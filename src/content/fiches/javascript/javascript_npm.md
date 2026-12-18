---
title: "npm : gérer un projet, ses dépendances et ses scripts"
description: "Comprendre package.json et package-lock.json, installer et mettre à jour des paquets, lancer les scripts npm, exécuter un outil avec npx et publier un paquet."
technology: javascript
difficulty: debutant
tags: [npm, node, package-json, package-lock, dependances, scripts, npx]
publishedAt: 2026-12-18
updatedAt: 2026-12-18
draft: false
---

## Définition

**npm** (*Node Package Manager*) est le gestionnaire de paquets livré avec Node.js. La commande `npm` sert à :

- décrire un projet et ses dépendances dans `package.json` ;
- installer, mettre à jour et supprimer des paquets ;
- lancer des scripts comme `npm run dev` ou `npm test` ;
- exécuter un outil sans l'installer durablement avec `npx` ;
- publier un paquet sur le registre npm.

| Outil | Rôle |
| --- | --- |
| `node` | Exécute du JavaScript hors du navigateur |
| `npm` | Gère les paquets, les dépendances et les scripts d'un projet |
| `nvm` | Installe et change de version de Node.js, et donc de npm |

Node.js et npm s'installent ensemble. Pour installer Node.js ou gérer plusieurs versions avec nvm, voir la fiche [Gérer Node.js et npm avec nvm](/fiches/javascript_nvm).

Vérifier les versions disponibles dans le terminal :

```bash
node --version
npm --version
```

## Initialiser un projet

Dans le dossier du projet, `npm init` crée le fichier `package.json` :

```bash
mkdir mon-projet
cd mon-projet
npm init -y
```

Sans option, `npm init` pose des questions. Avec `-y`, npm accepte les valeurs par défaut. Le fichier `package.json` peut ensuite être complété par les commandes d'installation.

| Élément | Rôle | À versionner dans Git ? |
| --- | --- | --- |
| `package.json` | Décrit le projet, ses scripts et les dépendances demandées | Oui |
| `package-lock.json` | Fixe les versions exactes réellement résolues | Oui |
| `node_modules/` | Contient les paquets téléchargés, recréables avec npm | Non |

Ajouter `node_modules/` au fichier `.gitignore`. Le fichier `package-lock.json` est créé au premier `npm install` qui installe des dépendances. Il se versionne avec `package.json` pour que les autres postes et la CI installent la même arborescence.

## Comprendre `package.json`

Un `package.json` minimal pour un projet applicatif ressemble à ceci :

```json
{
  "name": "mon-projet",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "start": "node src/index.js",
    "test": "node --test"
  },
  "dependencies": {
    "express": "^5.0.0"
  },
  "devDependencies": {
    "eslint": "^9.0.0"
  }
}
```

Les numéros de version de cet exemple sont illustratifs : npm choisit les versions disponibles au moment de l'installation.

| Champ | Utilité |
| --- | --- |
| `name` et `version` | Identifient le paquet ; obligatoires pour publier |
| `private` | Si `true`, empêche `npm publish` et protège un projet non destiné à la publication |
| `type` | Pour Node.js : `"module"` traite les fichiers `.js` comme des modules ES (`import`/`export`) |
| `scripts` | Définit des commandes raccourcies lancées avec `npm run` |
| `dependencies` | Paquets nécessaires à l'exécution de l'application |
| `devDependencies` | Outils de développement : tests, linter, build |
| `engines` | Documente les versions de Node.js attendues ; npm avertit en cas d'écart et refuse l'installation si `engine-strict=true` |

`engines` ne change pas la version de Node.js installée sur la machine : il faut utiliser nvm ou le gestionnaire de versions du système pour installer la bonne version.

## Installer, ajouter et retirer des dépendances

Depuis le dossier qui contient `package.json` :

```bash
# Installer toutes les dépendances déclarées
npm install

# Ajouter un paquet nécessaire à l'exécution
npm install express

# Ajouter un outil utilisé seulement pendant le développement
npm install --save-dev eslint

# Installer une version précise et l'enregistrer sans ^
npm install --save-exact express@5.1.0

# Installer uniquement les dépendances d'exécution
npm install --omit=dev

# Retirer un paquet et sa ligne de package.json
npm uninstall express
```

