---
title: "Fusionner proprement deux branches en local"
description: "Préparer l'arbre, simuler le merge avec merge-tree, fusionner deux branches locales, gérer fast-forward ou commit de fusion, puis vérifier."
technology: git
difficulty: debutant
tags:
  - git
  - merge
  - branches
  - fast-forward
  - merge-tree
  - local
publishedAt: 2026-11-30
updatedAt: 2026-12-03
draft: false
---

## Définition

Un **merge** local intègre l'historique d'une branche **source** dans la branche **cible** (celle sur laquelle vous êtes placé). Git ne réécrit pas les commits déjà présents : il avance la cible, ou crée un **commit de fusion** à deux parents.

Sens de la commande : on se place sur la **destination**, puis on merge la **branche à intégrer**.

```bash
git switch main                 # cible = où on veut le résultat
git merge feature-login         # source = ce qu'on apporte
```

Après coup, `main` contient le travail de `feature-login`. La branche source existe toujours jusqu'à suppression volontaire.

Pour un écart *ahead/behind* avec le distant, voir la fiche branches divergentes. Pour les marqueurs de conflit en détail, la fiche conflits.

## Préparer un merge propre

Git déconseille de merger avec des modifications locales non triviales non commitées : en cas de conflit, `merge --abort` peut mal restaurer l'état d'avant.

```bash
git status                      # working tree propre
# sinon : commit, ou git stash push -u -m "avant merge"

git fetch origin                # si la cible doit coller au distant
git switch main
git pull                        # ou : git merge origin/main  (cible à jour)
```

Vérifier ce qui va entrer :

```bash
git log --oneline main..feature-login    # commits de la source absents de main
git diff main...feature-login            # diff depuis l'ancêtre commun (trois points)
```

## Simuler le merge (dry-run)

`git merge` n'a pas de `--dry-run`. Pour voir **comment** la fusion se passerait **sans** toucher à l'index ni aux fichiers du disque, utiliser `git merge-tree` (même moteur qu'un vrai merge : contenus, renommages, etc.) :

```bash
# Cible en premier, source en second (comme si on était sur main)
git merge-tree --write-tree main feature-login
echo $?    # 0 = fusion propre ; 1 = conflits ; autre = erreur
```

| Résultat | Ce que vous voyez |
| --- | --- |
| Fusion propre | Une ligne : l'OID de l'arbre résultant ; code de sortie `0` |
| Conflits | OID, puis infos sur les fichiers en conflit et messages du type `CONFLICT (…)`; code `1` |

Pour une lecture humaine des conflits seulement :

```bash
git merge-tree --write-tree --name-only --messages main feature-login
```

`--quiet` ne garde que le code de sortie (pratique en script : « est-ce que ça mergerait sans conflit ? »).

Alternative qui **modifie** l'arbre de travail, sans commit : `git merge --no-commit feature-login`, inspecter, puis `git merge --abort`. Ce n'est pas un vrai dry-run : préférer `merge-tree` pour une simulation sans effet de bord.

## Enchaînement type

```bash
git switch main
git log --oneline main..feature-login    # ce qui va entrer
git diff main...feature-login            # revue du contenu avant fusion (trois points)
git merge-tree --write-tree --name-only --messages main feature-login   # simulation
git merge feature-login
# tests / build du projet
git log --oneline --graph -10
git branch -d feature-login              # optionnel : branche locale devenue inutile
```

Message de commit de fusion par défaut : `Merge branch 'feature-login'`. On peut le préciser :

```bash
git merge feature-login -m "Merge branch 'feature-login' : auth par e-mail"
```

## Fast-forward ou commit de fusion

Deux cas décrits dans Pro Git et `git-merge` :

| Situation | Comportement par défaut (`--ff`) | Résultat |
| --- | --- | --- |
| La source est **directement devant** la cible (pas de commits exclusifs sur la cible) | *Fast-forward* | Le pointeur de la cible avance ; **pas** de commit de merge |
| Les deux branches ont **divergé** | Merge à trois voies | Nouveau commit avec **deux parents** |

```bash
git merge feature-login                 # ff si possible, sinon commit de merge
git merge --no-ff feature-login         # toujours un commit de merge (historique de feature visible)
git merge --ff-only feature-login       # refuse si un vrai merge serait nécessaire
```

`--no-ff` est fréquent quand on veut **garder la trace** qu'une feature est entrée d'un bloc (politique d'équipe / GitHub « Create a merge commit »). `--ff-only` protège une branche qu'on ne veut avancer que sans divergence.

## Si Git s'arrête sur des conflits

```text
Automatic merge failed; fix conflicts and then commit the result.
```

```bash
git status                              # fichiers « both modified », etc.
# Éditer : retirer <<<<<<< ======= >>>>>>>
git add chemin/du/fichier
git commit                              # conclut le merge (message prérempli)
# équivalent moderne : git merge --continue

# Tout annuler et revenir à l'état d'avant le merge :
git merge --abort
```

Pendant un merge, `ours` = branche cible (où vous étiez), `theirs` = branche fusionnée. Ce n'est **pas** le même sens que pendant un rebase.

## Options utiles au quotidien

```bash
git merge --no-commit feature-login     # fusionne l'arbre, sans commit : inspecter avant
git merge --squash feature-login        # applique les changements sans garder l'historique source
git commit -m "Ajoute la connexion e-mail"   # un seul commit sur la cible après --squash
```

`--squash` ne crée pas de merge commit : utile pour intégrer une branche brouillon en **un** commit propre. La source n'est pas marquée comme « mergée » au sens graphe (pas de lien de parents) : à utiliser en connaissance de cause.

## Après le merge

```bash
git status
git log --oneline --graph -15
# lancer les tests / le build du projet
git push origin main                    # si la cible est suivie sur le distant
```

Ne poussez qu'une fois le résultat vérifié. Supprimer la branche distante de feature seulement si l'équipe n'en a plus besoin : `git push origin --delete feature-login`.

## À retenir

- Se placer sur la **cible**, revoir avec `log` / `diff …` (trois points), simuler avec `merge-tree`, puis `git merge <source>` ; arbre **propre** avant de commencer.
- `git merge-tree --write-tree <cible> <source>` : dry-run sans toucher au disque (`0` propre, `1` conflits).
- *Fast-forward* = avance du pointeur ; sinon commit de fusion à deux parents.
- `--no-ff` force un commit de merge ; `--ff-only` refuse tout sauf un avance simple.
- Conflits : éditer, `git add`, `git commit` (ou `merge --continue`) ; `merge --abort` pour annuler.
- Vérifier le graphe et les tests avant de pousser ; `-d` pour retirer la branche locale finie.

## Sources

- [Pro Git — Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [git-merge](https://git-scm.com/docs/git-merge) (`--ff`, `--no-ff`, `--ff-only`, `--abort`, `--continue`, `--squash`)
- [git-merge-tree](https://git-scm.com/docs/git-merge-tree) (simulation sans index ni working tree)
- [merge-options](https://git-scm.com/docs/merge-options)
