---
title: Comprendre les principes SOLID
description: Découvrez les cinq principes SOLID avec un exemple TypeScript de confirmation de commande, et apprenez à reconnaître quand les appliquer.
technology: backend
difficulty: debutant
tags: [solid, conception, programmation orientée objet, typescript, maintenabilité]
publishedAt: 2026-12-17
updatedAt: 2026-12-17
draft: false
---

## Définition

**SOLID** regroupe cinq principes de conception qui aident à faire évoluer un programme sans retoucher inutilement le code qui fonctionne déjà.

Prenons une boutique en ligne. Quand une commande est confirmée, la boutique envoie un courriel. Plus tard, elle veut aussi proposer une notification dans son application. Faut-il modifier la logique de confirmation pour chaque nouveau canal ? Les cinq principes permettent d'examiner ce problème sous des angles différents.

L'exemple est en TypeScript. Il suffit de savoir lire une fonction et un objet : pas besoin de connaître les classes ni l'héritage.

## Mots-clés

| Terme | Dans notre exemple |
| --- | --- |
| Responsabilité | Une raison de changer : modifier une règle de confirmation ou modifier le format d'un courriel sont deux raisons différentes. |
| Interface | La forme de ce que le code attend : ici, un objet qui possède une méthode `mettreEnFile`. |
| Contrat | La promesse de comportement : pour chaque message non vide, la méthode ajoute une entrée à la file d'envoi. |
| Implémentation | Une manière concrète de tenir cette promesse : préparer un courriel ou préparer une notification dans l'application. |
| Dépendance | Ce dont un morceau de code a besoin pour fonctionner : ici, la confirmation a besoin d'un canal de notification. |

## S — Responsabilité unique (SRP)

*Single Responsibility Principle.* Regroupe ce qui change pour la même raison et sépare ce qui change pour des raisons différentes.

**Avant :** la même fonction décide si la commande peut être confirmée et construit le courriel. Un changement de règle commerciale ou un nouveau modèle de courriel oblige à modifier cette fonction.

**Après :** le code des commandes décide **quand** notifier. Le canal courriel s'occupe de **comment** préparer l'envoi. Modifier le sujet du courriel ne touche plus à la décision de confirmer la commande.

Une responsabilité unique ne veut pas dire « une seule méthode » : plusieurs opérations peuvent servir le même rôle.

## O — Ouvert à l'extension, fermé à la modification (OCP)

*Open/Closed Principle.* Permets d'ajouter un comportement prévu sans réécrire le code qui l'utilise.

**Avant :** la fonction de confirmation contient un `if` pour le courriel. Pour chaque nouveau canal, il faut lui ajouter une branche.

**Après :** la fonction reçoit un canal et appelle toujours `mettreEnFile`. Pour ajouter la notification dans l'application, écris un nouveau canal, puis choisis-le à l'endroit où tu appelles la fonction. La fonction de confirmation ne change pas.

Cela ne veut pas dire « ne jamais modifier le code » : si la règle de confirmation elle-même change, c'est bien elle qu'il faut modifier.

## L — Substitution de Liskov (LSP)

*Liskov Substitution Principle.* Si le code attend un canal de notification, il doit pouvoir utiliser n'importe quel canal qui respecte le même contrat, sans traitement spécial.

**Contre-exemple :** un canal déclare `mettreEnFile(message: string): void`, mais ignore les messages de plus de 20 caractères. TypeScript accepte sa signature. Pourtant, le contrat promet d'ajouter une entrée pour **tout message non vide**. Le canal peut donc faire disparaître une confirmation sans avertissement.

Le courriel et la notification dans l'application n'ont pas besoin du même format. Ils doivent tenir la même promesse. Si un canal a une limite incompatible avec cette promesse, il faut la prendre en compte dans la conception, pas la cacher derrière le même contrat.

## I — Ségrégation des interfaces (ISP)

*Interface Segregation Principle.* Ne fais dépendre un morceau de code que des opérations dont il a besoin.

