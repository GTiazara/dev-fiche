---
title: "git stash : mettre son travail de côté, le retrouver et ne rien perdre"
description: "Fiche complète sur git stash : push, list, show, pop, apply, drop, branch, options -u -k -S -p, cas d'usage, pièges et récupération d'un stash perdu."
technology: git
difficulty: debutant
tags:
  - git
  - stash
  - working-tree
  - index
  - branches
  - terminal
publishedAt: 2026-12-10
updatedAt: 2026-12-10
draft: false
---

## Définition

`git stash` **enregistre** vos modifications en cours (fichiers modifiés et état de l'index), puis **remet** le dossier de travail dans l'état du dernier commit (`HEAD`). Vous obtenez un arbre **propre** sans avoir fait de commit. Plus tard, vous **réappliquez** ce travail, éventuellement sur un autre commit ou une autre branche.

Image simple : un tiroir. On y range un travail inachevé pour libérer le bureau, et on le ressort quand on veut.

Cas typiques :

- changer de branche alors que Git refuse (« vos modifications seraient écrasées ») ;
- faire un `pull --rebase` ou un `rebase` qui exige un arbre propre ;
- traiter une urgence (hotfix) sans commiter un travail à moitié fini ;
- tester un morceau de modifications isolément.

## Mots-clés

| Terme | Sens |
| --- | --- |
| Working tree | Les fichiers tels qu'ils sont sur le disque |
| Index (*staging area*) | Ce qui est prêt à partir au prochain commit (`git add`) |
| Fichier suivi / non suivi | Déjà connu de Git, ou nouveau (`??` dans `git status -s`) |
| Entrée de stash | Un « paquet » enregistré, nommé `stash@{n}` |
| `stash@{0}` | L'entrée la plus récente ; `stash@{1}` celle d'avant, etc. |

D'après la doc, une entrée est un **commit** particulier : un arbre pour le disque, un autre pour l'index, rattachés au `HEAD` du moment. Le dernier stash est dans `refs/stash`, les précédents dans son reflog. Conséquence importante : un stash **reste dans le dépôt local**. Il n'est ni poussé (`git push`) ni cloné.

## Cycle de base

```bash
git stash                 # équivaut à git stash push
git status                # arbre propre
# ... changer de branche, pull, hotfix ...
git stash pop             # remet le travail et supprime l'entrée
```

`git stash` sans argument ne range **que les fichiers suivis**. Les nouveaux fichiers (`??`) restent sur le disque tant qu'on n'ajoute pas `-u`.

## Ranger : `git stash push`

```bash
git stash push -m "essai filtre région"        # avec un message (recommandé)
git stash push -u -m "inclut les nouveaux fichiers"
git stash push -m "juste ce fichier" -- src/app.py
git stash push -S -m "seulement ce qui est staged"
git stash push -k -m "garde l'index en place"
git stash push -p                              # choix morceau par morceau
```

| Option | Effet |
| --- | --- |
| `-m "texte"` | Message pour reconnaître l'entrée dans la liste |
| `-u` / `--include-untracked` | Range aussi les fichiers **non suivis** |
| `-a` / `--all` | Range aussi les fichiers **ignorés** (`.gitignore`) : à manier avec prudence |
| `-S` / `--staged` | Range **uniquement** ce qui est dans l'index (comme un commit, mais dans le stash) |
| `-k` / `--keep-index` | Range tout, mais **laisse** l'index (staged) en place |
| `-p` / `--patch` | Choix interactif des morceaux (*hunks*) à ranger |
| `-- chemin` | Limite le stash à ces fichiers ou dossiers |
| `-q` | Mode silencieux |

Sans `-m`, l'entrée s'appelle `WIP on <branche> : <commit>` : difficile à distinguer au bout de quelques stash.

`git stash save "msg"` existe encore mais est **déprécié** au profit de `git stash push -m "msg"`.

## Voir ce qu'on a rangé

```bash
git stash list
git stash show                 # résumé (diffstat) du plus récent
git stash show -p              # diff complet
git stash show -p stash@{1}    # une entrée précise
git stash show -u              # inclut les fichiers non suivis du stash
```

Sortie type de `list` :

```text
stash@{0}: On main: essai filtre région
stash@{1}: WIP on feature-login: 6ebd0e2 Ajoute le formulaire
```

La ligne donne l'indice, la branche d'origine et le message (ou le dernier commit). On peut écrire simplement `1` pour `stash@{1}`.

## Remettre : `pop` ou `apply`

```bash
git stash pop                  # applique le plus récent PUIS le supprime
git stash apply                # applique SANS supprimer
git stash pop stash@{2}        # une entrée précise
git stash apply stash@{1}
git stash pop --index          # essaie de restaurer aussi ce qui était staged
```

| Commande | Entrée supprimée ? | Usage |
| --- | --- | --- |
| `pop` | Oui, **si** l'application réussit sans conflit | Cas courant |
| `apply` | Non | Tester, ou réappliquer sur plusieurs branches |
| `--index` | — | Retrouver les fichiers déjà `git add` comme staged |

Sans `--index`, tout revient comme **modifications non indexées** : le staged d'origine est perdu (les changements sont là, mais à ré-ajouter). Le réglage `stash.index true` rend `--index` automatique.

La doc précise que, pour `pop`, le dossier de travail doit correspondre à l'index (rien de modifié non indexé qui gênerait). En pratique, réappliquez sur un arbre propre : un arbre sale qui touche les mêmes fichiers mène aux conflits.

## Supprimer

```bash
git stash drop                 # supprime stash@{0}
git stash drop stash@{1}
git stash clear                # vide TOUTE la pile (à éviter sans vérifier)
```

`clear` et `drop` sont difficiles à annuler : voir plus bas pour la récupération.

## Reprendre sur une branche dédiée

```bash
git stash branch correctif-filtre stash@{0}
```

Crée la branche `correctif-filtre` **à partir du commit où le stash a été fait**, y applique le stash, puis le supprime si l'application réussit. C'est la sortie de secours quand `apply` produit des conflits parce que la branche d'origine a trop changé.

## Conflits

Un `pop` ou `apply` peut entrer en conflit avec l'état actuel. Dans ce cas :

1. Git écrit les marqueurs `<<<<<<<` / `=======` / `>>>>>>>` dans les fichiers (« Updated upstream » et « Stashed changes ») ;
2. le stash **n'est pas supprimé** (code de sortie `1`) ;
3. vous résolvez les fichiers, vous les ajoutez (`git add`), puis vous supprimez vous-même l'entrée devenue inutile :

```bash
git stash drop stash@{0}
```

Détail des marqueurs et de la résolution : fiche conflits Git.

## Cas d'usage pas à pas

### Changer de branche avec un travail en cours

```bash
git stash push -u -m "wip formulaire"
git switch autre-branche
# ... travail ...
git switch ma-branche
git stash pop
```

### Mettre à jour avant de poursuivre (pull / rebase)

```bash
git stash push -u -m "avant pull"
git pull --rebase
git stash pop
```

Variante sans stash manuel : `git pull --rebase --autostash` (fiche sur les stratégies de pull).

### Urgence : hotfix

```bash
git stash push -u -m "feature en cours"
git switch -c hotfix/prod main
# corriger, commiter, pousser
git switch ma-feature
git stash pop
```

### Tester un commit partiel (`--keep-index`)

Vous avez deux changements dans un fichier et voulez ne commiter que le premier, après l'avoir testé seul :

```bash
git add -p fichier            # ne stager que la première partie
git stash push --keep-index   # range le reste, garde le staged
# lancer les tests sur la partie 1
git commit -m "Première partie"
git stash pop                 # retrouver la suite
```

### Mettre de côté une idée sans rapport (`--staged`)

Vous codez une grosse fonctionnalité et repérez un petit bug ailleurs :

```bash
git add -p fichier            # stager seulement la correction sans rapport
git stash push --staged -m "bug typo header"
# terminer la fonctionnalité, commiter
git switch correctif-typo
git stash pop
```

## Stash ou commit temporaire ?

| | `git stash` | Commit `WIP` sur une branche |
| --- | --- | --- |
| Visible dans l'historique | Non | Oui |
| Poussable / partageable | Non (local) | Oui |
| Sauvegarde si le disque lâche | Non | Seulement si poussé |
| Risque d'oubli | Élevé (liste cachée) | Plus faible |

Un stash est fait pour du **court terme**. Pour plusieurs jours de travail, ou pour sauvegarder sur le serveur, un commit sur une branche vaut mieux.

## Pièges fréquents

| Piège | Pourquoi / quoi faire |
| --- | --- |
| Nouveau fichier absent du stash | Sans `-u`, les fichiers non suivis ne sont pas rangés |
| Staged perdu au retour | Utiliser `pop --index` (ou `stash.index true`) |
| Empiler sans message | Toujours `-m` ; vérifier avec `git stash list` avant `pop` |
| `pop` sur la mauvaise entrée | Cibler `stash@{n}`, relire `git stash show -p` avant |
| `-a` qui range des ignorés (`node_modules`, `.env`) | Préférer `-u` sauf besoin précis |
| Croire que le stash est sauvegardé | Local au dépôt, jamais poussé |
| `git stash clear` par réflexe | Vide tout ; vérifier d'abord `list` |

## Retrouver un stash supprimé par erreur

Le stash est un commit : même après `drop`, il reste dans la base d'objets jusqu'au nettoyage automatique de Git (*garbage collection*). `git stash drop` affiche le SHA de l'entrée supprimée — notez-le, il permet de la remettre :

```bash
git stash drop
# refs/stash@{0} supprimé (e9360f4d0978c955464817d9946febd88ab137a1)
git stash apply e9360f4d0978c955464817d9946febd88ab137a1
```

Si vous n'avez pas le SHA, la doc propose de chercher les commits inaccessibles :

```bash
git fsck --unreachable |
  grep commit | cut -d' ' -f3 |
  xargs git log --merges --no-walk --grep=WIP
```

Pas de garantie : après un nettoyage, ces objets peuvent avoir disparu.

## Réglages utiles

| Réglage | Effet |
| --- | --- |
| `stash.index` | `true` : `pop` / `apply` se comportent comme avec `--index` |
| `stash.showIncludeUntracked` | `true` : `git stash show` montre aussi les fichiers non suivis |
| `stash.showPatch` | `true` : `git stash show` affiche le diff complet par défaut |
| `stash.showStat` | `true` par défaut : résumé diffstat |

```bash
git config --global stash.showPatch true
```

## Aller plus loin : export et import

Dans les versions récentes de Git (ajout noté dans le manuel à partir de la 2.51), `git stash export` transforme des stash en une chaîne de commits transférable avec les mécanismes normaux `fetch` / `push`, et `git stash import <commit>` les réimporte :

```bash
git stash export --to-ref refs/stashes/mes-stash   # exporte tous les stash dans une référence
git stash import refs/stashes/mes-stash            # les réimporte (ex. sur une autre machine)
```

À réserver aux besoins avancés ; pour partager du travail, une branche reste plus simple. Vérifiez avec `git --version` : les versions plus anciennes ne connaissent pas ces sous-commandes.

Les sous-commandes `create` et `store` existent aussi, mais la doc les destine aux **scripts** : en usage normal, `push` suffit.

## À retenir

- `git stash push -m "…"` range le travail suivi et rend l'arbre propre ; `-u` ajoute les nouveaux fichiers.
- `list` / `show -p` pour savoir ce qu'il y a ; `pop` applique **et** supprime, `apply` applique seulement.
- `pop --index` retrouve le staged ; sinon tout revient en non-indexé.
- Conflit à la réapplication : le stash n'est pas supprimé, il faut `git stash drop` après résolution.
- `git stash branch <nom>` repart du commit d'origine quand `apply` est ingérable.
- `-S`, `-k`, `-p` et `-- chemin` servent à ranger une partie seulement.
- Un stash est **local** et de **courte durée** ; pour durer ou partager, utiliser une branche.
- Un stash supprimé peut souvent être retrouvé via son SHA ou `git fsck --unreachable`.

## Sources

- [git-stash — documentation officielle](https://git-scm.com/docs/git-stash) (sous-commandes, options, exemples, configuration, code de sortie)
- [Pro Git — Stashing and Cleaning](https://git-scm.com/book/en/v2/Git-Tools-Stashing-and-Cleaning)
- [git-config — section `stash.*`](https://git-scm.com/docs/git-config)
