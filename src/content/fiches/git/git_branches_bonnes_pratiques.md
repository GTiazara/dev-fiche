---
title: "Branches Git : conventions de nommage et bonnes pratiques"
description: "Choisir entre feature/, fix/, chore/ ou release/, comprendre les conventions usuelles et créer une branche depuis la bonne base, étape par étape."
technology: git
difficulty: debutant
tags:
  - git
  - branches
  - workflow
  - bonnes-pratiques
publishedAt: 2026-12-01
updatedAt: 2026-12-01
draft: false
---

## Pourquoi créer une branche ?

Vous voulez ajouter une recherche par tags sans modifier immédiatement la version commune du projet. Une **branche** permet d'enregistrer ce travail séparément, de le faire relire, puis de l'intégrer lorsqu'il est prêt.

Un **commit** est un enregistrement de l'état du projet. Une branche est un nom qui désigne un commit et avance à chaque nouveau commit réalisé sur cette branche.

```text
Avant le travail :
A --- B                  main et feature/recherche-par-tags

Après deux commits sur la nouvelle branche :
A --- B                  main
       \
        C --- D          feature/recherche-par-tags
```

Les lettres représentent des commits. Créer la branche ajoute un nom sur `B`, pas une copie complète du projet. Les commits `C` et `D` font ensuite avancer uniquement la nouvelle branche : `main` reste sur `B`.

**Créer une branche ne crée pas de commit et ne publie rien sur Internet.** Les modifications non enregistrées ne sont pas non plus automatiquement rangées à part : elles peuvent vous suivre lors d'un changement de branche. C'est pourquoi on vérifie d'abord `git status`.

## Choisir un préfixe selon l'objectif

Un préfixe est la partie du nom placée avant `/`. Il répond à la question : **pourquoi ce changement existe-t-il ?**

**Il n'existe pas de liste officielle des préfixes Git.** Les conventions ci-dessous sont rencontrées dans les workflows et les équipes ; elles ne constituent ni un classement de popularité ni une liste obligatoire.

### Les conventions de base

| Préfixe | Quand l'utiliser | Exemple |
| --- | --- | --- |
| `feature/` ou `feat/` | Ajouter une fonctionnalité | `feature/recherche-par-tags` |
| `fix/` ou `bugfix/` | Réparer un comportement incorrect | `fix/menu-mobile-inaccessible` |
| `hotfix/` | Corriger un incident urgent en production | `hotfix/connexion-impossible` |
| `chore/` | Effectuer une maintenance sans ajouter de fonctionnalité ni corriger de bug | `chore/config-version-2.1.0` |
| `release/` | Préparer une livraison, si le workflow prévoit ces branches | `release/2.1.0` |

Par exemple, **ajouter** un filtre par tags relève de `feature/`. **Réparer** un filtre qui renvoie les mauvais résultats relève de `fix/`. Pour les variantes comme `feature/` et `feat/`, retenez la forme déjà utilisée dans le dépôt plutôt que d'alterner.

**Git ne donne aucun pouvoir particulier à ces mots.** Une branche `hotfix/` ne déploie pas automatiquement une correction et n'accorde pas de priorité. Seules les règles de l'équipe ou une automatisation du projet peuvent lui donner un traitement particulier.

### Les catégories techniques utilisées par certaines équipes

Pour préciser la maintenance, des équipes reprennent aussi des catégories employées dans les messages de commit :

| Préfixe possible | Quand l'utiliser | Exemple |
| --- | --- | --- |
| `docs/` | Rédiger ou corriger la documentation | `docs/installation-linux` |
| `refactor/` | Réorganiser du code sans changer son comportement attendu | `refactor/validation-formulaire` |
| `perf/` | Améliorer les performances | `perf/recherche-catalogue` |
| `test/` | Ajouter ou remanier des tests | `test/validation-formulaire` |
| `build/` | Modifier les outils de construction ou de packaging | `build/config-vite` |
| `ci/` | Modifier l'intégration ou le déploiement continus (CI/CD) | `ci/verification-build` |
| `deps/` | Mettre à jour des dépendances | `deps/mise-a-jour-astro` |
| `style/` | Changer le formatage du code, sans modifier son comportement | `style/formatage-typescript` |
| `revert/` | Annuler des changements précédemment intégrés | `revert/nouveau-menu` |

Vous n'avez pas besoin de toutes ces catégories. Une équipe peut utiliser `chore/` pour les dépendances, une autre `deps/`. De même, `style/` désigne ici le **formatage du code** : réparer un affichage CSS cassé reste plutôt un `fix/`.

GitHub Flow recommande des noms courts et descriptifs, mais n'impose pas ces préfixes. La convention communautaire **Conventional Branch** formalise notamment `feature/`, `bugfix/`, `hotfix/`, `release/` et `chore/` ; elle n'est pas une règle de Git et n'impose pas le tableau technique ci-dessus.

