---
title: WebDAV, gérer des fichiers sur un serveur avec HTTP
description: Découvrir WebDAV, ses collections, ses méthodes principales et la façon dont un client peut organiser des ressources distantes.
technology: reseau
difficulty: intermediaire
tags: [webdav, http, serveur, fichiers, protocole, caldav]
publishedAt: 2026-12-05
updatedAt: 2026-12-05
draft: false
---

## Définition

**WebDAV** (Web Distributed Authoring and Versioning) est un ensemble d’extensions de HTTP qui permet à un client de gérer des ressources sur un serveur distant. Il sert notamment à créer et organiser des collections, lire ou modifier des propriétés, déplacer des ressources et, si le serveur le prend en charge, verrouiller une ressource pendant une modification.

On peut le voir comme un langage commun entre un client et un serveur : HTTP transporte les échanges, et WebDAV ajoute des méthodes et des règles pour manipuler les ressources. Une ressource peut être un document, une image ou un dossier distant. Dans WebDAV, un dossier est généralement appelé une **collection**.

WebDAV ne désigne pas un service précis ni une application de partage de fichiers. Il faut un serveur compatible et un client capable d’utiliser ses fonctionnalités. **CalDAV**, par exemple, réutilise WebDAV pour accéder aux calendriers.

## Les notions importantes

| Notion | Explication |
| --- | --- |
| Ressource | Élément accessible à une adresse, par exemple un fichier |
| Collection | Ressource qui contient d’autres ressources, comme un dossier |
| Propriété | Métadonnée associée à une ressource, comme son type ou sa date de modification |
| Verrou | Mécanisme facultatif qui aide à éviter que plusieurs personnes écrasent leurs modifications |
| Méthode | Action demandée au serveur, indiquée dans la requête HTTP |

## Méthodes WebDAV courantes

| Méthode | Rôle général |
| --- | --- |
| `PROPFIND` | Lire les propriétés d’une ressource ou lister une collection |
| `PROPPATCH` | Modifier les propriétés d’une ressource |
| `MKCOL` | Créer une collection |
| `COPY` | Copier une ressource vers une autre adresse |
| `MOVE` | Déplacer ou renommer une ressource |
| `LOCK` / `UNLOCK` | Demander ou retirer un verrou, si cette fonction est prise en charge |
| `GET` / `PUT` / `DELETE` | Lire, créer ou remplacer, et supprimer des ressources avec les règles HTTP correspondantes |

Un serveur peut ne pas prendre en charge toutes les méthodes ou tous les types de verrous. Le client doit tenir compte des réponses et capacités annoncées par le serveur.

## Exemple : créer une collection

Un client peut demander au serveur de créer une collection à l’adresse `/documents/projet/` avec la méthode `MKCOL` :

```http
MKCOL /documents/projet/ HTTP/1.1
Host: fichiers.example.net
Authorization: [identifiants fournis par le client]
```

Le serveur répond avec un code HTTP indiquant le résultat. Cette requête est un exemple de forme : le mécanisme d’authentification, le protocole TLS et les droits dépendent du serveur. N’envoyez pas de vrais identifiants dans un exemple public.

Pour examiner une collection, le client utilise souvent `PROPFIND` et précise quelles propriétés il souhaite lire. La réponse peut contenir plusieurs éléments XML, car une seule requête peut décrire la collection et ses membres.

## Parcours simple d’un client

1. Le client se connecte à une URL WebDAV avec les droits nécessaires.
2. Il demande les propriétés et le contenu d’une collection pour afficher son arborescence.
3. Pour ajouter un fichier, il envoie le contenu à l’adresse cible, souvent avec `PUT`.
4. Pour le renommer ou le déplacer, il peut utiliser `MOVE` ; pour créer un dossier, `MKCOL`.
5. Il interprète les réponses HTTP et WebDAV pour savoir si l’action a réussi ou si un conflit existe.

Les verrous peuvent réduire le risque de modifications concurrentes, mais ils ne sont pas universels et ne remplacent pas les contrôles d’accès. Les clients doivent aussi gérer les modifications faites par d’autres moyens, qui ne suivent pas forcément le verrouillage WebDAV.

## Quand utiliser WebDAV

- Accéder à des fichiers distants depuis plusieurs logiciels compatibles.
- Publier ou mettre à jour des ressources web avec un client adapté.
- Construire un service spécialisé qui s’appuie sur les collections et propriétés WebDAV, comme CalDAV pour les calendriers.

Avant de configurer un client, vérifiez l’URL, les méthodes supportées et le mode d’authentification documentés par le fournisseur. En pratique, privilégiez HTTPS pour protéger les échanges sur le réseau.

## Ressources de référence

- [RFC 4918 — HTTP Extensions for Web Distributed Authoring and Versioning (WebDAV)](https://www.rfc-editor.org/rfc/rfc4918.html) : spécification principale de WebDAV, publiée par l’IETF et éditée par le RFC Editor.
- [RFC 5689 — Extended MKCOL for Web Distributed Authoring and Versioning (WebDAV)](https://www.rfc-editor.org/rfc/rfc5689.html) : extension de la création de collections.
- [RFC 7237 — Initial Hypertext Transfer Protocol (HTTP) Method Registrations](https://www.rfc-editor.org/rfc/rfc7237.html) : registre initial de méthodes HTTP, notamment les méthodes WebDAV.
- [RFC 4791 — Calendaring Extensions to WebDAV (CalDAV)](https://www.rfc-editor.org/rfc/rfc4791.html) : exemple d’un protocole spécialisé construit sur WebDAV.

## À retenir

WebDAV étend HTTP pour gérer des ressources distantes, leurs collections et leurs propriétés. Ses méthodes incluent `PROPFIND`, `MKCOL`, `COPY` et `MOVE`, en plus de méthodes HTTP comme `GET` et `PUT`. Les fonctions disponibles dépendent du serveur ; les verrous sont facultatifs et les droits restent contrôlés par l’authentification et les permissions.
