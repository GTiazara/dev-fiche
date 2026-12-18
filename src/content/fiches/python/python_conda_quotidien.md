---
title: "Utiliser Conda au quotidien avec Miniforge"
description: "Créer et activer un environnement Conda, installer des paquets depuis conda-forge et partager la configuration d'un projet Python."
technology: python
difficulty: debutant
tags: [python, conda, miniforge, conda-forge, environnement, dependances]
publishedAt: 2026-12-11
updatedAt: 2026-12-18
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

Conda affiche les paquets qu'il prévoit d'installer et demande confirmation. `--name` s'abrège en `-n` : `conda create -n analyse python=3.12` est équivalent. Activez ensuite l'environnement :

```bash
conda activate analyse
python --version
```

Le nom `analyse` apparaît généralement au début de l'invite du terminal. Les commandes `python` et `conda install` visent alors cet environnement.

Pour voir les environnements disponibles et celui qui est actif :

```bash
conda env list
```

La ligne marquée d'un astérisque indique l'environnement actif.

Pour cloner un environnement existant ou en supprimer un :

```bash
conda create --name essai --clone analyse
conda env remove --name essai
```

`--clone` copie les paquets de `analyse` dans un nouvel environnement. `conda env remove` supprime l'environnement désigné : désactivez-le d'abord avec `conda deactivate` s'il est actif.

Quand le travail est terminé, quittez l'environnement actif :

```bash
conda deactivate
```

Les commandes `conda install`, `conda update`, `conda remove` et `conda run` acceptent `--name` ou `-n` pour viser un environnement sans l'activer ; `conda create` utilise aussi `--name` ou `-n` pour nommer le nouvel environnement. Par exemple, `conda install --name analyse pandas` installe dans `analyse` sans changer d'environnement.

## Installer et gérer des paquets

Dans l'environnement activé, installez les paquets nécessaires :

```bash
conda install pandas matplotlib
```

Précisez une version ou un canal quand c'est utile :

```bash
# Installer la série 2.2 de pandas (2.2.x)
conda install pandas=2.2

# Imposer conda-forge pour ce paquet
conda install conda-forge::pandas

# Voir ce que ferait l'installation sans rien modifier
conda install --dry-run pandas=2.2
```

Pour chercher un paquet ou connaître les versions disponibles sur les canaux configurés :

```bash
conda search pandas
conda search "pandas=2.2"
```

### Lister, mettre à jour et retirer

Miniforge utilise conda-forge par défaut. Consultez la liste des paquets installés et leurs canaux d'origine :

```bash
conda list
conda list pandas
conda list --show-channel-urls
```

Mettre à jour un paquet précis, tout un environnement ou l'outil Conda de `base` :

```bash
conda update pandas
conda update --name analyse --all
conda update --name base conda
```

`--all` met à jour tous les paquets de l'environnement ciblé. Une mise à jour peut changer plusieurs dépendances : lisez le résumé proposé par Conda avant de confirmer, et utilisez `--dry-run` pour voir le plan sans l'appliquer.

Retirer un paquet, puis revenir à un état antérieur si une modification pose problème :

```bash
conda remove matplotlib
conda list --revisions
conda install --name analyse --revision 2
```

`conda list --revisions` affiche l'historique de l'environnement actif ; remplacez `2` par le numéro de la révision à restaurer.

### Repli avec `pip`

Si un paquet est introuvable avec Conda, vérifiez d'abord s'il existe sur conda-forge. Si vous devez utiliser `pip`, activez le bon environnement et installez avec son interpréteur :

```bash
python -m pip install nom-du-paquet
python -m pip install -r requirements.txt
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

Quand le fichier change, mettez l'environnement à jour en précisant son nom :

```bash
conda env update --name analyse --file environment.yml --prune
```

`--name analyse` cible l'environnement voulu sans dépendre de celui qui est activé. `--prune` retire de cet environnement les paquets qui ne sont plus déclarés dans le fichier. Relisez celui-ci avant la mise à jour, car cette option peut donc désinstaller des paquets.

Pour exporter un environnement existant vers `environment.yml` :

```bash
# Export complet : versions exactes, dépendances transitives et numéros de build
conda env export --name analyse > environment.yml

# Export des seuls paquets demandés explicitement (plus portable, versions moins précises)
conda env export --name analyse --from-history > environment.yml

