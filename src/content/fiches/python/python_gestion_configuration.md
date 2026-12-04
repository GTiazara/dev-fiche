---
title: "Configurer un projet : fichiers, variables d'environnement et Hydra"
description: Choisir où stocker les réglages d'un projet, distinguer .env et fichiers INI, puis découvrir OmegaConf et Hydra pour composer des configurations Python.
technology: python
difficulty: debutant
tags: [python, configuration, dotenv, ini, omegaconf, hydra, secrets]
publishedAt: 2026-12-01
updatedAt: 2026-12-01
draft: false
---

## Qu'est-ce que la configuration d'un projet ?

La **configuration** regroupe les valeurs qui modifient le comportement d'un programme sans changer son code : port d'écoute, adresse d'une base, niveau de journalisation, chemin de données ou choix d'un modèle.

Ces valeurs n'ont pas toutes le même rôle :

- Les **réglages par défaut** sont souvent utiles dans le dépôt et peuvent être versionnés.
- Les **valeurs propres à une machine ou un déploiement** varient entre le poste local, les tests et la production.
- Les **secrets** (mots de passe, clés API, jetons) doivent être protégés et ne doivent pas être commités.

Séparer ces éléments évite de modifier le code pour chaque environnement et réduit le risque de publier un secret.

## Choisir une source de configuration

| Source | Exemple | Quand l'utiliser ? |
| --- | --- | --- |
| Variables d'environnement | `PORT=8080` | Déploiement, conteneurs et valeurs qui varient selon l'environnement |
| Fichier `.env` | `DATABASE_URL=...` | Commodité en développement local pour définir des variables d'environnement |
| Fichier INI | Sections `[serveur]` et `[journalisation]` | Configuration simple en sections, notamment avec les applications qui utilisent déjà INI |
| TOML ou YAML | Arborescence de réglages | Configuration structurée à conserver dans le dépôt, sans secret réel |
| OmegaConf | YAML, valeurs Python et fusion | Configuration Python hiérarchique, interpolation et validation typée |
| Hydra | Groupes de configurations, options CLI | Applications Python avec beaucoup de variantes d'expérience ou d'environnement |

Le format et l'outil sont deux choses distinctes : **INI**, YAML et TOML décrivent une syntaxe ; **ConfigParser**, OmegaConf et Hydra lisent ou organisent ces réglages. `.env` est une convention de fichier clé-valeur courante, pas un format universel doté d'une spécification unique : son interprétation dépend de l'outil.

## Variables d'environnement et fichier `.env`

Le processus reçoit les variables d'environnement de son système d'exécution. En Python, elles se lisent par exemple avec `os.environ` ou `os.getenv`. Un fichier `.env` n'est pas chargé automatiquement par Python : une bibliothèque ou un outil de lancement doit le lire.

Exemple de fichier local :

```dotenv
APP_ENV=development
PORT=8080
DATABASE_URL=postgresql://localhost/app
```

Avec le paquet tiers `python-dotenv`, on peut charger ce fichier dans l'environnement du processus :

```python
from dotenv import load_dotenv
import os

load_dotenv()
port = int(os.environ.get("PORT", "8080"))
```

La conversion en entier est explicite : les variables d'environnement sont des chaînes de caractères. Une application réelle devrait aussi vérifier les valeurs et signaler clairement une configuration absente ou invalide.

Dans un dépôt, la pratique courante est d'ignorer le fichier local et de fournir un modèle sans secret :

```gitignore
.env
.env.*
!.env.example
```

`.env.example` peut lister les noms attendus avec des valeurs factices :

```dotenv
APP_ENV=development
PORT=8080
DATABASE_URL=postgresql://user:password@localhost/database
API_TOKEN=remplacer-localement
```

Ne copiez pas de vraie clé dans cet exemple. En production, préférez les variables fournies par la plateforme ou un gestionnaire de secrets adapté. Un fichier `.env` n'est pas un coffre-fort : l'ignorer par Git ne protège pas contre une fuite par sauvegarde, partage ou journalisation.

## Fichiers INI avec Python

Le module standard `configparser` lit les fichiers de type INI. Ils regroupent des clés sous des sections :

```ini
[serveur]
host = 127.0.0.1
port = 8080

[journalisation]
niveau = INFO
```

Lecture et conversion d'une valeur :

```python
from configparser import ConfigParser

config = ConfigParser()
config.read("config.ini", encoding="utf-8")

host = config["serveur"]["host"]
port = config.getint("serveur", "port")
```

