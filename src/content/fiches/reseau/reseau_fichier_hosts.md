---
title: Le fichier hosts, résolution locale de noms de domaine
description: Configurer le fichier hosts sur Windows et Linux pour associer manuellement des adresses IP à des noms de domaine avant toute requête DNS.
technology: reseau
difficulty: debutant
tags: [reseau, dns, hosts, windows, linux, resolution-ip]
publishedAt: 2026-10-25
updatedAt: 2026-12-08
draft: false
quiz:
  - question: Sous Windows, que se passe-t-il lorsqu'un nom recherché figure dans le fichier hosts ?
    choices:
      - Le client DNS utilise l'adresse indiquée sans interroger un serveur DNS
      - Uniquement si tous les serveurs DNS externes sont injoignables
      - Seulement lors de connexions à distance en SSH
    answer: 0
    explanation: Windows charge les correspondances du fichier hosts dans le cache du client DNS et ne questionne pas le serveur DNS pour ce nom.
  - question: Quel est l'emplacement du fichier hosts sous Windows ?
    choices:
      - C:\Windows\System32\drivers\etc\hosts
      - C:\Windows\System32\config\hosts
      - C:\Program Files\Common Files\hosts
    answer: 0
    explanation: Sous Windows moderne, le fichier se trouve dans C:\Windows\System32\drivers\etc\ et n'a aucune extension de fichier.
  - question: Quelle condition est indispensable pour enregistrer les modifications du fichier hosts ?
    choices:
      - Ouvrir l'éditeur avec les droits Administrateur (Windows) ou sudo (Linux)
      - Redémarrer obligatoirement l'ordinateur après la sauvegarde
      - Enregistrer le fichier avec une extension .txt
    answer: 0
    explanation: Le fichier hosts étant un fichier système protégé, son écriture exige une élévation de privilèges (administrateur ou root), sans jamais lui ajouter d'extension .txt.
---

## Définition

Le fichier `hosts` est un fichier texte simple qui associe manuellement des adresses IP à des noms d'hôtes. Le système peut consulter cette table locale pendant la résolution d'un nom, selon l'ordre de résolution configuré.

Historiquement conçu avant l'apparition du système DNS (Domain Name System), il sert encore à définir des correspondances locales. Sur Windows, les entrées du fichier sont chargées dans le cache du client DNS et utilisées avant une requête DNS. Sous Linux, l'ordre dépend de la configuration du service de noms (notamment `/etc/nsswitch.conf`) : ne supposez donc pas que `hosts` passe toujours avant toutes les autres sources.

## Emplacements système

Le fichier n'a **aucune extension** (il s'appelle `hosts` et non `hosts.txt`) :

| Système d'exploitation | Chemin complet | Privilèges requis |
| --- | --- | --- |
| **Windows** | `C:\Windows\System32\drivers\etc\hosts` | Administrateur |
| **Linux** | `/etc/hosts` | `root` ou `sudo` |
| **macOS** | `/etc/hosts` (ou `/private/etc/hosts`) | `root` ou `sudo` |

## Syntaxe du fichier

Chaque ligne associe une adresse IP (IPv4 ou IPv6) à un ou plusieurs noms de domaine, séparés par des espaces ou des tabulations. Le caractère `#` introduit un commentaire :

```text
# Format : <Adresse IP>    <Nom d'hôte principal> [alias...]
127.0.0.1       localhost
::1             localhost

# Redirection locale pour le développement
127.0.0.1       mon-projet.local api.mon-projet.local

# Prévisualisation d'un serveur avant migration DNS publique
203.0.113.42    www.mon-site.com mon-site.com

# Blocage local d'un domaine indésirable
0.0.0.0         telemetrie.exemple.com
```

## Procédure de modification

### 1. Sur Windows

1. Dans le menu Démarrer, cherchez **Bloc-notes** (Notepad).
2. Faites un clic droit > **Exécuter en tant qu'administrateur**.
3. Menu **Fichier > Ouvrir**, collez le chemin `C:\Windows\System32\drivers\etc\`.
4. En bas à droite de la boîte de dialogue, sélectionnez **Tous les fichiers (*.*)** pour afficher le fichier `hosts`.
5. Ajoutez vos lignes, sauvegardez (`Ctrl+S`).

En ligne de commande PowerShell (avec privilèges élevés) :

```powershell
Start-Process notepad.exe "C:\Windows\System32\drivers\etc\hosts" -Verb runAs
```

Après modification, videz le cache DNS pour appliquer les changements sans redémarrer :

```powershell
ipconfig /flushdns
```

### 2. Sur Linux

Ouvrez un terminal et éditez le fichier avec votre éditeur favori sous `sudo` :

```bash
sudo nano /etc/hosts
```

Ajoutez vos correspondances, sauvegardez (`Ctrl+O`, `Entrée`, puis `Ctrl+X`).

La modification est souvent prise en compte sans action supplémentaire. Si votre système utilise `systemd-resolved` et qu'une ancienne réponse reste en cache, vous pouvez le vider :

```bash
sudo resolvectl flush-caches
```

## Cas d'usage fréquents

- **Développement web local** : attribuer des noms conviviaux comme `mon-app.test` ou `client.local` à une machine locale (`127.0.0.1`) ou une machine virtuelle sur le réseau local.
- **Recette avant bascule DNS** : tester un nouveau serveur d'hébergement avec le vrai nom de domaine de production avant de modifier les enregistrements DNS publics chez le registrar.
- **Blocage de domaines** : rediriger un domaine publicitaire ou de pistage vers `0.0.0.0` pour neutraliser ses requêtes sur la machine.

## Mots-clés

| Terme | Définition |
| --- | --- |
| `hosts` | Table statique locale de résolution de noms d'hôtes |
| `DNS` | Système distribué de résolution de noms sur Internet |
| `127.0.0.1` / `::1` | Adresse de bouclage local (localhost) |
| `0.0.0.0` | Adresse non routable couramment employée pour bloquer un domaine |
| `Flush DNS` | Purge du cache du résolveur DNS pour forcer une nouvelle lecture |

## Pièges et points de vigilance

- **Extension parasite `.txt` sous Windows** : si le Bloc-notes enregistre sous le nom `hosts.txt`, le système ignorera purement et simplement le fichier.
- **Ordre de résolution** : le comportement dépend du système et de sa configuration. Sous Linux, vérifiez l'ordre `hosts` dans `/etc/nsswitch.conf` si une entrée n'est pas utilisée.
- **Oubli après test** : pensez toujours à nettoyer ou commenter vos lignes une fois la phase de test ou de migration terminée, sous peine de ne plus joindre le vrai serveur public.

## À retenir

Le fichier `hosts` définit des correspondances locales entre adresses IP et noms. Son chemin est `C:\Windows\System32\drivers\etc\hosts` sous Windows et `/etc/hosts` sous Linux. Il s'édite avec les privilèges Administrateur ou root, sans extension. Sous Windows, `ipconfig /flushdns` vide le cache du client DNS ; sous Linux, ne videz un cache que si le service utilisé en maintient un.

## Sources

- [Microsoft Learn — DNS queries and lookups in Windows](https://learn.microsoft.com/en-us/windows-server/networking/dns/queries-lookups)
- [Linux man-pages — hosts(5)](https://man7.org/linux/man-pages/man5/hosts.5.html)
- [Linux man-pages — nsswitch.conf(5)](https://man7.org/linux/man-pages/man5/nsswitch.conf.5.html)

