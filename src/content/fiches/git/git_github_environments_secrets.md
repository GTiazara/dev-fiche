---
title: "GitHub Actions : secrets, variables et environnements de déploiement"
description: "Clarifier quand créer un secret ou une variable au niveau du dépôt, d'un environnement ou de l'organisation, et savoir les utiliser dans un workflow GitHub Actions."
technology: git
difficulty: intermediaire
tags:
  - github
  - actions
  - ci
  - secrets
  - variables
  - environments
  - deploiement
  - workflow
publishedAt: 2026-12-17
updatedAt: 2026-12-17
draft: false
quiz:
  - question: "Faut-il créer un environnement GitHub pour pouvoir créer un secret du dépôt ?"
    choices:
      - "Oui, c'est obligatoire"
      - "Non : un secret de dépôt se crée sans environnement"
      - "Oui, uniquement pour les dépôts publics"
    answer: 1
    explanation: "Les secrets de dépôt vivent dans Settings → Secrets and variables → Actions, indépendamment de tout environnement. Seuls les secrets d'environnement exigent d'avoir créé cet environnement."
  - question: "Un secret stocké dans un environnement est disponible…"
    choices:
      - "à tous les jobs de tous les workflows du dépôt"
      - "uniquement aux jobs dont le champ environment: porte le même nom, après validation des règles de protection"
      - "uniquement aux pushes sur la branche principale"
    answer: 1
    explanation: "Les secrets d'environnement ne sont visibles que par les jobs qui référencent cet environnement, et seulement une fois les règles (ex. approbation) passées."
  - question: "Le même secret DEPLOY_KEY existe à la fois au niveau dépôt et au niveau de l'environnement production. Job qui utilise production : quelle valeur reçoit-il ?"
    choices:
      - "Celle de l'environnement : le niveau le plus spécifique l'emporte"
      - "Celle du dépôt"
      - "Les deux, dans l'ordre de définition"
    answer: 0
    explanation: "En cas de nom identique, la priorité est environnement > dépôt > organisation. Le job concerné reçoit la valeur de l'environnement."
  - question: "Comment lire dans un workflow une variable de configuration nommée REGION ?"
    choices:
      - "${{ secrets.REGION }}"
      - "${{ vars.REGION }}"
      - "${{ env.REGION }}"
    answer: 1
    explanation: "Les variables de configuration (niveaux organisation, dépôt, environnement) se lisent avec le contexte vars. Le contexte secrets sert aux secrets."
  - question: "Pourquoi une variable ne doit-elle pas contenir de clé API sensible ?"
    choices:
      - "Parce que les variables sont limitées à 10 caractères"
      - "Parce qu'elles ne sont pas masquées dans les logs : elles s'affichent en clair"
      - "Parce qu'elles expirent après 24 h"
    answer: 1
    explanation: "Une variable est un texte en clair, visible par quiconque lit les logs du workflow. Un mot de passe ou une clé va dans un secret, qui est masqué."
---

## Définition

Dans GitHub Actions, un **secret** et une **variable** stockent chacun une valeur que votre workflow peut lire. La différence tient à ce que la valeur est, ou non, sensible :

| Élément | Contenu type | Visible dans les logs | Lisible dans le workflow via |
| --- | --- | --- | --- |
| **Secret** | Mot de passe, clé API, jeton, certificat | Masqué automatiquement | `${{ secrets.NOM }}` |
| **Variable** | Nom d'hôte, région, version, niveau de logs (donc **non sensible**) | Affiché en clair | `${{ vars.NOM }}` |

