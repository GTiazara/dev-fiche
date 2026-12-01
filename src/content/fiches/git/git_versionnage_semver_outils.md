---
title: "Versionner un projet : SemVer, major, minor et patch"
description: "Comprendre le format X.Y.Z, choisir une hausse de version cohérente et comparer des outils de versionnage et de publication pour les projets logiciels."
technology: git
difficulty: debutant
tags: [versionnage, semver, poetry, commitizen, changesets, release]
publishedAt: 2026-12-01
updatedAt: 2026-12-01
draft: false
---

## Versionner un projet, à quoi ça sert ?

Une **version de projet** identifie un état publié du logiciel. Elle aide les personnes qui l'utilisent à savoir si une mise à jour apporte une correction, une fonctionnalité compatible ou un changement qui peut casser leur code.

Le versionnage sémantique, ou **SemVer**, est une convention pour exprimer cette compatibilité. Il ne remplace pas Git : Git conserve l'historique des modifications, tandis qu'un numéro de version décrit une publication. Le tag Git `v2.4.1` peut pointer vers le commit correspondant à la version `2.4.1`.

## Lire une version `X.Y.Z`

Pour un logiciel dont l'API est publiée et suivie, SemVer utilise `MAJOR.MINOR.PATCH` :

| Partie | Quand l'augmenter ? | Exemple depuis `2.4.1` |
| --- | --- | --- |
| **MAJOR** (`X`) | Changement incompatible avec l'API publique | `3.0.0` |
| **MINOR** (`Y`) | Nouvelle fonctionnalité compatible avec l'existant | `2.5.0` |
| **PATCH** (`Z`) | Correction compatible, sans nouvelle fonctionnalité incompatible | `2.4.2` |

Quand une partie augmente, les parties à sa droite reviennent à zéro. Ainsi, une hausse mineure de `2.4.1` donne `2.5.0`, et non `2.5.1`.

### Comment reconnaître une rupture ?

Supposons qu'une bibliothèque fournisse `calculer_total(prix, taxe)`. Si une version change la fonction pour exiger un troisième argument sans valeur par défaut, des programmes existants peuvent cesser de fonctionner : c'est une rupture, donc une hausse **MAJOR** selon SemVer.

À l'inverse, ajouter une nouvelle fonction sans changer le comportement des fonctions existantes peut être une hausse **MINOR**. Corriger un résultat erroné sans changer l'interface peut être **PATCH**.

La spécification SemVer s'applique à un logiciel qui déclare une API publique et suit ces règles. Le choix du numéro ne se déduit donc pas mécaniquement du nombre de commits : l'équipe doit identifier l'effet du changement sur les usages existants. Avant la version `1.0.0`, SemVer considère l'API comme instable et autorise davantage de changements incompatibles dans les versions mineures (`0.Y.Z`).

## Préversions et métadonnées

Une version en cours de test peut ajouter un suffixe précédé d'un tiret :

```text
2.5.0-alpha.1
2.5.0-beta.2
2.5.0-rc.1
2.5.0
```

`alpha`, `beta` et `rc` sont des conventions de nommage courantes : SemVer définit la syntaxe et l'ordre de précédence, mais ne prescrit pas ce cycle précis. Une préversion a une priorité inférieure à la version finale correspondante. Les métadonnées de build, après `+` (par exemple `2.5.0+build.42`), ne changent pas la priorité SemVer.

## Du changement à la publication

Un flux de travail simple peut être organisé ainsi :

1. Décrire ce qui a changé et vérifier si cela affecte la compatibilité.
2. Choisir la prochaine version (`PATCH`, `MINOR` ou `MAJOR`).
3. Mettre à jour la version déclarée et le journal des changements (`CHANGELOG.md`), si le projet en utilise un.
4. Construire et vérifier le paquet, puis créer un tag Git, souvent `vX.Y.Z`.
5. Publier l'artefact dans le registre ou le canal de distribution du projet.

Le tag, le numéro inscrit dans le manifeste (`pyproject.toml`, `package.json`, etc.) et la version réellement publiée doivent rester cohérents. Certaines chaînes d'outils automatisent plusieurs étapes ; il faut savoir si elles modifient les fichiers, créent un commit ou un tag, et publient effectivement le paquet.

## Outils utiles