`npm i` est un alias courant de `npm install`. Sans paquet précisé, `npm install` lit `package.json` et `package-lock.json`, puis installe l'arborescence dans `node_modules/`.

| Commande | Effet |
| --- | --- |
| `npm install <paquet>` | Ajoute le paquet à `dependencies` |
| `npm install -D <paquet>` | Ajoute le paquet à `devDependencies` (`-D` = `--save-dev`) |
| `npm install -E <paquet>` | Enregistre la version exacte (`-E` = `--save-exact`) |
| `npm uninstall <paquet>` | Retire le paquet de `node_modules` et de `package.json` |
| `npm install -g <paquet>` | Installe un outil globalement, hors du projet et hors de `package.json` |

Préférer les paquets locaux pour un projet : la version utilisée est déclarée et reproductible. Réserver `-g` aux outils en ligne de commande utilisés partout ; avec nvm, `sudo` est inutile et doit être évité.

### `npm install` ou `npm ci` ?

| Commande | Quand l'utiliser | Comportement |
| --- | --- | --- |
| `npm install` | Développement local, ajout ou modification de dépendances | Installe et peut mettre à jour `package-lock.json` |
| `npm ci` | CI, build automatisé, déploiement, installation propre | Exige un `package-lock.json` synchronisé, supprime `node_modules/` et installe exactement le verrou sans modifier `package.json` ni le lockfile |

Si `npm ci` échoue parce que le lockfile n'est plus synchronisé avec `package.json`, lancer `npm install` en local, versionner le `package-lock.json` mis à jour, puis relancer `npm ci`.

Pour une installation de production, les deux commandes acceptent `--omit=dev` :

```bash
npm ci --omit=dev
```

## Comprendre les versions et `package-lock.json`

Dans `package.json`, une dépendance est enregistrée avec une plage de versions SemVer. Par défaut, npm utilise `^` :

| Écriture | Versions acceptées | Exemple depuis `1.2.3` |
| --- | --- | --- |
| `^1.2.3` | Mises à jour compatibles avant `2.0.0` | `1.3.0` et `1.9.0` acceptées, `2.0.0` refusée |
| `~1.2.3` | Correctifs de la même version mineure | `1.2.9` acceptée, `1.3.0` refusée |
| `1.2.3` | Version exacte uniquement | seule `1.2.3` convient |

Pour les versions `0.x`, la règle de `^` est plus restrictive : elle ne change pas le chiffre non nul le plus à gauche. Par exemple, `^0.2.3` accepte les versions `0.2.x` mais pas `0.3.0`.

`npm install <paquet>` enregistre par défaut une plage avec `^`. `npm install --save-exact <paquet>` enregistre une version exacte.

`package-lock.json` complète `package.json` :

- il fixe la version exacte de chaque paquet, y compris les dépendances des dépendances ;
- il contient les URL de résolution et les sommes d'intégrité des paquets ;
- il ne se modifie pas à la main : les commandes npm le mettent à jour ;
- il permet à `npm ci` et à `npm install` sur un autre poste d'installer la même arborescence.

`npm install <paquet>@latest` installe explicitement la dernière version publiée. Une version majeure peut contenir des changements incompatibles : lire les notes de version et relancer les tests après une telle mise à jour.

## Lancer les scripts npm

Le champ `scripts` de `package.json` regroupe les commandes du projet :

```json
{
  "scripts": {
    "start": "node src/index.js",
    "test": "node --test",
    "lint": "eslint ."
  }
}
```

Lancer les scripts depuis le dossier du projet :

```bash
npm run                 # liste les scripts définis
npm run lint            # exécute le script "lint"
npm test                # raccourci de npm run test
npm start               # raccourci de npm run start
npm run lint -- --fix   # transmet --fix au script "lint"
```

Les scripts s'exécutent depuis la racine du paquet. npm ajoute aussi `node_modules/.bin` au `PATH` : un outil installé localement peut donc être appelé directement dans un script, comme `eslint .`, sans chemin complet.

Le séparateur `--` permet de transmettre des options au script plutôt que de les faire interpréter par npm lui-même.

## Exécuter un outil ponctuel avec `npx`

`npx` exécute le binaire d'un paquet npm sans l'ajouter durablement au projet :

```bash
npx eslint .
npx --yes create-vite@latest mon-app
```

