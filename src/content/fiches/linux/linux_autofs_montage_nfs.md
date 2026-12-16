---
title: "Monter des partages réseau NFS à la demande avec Autofs"
description: "Configurer plusieurs partages NFS fictifs sous Linux avec Autofs, vérifier les montages et diagnostiquer les erreurs, y compris avec Kerberos."
technology: linux
difficulty: intermediaire
tags:
  - linux
  - nfs
  - autofs
  - montage
  - reseau
  - kerberos
  - stockage
publishedAt: 2026-12-16
updatedAt: 2026-12-16
draft: false
---

## Le principe

Un **montage** rend un système de fichiers accessible dans un répertoire local. Avec NFS, les fichiers restent sur le serveur et sont accessibles par le réseau. **Autofs** monte un partage lorsqu'on accède à son répertoire, puis peut le démonter après une période d'inactivité.

Cette fiche configure le **client** sous Debian ou Ubuntu. Elle suppose qu'un administrateur a déjà créé et autorisé les partages sur le serveur NFS : créer les fichiers Autofs sur le client ne crée ni serveur ni partage distant.

| Terme | Rôle dans l'exemple |
|---|---|
| Serveur NFS | `nfs.example.com`, machine qui héberge les données |
| Export | `/exports/projets`, chemin NFS publié par le serveur |
| Point de montage parent | `/mnt/stores`, répertoire local géré par Autofs |
| Carte Autofs | `/etc/auto.stores`, fichier qui associe les noms locaux aux exports |
| Montage d'un partage | `/mnt/stores/projets`, créé à la demande |

**Tous les noms et chemins réseau de cette fiche sont fictifs.** Remplacez-les par les informations fournies par l'administrateur du serveur. Le chemin NFS à utiliser peut différer du chemin physique sur le serveur.

## 1. Vérifier les prérequis

Il faut disposer :

- d'un serveur NFS accessible, éventuellement après connexion au VPN ;
- du nom du serveur, des chemins exportés, de la version NFS et des options de sécurité autorisées ;
- des droits d'accès aux exports, et des droits administrateur sur le client ;
- pour Kerberos, d'un compte autorisé et d'un poste configuré pour le domaine concerné.

Vérifiez la résolution du nom du serveur, après avoir remplacé le nom fictif :

```bash
getent hosts nfs.example.com
```

Une adresse affichée confirme seulement que le nom est résolu : elle ne garantit ni l'accès au service NFS, ni les permissions sur les fichiers.

Avant de choisir `/mnt/stores`, vérifiez qu'il ne sert pas déjà à un autre montage ou à des données locales :

```bash
findmnt -M /mnt/stores
ls -ld /mnt/stores
```

Si le dossier n'existe pas, `ls` le signale : il sera créé à l'étape suivante. Ne réutilisez pas un point déjà géré par un autre montage. Les fichiers locaux présents sous un point de montage sont masqués pendant le montage, sans être supprimés.

## 2. Installer le client

Sur Debian ou Ubuntu :

```bash
sudo apt update
sudo apt install autofs nfs-common
```

`autofs` gère les montages à la demande ; `nfs-common` fournit les outils client NFS. Sur une autre distribution, les noms de paquets et l'organisation des fichiers peuvent différer.

Créez le répertoire parent s'il est libre :

```bash
sudo mkdir -p /mnt/stores
```

## 3. Déclarer le répertoire géré par Autofs

Autofs lit une **carte maîtresse** qui associe un répertoire parent à une carte de montages. Vérifiez que la configuration locale inclut le dossier `/etc/auto.master.d` :

```bash
grep -nF '/etc/auto.master.d' /etc/auto.master
```

Sur une installation courante, une ligne active `+dir:/etc/auto.master.d` inclut les fichiers se terminant par `.autofs`. Une ligne commençant par `#` est un commentaire. Si le dossier n'est pas inclus ou si la carte maîtresse est différente, consultez la configuration locale avant de continuer.