### Ne pas confondre branche et message de commit

**Conventional Commits** définit une syntaxe pour les messages de commit, pas pour les branches. Un projet peut adopter l'une des conventions sans adopter l'autre :

```text
Nom de branche :    feature/recherche-par-tags
Message de commit : feat: ajouter la recherche par tags
```

Le `/` sépare les parties du nom de branche. Le `:` appartient ici au message de commit ; il est interdit dans un nom de branche Git.

### Exemple : mettre à jour des fichiers de configuration

**Le type de fichier ne détermine pas le préfixe : c'est l'intention du changement qui compte.**

| Ce que vous voulez faire | Nom de branche possible |
| --- | --- |
| Mettre à jour les numéros de version dans la configuration | `chore/config-version-2.1.0` |
| Réparer une configuration qui empêche le démarrage | `fix/config-demarrage` |
| Modifier les options de construction du projet | `build/config-compilation` |
| Modifier la configuration des tests automatisés sur GitHub Actions | `ci/verification-tests` |
| Préparer toute la livraison 2.1.0 : version, notes et stabilisation | `release/2.1.0`, seulement si le workflow le prévoit |

Pour le premier cas, après avoir sélectionné et actualisé la bonne branche de départ comme dans le guide ci-dessous :

```bash
git switch -c chore/config-version-2.1.0
```

Le nom indique une maintenance liée à la version. Il ne crée ni livraison ni **tag** : un tag est un repère de version distinct d'une branche.

## Construire un nom lisible

```text
feature/321-recherche-par-tags
   |     |          |
 type  ticket     objectif
```

`321` est ici le numéro d'un ticket de suivi ; il est facultatif. Sans ticket, `feature/recherche-par-tags` suffit.

Privilégiez les minuscules, les tirets et quelques mots précis, sans espaces ni accents pour faciliter l'utilisation dans les outils. Les points conviennent aux versions, comme dans `release/2.1.0`. `fix/menu-mobile-inaccessible` explique le travail ; `fix/truc`, `test2` et `ma-branche` ne l'expliquent pas.

Évitez les noms qui ne diffèrent que par la casse, comme `Feature/menu` et `feature/menu`. Si votre plateforme attend un format particulier pour associer les tickets, respectez-le : GitLab documente par exemple le format `321-description` avec le numéro au début.

## Exemple guidé : créer et partager une fonctionnalité

**Prérequis :** un dépôt déjà cloné, un distant nommé `origin`, une branche principale `main` qui suit `origin/main` et les droits nécessaires pour publier une branche. Adaptez ces noms si le projet utilise autre chose. Les commandes se lancent dans le dossier du dépôt.

### 1. Vérifier le travail en cours

```bash
git status
```

Si Git signale des modifications, terminez et enregistrez ce travail sur la branche appropriée, ou mettez-le temporairement de côté avant de continuer. Ne supprimez pas des fichiers pour obtenir un état propre.

### 2. Partir de la bonne version

```bash
git switch main
git pull --ff-only
```

- `switch main` sélectionne la branche principale.
- `pull --ff-only` récupère les nouveautés de son amont et avance `main` si son historique le permet, sans créer de commit de fusion.

**Si une commande échoue, arrêtez-vous avant la suivante.** Si `pull` signale une divergence, traitez-la avant de créer la branche : voir la [fiche sur les branches divergées](/fiches/git_branches_divergentes).

La branche de départ compte plus que le préfixe. Si vous créez une nouvelle branche depuis une fonctionnalité encore inachevée, elle héritera aussi de ses commits.

### 3. Créer la branche et la sélectionner

```bash
git switch -c feature/recherche-par-tags
git branch --show-current
```

`-c` demande la création. La seconde commande doit afficher `feature/recherche-par-tags` : les prochains commits seront enregistrés sur cette branche.

À distinguer : `git branch nom` crée seulement une branche, alors que `git switch -c nom` la crée **et** vous place dessus.

### 4. Modifier, vérifier, puis enregistrer

Implémentez maintenant la recherche par tags et lancez les tests adaptés au projet. Puis examinez vos changements :

```bash
git diff
git add -p
git diff --cached
git commit -m "Ajouter la recherche par tags"
```

- `diff` montre les modifications non préparées des fichiers déjà suivis.
- `add -p` propose de sélectionner les modifications par morceaux : `y` pour inclure, `n` pour laisser de côté.
- `diff --cached` montre exactement ce qui entrera dans le commit.
- `commit` enregistre cette sélection **localement**.

Pour les nouveaux fichiers, utilisez aussi `git status` : ils ne sont pas inclus par `add -p`. Ajoutez-les explicitement avec `git add` suivi de leurs chemins.

### 5. Publier la branche

```bash
git push -u origin feature/recherche-par-tags
```