Les valeurs sont d'abord textuelles ; les méthodes comme `getint()`, `getboolean()` et `getfloat()` effectuent des conversions utiles. INI convient à des réglages simples. Pour une structure fortement imbriquée, un format et un outil qui prennent en charge les données hiérarchiques seront souvent plus adaptés.

## OmegaConf : composer des réglages Python

**OmegaConf** fournit une configuration hiérarchique pour Python. Il peut créer une configuration depuis des données Python ou YAML, fusionner plusieurs sources, interpoler des valeurs et valider des structures typées.

```yaml
# conf.yaml
serveur:
  hote: localhost
  port: 8080
url: http://${serveur.hote}:${serveur.port}
```

```python
from omegaconf import OmegaConf

config = OmegaConf.load("conf.yaml")
surcharges = OmegaConf.create({"serveur": {"port": 9000}})
config = OmegaConf.merge(config, surcharges)

print(config.url)  # http://localhost:9000
```

L'interpolation `${serveur.port}` référence une autre valeur. La fusion permet de partir d'une configuration de base et de remplacer seulement les clés nécessaires.

## Hydra : choisir et surcharger des configurations

**Hydra** s'appuie sur OmegaConf et ajoute notamment la composition de configurations, les surcharges en ligne de commande et le lancement de plusieurs variantes (*multirun*). Il est courant dans les applications de recherche, d'apprentissage automatique et les projets avec plusieurs combinaisons de paramètres.

Arborescence possible :

```text
conf/
├── config.yaml
└── optimiseur/
    ├── adam.yaml
    └── sgd.yaml
```

Le fichier principal sélectionne une configuration par défaut :

```yaml
# conf/config.yaml
defaults:
  - optimiseur: adam
  - _self_

epochs: 20
```

L'application peut changer de choix et de valeur sans modifier le fichier :

```bash
python train.py optimiseur=sgd epochs=50
```

Hydra compose alors la configuration finale. L'ordre des éléments de `defaults` compte lorsque plusieurs fichiers définissent la même clé ; `_self_` permet de rendre explicite la place du fichier principal dans cette composition.

## Organiser les priorités

Une règle fréquente consiste à partir de valeurs par défaut versionnées, puis à appliquer les réglages locaux ou de déploiement :

```text
configuration par défaut
        ↓
fichier de l'environnement (si utilisé)
        ↓
variables d'environnement ou options CLI
        ↓
configuration finale validée
```

Ce schéma n'est pas imposé par un standard : définissez l'ordre dans le projet et documentez-le. Si deux sources donnent des valeurs différentes, les mainteneurs doivent pouvoir savoir laquelle gagne.

Pour une application simple, quelques variables d'environnement et une validation à l'entrée peuvent suffire. Pour des paramètres imbriqués ou des variantes nombreuses, OmegaConf peut aider. Hydra devient utile quand il faut sélectionner, combiner ou lancer facilement de nombreuses configurations. Adopter une bibliothèque complexe pour quelques valeurs simples ajoute du travail sans bénéfice clair.

## À retenir

- La configuration sépare les réglages du code ; les secrets réclament une protection spécifique.
- `.env` est pratique localement, mais Python a besoin d'un outil pour le charger et la syntaxe varie selon cet outil.
- INI organise des clés par sections ; le module standard Python `configparser` sait lire et convertir ses valeurs.
- OmegaConf aide à fusionner, interpoler et valider des configurations hiérarchiques.
- Hydra ajoute à OmegaConf des mécanismes de composition, de surcharge en ligne de commande et de lancements multiples.
- Écrivez la priorité entre les sources et validez les valeurs au démarrage.

## Sources fiables

- [The Twelve-Factor App : configuration](https://www.12factor.net/config)
- [Documentation Python : `configparser`](https://docs.python.org/3/library/configparser.html)
- [Documentation du projet `python-dotenv`](https://pypi.org/project/python-dotenv/)
- [Documentation OmegaConf : présentation](https://omegaconf.readthedocs.io/en/latest/index.html)
- [Documentation OmegaConf : première configuration](https://omegaconf.readthedocs.io/en/latest/usage.html)
- [Documentation Hydra : démarrer avec une application](https://hydra.cc/docs/tutorials/basic/your_first_app/)
- [Documentation Hydra : liste des configurations par défaut](https://hydra.cc/docs/advanced/defaults_list/)

