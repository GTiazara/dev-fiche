---
title: "Observer les processus et les utilisateurs sous Linux"
description: "Utiliser htop, top, ps et w pour examiner les processus et les sessions connectées sur une machine Linux."
technology: linux
difficulty: debutant
tags: [linux, processus, htop, top, ps, utilisateurs, terminal]
publishedAt: 2026-12-10
updatedAt: 2026-12-10
draft: false
---

## Processus et sessions : quelle différence ?

Un **processus** est une instance d'un programme en cours d'exécution ou en attente. Il possède un identifiant, le **PID**, et un compte utilisateur propriétaire. Un service peut continuer à fonctionner même si personne n'est connecté à ce compte.

Une **session** correspond à une connexion d'un utilisateur, par exemple dans un terminal local ou par SSH. Un même utilisateur peut avoir plusieurs sessions. Être connecté ne signifie pas forcément être devant son écran.

## Observer les processus avec htop

`htop` affiche les processus dans une interface qui se met à jour régulièrement, avec notamment l'utilisation du processeur et de la mémoire.

```bash
htop
```

Si la commande est absente, installez le paquet `htop` avec le gestionnaire de paquets de votre distribution. Par exemple, sur Debian ou Ubuntu :

```bash
sudo apt update
sudo apt install htop
```

Dans la liste, les colonnes affichées dépendent de la configuration. Les plus utiles pour commencer sont :

| Colonne | Signification |
| --- | --- |
| `PID` | Identifiant du processus |
| `USER` | Compte propriétaire du processus |
| `CPU%` | Utilisation du processeur par le processus |
| `MEM%` | Part de mémoire physique utilisée |
| `Command` | Commande associée au processus |

Utilisez les flèches pour naviguer, puis :

| Touche | Action |
| --- | --- |
| `F3` | Chercher une commande |
| `F4` | Filtrer la liste par commande ; rouvrir le filtre puis appuyer sur Échap pour l'annuler |
| `F5` | Afficher les relations entre processus parents et enfants |
| `F6` | Choisir la colonne de tri |
| `u` | Filtrer les processus par utilisateur |
| `q` | Quitter |

Par exemple, pour suivre les processus de votre compte :

```bash
htop -u "$USER"
```

`$USER` désigne généralement le nom de votre compte dans le terminal. Remplacez-le par un autre nom de compte pour examiner ses processus. La visibilité des informations dépend des permissions et de la configuration du système.

## Autres façons de voir les processus

### top : une vue actualisée

```bash
top
```

Comme `htop`, `top` affiche une vue actualisée des processus et de l'utilisation du système. Appuyez sur `q` pour quitter.

### ps : une liste à un instant donné

```bash
ps aux
```

Cette commande affiche un instantané des processus visibles, y compris ceux des autres comptes et ceux sans terminal. Repérez `USER`, `PID`, `%CPU`, `%MEM` et `COMMAND` dans l'en-tête.

Pour examiner les processus d'un compte, remplacez `alice` par son nom :

```bash
ps -u alice -o user,pid,pcpu,pmem,args --sort=-pcpu
```

La liste est triée par utilisation CPU décroissante. Avec `ps`, `%CPU` est une moyenne calculée sur la durée de vie du processus : ce n'est pas nécessairement son activité à cet instant. Pour suivre son évolution, utilisez plutôt `htop` ou `top`.

### pgrep : retrouver un programme

```bash
pgrep -a sshd
```

`pgrep` recherche ici les processus dont le nom contient `sshd`, puis affiche leur PID et leur ligne de commande. Si aucun résultat n'apparaît, aucun processus visible ne correspond à ce nom.

## Voir qui est connecté

```bash
w
```

`w` présente les sessions connues du système. Pour chaque ligne, regardez notamment :

| Colonne | Signification |
| --- | --- |
| `USER` | Compte connecté |
| `TTY` | Terminal associé à la session |
| `FROM` | Origine de la connexion, si cette colonne est affichée |
| `IDLE` | Temps d'inactivité associé au terminal |
| `WHAT` | Commande courante associée à la session |

Un `IDLE` faible suggère une activité récente dans le terminal, mais ne prouve pas qu'une personne utilise la machine à cet instant. Il peut être incorrect pour certaines sessions graphiques et ne mesure pas toute activité de la souris ou des applications. `WHAT` ne répertorie pas non plus tous les processus de l'utilisateur.

Pour obtenir une liste plus simple des sessions enregistrées :

```bash
who
```

`who` indique notamment le compte, le terminal et l'heure de connexion. Selon le système et la façon dont les sessions sont enregistrées, `w` et `who` peuvent ne pas afficher toutes les sessions graphiques ou distantes.

## En pratique

1. Lancez `w` pour repérer les sessions et leur inactivité apparente.
2. Lancez `htop`, puis appuyez sur `u` et choisissez un compte pour examiner ses processus.
3. Vérifiez la commande et sa consommation, sans supposer qu'un processus actif signifie qu'une personne est présente.

## À retenir

- `htop` et `top` permettent de suivre les processus dans une vue actualisée ; `q` les ferme.
- `ps aux` prend un instantané et `pgrep -a nom` recherche un programme par son nom.
- `w` montre les sessions connues et leur inactivité apparente ; `who` donne une liste plus simple des connexions.
- Un compte connecté peut être inactif, et un processus peut fonctionner sans utilisateur connecté.

## Sources

- [Manuel Debian de htop](https://manpages.debian.org/unstable/htop/htop.1.en.html)
- [Manuel Linux de top](https://man7.org/linux/man-pages/man1/top.1.html)
- [Manuel Linux de ps](https://man7.org/linux/man-pages/man1/ps.1.html)
- [Manuel Linux de pgrep](https://man7.org/linux/man-pages/man1/pgrep.1.html)
- [Manuel Linux de w](https://man7.org/linux/man-pages/man1/w.1.html)
- [Manuel GNU de who](https://www.gnu.org/software/coreutils/manual/html_node/who-invocation.html)