Créez, avec un éditeur et les droits administrateur, le fichier `/etc/auto.master.d/stores.autofs` contenant :

```text
/mnt/stores /etc/auto.stores --timeout=300 --ghost
```

La première colonne est le répertoire parent local ; la deuxième est le fichier de carte. `--timeout=300` fixe ici un délai d'inactivité de 300 secondes avant tentative de démontage ; un partage occupé peut rester monté. `--ghost` rend les noms des sous-répertoires visibles même avant leur montage : les voir ne prouve donc pas que le serveur est déjà monté.

Le nom `/etc/auto.stores` est un **choix de configuration**, pas un fichier créé automatiquement par Autofs. Utilisez un autre nom si ce fichier existe déjà et contient une configuration à préserver ; reportez alors ce nouveau nom dans la carte maîtresse.

## 4. Définir les partages

Créez le fichier `/etc/auto.stores` avec les droits administrateur et adaptez cet exemple aux exports réellement autorisés :

```text
projets   -fstype=nfs,vers=4,rw,hard   nfs.example.com:/exports/projets
archives  -fstype=nfs,vers=4,ro,hard   nfs.example.com:/exports/archives
equipe    -fstype=nfs,vers=4,rw,hard   fichiers.example.com:/exports/equipe
```

Chaque ligne contient un **nom local**, des **options** précédées de `-`, puis une **source** sous la forme `serveur:/chemin/exporté`. Par exemple, accéder à `/mnt/stores/projets` demande le montage de `nfs.example.com:/exports/projets`.

| Option | Effet |
|---|---|
| `fstype=nfs,vers=4` | Utilise NFS version 4 ; choisissez la version prise en charge par le serveur |
| `ro` / `rw` | Demande un montage en lecture seule / lecture-écriture |
| `hard` | Réessaie les requêtes NFS lorsque le serveur ne répond pas ; une commande peut donc rester bloquée en cas de panne |

`rw` ne donne pas de droits supplémentaires : le serveur et les permissions des fichiers décident toujours des accès. Ces exemples utilisent la sécurité négociée par défaut : ils ne garantissent pas une authentification forte ni le chiffrement des échanges. Pour un réseau nécessitant Kerberos, utilisez les options imposées par l'administrateur, comme dans la section suivante.

## 5. Si le serveur exige Kerberos

Kerberos fournit une authentification par tickets. La configuration du domaine Kerberos, du client NFS et du serveur doit être en place avant cette étape ; selon l'organisation, le poste doit aussi être intégré au domaine et disposer d'identifiants de machine. Demandez la procédure à l'équipe qui administre le réseau : copier un fichier `keytab` d'une autre machine n'est pas une solution.

Pour un export fictif configuré pour `sec=krb5`, la ligne de la carte peut être :

```text
projets  -fstype=nfs,vers=4,rw,hard,sec=krb5  nfs.example.com:/exports/projets
```

`sec=krb5` assure l'authentification Kerberos, mais ne chiffre pas à lui seul les données NFS. Le serveur peut imposer `sec=krb5i` pour l'intégrité ou `sec=krb5p` pour l'intégrité et le chiffrement : ne choisissez pas l'option indépendamment de la configuration du serveur.

Sur le compte utilisateur qui accède aux fichiers, vérifiez le ticket :

```bash
klist
```

Si nécessaire, obtenez un ticket avec le compte et la méthode indiqués par votre organisation :

```bash
kinit
klist
```

`kinit` peut demander un mot de passe dans le terminal. Ne le mettez pas dans un fichier de configuration ou une commande. Un ticket utilisateur valide ne suffit pas toujours : le réseau, les droits et la configuration Kerberos/NFS du poste et du serveur doivent également être corrects.

## 6. Activer et vérifier

Activez Autofs, puis rechargez la carte maîtresse après sa création ou sa modification :

