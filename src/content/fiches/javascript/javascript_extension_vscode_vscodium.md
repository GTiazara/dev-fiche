---
title: Créer et publier une extension pour VS Code et VSCodium
description: Créer une commande JavaScript, la tester dans une fenêtre de développement, construire un VSIX et le publier sur Open VSX ou le VS Code Marketplace.
technology: javascript
difficulty: debutant
tags: [vscode, vscodium, extension, javascript, open-vsx, publication]
publishedAt: 2026-12-16
updatedAt: 2026-12-18
draft: false
---

## Objectif

Une **extension** ajoute des fonctionnalités à l'éditeur : commandes, vues, thèmes ou langages. Cette fiche crée une petite extension fictive en JavaScript. Sa commande affiche « Bonjour depuis mon extension ! ».

L'exemple utilise la même API pour VS Code et VSCodium. Il ne crée ni chat ni connexion réseau : ces fonctionnalités demanderaient du code et des précautions supplémentaires.

| Terme | Rôle |
| --- | --- |
| Manifeste `package.json` | Décrit l'extension et les contributions proposées à l'éditeur |
| Hôte d'extension | Exécute le code de l'extension dans l'éditeur |
| VSIX | Archive installable contenant l'extension |
| Publisher ou namespace | Identifie le compte ou l'organisation qui publie l'extension |
| Registre | Catalogue où les utilisateurs découvrent et installent l'extension |

Le **VS Code Marketplace** et **Open VSX** sont deux registres indépendants. VS Code utilise normalement le premier ; VSCodium utilise généralement Open VSX. Publier sur l'un ne publie pas automatiquement sur l'autre.

## Prérequis

- VS Code ou VSCodium, ici compatible avec l'API VS Code **1.85 ou supérieure** dans la série 1.x.
- Node.js et npm pour les outils d'empaquetage. Les versions récentes de `@vscode/vsce` demandent Node.js 22 ou supérieur ; vérifier les prérequis de la version utilisée.
- Un dossier de travail et un terminal. Les raccourcis ci-dessous sont ceux de Linux et Windows ; sur macOS, utiliser `Cmd` à la place de `Ctrl`.

Les noms `exemple-editeur`, `bonjour-editeur` et **Bonjour Editeur Exemple** sont fictifs. Avant une vraie publication, choisissez un namespace auquel vous avez accès, un identifiant et un nom d'affichage disponibles.

## 1. Créer le projet

Créer un dossier `bonjour-editeur`, l'ouvrir dans l'éditeur et y créer les fichiers suivants :

```text
bonjour-editeur/
├── .vscode/
│   └── launch.json
├── extension.js
├── package.json
└── README.md
```

Il n'y a pas de dépendance npm d'exécution dans cet exemple. Le module `vscode` est fourni par l'éditeur lorsque l'extension s'exécute.

### Décrire l'extension

Dans `package.json` :

```json
{
  "name": "bonjour-editeur",
  "displayName": "Bonjour Editeur Exemple",
  "description": "Une commande de salutation pour apprendre à créer une extension.",
  "version": "0.0.1",
  "publisher": "exemple-editeur",
  "engines": { "vscode": "^1.85.0" },
  "categories": ["Other"],
  "main": "./extension.js",
  "contributes": {
    "commands": [
      {
        "command": "bonjourEditeur.saluer",
        "title": "Bonjour Editeur : saluer"
      }
    ]
  }
}
```

`name` est l'identifiant technique de l'extension, `displayName` le nom visible et `publisher` le namespace. Ensemble, `publisher` et `name` forment l'identifiant complet, ici `exemple-editeur.bonjour-editeur`. Le nom de la commande dans `contributes.commands` doit correspondre à celui enregistré dans le code.

Avec une version de l'API VS Code 1.74 ou supérieure, une commande déclarée dans `contributes.commands` active automatiquement l'extension quand elle est appelée. Une liste explicite `activationEvents` n'est donc pas nécessaire ici.

### Écrire la commande

Dans `extension.js` :

```js
const vscode = require("vscode");

function activate(context) {
  const commande = vscode.commands.registerCommand("bonjourEditeur.saluer", () => {
    vscode.window.showInformationMessage("Bonjour depuis mon extension !");
  });
  context.subscriptions.push(commande);
}

module.exports = { activate };
```

L'éditeur appelle `activate` quand la commande est utilisée. `registerCommand` associe l'identifiant à une fonction ; l'ajout à `context.subscriptions` permet à l'éditeur de libérer l'enregistrement à la désactivation.

### Configurer le lancement

