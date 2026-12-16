---
title: "Vérifier si une application est installée sous Linux"
description: "Identifier le format d'installation d'une application Linux, vérifier sa présence et retrouver sa version, son origine, son exécutable et ses fichiers."
technology: linux
difficulty: debutant
tags:
  - linux
  - applications
  - paquets
  - dpkg
  - rpm
  - snap
  - flatpak
publishedAt: 2026-12-16
updatedAt: 2026-12-16
draft: false
---

# 1. Une application, plusieurs identifiants

Linux n'a pas une commande unique qui retrouve toutes les applications. Une même application peut être installée comme paquet de la distribution (`.deb` ou `.rpm`), Snap, Flatpak, AppImage ou programme installé manuellement.

Son nom dans le menu, le nom du paquet, la commande à lancer et l'identifiant Flatpak peuvent être différents. Par exemple, VLC peut s'appeler `vlc` dans un gestionnaire de paquets et `org.videolan.VLC` dans Flatpak. Il peut aussi être installé plusieurs fois, sous des formats différents.

Pour un résultat fiable, vérifiez d'abord le gestionnaire qui a servi à l'installation, puis les autres formats si nécessaire.

# 2. Vérifier si une commande est accessible

Si vous connaissez la commande de lancement, cherchez-la dans le `PATH` du terminal :

```bash
command -v vlc
type -a vlc
```

`command -v` affiche la commande que le shell utilisera, si elle est accessible. `type -a` peut aussi révéler plusieurs exécutables, un alias ou une fonction portant ce nom. Pour afficher la version, essayez ensuite :

```bash
vlc --version
```

Cette vérification ne suffit pas à prouver que l'application est absente : une application graphique peut ne pas fournir de commande dans le `PATH`, ou être lancée par Snap, Flatpak ou un raccourci de bureau.

# 3. Chercher un paquet Debian ou Ubuntu

Sur Debian, Ubuntu et leurs dérivés, `dpkg-query` interroge la base des paquets installés. Remplacez `vlc` par le nom probable du paquet :

```bash
dpkg-query -W -f='${binary:Package}\t${Version}\t${Status}\n' vlc
```

Une ligne contenant `install ok installed` confirme que le paquet est installé. Si le nom est incorrect ou que le paquet est absent, `dpkg-query` affiche un message et renvoie une erreur. Le nom commercial de l'application peut différer du nom du paquet.

Pour voir les détails et les fichiers associés :

```bash
dpkg-query -s vlc
dpkg-query -L vlc
```

Pour trouver quel paquet gère un fichier précis :

```bash
dpkg-query -S /usr/bin/vlc
```

# 4. Chercher un paquet RPM

Sur Fedora, RHEL, Rocky Linux, AlmaLinux et d'autres distributions utilisant RPM, interrogez la base RPM :

```bash
rpm -q vlc
rpm -qi vlc
rpm -ql vlc
```

`rpm -q` confirme si le paquet est connu comme installé. `-i` affiche ses informations (dont la version et la description), et `-l` énumère ses fichiers.

Avec DNF, vous pouvez également rechercher parmi les paquets installés :

```bash
dnf list --installed '*vlc*'
```

Les guillemets empêchent le shell de développer le caractère `*` avant que DNF ne reçoive le motif.

# 5. Vérifier Snap et Flatpak

Ces formats ont leurs propres bases d'applications : un paquet Debian ou RPM n'y apparaîtra pas.

## Snap

```bash
snap list vlc
snap info vlc
```

`snap list` affiche le paquet Snap installé, sa version et sa révision. `snap info` donne des informations sur le snap et ses canaux. L'absence de résultat dans Snap ne dit rien sur une éventuelle installation par un autre moyen.

## Flatpak

```bash
flatpak list --app
flatpak info org.videolan.VLC
```

Flatpak identifie les applications par un identifiant unique, souvent de la forme `com.exemple.Application`. Pour retrouver l'origine, l'emplacement et les permissions déclarées d'une application :

```bash
flatpak info --show-origin --show-location --show-permissions org.videolan.VLC
```

Une installation Flatpak peut être propre à votre compte ou disponible pour tous les utilisateurs. Par défaut, `flatpak info` recherche dans les installations utilisateur et système ; ajoutez `--user` ou `--system` pour limiter la recherche.

