# Base de données — {{PROJECT_NAME}}

Rôle : contrat du schéma de la base. Source de vérité : le fichier de schéma et ses migrations ; ce document doit leur
correspondre et se met à jour **dans la même tâche que toute migration**.

## 1. Conventions

- **Identifiants** : `id` non devinable, généré par l'application ; jamais un entier séquentiel exposé.
- **Horodatage** : `createdAt` et `updatedAt` sur chaque table ; l'heure est stockée en UTC et convertie à l'affichage
  ({{TIMEZONE}}).
- **Suppression logique** : `deletedAt` (nul par défaut) sur les entités que l'utilisateur supprime ; toute lecture
  applicative filtre les lignes supprimées.
- **Enums** : valeurs en MAJUSCULES. Une nouvelle valeur d'enum a **sa propre migration**.
- **Nommage** : modèles au singulier, identifiants en anglais, une seule casse par nature d'objet (modèle, champ).
- **Accès** : seuls les dépôts touchent la base ; SQL brut uniquement par requête paramétrée, jamais par concaténation.
- **Jamais d'entité exposée brute** : l'API renvoie des DTO (`docs/API.md` §1).

> **À compléter** : le chemin du schéma, les types exacts retenus (identifiant, horodatage) et la casse de nommage.

## 2. Enums

| Enum | Valeurs | Rôle |
| --- | --- | --- |
| `<Enum>` | `<VALEUR>`, `<VALEUR>` | `<ce qu'il qualifie>` ; défaut `<VALEUR>` |

## 3. Entités

Une sous-section `### Modèle` par entité, avec ce tableau, puis une ligne « Relations : … » et une ligne « Index : … ».
Une entité secondaire peut tenir en un paragraphe ; la migration qui l'introduit est nommée dans son titre.

| Champ | Type | Contraintes |
| --- | --- | --- |
| id | `<type>` | PK |
| `<champ>` | `<type>` | `<unique, défaut, nul, FK → Modèle.champ, règle de validation, « jamais exposé »>` |
| createdAt | `<type>` | défaut : maintenant |
| updatedAt | `<type>` | mis à jour à chaque écriture |
| deletedAt | `<type>` | nul ; suppression logique |

> **À compléter** : les entités du projet.

## 4. Relations (résumé)

```
<Modèle> 1 ─── n <Modèle>        (<Modèle>.<clé étrangère>)
```

> **À compléter** : le schéma des relations du projet et la liste des entités **volontairement non créées**, avec la
> raison.

## 5. Règles métier portées par la base ou le service

| Règle | Où |
| --- | --- |
| `<règle, en une phrase>` | `<contrainte de la base, ou règle pure + service qui l'applique>` |

Chaque ligne a un test ; la règle métier n°1 (`CLAUDE.md`) y figure, avec ses états intermédiaires.

## 6. Données sensibles et conservation

| Donnée | Table | Exposition |
| --- | --- | --- |
| `<champ>` | `<Modèle>` | `<jamais renvoyé / renvoyé au seul titulaire / renvoyé après telle condition>` |

Durées de conservation : une **constante unique** partagée par le code, appliquée par une tâche de purge planifiée ; ce
tableau et `docs/RGPD.md` en sont le reflet.

| Donnée | Durée | Mécanisme |
| --- | --- | --- |
| `<donnée>` | `<durée>` | `<purge, anonymisation>` |

> **À compléter** : les durées réelles (décision de {{OWNER}}), la tâche de purge et son test. Lors d'une purge,
> supprimer l'objet stocké avant la ligne en base, pour qu'un échec se rejoue simplement.

## 7. Stratégie de migration

Les migrations sont appliquées **avant** le démarrage du nouveau code, pendant que l'ancienne version sert encore le
trafic. Chaque migration doit donc être compatible avec l'ancien **et** le nouveau code.

1. Migrations par l'outil du projet uniquement ; jamais de modification manuelle du schéma d'une base.
2. **Ne jamais modifier une migration déjà appliquée** : on en ajoute une nouvelle.
3. Chaque fichier de migration commence par `-- migration-phase: expand` ou `-- migration-phase: contract`.
4. Phase **expand** (par défaut) : ajouts seulement — table, colonne nulle ou avec valeur par défaut, index, valeur
   d'enum.
5. Phase **contract** : suppressions, renommages, durcissements ; elle porte aussi `-- contract-after: X.Y.Z`, la
   version à partir de laquelle le code n'utilise plus l'ancien objet, et se joue au plus tôt une version plus tard.
6. Remplissage des données existantes par lots, entre l'ajout (expand) et le durcissement (contract).

Contrôle automatique, en CI (`docs/TESTING.md` §1) :

| Niveau | Cas |
| --- | --- |
| Erreur | en-tête `-- migration-phase:` absent |
| Erreur | migration `contract` sans `-- contract-after: X.Y.Z` ; `contract-after` sur une migration `expand` |
| Erreur | en phase `expand` : suppression de table, de colonne ou de type, vidage de table, tout renommage, changement de type de colonne, passage à `NOT NULL` |
| Erreur | ajout d'une colonne `NOT NULL` sans valeur par défaut sur une table existante, quelle que soit la phase |
| Avertissement | création d'index bloquante sur une table existante (verrou en écriture) |
| Avertissement | ajout d'une contrainte validée sous verrou sur une table existante ; l'ajouter non validée, puis la valider dans une migration suivante |

Un projet existant qui adopte ce contrôle exempte ses migrations antérieures à une date donnée, écrite ici.

## 8. Décisions validées

En ajout seul : une ligne datée par décision de schéma (« AAAA-MM-JJ HH:MM : décision, raison, migration »). Une
décision remplacée reste visible, marquée « abrogée le … ».

> **À compléter** : la première décision (schéma initial).

## 9. Environnements

| Environnement | Base | Créée par | Données |
| --- | --- | --- | --- |
| local | `<base>` | la pile de développement | données de démonstration, si activées |
| test | `<base>_test` | le service de test | créées et nettoyées par les tests |

Les tests d'intégration refusent toute base dont le nom ne finit pas par `_test` (`docs/TESTING.md` §9). Les données de
démonstration sont désactivées par défaut hors du poste local et ne sont jamais une solution définitive.

> **À compléter** : les bases des environnements serveur, leur sauvegarde (`docs/BACKUP.md`) et qui y a accès.
