---
title: "Anaconda Distribution et Miniconda : comprendre les licences et migrer"
description: "Comprendre les conditions d'utilisation d'Anaconda Distribution et de Miniconda, puis migrer un environnement vers Miniforge et conda-forge."
technology: python
difficulty: intermediaire
tags: [python, conda, anaconda, miniforge, conda-forge, dependances]
publishedAt: 2026-12-11
updatedAt: 2026-12-11
draft: false
---

## Quelles conditions pour les distributions Anaconda ?

Les restrictions concernent surtout les **distributions fournies par Anaconda** et les dépôts de paquets auxquels elles donnent accès. Cela ne signifie pas que **Conda**, le gestionnaire d'environnements et de paquets, ni tous les paquets de son écosystème ont cessé d'être open source.

**Anaconda Distribution** est une distribution logicielle d'Anaconda, distincte du gestionnaire Conda. Selon les conditions d'Anaconda en vigueur depuis le 15 juillet 2025, son usage professionnel peut nécessiter un abonnement : les organisations à but lucratif de plus de 200 employés ou prestataires, affiliés compris, doivent souscrire au plan Business sauf si elles relèvent d'une catégorie admissible à l'usage gratuit.

**Miniconda** est un installateur plus léger, lui aussi fourni par Anaconda et soumis à sa propre licence. Son installation seule ne demande pas de licence commerciale, mais Miniconda pointe par défaut vers le dépôt de paquets d'Anaconda. Pour une organisation dépassant le seuil de 200 personnes, l'accès aux mises à jour de paquets depuis ces dépôts peut nécessiter une licence commerciale, sauf exception d'usage gratuit. Les versions récentes affichent une demande d'acceptation des conditions lors de l'accès aux dépôts d'Anaconda.

L'usage gratuit reste notamment prévu pour les particuliers à titre personnel non commercial, certains établissements d'enseignement et organismes admissibles, ainsi que les entreprises à but lucratif comptant au plus 200 employés ou prestataires, affiliés compris. Les règles dépendent donc à la fois de l'installateur, du dépôt utilisé et du statut de l'organisation. Vérifiez les textes officiels avant un usage professionnel.

## Distinguer les outils

| Nom | Rôle |
| --- | --- |
| **Conda** | Gestionnaire open source qui crée des environnements isolés et installe des paquets |
| **Anaconda Distribution** | Distribution logicielle d'Anaconda, distincte de Conda ; son usage professionnel et l'accès à ses dépôts sont soumis aux conditions d'Anaconda |
| **Miniconda** | Installateur léger d'Anaconda ; gratuit à installer, mais configuré par défaut pour utiliser les dépôts Anaconda dont l'accès peut être payant pour certaines organisations |
| **Miniforge** | Installateur communautaire minimal de Conda et Mamba, configuré pour utiliser conda-forge |
| **conda-forge** | Canal communautaire qui construit et distribue des paquets Conda ; ce n'est pas un gestionnaire ni un installateur |

Miniforge n'est donc pas un autre gestionnaire : après son installation, on utilise toujours `conda` ou `mamba`. Le changement porte surtout sur la distribution et le canal de paquets par défaut.

## Essayer conda-forge sans remplacer Anaconda

Pour tester le canal dans un environnement isolé, sans toucher à l'installation actuelle :

```bash
conda create --name essai-forge python=3 pandas --channel conda-forge --override-channels
conda activate essai-forge
conda list --show-channel-urls
```

`--override-channels` empêche Conda de consulter les canaux configurés ailleurs, notamment `defaults`, pendant cette création. Vérifiez ensuite les URL affichées par `conda list` : les paquets Conda installés pour cet essai doivent venir de `conda-forge`. Pour installer d'autres paquets dans cet environnement en répétant la même garantie, ajoutez `--channel conda-forge --override-channels` à la commande `conda install`.

## Recréer un environnement avec Miniforge

