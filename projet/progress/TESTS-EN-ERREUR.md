# Tests en erreur — {{PROJECT_NAME}}

> Rapport à coller tel quel dans un message à l'agent pour corriger les tests. Produit le **AAAA-MM-JJ HH:MM** ({{TIMEZONE}}), sur le commit `<empreinte>` (branche `<branche>`).
> Tâche de correction : `progress/TODO.md`, « Corriger les tests en erreur ».
> Gabarit : ce fichier est remplacé à chaque nouveau rapport ; tant qu'aucun rapport n'a été produit, il ne décrit aucun échec réel.

## Environnement et commandes exécutées

**Où** : `<poste, pile démarrée ou non, état des données>`.

```sh
# une ligne par suite lancée, avec ce qu'elle couvre
<commande exacte>
```

## Résultat en une phrase

**N défaut(s) réel(s)** (dans le code ou dans les tests), distingués des échecs dus à l'environnement (pile non relancée, données restantes, horloge).

## Tests en échec

### 1. `<fichier de test>` — « nom exact du test »

- **Fichier** : `<chemin>:<ligne>`
- **Rejouer seul** : `<commande exacte>`
- **Erreur** (telle quelle) :
  ```
  <message d'erreur recopié, sans le reformuler>
  ```
- **Cause** : ce qui a été mesuré ou lu, pas une supposition ; écrire « cause probable » sinon.
- **Correction attendue** : ce qu'il faut changer, et ce qu'il ne faut **pas** toucher.

### 2. Échecs dus à l'environnement (pas de correction de code)

- `<test>` : ce qui manquait (service non relancé, données d'un passage précédent) et le geste qui le fait repasser.

## Ignorés volontairement

- `<test>` : pourquoi il est ignoré, dans quelles conditions il tourne.

## Avertissements (non bloquants)

- Lint, dépréciations, tests qui ne passent que dans le service de test (qui est la référence).

## Récapitulatif par paquet

| Paquet | Tests | Types | Lint |
| --- | --- | --- | --- |
| `<paquet>` | | | |
| **Total** | | | |

## Corrigé depuis le rapport précédent

- Néant (premier rapport).
