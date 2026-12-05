---
title: CalDAV, synchroniser des calendriers avec WebDAV
description: Comprendre comment CalDAV permet aux applications de lire et modifier des calendriers sur un serveur à partir d’iCalendar et de WebDAV.
technology: reseau
difficulty: intermediaire
tags: [caldav, webdav, icalendar, calendrier, http, synchronisation]
publishedAt: 2026-12-05
updatedAt: 2026-12-05
draft: false
---

## Définition

**CalDAV** est un protocole standard qui permet à une application de calendrier d’accéder à des calendriers conservés sur un serveur, de les consulter et de les modifier. Il étend **WebDAV**, lui-même fondé sur HTTP, avec des règles adaptées aux calendriers.

CalDAV transporte des données au format **iCalendar** (souvent nommé iCal), défini par la RFC 5545. Ce format décrit notamment les calendriers (`VCALENDAR`) et leurs événements (`VEVENT`). CalDAV précise comment ces objets sont organisés et manipulés sur un serveur. Ce n’est donc ni une application de calendrier, ni un format de fichier à lui seul.

## Comment ça fonctionne

1. Le client découvre ou reçoit l’adresse du serveur CalDAV et s’y connecte, généralement en HTTPS.
2. Il interroge le serveur avec des méthodes et propriétés WebDAV pour repérer les calendriers accessibles.
3. Il lit ou met à jour des ressources contenant des objets iCalendar. Le serveur peut aussi répondre à des recherches de calendrier, par exemple pour une période donnée.
4. Le client synchronise les changements afin que plusieurs appareils retrouvent les mêmes événements.

Les détails d’authentification, l’adresse du serveur et les fonctions prises en charge dépendent du service. Une URL CalDAV seule ne donne pas nécessairement accès au calendrier : il faut les droits et paramètres requis par le serveur.

## Les trois briques à distinguer

| Élément | Rôle |
| --- | --- |
| HTTP | Transport des requêtes et réponses entre le client et le serveur |
| WebDAV | Ajoute à HTTP des opérations et propriétés pour manipuler des ressources |
| iCalendar | Représente les calendriers et événements échangés |
| CalDAV | Définit comment utiliser WebDAV pour accéder aux données iCalendar |

## Exemple de donnée iCalendar

Voici un événement au format iCalendar. C’est le contenu d’une ressource calendrier, pas une requête CalDAV complète : les requêtes réseau et leurs en-têtes dépendent du serveur.

```text
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//Exemple pédagogique//FR
BEGIN:VEVENT
UID:reunion-20261208T140000@example.invalid
DTSTAMP:20261205T100000Z
DTSTART:20261208T140000Z
DTEND:20261208T143000Z
SUMMARY:Réunion de projet
END:VEVENT
END:VCALENDAR
```

`UID` identifie l’événement, `DTSTART` et `DTEND` indiquent ses horaires, et `SUMMARY` fournit son titre. Les dates terminées par `Z` sont exprimées en UTC. Une implémentation réelle doit respecter les règles iCalendar d’encodage, de dates et de fuseaux horaires.

## Quand l’utiliser

- Connecter plusieurs applications de calendrier à un même serveur compatible.
- Synchroniser un calendrier entre ordinateur et téléphone sans dépendre d’un format propriétaire.
- Permettre à des utilisateurs autorisés de consulter ou partager des calendriers, selon les capacités du serveur.

CalDAV ne garantit pas à lui seul que deux applications affichent chaque fonction de la même façon : la compatibilité dépend aussi des extensions prises en charge par le client et le serveur. L’échange d’invitations et les réponses aux réunions relèvent de mécanismes de planification associés, notamment iTIP et l’extension CalDAV de planification (RFC 6638).

## Mots-clés

| Terme | Définition |
| --- | --- |
| `CalDAV` | Extensions de calendrier de WebDAV, spécifiées principalement dans la RFC 4791 |
| `WebDAV` | Extensions HTTP pour gérer des ressources à distance, décrites dans la RFC 4918 |
| `iCalendar` | Format texte normalisé de représentation des calendriers, décrit dans la RFC 5545 |
| `VEVENT` | Composant iCalendar représentant un événement |
| `Synchronisation` | Mise en cohérence des changements entre le serveur et les clients |

## Ressources de référence

- [RFC 4791 — Calendaring Extensions to WebDAV (CalDAV)](https://www.rfc-editor.org/rfc/rfc4791.html) : spécification principale du protocole CalDAV.
- [RFC 5545 — Internet Calendaring and Scheduling Core Object Specification (iCalendar)](https://www.rfc-editor.org/rfc/rfc5545.html) : format des objets calendrier transportés.
- [RFC 4918 — HTTP Extensions for Web Distributed Authoring and Versioning (WebDAV)](https://www.rfc-editor.org/rfc/rfc4918.html) : protocole WebDAV étendu par CalDAV.
- [RFC 6638 — Scheduling Extensions to CalDAV](https://www.rfc-editor.org/rfc/rfc6638.html) : extensions pour les échanges de planification, comme les invitations.

## À retenir

CalDAV est un protocole d’accès et de synchronisation de calendriers. Il s’appuie sur WebDAV au-dessus de HTTP et échange des données au format iCalendar. CalDAV définit l’accès aux calendriers ; les détails de connexion et certaines fonctions de planification dépendent des extensions et du serveur utilisés.