- Si le paquet est déjà installé dans le projet, `npx` utilise la version locale.
- Sinon, npm le récupère temporairement dans son cache et peut demander une confirmation ; `--yes` l'accepte d'avance.
- Pour un outil utilisé régulièrement dans le projet, mieux vaut l'installer en `devDependencies` et le lancer via `npx` ou un script npm.

`npx` est un raccourci de `npm exec` : il ne crée pas de dépendance dans `package.json`.

## Mettre à jour et vérifier les dépendances

```bash
# Lister les dépendances directes installées
npm ls --depth=0

# Comprendre pourquoi un paquet est présent dans l'arbre
npm explain <paquet>

# Comparer les versions installées, voulues et disponibles
npm outdated

# Mettre à jour dans les limites de package.json
npm update

# Passer explicitement un paquet à la dernière version
npm install <paquet>@latest
```

Dans `npm outdated`, la colonne `current` indique la version installée, `wanted` la version maximale autorisée par `package.json` et `latest` la dernière version publiée sur le registre. Par défaut, la commande affiche les dépendances directes du projet.

`npm update` respecte les plages de versions déclarées. Pour franchir une version majeure, utiliser `npm install <paquet>@latest` ou indiquer une version précise, puis vérifier les changements et relancer les tests.

Pour les vulnérabilités connues :

```bash
npm audit
npm audit fix
```

`npm audit` signale les vulnérabilités connues dans l'arbre installé. `npm audit fix` applique les corrections compatibles avec les plages actuelles. `npm audit fix --force` peut installer des mises à jour majeures incompatibles : à n'utiliser qu'après avoir lu les changements annoncés. Certaines vulnérabilités ne peuvent pas être corrigées automatiquement.

## Configurer npm

Le registre public par défaut est `https://registry.npmjs.org/`. Afficher la configuration effective et modifier un réglage pour un projet :

```bash
npm config list
npm config get registry
npm config set save-exact true --location=project
```

La dernière commande crée un fichier `.npmrc` à la racine du projet, qui peut être versionné. Sans `--location=project`, le réglage est enregistré dans la configuration de l'utilisateur (`~/.npmrc`).

Exemples de réglages utiles :

| Réglage | Effet |
| --- | --- |
| `save-exact=true` | Enregistre les versions exactes au lieu de `^` |
| `registry=https://...` | Utilise un autre registre, par exemple un registre d'entreprise |
| `engine-strict=true` | Transforme un écart avec `engines` en erreur d'installation |

Ne pas placer de jeton d'authentification dans un `.npmrc` versionné. Les identifiants de publication restent dans la configuration utilisateur ou dans les secrets de la CI.

## Publier un paquet

Un paquet publiable doit avoir un nom disponible, une version, un `README.md` et une licence. Pour un projet privé, `"private": true` empêche volontairement la publication ; il faut le retirer ou le passer à `false` pour publier.

Avant d'envoyer le paquet sur le registre npm :

```bash
# Afficher les fichiers qui seraient inclus dans l'archive
npm pack --dry-run

# Se connecter au registre (une confirmation 2FA peut être demandée)
npm login
```

Vérifier la liste des fichiers : les sources inutiles, fichiers `.env`, secrets et journaux ne doivent pas être inclus. Le champ `files` de `package.json` ou un fichier `.npmignore` permet de contrôler le contenu de l'archive.

Publier un paquet non scopé, public :

```bash
npm publish
```

Un paquet scopé, comme `@compte/mon-paquet`, est privé par défaut ; pour le rendre public, préciser l'accès :

```bash
npm publish --access public
```

Pour une nouvelle version :

```bash
npm version patch   # ou minor, ou major
npm publish
```

`npm version` met à jour la version dans `package.json` et `package-lock.json`. Dans un dépôt Git, il crée aussi un commit et un tag, sauf si l'option `--no-git-tag-version` est utilisée. Une combinaison nom + version déjà publiée ne peut pas être publiée une seconde fois, même après un retrait du registre.