# Export complet sans les numéros de build, liés à la plateforme
conda env export --name analyse --no-builds > environment.yml
```

Choisissez une seule de ces formes : chacune réécrit `environment.yml`. L'export complet contient toutes les dépendances résolues et des numéros de build propres à une plateforme ; `--from-history` convient mieux pour un fichier partagé et maintenu à la main. Vérifiez les canaux du fichier obtenu avant de le versionner.

Pour lancer un script sans activer l'environnement dans le terminal :

```bash
conda run --name analyse python script.py
```

Le raccourci `-n` est équivalent : `conda run -n analyse python script.py`.

## Entretenir et dépanner

Vider le cache de paquets téléchargés et les données temporaires, sans toucher aux environnements installés :

```bash
conda clean --all --dry-run
conda clean --all
```

`--all` supprime le cache d'index, les paquets inutilisés, les archives téléchargées, les fichiers temporaires et les journaux. `--dry-run` affiche ce qui serait supprimé avant de le faire.

Dans les versions récentes de Conda, `conda doctor` affiche un rapport de santé de l'environnement actif ; `conda doctor --fix` propose de corriger les problèmes qui disposent d'une correction automatique.

Vérifier les canaux configurés et l'origine des réglages :

```bash
conda config --show channels
conda config --show-sources
```

Si `conda activate` échoue avec un message indiquant que le shell n'est pas initialisé (`Your shell has not been properly initialized`), initialisez le shell puis rouvrez le terminal :

```bash
conda init bash          # Linux ou macOS avec bash
conda init zsh           # macOS avec zsh
conda init powershell    # Windows avec PowerShell
```

Sous Windows, le **Miniforge Prompt** est déjà configuré ; `conda init` est surtout utile si vous utilisez un autre terminal.

## Autres commandes utiles

Définir une variable d'environnement propre à un environnement Conda :

```bash
conda env config vars set --name analyse API_URL=http://localhost:8000
conda env config vars list --name analyse
```

La variable est enregistrée pour cet environnement ; réactivez-le (`conda deactivate` puis `conda activate analyse`) pour qu'elle soit prise en compte dans le terminal.

`conda list --explicit` exporte la liste exacte des paquets avec leurs URL et numéros de build. Le fichier obtenu recrée un environnement identique sur la même plateforme :

```bash
conda list --explicit --name analyse > spec-explicit.txt
conda create --name copie --file spec-explicit.txt
```

Miniforge installe aussi **mamba**, qui accepte les mêmes commandes en remplaçant `conda` par `mamba` (`mamba install`, `mamba env create`). Il est souvent plus rapide sur les gros environnements ; les fichiers `environment.yml` et les environnements sont compatibles entre les deux outils.

## À retenir

- Créez un environnement Conda par projet et gardez `base` pour Conda ; `conda env list` montre l'environnement actif et `conda env remove --name <env>` le supprime après désactivation.
- Activez l'environnement avant d'installer ou d'utiliser les dépendances ; `--name` ou `-n` permet de viser un environnement sans l'activer.
- Miniforge choisit conda-forge par défaut ; évitez de mélanger `defaults` et conda-forge et vérifiez les canaux avec `conda list --show-channel-urls` ou `conda config --show channels`.
- Installez d'abord les paquets avec Conda ; réservez `pip` aux paquets absents du canal (`python -m pip install -r requirements.txt`) et notez-les dans le fichier du projet.
- `conda search` cherche un paquet, `conda install paquet=2.2` fixe une version et `conda install conda-forge::paquet` un canal. `conda update --all` met à jour un environnement : relisez le résumé et utilisez `--dry-run`.
- Versionnez `environment.yml` pour partager les dépendances ; `conda env export --from-history` produit un fichier portable, l'export complet est plus précis mais lié à la plateforme. `conda env update --name <env> --file environment.yml --prune` met à jour un environnement.
- `conda list --revisions` et `conda install --revision N` permettent de revenir à un état antérieur d'un environnement.
- `conda clean --all` libère le cache ; `conda doctor` vérifie la santé de l'environnement ; si l'activation échoue, `conda init <shell>` puis rouvrez le terminal.
- Miniforge installe aussi `mamba`, aux mêmes commandes que `conda` et souvent plus rapide sur les gros environnements.

## Sources fiables

- [Documentation Conda : gérer les environnements](https://docs.conda.io/projects/conda/en/stable/user-guide/tasks/manage-environments.html)
- [Documentation Conda : gérer les paquets](https://docs.conda.io/projects/conda/en/stable/user-guide/tasks/manage-pkgs.html)
- [Documentation Conda : interopérabilité entre Conda et pip](https://docs.conda.io/projects/conda/en/stable/user-guide/configuration/pip-interoperability.html)
- [Documentation conda-forge : présentation](https://conda-forge.org/docs/user/introduction/)
- [Dépôt officiel de Miniforge](https://github.com/conda-forge/miniforge)
- [Documentation Conda : `conda install`](https://docs.conda.io/projects/conda/en/stable/commands/install.html), [`conda update`](https://docs.conda.io/projects/conda/en/stable/commands/update.html), [`conda search`](https://docs.conda.io/projects/conda/en/stable/commands/search.html) et [`conda clean`](https://docs.conda.io/projects/conda/en/stable/commands/clean.html)
- [Documentation Conda : `conda create`](https://docs.conda.io/projects/conda/en/stable/commands/create.html), [`conda run`](https://docs.conda.io/projects/conda/en/stable/commands/run.html) et [`conda init`](https://docs.conda.io/projects/conda/en/stable/commands/init.html)
- [Documentation Conda : `conda env remove`](https://docs.conda.io/projects/conda/en/stable/commands/env/remove.html), [`conda env export`](https://docs.conda.io/projects/conda/en/stable/commands/env/export.html), [`conda env update`](https://docs.conda.io/projects/conda/en/stable/commands/env/update.html) et [`conda env config vars set`](https://docs.conda.io/projects/conda/en/stable/commands/env/config/vars/set.html)
- [Documentation Conda : `conda config`](https://docs.conda.io/projects/conda/en/stable/commands/config.html), [`conda list`](https://docs.conda.io/projects/conda/en/stable/commands/list.html) et [`conda doctor`](https://docs.conda.io/projects/conda/en/stable/commands/doctor.html)
- [Documentation Mamba](https://mamba.readthedocs.io/en/latest/)
