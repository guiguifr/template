# Duplication et code mort — {{PROJECT_NAME}}

Rôle : mesure de la duplication, familles à factoriser, doublons acceptés, politique de code mort. Sources de vérité :
la configuration des deux outils pour les réglages, leurs rapports pour les chiffres.

## 1. Outils et commandes

| Contrôle | Outil | Commande | Bloquant |
| --- | --- | --- | --- |
| Duplication | `<outil>` | `<commande>` | non : c'est une **mesure** |
| Code mort et dépendances inutilisées | `<outil>` | `<commande>` | oui : échec au moindre écart |

> **À compléter** : la définition d'un doublon (taille minimale du bloc), le périmètre mesuré, ce qui est ignoré (code
> généré, migrations, données de départ, sorties de build, tests) et où vont les rapports (hors de Git).

Pourquoi une mesure sans seuil bloquant : un seuil pousse à factoriser de force des blocs qui se ressemblent par
hasard, ce qui produit de mauvaises abstractions (`CLAUDE.md` : « pas d'abstraction prématurée »). Le repère est de
rester **sous 5 %** de lignes dupliquées ; au-delà, une famille à factoriser est ouverte (§3).

## 2. Mesures

| Date | Périmètre | Fichiers | Lignes | Doublons (blocs) | Lignes dupliquées | Taux |
| --- | --- | --: | --: | --: | --: | --: |
| AAAA-MM-JJ | `<périmètre>` | — | — | — | — | — |

### 2.1 Par application

| Application ou paquet | Lignes | Lignes dupliquées | Taux |
| --- | --: | --: | --: |
| `<application>` | — | — | — |

> **À compléter** : à chaque nouvelle mesure, reporter les chiffres avec la date, sans effacer les précédentes : la
> tendance compte plus que la valeur.

## 3. Familles à factoriser

Une « famille » est un groupe de doublons qui expriment la **même règle** : s'ils divergent, c'est un bogue. Chaque
famille devient une tâche de `progress/TODO.md` ; une fois traitée, elle reste ici, barrée, avec la date et l'effet
mesuré.

Format d'une entrée :

1. **Nom de la famille** — fichiers concernés, nombre de blocs, ce qui est dupliqué, factorisation proposée (fonction,
   composant, schéma partagé), risque.
2. ~~**Famille traitée**~~ — fait le AAAA-MM-JJ : avant N blocs / après 0, fichier commun créé, tests qui couvrent.

> **À compléter** : les familles relevées par la première mesure.

## 4. Doublons acceptés (pas de tâche)

Un doublon est accepté quand le factoriser coûterait plus qu'il ne rapporte : deux blocs qui se ressemblent mais
obéissent à des règles différentes, code d'exemple, structure imposée par un outil. Chaque acceptation est justifiée.

| Doublon | Fichiers | Raison de l'acceptation |
| --- | --- | --- |
| `<ce qui se répète>` | `<fichiers>` | `<pourquoi les copies peuvent diverger sans dommage>` |

Un doublon accepté dont les copies doivent rester identiques n'est pas acceptable : c'est une famille (§3).

## 5. Code mort et dépendances

Le contrôle échoue sur tout **fichier**, **export**, **dépendance** ou **type exporté** inutilisé. Règles :

- N'exporter que ce qui est importé ailleurs ; un symbole utilisé dans son seul fichier n'est pas exporté.
- Un fichier sans importateur est supprimé, pas conservé « au cas où » : Git garde l'historique.
- Une dépendance inutilisée est retirée dans le conteneur, puis le fichier de verrouillage est mis à jour.
- Les points d'entrée qui ne sont importés par personne (configurations, scripts, tests de bout en bout) sont déclarés
  comme tels dans la configuration de l'outil.
- **Chaque dépendance ignorée est justifiée ci-dessous** ; une entrée sans raison est refusée en revue.

| Dépendance ignorée | Application ou paquet | Raison (utilisée par quoi, pourquoi l'outil ne la voit pas) |
| --- | --- | --- |
| — | — | — |

## 6. Limites assumées

- La mesure compare des jetons, pas du sens : elle ne voit ni deux règles identiques écrites différemment, ni un
  doublon entre le code et un schéma ; la revue de code reste nécessaire.
- Les tests sont exclus de la mesure : leur duplication est tolérée tant qu'elle garde chaque test lisible seul.
- Un export utilisé uniquement par ses propres tests n'est pas détecté ; à repérer en revue.