Chacun peut être défini à **trois niveaux** : **organisation** (pour les dépôts d'une org), **dépôt** et **environnement**. Le niveau choisi décide **quels jobs** peuvent lire la valeur.

> **Idée à retenir** : un secret protège une valeur ; une variable transporte une valeur non confidentielle. Un environnement ajoute une **frontière** supplémentaire, et éventuellement une **approbation humaine**, autour d'un groupe de secrets et de variables.

## Les trois niveaux de portée

| Niveau | Qui crée | Où dans l'interface | Disponible pour |
| --- | --- | --- | --- |
| **Organisation** | Owners d'org (+ choix des dépôts autorisés) | Page de l'org → **Settings** → *Secrets and variables* → **Actions** | Les dépôts autorisés par la politique d'accès |
| **Dépôt** | Accès `write` (dépôt d'org) ou *collaborator* (dépôt perso) | Dépôt → **Settings** → *Secrets and variables* → **Actions** | Tous les workflows du dépôt |
| **Environnement** | Owner du dépôt perso, ou accès `admin` (dépôt d'org) | Dépôt → **Settings** → **Environments** → nom de l'environnement | Seuls les jobs qui référencent cet `<name>` d'environnement |

Un secret de dépôt est donc visible par **tous** les jobs du dépôt, tandis qu'un secret d'environnement n'est visible que par les jobs qui passent par cet environnement — et uniquement **après** que les règles de protection de l'environnement ont été validées (ex. approbation d'un reviewer).

## Clarifier la confusion : « il faut créer un environnement ? »

**Non, pas pour tout.** La réponse dépend du niveau visé :

- **Secret ou variable de dépôt** : aucun environnement requis. Tout se passe dans **Settings → Secrets and variables → Actions** → onglet **Secrets** ou **Variables**, puis *New repository secret* / *New repository variable*.
- **Secret ou variable d'environnement** : il faut d'abord **créer l'environnement** (Settings → **Environments**), puis ouvrir la page de cet environnement pour y ajouter ses **Environment secrets** et **Environment variables**.

L'impression de devoir « créer un environnement puis choisir entre *environment secret* et *repository secret* » vient de l'endroit où se trouvent les deux menus : la page de l'environnement affiche ses propres secrets/variables, et la page *Secrets and variables → Actions* n'est **pas** liée à un environnement — elle concerne le dépôt.

| Je veux… | Je fais |
| --- | --- |
| Une valeur disponible partout dans le dépôt | Secret / variable **de dépôt**, sans environnement |
| Une valeur réservée à `production` (avec approbation, branches limitées…) | Environnement `production` + secrets / variables **d'environnement** |
| Une valeur commune à plusieurs dépôts d'une même org | Secret / variable **d'organisation** |

## Créer un environnement

1. Dépôt → **Settings** → **Environments**.
2. **New environment**, nommez-le (`production`, `staging`, `test`…), **Configure environment**.
3. Optionnellement, ajoutez des **règles de protection** (voir plus bas) puis des **Environment secrets** / **Environment variables**.

Un workflow qui référence un environnement **qui n'existe pas encore** fait créer automatiquement un environnement du même nom — mais **sans aucunes règles de protection ni secrets**. C'est pratique pour démarrer, risqué si vous croyiez avoir protégé `production`.

## Créer secrets et variables

### Interface (niveau dépôt)

**Settings → Secrets and variables → Actions** :

- onglet **Secrets** → *New repository secret* → nom + valeur
- onglet **Variables** → *New repository variable* → nom + valeur

### Interface (niveau environnement)

**Settings → Environments** → cliquer sur l'environnement → sections **Environment secrets** et **Environment variables** → *Add secret* / *Add variable*.

### En ligne de commande avec `gh`

```bash
# Secret / variable de dépôt
gh secret set API_KEY
gh variable set REGION --body fr-par

# Secret / variable d'environnement
gh secret set --env production API_KEY
gh variable set --env production REGION --body fr-par

# Secret / variable d'organisation (nécessite le scope admin:org)
gh secret set --org mon-org AWS_ACCOUNT
gh variable set --org mon-org --visibility selected --repos app-a,app-b BASE_URL --body https://api.example.com
```

`gh secret set` lit la valeur **via la saisie interactive ou un stdin** ; évitez de la passer en argument d'une commande (elle traînerait dans l'historique du shell).

## Les utiliser dans un workflow

Deux règles de syntaxe :

- **Secret** : contexte `secrets` → `${{ secrets.API_KEY }}`
- **Variable de configuration** : contexte `vars` → `${{ vars.REGION }}`

Pour un secret d'environnement ou une variable d'environnement, le job doit déclarer l'environnement avec la clé `environment:` :

```yaml
name: Deployer en production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production   # donne accès aux secrets/variables de cet environnement
    steps:
      - uses: actions/checkout@v4

      - name: Déployer
        env:
          API_KEY: ${{ secrets.API_KEY }}   # secret d'environnement (ou dépôt)
          REGION:  ${{ vars.REGION }}        # variable d'environnement (ou dépôt)
        run: |
          deploy-tool --region "$REGION" --api-key "$API_KEY"
```

- Dans la plupart des shells, `"$REGION"` et `"$API_KEY"` (guillemets) évitent que des caractères spéciaux du secret soient interprétés.
- Évitez de passer un secret en **argument de ligne de commande** : il peut apparaître dans l'historique des processus (`ps`). Préférez une variable d'environnement du step.
- Un secret **non défini** est résolu comme une **chaîne vide** (aucune erreur) : testez, ou vérifiez à l'exécution, pour ne pas déployer avec une valeur manquante.

## Priorité en cas de même nom

Si le même nom existe à plusieurs niveaux, le niveau **le plus spécifique** l'emporte :

```text
environnement  >  dépôt  >  organisation
```

- Un secret `API_KEY` d'environnement écrase le secret `API_KEY` du dépôt **pour les jobs qui utilisent cet environnement** (les autres jobs gardent celui du dépôt).
- Un secret de dépôt écrase le secret d'organisation de même nom.

C'est utile pour définir une valeur par défaut (organisation) et la surcharger par environnement. C'est aussi un piège : si un workflow crée automatiquement un environnement `production`, ses secrets écrasent silencieusement ceux du dépôt — vérifiez d'où vient chaque valeur.

## Règles de protection d'un environnement

Les règles de protection contrôlent *quand* un job peut utiliser l'environnement — et donc **quand ses secrets deviennent accessibles** :

| Règle | Effet |
| --- | --- |
| **Required reviewers** | Un job en attente d'approbation : tant qu'aucun reviewer n'accepte, le job (et ses secrets d'environnement) ne démarre pas. Jusqu'à 6 personnes/équipes ; une seule approbation suffit. |
| **Wait timer** | Délai (1 à 43 200 min) avant que le job démarre. |
| **Deployment branches and tags** | Seuls les branches/tags autorisés peuvent déployer sur cet environnement. |
| **Règles personnalisées** | Apps tierces (Datadog, ServiceNow…) qui donnent ou refusent l'approbation. |
| **Administrators bypass** | Par défaut, les admins peuvent contourner les règles ; l'option permet de l'interdire. |

Limites de disponibilité à connaître :

- **Required reviewers et wait timer** : uniquement sur les **dépôts publics** avec les plans GitHub Free / Pro / Team.
- **Environnements, secrets et règles en général** : nécessitent Pro / Team / Enterprise sur les **dépôts privés ou internes**.
- **Secrets et variables d'organisation** : pas accessibles par les dépôts **privés** sur le plan Free.

## Pièges fréquents

| Symptôme | Cause | Action |
| --- | --- | --- |
| `${{ secrets.NOM }}` = vide | Secret non défini, ou niveau incorrect | Créer le secret au bon niveau ; vérifier le nom ; rappeler que la valeur absente est une chaîne vide |
| Secret introuvable depuis un job | Le job n'a pas `environment: nom` | Ajouter `environment:` au job pour exposer les secrets de l'environnement |
| Secret non transmis | Workflow déclenché par une PR **issue d'un fork** (sauf `GITHUB_TOKEN`) ou par **Dependabot** | Prévoir une étiquette pour les forks, ou un workflow séparé avec `pull_request_target` et prudence |
| Secret visible (comportement anormal) | Valeur passée en argument CLI, ou masquée par `::add-mask::` manquant | Passer par une variable d'environnement de step |
| Variables révélées dans les logs | Brancher un `echo` sur une variable **sensible** | Mettre la valeur dans un secret, pas dans une variable |
| Environnement `production` sans protection | Environnement créé automatiquement par le workflow | Le recréer/le configurer manuellement avec les règles et secrets voulus |
| Le même job reçoit une valeur inattendue | Même nom défini à plusieurs niveaux | Appliquer la priorité env > dépôt > org pour comprendre la valeur reçue |

## À retenir

- **Secret** = valeur à masquer ; **variable** = valeur non sensible, affichée en clair.
- Trois niveaux : **organisation**, **dépôt**, **environnement** ; un secret/variable de dépôt ne demande **aucun environnement**.
- Un **environnement** restreint les secrets/variables aux jobs qui le référencent (`environment:`) et peut exiger une **approbation** avant d'exposer ses secrets.
- Syntaxe : `${{ secrets.NOM }}` et `${{ vars.NOM }}` ; un secret absent vaut une chaîne vide.
- Priorité en cas de doublon : **environnement > dépôt > organisation**.
- Les règles de protection (approbation, délai, branches) ne sont pas disponibles partout : dépôts publics sur plans gratuits, dépôts privés sur plans payants.

## Sources

- [Using secrets in GitHub Actions](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions) — création par niveau, usage dans les workflows, pièges forks/Dependabot.
- [Manage environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) — création d'environnement, secrets d'environnement, auto-création par un workflow.
- [Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) — règles de protection, disponibilité selon le plan.
- [Store information in variables](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables) — variables de configuration et contexte `vars`.
- [Variables reference](https://docs.github.com/en/actions/reference/workflows-and-actions/variables) — conventions de nommage, limites, cas d'usage.
