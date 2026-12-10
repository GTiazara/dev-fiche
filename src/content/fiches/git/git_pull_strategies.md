---
title: "git pull : merge, rebase ou ff-only, choisir sa stratégie"
description: "Comprendre ce que fait git pull (fetch puis intégration), les stratégies --ff-only, --rebase et --no-rebase, et les régler avec pull.rebase, pull.ff et autostash."
technology: git
difficulty: intermediaire
tags:
  - git
  - pull
  - rebase
  - merge
  - fast-forward
  - configuration
publishedAt: 2026-12-10
updatedAt: 2026-12-10
draft: false
---

## Définition

`git pull` fait **deux choses** à la suite :

1. `git fetch` : télécharge les nouveaux commits du dépôt distant (met à jour `origin/…`) ;
2. une **intégration** de la branche amont dans votre branche courante.

C'est cette seconde étape qui a plusieurs **stratégies**. Quand votre branche locale n'a que du retard, toutes donnent le même résultat (simple avance). Elles diffèrent quand les branches ont **divergé** : chacune a des commits que l'autre n'a pas.

```text
          A---B  main (local)
         /
    D---E---F---G  origin/main
```

## Les stratégies

La doc `git-pull` en liste quatre principales :

| Commande | Ce que Git fait | Si les branches ont divergé |
| --- | --- | --- |
| `git pull --ff-only` | Avance uniquement en *fast-forward* | **Échoue**, rien n'est modifié |
| `git pull --rebase` | `fetch` puis `git rebase` | Rejoue vos commits **au-dessus** du distant |
| `git pull --no-rebase` | `fetch` puis `git merge` | Crée un **commit de fusion** |
| `git pull --squash` | `fetch` puis `git merge --squash` | Applique les changements sans commit de merge ; vous commitez ensuite |

Résultat sur l'exemple (commits locaux `A` `B`, distant `F` `G`) :

```text
merge   :   D---E---F---G-------M      M = commit de fusion, deux parents
                 \             /
                  A-----------B

rebase  :   D---E---F---G---A'--B'     A' B' = vos commits rejoués (nouveaux SHA)
```

- **merge** : rien n'est réécrit, mais l'historique se ramifie.
- **rebase** : historique linéaire, mais vos commits locaux changent d'identifiant. À réserver à des commits **pas encore partagés**.
- **ff-only** : le plus prudent. Git refuse tant que vous n'avez pas choisi consciemment.

## Quand utiliser quoi

| Situation | Choix courant |
| --- | --- |
| Mettre à jour `main` locale, sans commit à vous dessus | `git pull --ff-only` |
| Branche de travail personnelle, historique propre voulu | `git pull --rebase` |
| Branche partagée, ou équipe qui interdit de réécrire | `git pull --no-rebase` (merge) |
| Intégrer une branche brouillon en un seul commit | `git pull --squash`, puis `git commit` |

## Quand git pull refuse : « branches divergentes »

Sans stratégie choisie, un `pull` sur branches divergées s'arrête avec :

```text
astuce: Vous avez des branches divergentes et vous devez spécifier comment
astuce: les réconcilier. [...]
astuce:   git config pull.rebase false  # fusion
astuce:   git config pull.rebase true   # rebasage
astuce:   git config pull.ff only       # avance rapide seulement
fatal: Besoin de spécifier comment réconcilier des branches divergentes.
```

(Le texte est en français ou en anglais selon la langue de Git.) Ce n'est pas une panne : Git demande **laquelle des stratégies** appliquer. Trois sorties :

```bash
git pull --rebase           # pour cette fois
git pull --no-rebase        # pour cette fois
git config pull.rebase true # une fois pour ce dépôt (--global pour tous)
```

Pour comprendre l'écart avant de choisir, voir `git fetch` puis `git log --oneline --left-right HEAD...@{upstream}` (fiche sur les branches divergées).

## Régler une valeur par défaut

| Réglage | Effet |
| --- | --- |
| `pull.rebase true` | `git pull` fait toujours un rebase |
| `pull.rebase false` | `git pull` fait toujours un merge |
| `pull.rebase merges` | Rebase en conservant les commits de fusion locaux (`--rebase-merges`) |
| `pull.ff only` | N'accepte que le fast-forward (équivaut à `--ff-only`) |
| `pull.autoStash true` | Met de côté puis restaure vos modifications non commitées autour du pull |

```bash
git config --global pull.rebase true     # défaut personnel : rebase
git config pull.ff only                  # uniquement dans ce dépôt
git config --get pull.rebase             # relire la valeur
```

Une option en ligne de commande (`--rebase`, `--no-rebase`, `--ff-only`) l'emporte sur la configuration pour cet appel. Pour les cas où vous souhaitez un défaut par branche, la doc mentionne aussi `branch.<nom>.rebase`.

## Modifications non commitées : autostash

Un pull qui **rebase** refuse de travailler avec des modifications locales non commitées. Un pull qui **merge** les tolère si elles ne touchent pas les mêmes fichiers.

```bash
git pull --rebase --autostash
```

`--autostash` crée un stash temporaire, rebase, puis réapplique le stash. La réapplication peut elle-même provoquer des conflits : à utiliser en connaissance de cause. En réglage durable : `pull.autoStash true`.

## En cas de conflit pendant le pull

- Pull en **merge** : résoudre, `git add`, `git commit`, ou `git merge --abort`.
- Pull en **rebase** : résoudre, `git add`, `git rebase --continue`, ou `git rebase --abort`.

Dans les deux cas, on peut annuler sans risque tant qu'on n'a pas conclu. La résolution fichier par fichier est détaillée dans la fiche sur les conflits.

## Pull ou fetch + intégration manuelle

`git pull` cache l'étape d'intégration. Le faire en deux temps donne le temps de regarder :

```bash
git fetch origin
git log --oneline HEAD..origin/main      # ce qui arrive
git diff HEAD...origin/main              # son contenu
git rebase origin/main                   # ou : git merge origin/main
```

C'est équivalent à `git pull --rebase` (ou `--no-rebase`), avec un contrôle intermédiaire.

## À retenir

- `git pull` = `git fetch` + intégration (merge, rebase ou fast-forward seul).
- `--ff-only` : sûr, échoue en cas de divergence. `--rebase` : historique linéaire, commits locaux réécrits. `--no-rebase` : commit de fusion.
- Un message « branches divergentes » demande de **choisir** une stratégie, pas de réparer quelque chose.
- Défaut durable : `pull.rebase true|false` ou `pull.ff only` (`--global` pour tous vos dépôts).
- Rebase + modifications non commitées : `--autostash` ou `pull.autoStash`.
- Ne rebasez que des commits non partagés ; sinon préférez le merge.

## Sources

- [git-pull — documentation officielle](https://git-scm.com/docs/git-pull) (`--ff-only`, `--rebase`, `--no-rebase`, `--squash`, `--autostash`)
- [git-config — section `pull.*`](https://git-scm.com/docs/git-config) (`pull.rebase`, `pull.ff`, `pull.autoStash`)
- [git-rebase](https://git-scm.com/docs/git-rebase) et [git-merge](https://git-scm.com/docs/git-merge)
- [Pro Git — Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing) (risques sur historique publié)