## Dépannage

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| `npm: command not found` | Node.js ou npm absent du `PATH` | Installer Node.js ou suivre la fiche [nvm](/fiches/javascript_nvm), puis rouvrir le terminal |
| `npm ERR! code ERESOLVE` | Conflit de dépendances ou de `peerDependencies` | Lire les paquets et versions signalés, aligner les versions ou mettre à jour le paquet concerné ; `--legacy-peer-deps` et `--force` sont des contournements à éviter par défaut |
| `npm ci` échoue | `package.json` et `package-lock.json` ne sont plus synchronisés | Lancer `npm install`, versionner le lockfile mis à jour, puis relancer `npm ci` |
| `EACCES` ou erreur de permission | Installation dans un dossier système ou droits incorrects | Ne pas utiliser `sudo` avec npm ; installer Node avec nvm ou corriger le dossier de préfixe |
| `EBADENGINE` ou avertissement `engines` | Version de Node.js ou de npm incompatible | Installer une version de Node.js compatible avec nvm, ou choisir une version du paquet compatible |

`npm doctor` effectue plusieurs contrôles sur l'environnement npm (chemins, permissions, registre, cache).

## À retenir

- npm est le gestionnaire de paquets livré avec Node.js ; nvm sert à installer et changer de version de Node.js et de npm.
- `package.json` déclare le projet et ses dépendances ; `package-lock.json` fixe les versions exactes. Les deux se versionnent dans Git, `node_modules/` non.
- `npm install <paquet>` ajoute une dépendance d'exécution, `npm install -D <paquet>` un outil de développement, et `--save-exact` fige la version.
- `npm ci` est préférable en CI et pour une installation propre : il exige un lockfile synchronisé et ne modifie pas `package.json`.
- `^1.2.3` accepte les mises à jour compatibles avant `2.0.0` ; `~1.2.3` se limite aux correctifs `1.2.x` ; `1.2.3` est exact.
- `npm run <script>` exécute un script ; `npm test` et `npm start` sont des raccourcis, et `--` transmet des options au script.
- `npx` exécute un outil local ou téléchargé temporairement pour un usage ponctuel.
- `npm outdated`, `npm update` et `npm install <paquet>@latest` servent aux mises à jour ; `npm audit` et `npm audit fix` aux vulnérabilités.
- Avant de publier : `npm pack --dry-run`, `npm login`, `npm publish` ; contrôler les fichiers inclus et ne jamais versionner de jeton.

## Sources

- [Documentation officielle de npm CLI](https://docs.npmjs.com/cli/v12/commands/npm)
- [npm : référence de `package.json`](https://docs.npmjs.com/cli/v12/configuring-npm/package-json)
- [npm : référence de `package-lock.json`](https://docs.npmjs.com/cli/v12/configuring-npm/package-lock-json)
- [npm install](https://docs.npmjs.com/cli/v12/commands/npm-install)
- [npm ci](https://docs.npmjs.com/cli/v12/commands/npm-ci)
- [npm run](https://docs.npmjs.com/cli/v12/commands/npm-run) et [scripts npm](https://docs.npmjs.com/cli/v12/using-npm/scripts)
- [npx](https://docs.npmjs.com/cli/v12/commands/npx) et [npm exec](https://docs.npmjs.com/cli/v12/commands/npm-exec)
- [npm outdated](https://docs.npmjs.com/cli/v12/commands/npm-outdated), [npm update](https://docs.npmjs.com/cli/v12/commands/npm-update) et [npm audit](https://docs.npmjs.com/cli/v12/commands/npm-audit)
- [Configuration npm](https://docs.npmjs.com/cli/v12/using-npm/config) et [fichier `.npmrc`](https://docs.npmjs.com/cli/v12/configuring-npm/npmrc)
- [npm publish](https://docs.npmjs.com/cli/v12/commands/npm-publish), [npm pack](https://docs.npmjs.com/cli/v12/commands/npm-pack) et [npm version](https://docs.npmjs.com/cli/v12/commands/npm-version)
- [npm : versionnage sémantique](https://docs.npmjs.com/about-semantic-versioning)
- [npm : publier un paquet public non scopé](https://docs.npmjs.com/creating-and-publishing-unscoped-public-packages) et [un paquet public scopé](https://docs.npmjs.com/creating-and-publishing-scoped-public-packages)
- [Node.js : modules et champ `type` de `package.json`](https://nodejs.org/api/packages.html)
- [Fiche DevFiches : gérer Node.js et npm avec nvm](/fiches/javascript_nvm)
