---
title: "Comprendre les licences logicielles : MIT, Apache, GPL et autres"
description: "Comparer les licences logicielles courantes, comprendre leurs obligations et savoir où vérifier les conditions de réutilisation et de distribution."
technology: git
difficulty: debutant
tags:
  - licences
  - open-source
  - mit
  - apache
  - gpl
  - copyleft
  - dependances
publishedAt: 2026-12-16
updatedAt: 2026-12-16
draft: false
---

## À quoi sert une licence ?

Une licence logicielle indique les droits accordés par les titulaires des droits sur un logiciel et les conditions à respecter : utilisation, modification, copie et distribution, par exemple.

Un code **accessible publiquement** n'est pas nécessairement libre de réutilisation. Sans licence explicite, le droit d'auteur s'applique ; des exceptions légales ou des conditions particulières de plateforme peuvent exister, mais ne remplacent pas une autorisation générale de réutilisation. En cas de doute, demandez une autorisation aux titulaires.

Une licence open source n'interdit pas, par principe, l'usage commercial. Elle peut toutefois imposer des conditions lorsque le logiciel est redistribué. **Gratuit**, **open source** et **sans obligation** ne signifient donc pas la même chose.

Cette fiche est un guide de lecture, pas un avis juridique. Consultez le texte de la licence et, pour une décision importante, une personne qualifiée.

## Les notions à connaître

| Terme | Signification |
|---|---|
| Permissive | Autorise généralement la réutilisation dans un logiciel ouvert ou propriétaire, sous certaines conditions |
| Copyleft | Impose, dans les situations prévues par la licence, de conserver certaines libertés pour le code couvert et ses destinataires |
| Distribution | Mise à disposition d'une copie à d'autres personnes, en code source ou sous une autre forme |
| Code source correspondant | Code nécessaire pour étudier et modifier la version concernée, selon la définition de la licence |
| Attribution | Conservation des mentions d'auteur, de droits ou d'autres informations exigées par la licence |
| SPDX | Identifiants normalisés pour désigner précisément des licences, par exemple `MIT` ou `Apache-2.0` |

Les obligations exactes dépendent de la **version** de la licence, de la manière dont le code est utilisé et de ce qui est distribué.

## Comparaison rapide

| Licence | Famille | À retenir lors de la réutilisation |
|---|---|---|
| `MIT` | Permissive | Conserver la mention de droits et le texte de permission dans les copies ou parties substantielles |
| `BSD-2-Clause` | Permissive | Conserver les mentions et conditions ; les modalités diffèrent entre source et binaire |
| `BSD-3-Clause` | Permissive | Comme BSD-2, avec une restriction supplémentaire sur l'utilisation des noms à des fins de promotion |
| `Apache-2.0` | Permissive | Conserver les mentions applicables, signaler les fichiers modifiés et gérer le fichier `NOTICE` s'il existe ; prévoit une licence de brevets |
| `MPL-2.0` | Copyleft au niveau des fichiers | En distribution, rendre disponible le code source des fichiers couverts, y compris leurs modifications, sous MPL |
| `LGPL-2.1-only` / `LGPL-3.0-only` | Copyleft limité, souvent pour une bibliothèque | La bibliothèque couverte reste soumise à la LGPL ; une application liée peut être sous une autre licence si les conditions sont respectées |
| `GPL-2.0-only` / `GPL-3.0-only` | Copyleft fort | La distribution d'une version modifiée ou d'une œuvre combinée couverte entraîne des obligations de licence et de source |
| `AGPL-3.0-only` | Copyleft fort avec clause réseau | Ajoute une obligation d'accès au source pour les utilisateurs interagissant par réseau avec une version modifiée |

Ce tableau résume les cas courants : il ne remplace ni les textes ni l'analyse des exceptions et des compatibilités.

## MIT et BSD : des licences permissives

### MIT

La licence MIT permet notamment d'utiliser, modifier, redistribuer et vendre le logiciel, y compris dans un projet propriétaire. Sa condition principale est de conserver la mention de droits et la permission dans les copies ou parties substantielles du logiciel. Elle comporte aussi une exclusion de garantie.

