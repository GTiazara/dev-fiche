---
title: "GitLab : Mark as draft sur une merge request"
description: "Comprendre l'intérêt d'une MR Draft : partager tôt, bloquer la fusion, puis passer en ready quand c'est revueable."
technology: git
difficulty: debutant
tags:
  - gitlab
  - merge-request
  - draft
  - glab
  - revue
publishedAt: 2026-12-04
updatedAt: 2026-12-04
draft: false
---

## Définition

Sur GitLab, une merge request **Draft** (brouillon) dit clairement : « ce changement existe, on peut en parler, **mais il ne doit pas encore entrer** dans la branche cible. »

Tant que le drapeau Draft est actif, la MR **ne peut pas** être mergée — même si les pipelines sont verts, les approvals sont là et les autres règles de merge sont remplies (doc officielle *Draft merge requests*).

Ancien nom : *WIP* (*Work In Progress*). `glab` garde `--wip` comme alias de `--draft`.

## À quoi ça sert (pourquoi l'utiliser)

Une MR Draft sert surtout à quatre choses, dans cet ordre d'effet :

1. **Empêcher le merge** — GitLab **bloque** la fusion tant que la MR est en brouillon, même si le pipeline est vert et que les autres critères de merge sont remplis.
2. **Signaler aux reviewers** — Les développeurs voient tout de suite que le travail est **encore en cours**, pas une proposition finalisée.
3. **Éviter les reviews prématurées** — Les relecteurs comprennent qu'ils ne doivent **pas** encore faire une validation définitive (approve / « c'est bon pour `main` »). Un commentaire d'orientation reste bienvenu ; une revue « go / no-go » attend le passage en ready.
4. **Indiquer que la MR est incomplète** — Il peut rester du code à écrire, des tests à ajouter ou des corrections à apporter. Le badge Draft = « ne pas juger comme un livrable fini ».

Sans ce drapeau, ouvrir une MR tôt ressemble aux autres MR ouvertes : risque de merge accidentel et de revue trop tôt. Avec Draft puis **Mark as ready**, vous séparez clairement :

| Intention | État |
| --- | --- |
| Montrer le travail, CI, échanges informels | **Draft** |
| Demander une revue sérieuse puis fusionner | **Ready** |

Quand vous passez en ready, GitLab **notifie** participants et watchers. Les pipelines des drafts tournent en général comme les autres (sauf règle CI du type `$CI_MERGE_REQUEST_DRAFT`).

Draft ne remplace ni une bonne description, ni les tests, ni une petite MR : c'est un **verrou de merge** + un **signal d'équipe**.

## Passer en draft

Plusieurs moyens équivalents (doc GitLab) :

### Depuis l'interface

1. Ouvrir la merge request.
2. En haut à droite : **More actions** (⋯) → **Mark as draft**.
3. À la création / édition : cocher **Mark as draft** sous le champ Title, ou préfixer le titre.

### Préfixe dans le titre

Au début du titre de la MR :

| Préfixe accepté |
| --- |
| `Draft:` |
| `[Draft]` |
| `(Draft)` |

Exemple : `Draft: Ajoute le filtre par région`.

### Quick action dans un commentaire

```text
/draft
```

Une ligne dédiée dans un commentaire de la MR.

### Depuis un message de commit

Si un commit poussé sur la branche source commence par `draft:`, `Draft:`, `fixup!` ou `Fixup!`, GitLab peut marquer la MR en draft. Ce n'est **pas** une bascule : un second commit avec le même préfixe ne la repasse **pas** en ready.

### Avec glab

```bash
glab mr update --draft              # MR de la branche courante
glab mr update 42 --draft           # par IID
glab mr update 42 --wip             # alias de --draft
```

## Repasser en ready (Mark as ready)

Quand la MR est prête à être revue / mergée :

| Méthode | Action |
| --- | --- |
| UI | Bouton **Mark as ready** (haut à droite, ou en bas de la description pour Developer+) |
| Titre | Retirer `Draft:` / `[Draft]` / `(Draft)`, ou décocher Mark as draft |
| Commentaire | `/ready` |
| glab | `glab mr update 42 --ready` |

GitLab **notifie** les participants et les watchers quand une MR passe en ready.

## Filtrer les drafts dans la liste

Dans **Code → Merge requests**, filtre **Draft** = `Yes` (inclure) ou `No` (exclure les brouillons).

## Pipelines

Par défaut, une MR draft **lance les mêmes pipelines** qu'une MR ready — utile pour valider tôt. Pour économiser des minutes CI tant que ce n'est pas prêt, la doc CI propose `workflow:rules` avec `$CI_MERGE_REQUEST_DRAFT == "true"` et `when: never`.

## À retenir

- Draft : **bloque le merge**, **signale** le travail en cours, **évite** une review définitive trop tôt, **marque** la MR comme incomplète.
- Ready = « à relire / fusionnable », avec notification aux participants.
- Marquer : UI **Mark as draft**, préfixe de titre, `/draft`, ou `glab mr update --draft`.
- Prêt : **Mark as ready**, titre sans Draft, `/ready`, ou `glab mr update --ready`.
- Les pipelines des drafts tournent en général comme pour une MR normale.

## Sources

- [Draft merge requests — GitLab Docs](https://docs.gitlab.com/user/project/merge_requests/drafts/) (blocage du merge, Mark as draft / ready, pipelines)
- [Tutorial: Review a merge request](https://docs.gitlab.com/tutorials/reviews/) (une Draft n'attend pas la même lecture qu'une MR finie)
- [Merge requests workflow — contributing](https://docs.gitlab.com/development/contributing/merge_request_workflow/) (discuter tôt, itérations petites)
- [Skip pipelines for draft MRs — `workflow:rules`](https://docs.gitlab.com/ci/yaml/workflow/#skip-pipelines-for-draft-merge-requests) (`CI_MERGE_REQUEST_DRAFT`)
- [Quick actions `/draft` et `/ready`](https://docs.gitlab.com/user/project/quick_actions/)
- [glab mr update — `--draft` / `--ready`](https://docs.gitlab.com/cli/mr/update/)