| Outil | Pour quoi faire ? | À retenir |
| --- | --- | --- |
| **Poetry** | Augmenter la version d'un projet Python avec `poetry version patch`, `minor` ou `major` | La commande intégrée met à jour la version du projet dans la configuration Poetry. |
| **`poetry-bumpversion`** | Propager la version Poetry dans d'autres fichiers | Plugin tiers : il peut actualiser des chaînes configurées, par exemple `__version__` dans le paquet. Il ne choisit pas à lui seul la version selon les changements. |
| **Commitizen** | Déduire une hausse à partir des commits conventionnels, mettre à jour des fichiers et produire un changelog | Utile quand l'équipe suit une convention de commits et souhaite automatiser le bump et le journal. |
| **Changesets** | Décrire explicitement l'impact de changements, surtout dans un dépôt JavaScript/TypeScript multi-paquets | Chaque changeset indique quels paquets et quels niveaux de version seront concernés ; la commande de version met à jour versions et changelogs. |
| **semantic-release** | Automatiser les releases depuis les commits et la CI | Adapté à une publication entièrement automatisée ; la configuration détermine les commits pris en compte et les étapes de publication. |

### Exemple avec Poetry et son plugin

Poetry peut augmenter son propre champ de version :

```bash
poetry version patch
```

Si le projet répète aussi la version dans `mon_paquet/__init__.py`, le plugin tiers `poetry-bumpversion` permet de configurer cette propagation dans `pyproject.toml` :

```toml
[tool.poetry_bumpversion.file."mon_paquet/__init__.py"]
```

Le plugin se greffe à la commande `poetry version` et sait aussi effectuer un `--dry-run`. Sa documentation demande que la version dans le fichier cible corresponde d'abord à celle de la configuration Poetry. Vérifiez le dépôt du plugin, sa compatibilité avec votre version de Poetry et les fichiers réellement modifiés avant de l'adopter.

### Quel outil choisir ?

- Projet Python simple : commencer par `poetry version` si Poetry est déjà utilisé.
- Version répétée dans plusieurs fichiers Python : envisager `poetry-bumpversion` et vérifier son comportement sur un essai à blanc.
- Équipe Python qui formalise ses messages de commit : regarder **Commitizen**.
- Monorepo JavaScript/TypeScript avec paquets publiés séparément : regarder **Changesets**.
- Pipeline qui doit décider et publier sans intervention manuelle : envisager **semantic-release**, après avoir défini précisément les règles et permissions de publication.

Un outil ne peut pas savoir si un changement est réellement rétrocompatible sans règles adaptées au projet et une description fiable des changements. Automatisez les tâches répétitives, mais faites relire la décision de compatibilité.

## SemVer et versions Python

SemVer est une convention générale. Les outils de packaging Python attendent des identifiants de version conformes à **PEP 440**. Les formats usuels sont proches, mais pas identiques : une préversion Python s'écrit souvent `2.5.0rc1` ou `2.5.0a1`, et une version de développement `2.5.0.dev1`. Si le projet publie sur PyPI, suivez PEP 440 et vérifiez les conventions de Poetry et de l'outil de publication.

## À retenir

- `MAJOR.MINOR.PATCH` communique l'effet d'une nouvelle version sur la compatibilité : rupture, fonctionnalité compatible, correction compatible.
- Incrémenter une partie remet les suivantes à zéro : `2.4.1` → `2.5.0` pour une nouveauté compatible.
- SemVer concerne le contrat public d'un logiciel ; Git, les tags et les outils de release servent à suivre et publier les états du projet.
- Poetry sait augmenter sa version ; `poetry-bumpversion` propage cette version dans d'autres fichiers. Commitizen, Changesets et semantic-release répondent à des flux de release différents.
- Pour un paquet Python, tenir compte de PEP 440, en particulier pour les préversions.

## Sources fiables

- [Spécification SemVer 2.0.0](https://semver.org/lang/fr/)
- [Documentation Poetry : gestion de version](https://python-poetry.org/docs/cli/#version)
- [`poetry-bumpversion` sur PyPI](https://pypi.org/project/poetry-bumpversion/)
- [Documentation Commitizen : bump de version](https://commitizen-tools.github.io/commitizen/commands/bump/)
- [Guide Changesets : démarrage](https://changesets.dev/guide/getting-started)
- [Documentation semantic-release](https://semantic-release.gitbook.io/semantic-release/)
- [PEP 440 : identification et dépendances de version Python](https://peps.python.org/pep-0440/)
- [Guide Python Packaging : versionnage](https://packaging.python.org/en/latest/discussions/versioning/)

