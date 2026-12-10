---
title: "Polkit : choisir l'administrateur proposé par défaut dans les popups sudo"
description: "Comprendre pourquoi une popup d'authentification graphique pré-sélectionne un compte admin, et définir le compte prioritaire avec une règle AdminIdentities."
technology: linux
difficulty: intermediaire
tags:
  - linux
  - polkit
  - pkexec
  - sudo
  - authentification
publishedAt: 2026-12-10
updatedAt: 2026-12-10
draft: false
---

## Définition

**Polkit** (anciennement PolicyKit) est le service qui autorise ou refuse une action privilégiée demandée par une application graphique ou par `pkexec` (monter un disque, changer un réglage système, installer un paquet…). Quand l'action exige une authentification « administrateur », il ouvre une **popup** de mot de passe.

Cette popup propose une liste de comptes admin dans une liste déroulante. Polkit pré-sélectionne **le premier** : ce n'est pas forcément le compte que vous utilisez.

## D'où vient la liste des administrateurs

Par défaut, les « administrateurs » polkit sont les membres d'un groupe système :

| Distribution | Groupe admin par défaut |
| --- | --- |
| Debian / Ubuntu | `sudo` |
| Fedora / Arch / RHEL | `wheel` |

Voir qui est dans le groupe :

```bash
getent group sudo
# sudo:x:27:admin-perso,autre-admin
```

Si plusieurs comptes sont membres, c'est le premier de la liste qui apparaît dans la popup. Un compte non membre du groupe (votre compte de tous les jours, par exemple) n'y figure jamais.

## Choisir l'admin prioritaire

Une règle **JavaScript** déposée dans `/etc/polkit-1/rules.d/` remplace la liste par défaut. `polkit.addAdminRule` renvoie les identités à proposer, **la première étant pré-sélectionnée** :

```js
// /etc/polkit-1/rules.d/10-admin-priority.rules
polkit.addAdminRule(function(action, subject) {
    return ["unix-user:admin-perso", "unix-group:sudo"];
});
```

- `unix-user:<nom>` : un compte précis.
- `unix-group:<nom>` : tous les membres d'un groupe, gardés en secours derrière le compte prioritaire.
- Pour ne proposer **que** ce compte, ne renvoyer que `unix-user:...`.

Création du fichier (droits root nécessaires) :

```bash
sudo tee /etc/polkit-1/rules.d/10-admin-priority.rules >/dev/null <<'EOF'
polkit.addAdminRule(function(action, subject) {
    return ["unix-user:admin-perso", "unix-group:sudo"];
});
EOF
```

Les fichiers de `rules.d` sont lus dans l'**ordre alphabétique** des noms (`10-` avant `50-`). La première règle qui renvoie une liste l'emporte, d'où le préfixe `10-`.

## Vérifier

Polkit relit normalement les règles tout seul. Tester avec :

```bash
pkexec true
```

Le compte choisi doit être pré-sélectionné. Sinon, redémarrer le service :

```bash
sudo systemctl restart polkit
```

## Ancien format (polkit ≤ 0.105)

Les versions sans règles JavaScript utilisent un fichier de configuration. Vérifier sa version avec `pkaction --version`.

```ini
# /etc/polkit-1/localauthority.conf.d/60-admin.conf
[Configuration]
AdminIdentities=unix-user:admin-perso
```

## Pièges

| Symptôme | Piste |
| --- | --- |
| Aucun effet après la règle | Version polkit ≥ 0.106 : vérifier l'extension `.rules` et l'emplacement `rules.d` |
| Popup avec un seul compte | La règle ne renvoie qu'un `unix-user` : ajouter `unix-group:sudo` en secours |
| Erreur de syntaxe | Une erreur JS rend la règle ignorée : consulter `journalctl -u polkit` |
| `sudo` dans le terminal inchangé | Polkit ne concerne que les popups et `pkexec` ; `sudo` suit `/etc/sudoers` |

## À retenir

- Les popups d'authentification viennent de **polkit**, pas de `sudo`.
- Par défaut, les admins sont les membres du groupe `sudo` (Debian/Ubuntu) ou `wheel`, et le **premier** est pré-sélectionné.
- `polkit.addAdminRule` dans `/etc/polkit-1/rules.d/*.rules` change l'ordre ou la liste des admins proposés.
- Garder `unix-group:sudo` derrière le compte prioritaire pour avoir un secours.
- Tester avec `pkexec true`.

## Sources

- [polkit(8) — man page](https://www.freedesktop.org/software/polkit/docs/latest/polkit.8.html) — section *Administrator Authentication* et `addAdminRule`
- [pkexec(1) — man page](https://www.freedesktop.org/software/polkit/docs/latest/pkexec.1.html)
- [Polkit — ArchWiki](https://wiki.archlinux.org/title/Polkit) — règles `addAdminRule` et ordre de traitement