```bash
sudo systemctl enable --now autofs
sudo systemctl reload autofs
systemctl is-active autofs
findmnt -M /mnt/stores
```

Le rechargement prend aussi en compte les autres changements en attente dans la configuration Autofs. `active` indique que le service fonctionne ; `findmnt` doit montrer un montage de type `autofs` sur le parent. Si le service est actif mais que ce montage manque, vérifiez l'inclusion de la carte maîtresse et consultez les journaux.

Déclenchez ensuite un montage en accédant au sous-répertoire, puis vérifiez-le :

```bash
ls /mnt/stores/projets
findmnt -M /mnt/stores/projets -o TARGET,SOURCE,FSTYPE,OPTIONS
```

Le résultat de `findmnt` doit indiquer la source NFS attendue. Un échec ou une absence de résultat ne prouve pas à lui seul que le partage n'existe pas : vérifiez le serveur, la configuration et les journaux. Répétez avec `archives` ou `equipe` si ces exports existent.

## 7. Diagnostiquer les problèmes courants

```bash
systemctl status autofs --no-pager
sudo journalctl -u autofs -n 50 --no-pager
findmnt -R /mnt/stores -o TARGET,SOURCE,FSTYPE,OPTIONS
```

| Symptôme | Vérifications |
|---|---|
| `/mnt/stores` n'apparaît pas dans `findmnt -M` | Service actif, inclusion du fichier `.autofs`, chemin de la carte et rechargement |
| Le sous-répertoire est visible mais pas monté | Avec `--ghost`, c'est normal avant le premier accès ; accéder au sous-répertoire puis vérifier avec `findmnt -M` |
| Nom du serveur introuvable | Résolution DNS, réseau et VPN ; `getent hosts` vérifie uniquement la résolution |
| Accès refusé | Chemin NFS exporté, autorisation du client et permissions du compte sur le serveur |
| « Expiration de la clé » | Si Kerberos est utilisé, vérifier le ticket de l'utilisateur avec `klist`, puis en obtenir un nouveau si nécessaire ; consulter les journaux si l'erreur persiste |
| La commande reste bloquée | Avec `hard`, le client peut attendre un serveur NFS indisponible ; vérifier réseau et serveur avant de modifier les options |

Les journaux peuvent contenir des noms de machines et d'utilisateurs : masquez les informations sensibles avant de les partager.

## À retenir

- Autofs monte un partage NFS **au premier accès** ; les fichiers restent sur le serveur.
- La carte maîtresse associe `/mnt/stores` à une carte ; celle-ci décrit chaque nom local, ses options et son export distant.
- Rechargez Autofs après modification de la carte maîtresse, puis vérifiez séparément le parent et le partage avec `findmnt -M`.
- `--ghost` affiche des noms de répertoires même lorsqu'ils ne sont pas encore montés.
- Si Kerberos est exigé, `klist` vérifie le ticket et `kinit` peut en obtenir un nouveau ; la configuration du poste et les droits restent nécessaires.
- NFS, VPN, permissions et options de sécurité doivent être définis avec l'administrateur du serveur.

## Sources

- [Ubuntu : installation et configuration de NFS](https://ubuntu.com/server/docs/how-to/networking/install-nfs/)
- [Ubuntu : carte maîtresse Autofs](https://manpages.ubuntu.com/manpages/noble/man5/auto.master.5.html)
- [Ubuntu : format des cartes Autofs](https://manpages.ubuntu.com/manpages/noble/man5/autofs.5.html)
- [Ubuntu : service Autofs et rechargement](https://manpages.ubuntu.com/manpages/noble/man8/autofs.8.html)
- [Ubuntu : authentification Kerberos sur un poste](https://ubuntu.com/server/docs/how-to/kerberos/basic-workstation-authentication/)
- [Red Hat : montage NFS et sécurité Kerberos](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/managing_file_systems/mounting-nfs-shares_managing-file-systems)