Dans `.vscode/launch.json`, créer une configuration de développement :

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Lancer l'extension",
      "type": "extensionHost",
      "request": "launch",
      "runtimeExecutable": "${execPath}",
      "args": ["--extensionDevelopmentPath=${workspaceFolder}"]
    }
  ]
}
```

`${execPath}` désigne l'éditeur qui lance le débogage ; `${workspaceFolder}` désigne le dossier ouvert. La configuration lance donc le projet dans une nouvelle fenêtre de développement de VS Code ou de VSCodium.

Dans `README.md`, ajouter une présentation destinée aux futurs utilisateurs, par exemple :

```md
# Bonjour Editeur Exemple

Cette extension affiche une salutation depuis la palette de commandes.
```

## 2. Tester dans l'éditeur

1. Ouvrir le dossier `bonjour-editeur` dans VS Code ou VSCodium.
2. Appuyer sur **F5** : une fenêtre **Extension Development Host** s'ouvre.
3. Dans cette nouvelle fenêtre, ouvrir la palette avec `Ctrl+Shift+P` et lancer **Bonjour Editeur : saluer**.
4. Vérifier que la notification **Bonjour depuis mon extension !** apparaît.

Après une modification du code, redémarrer le débogage ou recharger la fenêtre de développement. Si la commande n'apparaît pas, vérifier la version de l'éditeur, l'identifiant de la commande et la présence du bon dossier dans la fenêtre de développement.

## 3. Commandes et raccourcis essentiels

Les raccourcis ci-dessous sont ceux de Windows et Linux. Sous macOS, `Cmd` remplace `Ctrl` et `Option` remplace `Alt`, sauf pour le terminal intégré qui reste `` Ctrl+` `` (`Control` + touche `` ` ``).

### Édition et navigation

| Action | Raccourci |
| --- | --- |
| Ouvrir la palette de commandes | `Ctrl+Shift+P` ou `F1` |
| Ouvrir rapidement un fichier | `Ctrl+P` |
| Rechercher dans le dossier | `Ctrl+Shift+F` |
| Aller à la ligne / au symbole | `Ctrl+G` / `Ctrl+Shift+O` |
| Aller à la définition / renommer un symbole | `F12` / `F2` |
| Afficher le terminal intégré | `` Ctrl+` `` |
| Afficher le panneau Sortie / Problèmes | `Ctrl+Shift+U` / `Ctrl+Shift+M` |
| Ouvrir les vues Extensions / Contrôle de source | `Ctrl+Shift+X` / `Ctrl+Shift+G` |
| Ouvrir l'éditeur des raccourcis clavier | `Ctrl+K Ctrl+S` |

### Déboguer l'extension

| Action | Raccourci |
| --- | --- |
| Démarrer le débogage ou continuer après un point d'arrêt | `F5` |
| Redémarrer la session de débogage | `Ctrl+Shift+F5` |
| Arrêter le débogage | `Shift+F5` |
| Basculer un point d'arrêt | `F9` |
| Passer à la ligne suivante / entrer dans la fonction / sortir | `F10` / `F11` / `Shift+F11` |
| Mettre en pause | `F6` |
| Ouvrir la vue Exécuter et déboguer | `Ctrl+Shift+D` |
| Afficher ou masquer la console de débogage | `Ctrl+Shift+Y` |

Hors session, `F5` lance la configuration sélectionnée dans `.vscode/launch.json` ; pendant une session, il reprend l'exécution jusqu'au point d'arrêt suivant. Après une modification du code, `Ctrl+Shift+F5` relance le débogage et donc la fenêtre **Extension Development Host**.

### Commandes de la palette pour développer

Ces commandes n'ont pas toutes un raccourci par défaut en version stable. Les chercher avec `Ctrl+Shift+P`, puis appuyer sur `Entrée`.

| Commande | Rôle |
| --- | --- |
| **Developer: Reload Window** | Recharger la fenêtre courante, par exemple la fenêtre de développement |
| **Developer: Restart Extension Host** | Redémarrer l'hôte d'extension sans recharger toute la fenêtre |
| **Developer: Show Running Extensions** | Voir les extensions actives et leurs informations de performance |
| **Developer: Toggle Developer Tools** | Ouvrir les DevTools de la fenêtre pour inspecter l'interface et sa console |
| **Extensions: Install from VSIX...** | Installer un paquet local pour tester l'installation réelle |

Pendant un débogage, les sorties de l'extension (`console.log`, erreurs) s'affichent dans la console de débogage (`Ctrl+Shift+Y`) ou dans le panneau Sortie (`Ctrl+Shift+U`). Pour donner un raccourci personnel à l'une de ces commandes, ouvrir `Ctrl+K Ctrl+S`, chercher la commande et cliquer sur son crayon.

### Tester l'extension

Les tests d'intégration s'exécutent dans une instance de VS Code nommée **Extension Development Host** et ont accès à l'API `vscode`. L'extension **Extension Test Runner** (`ms-vscode.extension-test-runner`) ajoute les commandes **Test: Run All Tests** et **Test: Debug All Tests**, ainsi qu'une vue **Testing** dans la barre d'activité.

Pour lancer les tests en ligne de commande avec l'outil officiel :

```bash
npm install --save-dev @vscode/test-cli @vscode/test-electron
```

Ajouter le script dans `package.json`, puis exécuter les tests :

```json
{
  "scripts": {
    "test": "vscode-test"
  }
}
```

```bash
npm test
npx vscode-test --label monGroupe
```

`vscode-test` lit le fichier `.vscode-test.js` (ou `.mjs`, `.cjs`) du projet ; `--label` limite l'exécution à une configuration nommée. Pour déboguer les tests avec les mêmes raccourcis que l'extension, ajouter cette configuration à `.vscode/launch.json`, la choisir dans la vue Exécuter et déboguer (`Ctrl+Shift+D`), puis appuyer sur `F5` :

```json
{
  "name": "Tests de l'extension",
  "type": "extensionHost",
  "request": "launch",
  "runtimeExecutable": "${execPath}",
  "args": [
    "--extensionDevelopmentPath=${workspaceFolder}",
    "--extensionTestsPath=${workspaceFolder}/out/test/suite/index"
  ],
  "outFiles": ["${workspaceFolder}/out/test/**/*.js"]
}
```

Les chemins de `--extensionTestsPath` et `outFiles` sont ceux de la documentation officielle : les adapter à l'arborescence et au dossier de sortie du projet. Pour un environnement propre, ajouter `--profile-temp` (profil temporaire) ou `--disable-extensions` (désactiver les autres extensions) aux `args` de la configuration.

## 4. Construire et installer un VSIX

Un VSIX permet de tester l'installation sans publier. À la racine du projet, créer `.vscodeignore` pour exclure les fichiers de développement et les paquets déjà générés :

```text
.vscode/**
.git/**
*.vsix
```

Puis construire et inspecter le paquet :

```bash
npx --yes @vscode/vsce ls --no-dependencies
npx --yes @vscode/vsce package --no-dependencies --allow-missing-repository
```

La seconde commande produit `bonjour-editeur-0.0.1.vsix`. Elle peut avertir qu'aucun fichier de licence n'est présent : ce premier paquet sert uniquement à l'essai local. `--no-dependencies` convient à cet exemple **sans dépendance d'exécution** ; ne pas l'utiliser aveuglément pour une extension qui en a besoin. `--allow-missing-repository` sert ici parce que l'exemple fictif ne possède pas de dépôt. Pour un vrai projet, renseigner l'URL de son dépôt et retirer cette option.

Avant de distribuer une vraie extension, choisir une licence adaptée, ajouter son fichier `LICENSE`, renseigner le champ `license` du manifeste et les autres métadonnées, puis vérifier le contenu listé. Après toute modification du manifeste ou des fichiers, reconstruire le VSIX : un paquet déjà construit ne se met pas à jour tout seul. Ne jamais inclure de jeton, de fichier `.env` ou de données privées. Si une icône de présentation est ajoutée au manifeste, utiliser un PNG : le Marketplace refuse une icône SVG dans ce champ.

Pour tester le VSIX, utiliser **Extensions: Install from VSIX...** dans la palette, puis sélectionner le fichier. On peut aussi, depuis le dossier du projet, utiliser la commande correspondant à l'éditeur installé :

```bash
code --install-extension ./bonjour-editeur-0.0.1.vsix
```

```bash
codium --install-extension ./bonjour-editeur-0.0.1.vsix
```

Ce sont deux alternatives : `code` concerne VS Code et `codium` VSCodium, si leurs commandes sont disponibles dans le terminal. Recharger l'éditeur si nécessaire, puis relancer la commande de salutation.

## 5. Publier sur Open VSX

Open VSX est un registre distinct du Marketplace Microsoft. Pour une première publication :

1. Créer un compte Eclipse, se connecter à [Open VSX](https://open-vsx.org/) avec GitHub et associer les comptes comme indiqué dans le guide officiel.
2. Lire et accepter le **Publisher Agreement** depuis son profil Open VSX.
3. Créer un jeton dans **Settings → Access Tokens**. Le conserver secret : ne pas le placer dans le dépôt, un message ou l'historique du terminal.
4. Choisir un namespace disponible ou utiliser un namespace sur lequel votre compte peut publier. Il doit correspondre à `publisher` dans `package.json` et dans le VSIX.

Dans un terminal Bash, depuis le dossier du VSIX, la saisie suivante ne réaffiche pas le jeton :

```bash
read -rs -p "Jeton Open VSX : " OVSX_PAT; echo
export OVSX_PAT
```

Pour un **nouveau** namespace seulement, remplacer `exemple-editeur` par le vôtre, identique au champ `publisher` du VSIX :

```bash
npx --yes ovsx create-namespace exemple-editeur
```

Publier ensuite le fichier construit, puis retirer le jeton de l'environnement du terminal :

```bash
npx --yes ovsx publish bonjour-editeur-0.0.1.vsix
unset OVSX_PAT
```

`ovsx` lit la variable `OVSX_PAT` ; il n'est pas nécessaire de mettre le jeton dans les arguments. Si le namespace existe déjà, ne pas tenter de le recréer : il faut disposer des droits de publication. Consultez le [guide Open VSX](https://github.com/eclipse-openvsx/openvsx/wiki/Publishing-Extensions) si une étape ou une commande évolue.

Créer un namespace ne rend pas automatiquement son propriétaire **vérifié**. La [revendication de propriété](https://github.com/eclipse-openvsx/openvsx/wiki/Namespace-Access) est une démarche distincte. Après publication, vérifier que la version devient publique : une analyse ou une vérification peut retarder sa disponibilité. En cas de blocage, consulter le message du registre ou contacter son équipe.

## 6. Publier sur le VS Code Marketplace

Le compte Open VSX ne crée pas de compte éditeur sur le Marketplace Microsoft :

1. Se connecter avec un compte Microsoft à la [gestion des éditeurs](https://marketplace.visualstudio.com/manage).
2. Créer un publisher dont l'**ID** correspond au champ `publisher` du VSIX, si cet ID est disponible, ou obtenir les droits sur cet éditeur.
3. Depuis la page de gestion, téléverser le VSIX avec l'action d'ajout d'une extension.
4. Vérifier la fiche et l'installation depuis VS Code.

Le Marketplace peut refuser un `displayName` déjà pris : choisir alors un autre nom d'affichage, reconstruire le VSIX et réessayer. Ce nom visible est distinct de l'identifiant technique `publisher.name`.

Pour automatiser les publications suivantes, Microsoft recommande la **publication fiable** (*Trusted Publishing*) avec GitHub Actions et une identité fédérée. Elle demande une configuration préalable du publisher et du workflow ; consulter le [guide Microsoft](https://code.visualstudio.com/api/working-with-extensions/publishing-extension) plutôt que de stocker un jeton dans le dépôt.

## 7. Mettre à jour l'extension

Modifier le code, tester de nouveau, puis augmenter `version` dans `package.json`, par exemple de `0.0.1` à `0.0.2`. Construire un nouveau VSIX et publier cette nouvelle version sur **chaque registre voulu**.

Garder le même `publisher` et le même `name` conserve l'identité de l'extension. Changer l'un des deux crée une autre identité : les installations existantes ne deviennent pas automatiquement la nouvelle extension. Une version supprimée peut rester réservée ; ne pas supprimer un paquet publié dans le seul but de réutiliser son numéro.

## À retenir

- `package.json` déclare l'extension et ses commandes ; `extension.js` implémente leur comportement.
- **F5** ouvre un hôte de développement ; `F9`, `F10`/`F11` et `Ctrl+Shift+F5` servent à déboguer ; un **VSIX** teste ensuite l'installation réelle.
- La palette (`Ctrl+Shift+P`) donne accès à **Developer: Reload Window**, **Developer: Restart Extension Host** et **Developer: Show Running Extensions**.
- Les tests d'intégration se lancent avec `npm test`, **Test: Run All Tests** (Extension Test Runner) ou une configuration de lancement contenant `--extensionTestsPath`.
- Open VSX et le VS Code Marketplace sont indépendants, même si le VSIX peut être le même.
- Le namespace doit être disponible ou accessible au compte qui publie ; sa vérification est une démarche distincte.
- Préserver les jetons, vérifier les fichiers inclus et augmenter la version à chaque mise à jour publiée.

## Sources

- [Microsoft : créer sa première extension](https://code.visualstudio.com/api/get-started/your-first-extension)
- [Microsoft : manifeste d'extension](https://code.visualstudio.com/api/references/extension-manifest)
- [Microsoft : événements d'activation](https://code.visualstudio.com/api/references/activation-events)
- [Microsoft : tester une extension](https://code.visualstudio.com/api/working-with-extensions/testing-extension)
- [Microsoft : raccourcis clavier par défaut](https://code.visualstudio.com/docs/reference/default-keybindings)
- [Microsoft : personnaliser les raccourcis clavier](https://code.visualstudio.com/docs/configure/keybindings)
- [Microsoft : déboguer du code](https://code.visualstudio.com/docs/debugtest/debugging)
- [Extension Test Runner](https://marketplace.visualstudio.com/items?itemName=ms-vscode.extension-test-runner)
- [Microsoft : publier une extension](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)
- [Open VSX : publier une extension](https://github.com/eclipse-openvsx/openvsx/wiki/Publishing-Extensions)
- [Open VSX : accès et vérification des namespaces](https://github.com/eclipse-openvsx/openvsx/wiki/Namespace-Access)