La migration ne consiste pas à copier le dossier d'une installation à l'autre. Exportez les dépendances demandées, installez Miniforge dans un répertoire distinct, puis recréez l'environnement. Gardez l'ancienne installation jusqu'à ce que le projet fonctionne dans le nouvel environnement.

### 1. Exporter les dépendances du projet

Depuis l'installation existante, remplacez `mon-projet` par le nom de l'environnement à migrer :

```bash
conda env export --from-history --name mon-projet > environment.yml
```

`--from-history` exporte les paquets explicitement demandés plutôt que toutes les dépendances résolues. Le fichier ne garantit donc pas les mêmes versions exactes. Ouvrez-le avant de le réutiliser : mettez `conda-forge` en canal et retirez `defaults` pour éviter de mélanger les deux écosystèmes.

Exemple de fichier à adapter :

```yaml
name: mon-projet
channels:
  - conda-forge
dependencies:
  - python=3.12
  - pandas
  - scikit-learn
```

Si l'environnement utilise des paquets installés avec `pip`, conservez la section `pip:` générée et vérifiez que ces paquets y figurent. L'export Conda ne peut pas toujours reconstituer les dépendances installées manuellement par d'autres moyens.

### 2. Installer Miniforge

Téléchargez l'installateur correspondant à votre système depuis la [page officielle de téléchargement de Miniforge](https://conda-forge.org/download/). L'installateur crée une nouvelle installation ; ne réutilisez pas le dossier d'Anaconda ou de Miniconda. Sur Windows, utilisez ensuite **Miniforge Prompt** ; sur Linux et macOS, ouvrez un nouveau terminal initialisé par l'installateur.

### 3. Recréer et vérifier l'environnement

Dans le nouveau terminal, vérifiez que la configuration des canaux ne réintroduit pas `defaults` :

```bash
conda config --show-sources
conda config --show channels
```

Miniforge configure normalement `conda-forge` comme canal par défaut. Si une ancienne configuration ajoute `defaults`, corrigez-la avant de continuer afin de ne pas mélanger les deux canaux. Placez-vous ensuite dans le dossier contenant `environment.yml` :

```bash
conda env create --file environment.yml
conda activate mon-projet
conda list --show-channel-urls
```

Vérifiez que les paquets Conda proviennent de `conda-forge`, puis lancez les tests ou le programme du projet. Les dépendances peuvent recevoir des versions différentes de celles de l'ancien environnement : comparez les résultats et ajustez le fichier YAML si nécessaire avant de supprimer l'ancienne installation.

Si l'export inclut des canaux autres que `conda-forge`, corrigez-les dans le fichier avant de créer l'environnement. Mélanger `defaults` et `conda-forge` dans un même environnement n'est pas une migration recommandée par la communauté conda-forge, car leurs paquets ne sont pas toujours compatibles.

## À retenir

- Conda et les licences individuelles des paquets ne se confondent pas avec les conditions d'accès aux distributions et dépôts d'Anaconda.
- Les conditions Anaconda peuvent exiger un abonnement professionnel selon le type et la taille de l'organisation ; vérifiez la politique en vigueur.
- **Miniforge** est un installateur ; **conda-forge** est un canal de paquets ; Conda reste le gestionnaire.
- Exportez les dépendances, examinez les canaux et recréez un environnement propre plutôt que de copier l'ancien.
- Ne mélangez pas `defaults` et `conda-forge` dans le même environnement ; validez le projet avant de supprimer l'ancienne installation.

## Sources fiables

- [Conditions d'utilisation d'Anaconda](https://www.anaconda.com/legal/terms/terms-of-service)
- [Informations légales et licences Anaconda](https://www.anaconda.com/legal)
- [Licence d'utilisation de Miniconda](https://www.anaconda.com/legal/terms/miniconda)
- [Documentation conda-forge : migrer depuis `defaults`](https://conda-forge.org/docs/user/transitioning_from_defaults/)
- [Dépôt officiel de Miniforge](https://github.com/conda-forge/miniforge)
- [Documentation Conda : exporter un environnement](https://docs.conda.io/projects/conda/en/stable/commands/env/export.html)