**Avant :** une interface de notification impose à la fois `mettreEnFile` et `consulterHistorique`. Le code de confirmation ne se sert jamais de l'historique, mais tous les canaux doivent quand même fournir cette opération.

**Après :** l'interface utilisée par la confirmation ne contient que `mettreEnFile`. Si un tableau de bord doit consulter l'historique, donne-lui une interface dédiée. Il n'est pas nécessaire de créer deux objets : un même objet peut remplir les deux rôles.

## D — Inversion des dépendances (DIP)

*Dependency Inversion Principle.* La logique des commandes dépend d'un contrat qui exprime son besoin, pas d'un outil précis. Les canaux concrets se conforment à ce contrat.

**Avant :** la fonction de confirmation importe un service de courriel. Pour changer de service ou tester sans envoyer de courriel, il faut gérer cette dépendance concrète.

**Après :** le code de confirmation décrit son besoin avec `CanalDeNotification`. Le code qui prépare les courriels et celui qui prépare les notifications dans l'application respectent tous les deux cette interface.

Passer le canal en paramètre est une **injection de dépendance**. L'**inversion** tient au fait que la fonction dépend de l'interface `CanalDeNotification`, et non d'un type propre au service de courriel. On peut injecter un service concret sans pour autant inverser la dépendance.

## Exemple de code

Cette démo TypeScript démarre après la confirmation de la commande. Les files sont des tableaux en mémoire : le code ne contacte aucun service et n'envoie aucun message.

```typescript
interface CanalDeNotification {
  // Pour chaque message non vide, ajoute une entrée à la file du canal.
  mettreEnFile(message: string): void;
}

// Reçoit l'identifiant d'une commande confirmée et confie son message au canal choisi.
function notifierConfirmation(idCommande: string, canal: CanalDeNotification): void {
  canal.mettreEnFile(`La commande ${idCommande} est confirmée.`);
}

type Courriel = { sujet: string; corps: string };
const fileCourriels: Courriel[] = [];
const fileApplication: string[] = [];

const courriel: CanalDeNotification = {
  // Reçoit le message et l'ajoute à la file avec un sujet de courriel.
  mettreEnFile(message: string): void {
    fileCourriels.push({ sujet: "Confirmation de commande", corps: message });
  },
};

const application: CanalDeNotification = {
  // Reçoit le message et l'ajoute tel quel à la file de l'application.
  mettreEnFile(message: string): void {
    fileApplication.push(message);
  },
};

notifierConfirmation("A-42", courriel);
notifierConfirmation("B-17", application);

console.log(fileCourriels[0]?.corps); // La commande A-42 est confirmée.
console.log(fileApplication[0]); // La commande B-17 est confirmée.
```

Le deuxième appel ne change que le canal et l'identifiant. La façon de préparer le message varie, mais `notifierConfirmation` n'a pas besoin de savoir quel canal elle utilise.

## À retenir

- **S :** sépare les parties qui changent pour des raisons différentes.
- **O :** ajoute un comportement sans réécrire le code stable qui l'utilise.
- **L :** vérifie que chaque implémentation tient la même promesse, pas seulement qu'elle a les bonnes méthodes.
- **I :** expose à chaque appelant les seules opérations dont il a besoin.
- **D :** fais dépendre la logique métier d'un contrat, pas d'un détail technique.

Pars d'un changement concret. Si la boutique n'a qu'un seul canal et que son code est simple à modifier, inutile d'ajouter une interface pour chaque objet. Sépare les parties au point où le changement pose problème.

## Sources

- [Robert C. Martin — Solid Relevance](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html) : les cinq principes et leur intention.
- [Microsoft Learn — Principes architecturaux](https://learn.microsoft.com/fr-fr/dotnet/architecture/modern-web-apps-azure/architectural-principles) : la séparation des responsabilités et l'inversion des dépendances.
- [Documentation TypeScript — Interfaces](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#interfaces) : la syntaxe des interfaces utilisée dans l'exemple.
