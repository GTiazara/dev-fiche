---
title: Créer et publier une extension pour VS Code et VSCodium
description: Créer une commande JavaScript, la tester dans une fenêtre de développement, construire un VSIX et le publier sur Open VSX ou le VS Code Marketplace.
technology: javascript
difficulty: debutant
tags: [vscode, vscodium, extension, javascript, open-vsx, publication]
publishedAt: 2026-12-16
updatedAt: 2026-12-16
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

## 3. Construire et installer un VSIX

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

## 4. Publier sur Open VSX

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

## 5. Publier sur le VS Code Marketplace

Le compte Open VSX ne crée pas de compte éditeur sur le Marketplace Microsoft :

1. Se connecter avec un compte Microsoft à la [gestion des éditeurs](https://marketplace.visualstudio.com/manage).
2. Créer un publisher dont l'**ID** correspond au champ `publisher` du VSIX, si cet ID est disponible, ou obtenir les droits sur cet éditeur.
3. Depuis la page de gestion, téléverser le VSIX avec l'action d'ajout d'une extension.
4. Vérifier la fiche et l'installation depuis VS Code.

Le Marketplace peut refuser un `displayName` déjà pris : choisir alors un autre nom d'affichage, reconstruire le VSIX et réessayer. Ce nom visible est distinct de l'identifiant technique `publisher.name`.

Pour automatiser les publications suivantes, Microsoft recommande la **publication fiable** (*Trusted Publishing*) avec GitHub Actions et une identité fédérée. Elle demande une configuration préalable du publisher et du workflow ; consulter le [guide Microsoft](https://code.visualstudio.com/api/working-with-extensions/publishing-extension) plutôt que de stocker un jeton dans le dépôt.

## 6. Mettre à jour l'extension

Modifier le code, tester de nouveau, puis augmenter `version` dans `package.json`, par exemple de `0.0.1` à `0.0.2`. Construire un nouveau VSIX et publier cette nouvelle version sur **chaque registre voulu**.

Garder le même `publisher` et le même `name` conserve l'identité de l'extension. Changer l'un des deux crée une autre identité : les installations existantes ne deviennent pas automatiquement la nouvelle extension. Une version supprimée peut rester réservée ; ne pas supprimer un paquet publié dans le seul but de réutiliser son numéro.

## À retenir

- `package.json` déclare l'extension et ses commandes ; `extension.js` implémente leur comportement.
- **F5** ouvre un hôte de développement ; un **VSIX** teste ensuite l'installation réelle.
- Open VSX et le VS Code Marketplace sont indépendants, même si le VSIX peut être le même.
- Le namespace doit être disponible ou accessible au compte qui publie ; sa vérification est une démarche distincte.
- Préserver les jetons, vérifier les fichiers inclus et augmenter la version à chaque mise à jour publiée.

## Sources

- [Microsoft : créer sa première extension](https://code.visualstudio.com/api/get-started/your-first-extension)
- [Microsoft : manifeste d'extension](https://code.visualstudio.com/api/references/extension-manifest)
- [Microsoft : événements d'activation](https://code.visualstudio.com/api/references/activation-events)
- [Microsoft : publier une extension](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)
- [Open VSX : publier une extension](https://github.com/eclipse-openvsx/openvsx/wiki/Publishing-Extensions)
- [Open VSX : accès et vérification des namespaces](https://github.com/eclipse-openvsx/openvsx/wiki/Namespace-Access)