**Exemple :** une application propriétaire distribue une bibliothèque MIT. Elle peut garder son propre code fermé, mais doit conserver les mentions requises pour la bibliothèque. Supprimer le fichier de licence du composant sans reporter ces mentions ne suffit pas à respecter cette obligation.

### BSD à deux ou trois clauses

Les licences BSD à deux et trois clauses sont elles aussi permissives. Elles demandent de conserver certaines mentions lors de la redistribution : dans le code source distribué, ou dans la documentation et les autres éléments accompagnant une distribution binaire.

La version à **trois clauses** ajoute une interdiction d'utiliser les noms des titulaires ou contributeurs pour promouvoir un produit dérivé sans autorisation préalable.

## Apache 2.0 : permissive avec clause de brevets

Apache 2.0 permet également d'intégrer le code dans un logiciel propriétaire. Elle accorde explicitement une licence sur certains brevets des contributeurs, sous les conditions prévues par son texte.

Lors d'une redistribution, il faut notamment :

- fournir une copie de la licence ;
- signaler dans les fichiers concernés les modifications apportées ;
- conserver les mentions applicables du code source distribué ;
- si le projet fournit un fichier `NOTICE`, reprendre les mentions d'attribution pertinentes de la manière prévue par la licence.

Le fichier `NOTICE` n'est pas systématiquement présent. Apache 2.0 prévoit aussi des conditions relatives aux actions en justice concernant les brevets. Lisez la licence pour les détails.

## MPL, LGPL et GPL : différents niveaux de copyleft

### MPL 2.0 : les fichiers couverts

La Mozilla Public License 2.0 applique son copyleft au niveau des fichiers contenant du code couvert. Si vous distribuez un fichier MPL modifié, son code source couvert et ses modifications doivent rester disponibles sous MPL, selon les conditions de la licence.

Vous pouvez combiner ces fichiers avec d'autres fichiers indépendants sous une autre licence, y compris propriétaire. Les nouveaux fichiers contenant du code MPL peuvent cependant être eux-mêmes couverts : la séparation en fichiers n'autorise pas à soustraire des modifications à la licence.

### LGPL : une bibliothèque liée à une application

La LGPL permet, sous conditions, de distribuer une application sous une autre licence tout en utilisant une bibliothèque LGPL. Les modifications de la bibliothèque restent soumises à la LGPL. Les destinataires doivent aussi pouvoir modifier ou remplacer la bibliothèque, selon les modalités prévues par la version applicable.

La différence entre liaison dynamique et liaison statique est importante : une liaison statique peut notamment nécessiter de fournir des fichiers permettant de relier l'application à une version modifiée de la bibliothèque. Vérifiez le texte de la licence et la façon dont le logiciel est distribué.

### GPL : préserver les droits sur le logiciel couvert

La GPL est un copyleft plus fort. Lorsqu'une version modifiée d'un programme GPL ou une œuvre combinée couverte est distribuée, la licence impose notamment de respecter les conditions GPL et de fournir l'accès au code source correspondant selon les modalités prévues.

Cela ne signifie pas que tout logiciel simplement présent sur la même machine devient GPL. Il faut examiner la manière dont les composants sont combinés et distribués. Une utilisation privée sans distribution ne déclenche pas automatiquement une obligation de publication.

**Exemple :** une équipe modifie un programme GPL et distribue cette version à des clients. Elle doit vérifier les obligations GPL applicables, notamment celles concernant la licence et le code source correspondant. Fournir l'accès au source aux destinataires ne signifie pas nécessairement le publier pour tout Internet.

### AGPL : attention aux services en ligne

La GNU AGPL version 3 ajoute une clause réseau à la GPL : si une version modifiée du programme est exécutée sur un serveur, ses utilisateurs qui interagissent avec elle par réseau doivent pouvoir obtenir le code source correspondant de cette version.

À l'inverse, l'exécution sur un serveur d'un programme couvert par la GPL ordinaire, sans distribution d'une copie, ne déclenche généralement pas à elle seule une obligation de fournir le source. Le code effectivement envoyé au navigateur ou distribué autrement est à examiner séparément.

L'AGPL ne rend pas automatiquement publics tous les programmes du serveur : il faut identifier le programme couvert et les interactions concernées.

## Vérifier une licence avant d'utiliser un projet