# 6. Retrouver l'origine et l'emplacement

Pour un programme accessible dans le terminal, repérez son exécutable :

```bash
command -v vlc
type -a vlc
```

Le résultat indique le chemin utilisé par le shell, pas forcément le dossier qui contient tous les fichiers de l'application. Selon son format, utilisez aussi la commande du gestionnaire :

| Installation | Fichiers ou emplacement |
|---|---|
| Debian / Ubuntu | `dpkg-query -L nom-du-paquet` |
| RPM | `rpm -ql nom-du-paquet` |
| Flatpak | `flatpak info --show-location identifiant` |
| Snap | `snap list nom-du-snap`, puis `snap info nom-du-snap` |
| AppImage ou installation manuelle | Rechercher le fichier dans son dossier de téléchargement, `~/Applications`, `~/.local/bin` ou `/opt` |

Une AppImage est un fichier autonome : elle n'est généralement pas enregistrée dans la base des paquets. Une archive ou un script d'installation peut également placer les fichiers sans laisser de trace dans `dpkg` ou RPM. Dans ces cas, vérifiez les dossiers où vous installez habituellement les logiciels et la documentation fournie par l'éditeur.

# 7. Nom inconnu ou application introuvable

Essayez le nom affiché dans le menu, une partie de ce nom, puis le nom de la commande. Les commandes de recherche par paquet peuvent aider à découvrir le nom exact, mais elles cherchent aussi dans les dépôts disponibles et ne prouvent pas à elles seules qu'un paquet est installé :

```bash
apt search vlc
dnf search vlc
```

Vérifiez ensuite les formats pertinents :

```bash
dpkg-query -W '*vlc*'
rpm -qa '*vlc*'
snap list
flatpak list --app
```

Ces listes peuvent être longues. Repérez le nom ou l'identifiant exact, puis interrogez le gestionnaire concerné pour obtenir les détails.

Si vous cherchez une application graphique, son raccourci peut aussi se trouver dans le menu du bureau sans que son nom corresponde à la commande. Les entrées de menu sont des fichiers `.desktop`, généralement placés dans `/usr/share/applications` ou `~/.local/share/applications`.

# 8. Application installée ou service actif ?

Une application peut être installée sans être en cours d'exécution. Inversement, un programme peut tourner depuis un dossier manuel et ne pas apparaître dans les bases de paquets.

Pour un logiciel serveur géré par systemd, le statut du service est une vérification distincte :

```bash
systemctl status nginx
```

Remplacez `nginx` par le nom réel du service. Un service arrêté peut être installé ; un service introuvable ne permet pas de conclure que l'application elle-même est absente.

## À retenir

- Il n'existe pas de commande universelle : commencez par identifier le format d'installation.
- `command -v nom` vérifie si une commande est accessible dans le terminal, pas si toute application graphique est installée.
- Pour Debian/Ubuntu, utilisez `dpkg-query`; pour RPM, `rpm -q`; pour Snap, `snap list`; pour Flatpak, `flatpak list --app`.
- Les informations utiles comprennent le nom exact, la version, l'origine, l'emplacement et les fichiers installés. Utilisez la commande propre au gestionnaire.
- Les AppImages, archives et installations manuelles peuvent ne figurer dans aucun gestionnaire de paquets.
- Être installé ne signifie pas être en cours d'exécution : le statut d'un service système est une vérification différente.

## Sources

- [Manuel Debian de dpkg-query](https://manpages.debian.org/stable/dpkg-query)
- [Manuel officiel RPM](https://rpm.org/docs/latest/man/rpm.8.html)
- [Documentation Fedora sur les listes DNF](https://docs.fedoraproject.org/en-US/fedora-server/administration/dnf/usage-listings/)
- [Documentation Snap](https://snapcraft.io/docs/reference/)
- [Documentation Flatpak : utilisation et commandes](https://docs.flatpak.org/en/latest/using-flatpak.html)
- [Spécification des entrées de bureau freedesktop.org](https://specifications.freedesktop.org/desktop-entry/latest/)
- [Manuel POSIX de la commande `command`](https://www.man7.org/linux/man-pages/man1/command.1p.html)
- [Documentation AppImage : FUSE](https://docs.appimage.org/user-guide/troubleshooting/fuse.html)
