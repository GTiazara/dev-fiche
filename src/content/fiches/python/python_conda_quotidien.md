---
title: "Utiliser Conda au quotidien avec Miniforge"
description: "Créer et activer un environnement Conda, installer des paquets depuis conda-forge et partager la configuration d'un projet Python."
technology: python
difficulty: debutant
tags: [python, conda, miniforge, conda-forge, environnement, dependances]
publishedAt: 2026-12-11
updatedAt: 2026-12-11
draft: false
---

## Conda, Miniforge et conda-forge

**Conda** crée des environnements Python isolés et y installe des paquets. **Miniforge** est un installateur de Conda préconfiguré pour utiliser **conda-forge**, le canal communautaire de paquets. Une fois Miniforge installé, on utilise les commandes `conda` dans un terminal, comme avec les autres distributions Conda.

Un environnement regroupe un interpréteur Python et les paquets nécessaires à un projet. En séparer un par projet aide à éviter les conflits de versions. Avec Miniforge, installez les paquets dans ces environnements, pas dans `base`, qui sert au fonctionnement de Conda.

Sous Windows, ouvrez **Miniforge Prompt**. Sous Linux ou macOS, ouvrez un terminal initialisé par l'installation. Vérifiez que la commande est accessible :

```bash
conda --version
conda info
```

## Créer et activer un environnement

Créez un environnement nommé `analyse` avec Python 3.12 :

```bash
conda create --name analyse python=3.12
```

Conda affiche les paquets qu'il prévoit d'installer et demande confirmation. Activez ensuite l'environnement :

```bash
conda activate analyse
python --version
```

Le nom `analyse` apparaît généralement au début de l'invite du terminal. Les commandes `python` et `conda install` visent alors cet environnement.

Pour voir les environnements disponibles et celui qui est actif :

```bash
conda env list
```

Quand le travail est terminé, quittez l'environnement actif :

```bash
conda deactivate
```

## Installer et gérer des paquets

Dans l'environnement activé, installez les paquets nécessaires :

```bash
conda install pandas matplotlib
```

Miniforge utilise conda-forge par défaut. Consultez la liste des paquets installés et leurs canaux d'origine :

```bash
conda list
conda list --show-channel-urls
```

Pour mettre à jour ou retirer un paquet précis :

```bash
conda update pandas
conda remove matplotlib
```

Avant de confirmer une installation ou une mise à jour, lisez le résumé proposé par Conda : il peut ajuster d'autres versions pour satisfaire les dépendances.

Si un paquet est introuvable avec Conda, vérifiez d'abord s'il existe sur conda-forge. Si vous devez utiliser `pip`, activez le bon environnement et installez avec son interpréteur :

```bash
python -m pip install nom-du-paquet
```

Installez d'abord autant de dépendances que possible avec Conda, puis utilisez `pip` pour celles qui manquent. Notez les paquets `pip` ajoutés afin de pouvoir les réinstaller sur une autre machine.

## Décrire le projet dans `environment.yml`

Pour partager les dépendances principales d'un projet, versionnez un fichier `environment.yml` avec le code :

```yaml
name: analyse
channels:
  - conda-forge
dependencies:
  - python=3.12
  - pandas
  - matplotlib
  - pip
  - pip:
      - nom-du-paquet-pypi
```

La section `pip:` est facultative ; utilisez-la seulement pour les paquets qui ne sont pas disponibles sur conda-forge. Gardez `conda-forge` comme canal et évitez de mélanger ses paquets avec ceux de `defaults`.

À partir du dossier du projet, créez l'environnement décrit par le fichier :

```bash
conda env create --file environment.yml
conda activate analyse
```

Quand le fichier change, mettez l'environnement à jour :

```bash
conda env update --file environment.yml --prune
```

`--prune` retire de cet environnement les paquets qui ne sont plus déclarés dans le fichier. Relisez celui-ci avant la mise à jour, car cette option peut donc désinstaller des paquets.

Pour lancer un script sans activer l'environnement dans le terminal :

```bash
conda run --name analyse python script.py
```

## À retenir

- Créez un environnement Conda par projet et gardez `base` pour Conda.
- Activez l'environnement avant d'installer ou d'utiliser les dépendances du projet.
- Miniforge choisit conda-forge par défaut ; évitez de mélanger les paquets de `defaults` et de conda-forge.
- Versionnez `environment.yml` pour partager les dépendances ; `--prune` retire aussi les paquets non déclarés.
- Installez d'abord les paquets avec Conda ; réservez `pip` aux paquets absents du canal et notez-les dans le fichier du projet.

## Sources fiables

- [Documentation Conda : gérer les environnements](https://docs.conda.io/projects/conda/en/stable/user-guide/tasks/manage-environments.html)
- [Documentation Conda : gérer les paquets](https://docs.conda.io/projects/conda/en/stable/user-guide/tasks/manage-pkgs.html)
- [Documentation Conda : interopérabilité entre Conda et pip](https://docs.conda.io/projects/conda/en/stable/user-guide/configuration/pip-interoperability.html)
- [Documentation conda-forge : présentation](https://conda-forge.org/docs/user/introduction/)
- [Dépôt officiel de Miniforge](https://github.com/conda-forge/miniforge)