1. Cherchez le fichier `LICENSE` ou `COPYING` à la racine du dépôt, puis les mentions dans les fichiers concernés.
2. Vérifiez l'identifiant et la **version exacte**. `GPL-2.0-only` ne signifie pas la même chose que `GPL-2.0-or-later`.
3. Regardez si une exception, une double licence ou des conditions spécifiques s'appliquent.
4. Identifiez ce que vous faites : utilisation interne, modification, distribution de source ou de binaire, ou service accessible par réseau.
5. Vérifiez aussi les licences des dépendances, des extraits de code copiés et des ressources : elles peuvent différer de celle du projet principal.
6. Avant une distribution, préparez les mentions, textes de licence et éventuels codes sources à fournir selon les licences concernées.

Un fichier `package.json`, une page de dépôt ou un registre de paquets peut afficher un identifiant de licence. Cette indication est utile, mais vérifiez également les fichiers livrés et les éventuelles exceptions.

### Plusieurs licences et compatibilité

Une expression SPDX peut décrire un choix ou une combinaison :

| Expression | Lecture |
|---|---|
| `MIT OR Apache-2.0` | Le destinataire peut choisir l'une des deux licences proposées |
| `MIT AND Apache-2.0` | Les obligations des deux licences s'appliquent dans le cadre indiqué |

Des licences peuvent être **incompatibles** pour une combinaison ou une distribution donnée, même si elles sont toutes deux open source. La compatibilité dépend notamment des versions, des exceptions et du type de combinaison ; il ne suffit pas de comparer les noms dans un tableau.

Les images, polices, données et textes de documentation peuvent avoir leurs propres licences. Les licences Creative Commons sont courantes pour des contenus, mais Creative Commons ne les recommande pas pour le code logiciel.

## Choisir une licence pour son projet

Avant de publier, vérifiez que vous avez le droit de placer le code concerné sous la licence choisie, y compris si plusieurs personnes ou organisations y ont contribué.

1. Choisissez les droits et obligations souhaités : réutilisation permissive, partage des modifications de certains fichiers ou copyleft plus large, par exemple.
2. Vérifiez la compatibilité avec les dépendances et le mode de distribution prévu.
3. Ajoutez le texte officiel de la licence choisie dans un fichier `LICENSE` ou `COPYING`, ainsi que les mentions requises. Ne modifiez pas le texte standard sans en comprendre les conséquences.
4. Indiquez, si nécessaire, les licences différentes des ressources et composants tiers.
5. Renseignez les métadonnées du projet avec l'identifiant SPDX correspondant. Dans un projet npm, par exemple :

```json
{
  "license": "MIT"
}
```

Cette métadonnée est un **exemple**, pas une décision de licence : elle ne remplace pas le texte de licence ni les vérifications précédentes.

## À retenir

- Une licence définit des droits **et** des conditions ; un dépôt public n'autorise pas automatiquement toute réutilisation.
- MIT, BSD et Apache 2.0 sont permissives, mais imposent notamment de conserver certaines mentions.
- MPL, LGPL, GPL et AGPL appliquent des formes de copyleft dont la portée et les déclencheurs diffèrent.
- L'AGPL prévoit une obligation d'accès au source pour les utilisateurs d'une version modifiée accessible par réseau.
- Vérifiez les versions, les dépendances, les modes de distribution et les textes officiels avant de choisir ou de combiner des licences.

## Sources

- [Open Source Initiative : licence MIT](https://opensource.org/license/mit) et [licence BSD à trois clauses](https://opensource.org/license/bsd-3-clause)
- [Apache Software Foundation : licence Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- [Mozilla : questions fréquentes sur la MPL 2.0](https://www.mozilla.org/en-US/MPL/2.0/FAQ/)
- [Projet GNU : questions fréquentes sur les licences GPL et LGPL](https://www.gnu.org/licenses/gpl-faq.fr.html) et [pourquoi la GNU AGPL](https://www.gnu.org/licenses/why-affero-gpl.fr.html)
- [SPDX : expressions de licences](https://spdx.github.io/spdx-spec/v3.0.1/annexes/spdx-license-expressions/)
- [GitHub : choisir une licence pour un dépôt](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
- [Creative Commons : questions fréquentes](https://creativecommons.org/faq/)