`origin` désigne le dépôt distant. `-u` associe la branche locale à la branche distante de même nom : cette association est appelée **amont** (*upstream*). Pour les prochains envois de commits sur cette branche, `git push` suffira.

Vous avez maintenant partagé votre travail, mais **vous n'avez pas encore modifié `main` sur le distant**.

### 6. Faire relire et intégrer

Sur GitHub, ouvrez une **pull request** de `feature/recherche-par-tags` vers `main`. Sur GitLab, cette demande s'appelle une **merge request**. Elle permet de discuter des changements, de consulter les tests automatisés et d'approuver leur intégration.

Gardez la demande centrée sur la recherche par tags. Une correction de menu sans rapport mérite une autre branche : elle sera plus simple à relire et pourra être intégrée indépendamment.

Gardez aussi les branches aussi courtes que possible dans le temps : de petits changements relus régulièrement limitent l'écart avec la branche principale.

### 7. Nettoyer après l'intégration

Une fois la demande fusionnée, supprimez la branche distante depuis l'interface de la plateforme, si elle n'a pas déjà été supprimée automatiquement. Puis, avec un état de travail propre :

```bash
git switch main
git pull --ff-only
git fetch --prune origin
git branch -d feature/recherche-par-tags
```

On revient d'abord sur `main`, car Git refuse de supprimer la branche actuellement utilisée. `fetch --prune` nettoie les références locales aux branches supprimées du distant ; il ne supprime pas vos branches locales.

Si `-d` refuse la suppression, ne remplacez pas automatiquement par `-D`, qui force l'opération. Cela peut arriver après une intégration par **squash** : les changements ont été regroupés dans un nouveau commit, et Git ne reconnaît pas les commits d'origine comme fusionnés. Vérifiez la demande et le contenu intégré avant de décider.

## Pièges à connaître

### Le nom est valide, mais pas forcément pertinent

Git interdit notamment les espaces, `..`, `:`, `?` et `*` dans un nom de branche. Cette commande vérifie la syntaxe :

```bash
git check-ref-format --branch feature/recherche-par-tags
```

Pour cet exemple valide, elle affiche `feature/recherche-par-tags` et réussit. Un nom invalide provoque une erreur. Ce contrôle ne dit pas si le nom décrit bien votre travail, ni si la branche existe déjà.

### Le `/` ne crée pas une branche parente

`feature/recherche-par-tags` est **un seul nom de branche**. Vous n'avez pas besoin de créer `feature` auparavant. Au contraire, une branche nommée exactement `feature` peut entrer en conflit avec le nom `feature/recherche-par-tags`.

En revanche, `feature/recherche` et `feature/menu` peuvent coexister. Le préfixe commun sert à les regrouper visuellement, pas à partager automatiquement leur contenu.

### `hotfix/` ne choisit pas la version à réparer

Une correction urgente doit partir de la ligne de code réellement concernée. Dans un flux simple, ce peut être `main`. Dans Gitflow, les fonctionnalités partent généralement de `develop` et les hotfixes de `main`, puis sont reportés dans les autres branches concernées.

Gitflow est un modèle plus complexe, pas une obligation ni un prérequis aux préfixes. **Suivez le workflow du projet ; ne déduisez pas la base du seul nom `hotfix/`.**

## À retenir

- Une branche donne un nom à une ligne de travail ; créer ce nom ne crée ni commit ni publication.
- `feature/` ajoute, `fix/` répare, `hotfix/` signale une urgence, `chore/` entretient et `release/` prépare une livraison.
- `docs/`, `test/`, `ci/`, `build/` et les autres catégories précisent l'intention si l'équipe les utilise.
- Pour un fichier de configuration comme pour du code, choisissez selon l'objectif, pas selon l'extension du fichier.
- Les noms de branches et les messages Conventional Commits sont deux conventions distinctes.
- Choisissez un nom descriptif et une base adaptée au projet, avec un état de travail propre.
- `git switch -c` crée et sélectionne ; `git commit` enregistre ; `git push -u` publie et définit l'amont.
- Une branche courte et centrée sur un objectif facilite la relecture.
- Après intégration, revenez sur `main` avant de supprimer la branche locale.

## Sources

- [GitHub Docs — GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitLab Docs — noms de branches et association aux tickets](https://docs.gitlab.com/user/project/repository/branches/#name-your-branch)
- [Conventional Branch — convention communautaire de nommage des branches](https://conventionalbranch.org/)
- [Conventional Commits — convention des messages de commit, distincte du nommage des branches](https://www.conventionalcommits.org/en/v1.0.0/)
- [Documentation Git — `git-switch`](https://git-scm.com/docs/git-switch)
- [Documentation Git — `git-branch`](https://git-scm.com/docs/git-branch)
- [Documentation Git — `git-check-ref-format`](https://git-scm.com/docs/git-check-ref-format)
- [Pro Git — Branches in a Nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [Atlassian — Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
- [Atlassian — Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
