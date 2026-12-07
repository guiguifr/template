# API — {{PROJECT_NAME}}

Rôle : contrat HTTP de l'API, par ressource. Source de vérité : les schémas de validation partagés entre l'API et le
front (ce document décrit l'intention) et la référence de contrat versionnée (§6). Il se met à jour dans la même tâche
que tout changement d'endpoint.

## 1. Conventions

- **Préfixe** : toutes les routes sont sous un préfixe versionné (`/api/v1`). Le navigateur appelle l'API en relatif, le
  rendu serveur du front passe par une adresse interne.
- **Validation** : chaque route déclare les schémas de son corps, de ses paramètres, de sa chaîne de requête et de ses
  réponses. Les objets sont stricts : un champ inconnu est refusé (`400 VALIDATION_ERROR`). La sérialisation de sortie
  est stricte aussi : une réponse non conforme devient une erreur 500 journalisée, jamais une fuite de champ.
- **DTO** : jamais d'entité de la base exposée brute. Notation : `Nom` `{ champs }` (`nomDuSchéma`).
- **Format d'erreur** : `{ code, message, details? }`. `code` en `SCREAMING_SNAKE_CASE`, `message` lisible, `details`
  indexé par chemin de champ (`a.b`) pour une erreur de validation.
- **Pagination par curseur** : `?cursor=<opaque>&limit=<1-N>` → `{ data: […], nextCursor: string | null }`. Le curseur
  est opaque et validé. Une liste non paginée renvoie quand même `{ data }`.
- **Pas de mutation par `GET`.** Une requête mutante (`POST`, `PATCH`, `PUT`, `DELETE`) dont l'origine n'est pas dans la
  liste autorisée est refusée (`403 FORBIDDEN`).
- **Limitation de débit** : une limite globale par minute et par adresse IP sur toute l'API ; une limite propre à une
  route est écrite dans le titre de sa section ou dans sa cellule « Objectif » (ex. « 5 / 15 min »).
- **Version** : un changement incompatible volontaire passe par une nouvelle version du préfixe ou par une exception
  consignée (§6).

Légende de la colonne « Auth » : **Public** (aucune session) · **Connecté** (session valide) · **Propriétaire**
(connecté et propriétaire de la ressource) · **`<Rôle>`** (connecté avec ce rôle).

## 2. Codes d'erreur communs

| HTTP | Code | Quand |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | entrée refusée par un schéma ; `details` donne le message par champ |
| 401 | `UNAUTHORIZED` | session absente, expirée ou invalide |
| 403 | `FORBIDDEN` | refus générique (origine non autorisée, rôle insuffisant) |
| 404 | `NOT_FOUND` | ressource inconnue **ou masquée à l'appelant** (réponses identiques) |
| 409 | `CONFLICT` | état incompatible avec la demande |
| 429 | `RATE_LIMITED` | limite de débit atteinte ; en-tête `Retry-After` |
| 500 | `INTERNAL_ERROR` | erreur inattendue ; message fixe, la pile d'appels reste dans les journaux |

Les codes métier ont une liste unique, partagée par l'API et le front ; un code nouveau y est ajouté dans le même
changement que la route qui le renvoie.

> **À compléter** : les codes métier du projet (code HTTP, code, quand), dont ceux de la règle métier n°1.

## 3. Santé

| Méthode | Route | Objectif | Auth | Entrée | Réponse | Erreurs |
| --- | --- | --- | --- | --- | --- | --- |
| GET | `<route de santé>` | État de l'API et de ses dépendances (sondes) | Public | — | 200 `{ status: 'ok', checks: { … } }` | 503 même corps, `status: 'error'` |

La route est utilisée par les contrôles de santé des conteneurs et par le diagnostic (`docs/COMMANDES.md` §3) ; elle
répond 503 dès qu'un contrôle échoue et donne l'état de chaque dépendance.

## 4. Authentification et session

> **À compléter** : le tableau des routes (même forme qu'au §5), le DTO du compte — seule représentation d'un compte
> renvoyée par l'API — et les limites de débit dans le titre de la section (ex. « connexion : 5 / 15 min / IP +
> e-mail »).

Règles (décision et raisons dans un ADR, `docs/adr/README.md`) :

- Le jeton de session n'est jamais lisible par le code de la page ; la durée de la session est écrite ici.
- **Pas d'énumération de comptes** : identifiant inconnu et mauvais mot de passe donnent la même réponse (même code,
  même corps). L'identifiant est normalisé avant comparaison.
- Le condensat du mot de passe ne fait partie d'aucun DTO.
- Chaque règle cite le test qui la prouve.

## 5. Ressources

Une sous-section `### 5.N Ressource (chemin) — limite de débit propre` par ressource, toujours dans cet ordre :

1. Les DTO, dans la notation du §1, avec les bornes exactes (longueurs, valeurs admises, champ nul ou absent).
2. Le tableau des routes, à sept colonnes :

| Méthode | Route | Objectif | Auth | Entrée | Réponse | Erreurs |
| --- | --- | --- | --- | --- | --- | --- |
| `<MÉTHODE>` | `<route>` | `<ce que l'appelant obtient>` | `<légende du §1>` | `<DTO ou paramètres>` | `<code + forme>` | `<code HTTP + code d'erreur>` |

3. Les **règles d'accès, dans l'ordre où le service les vérifie** :
   1. sans session sur une route « Connecté » ou « Propriétaire » : `401 UNAUTHORIZED` ;
   2. ressource inconnue, supprimée ou masquée à l'appelant : `404 NOT_FOUND`, corps identique dans les trois cas ;
   3. ressource visible mais d'un autre, sur une route « Propriétaire » : `403`, rien n'est modifié ;
   4. règle métier refusée : son code HTTP et son code d'erreur propres ;
   5. opération rejouée : même résultat (idempotence), sans erreur.
4. Les tests qui prouvent ces règles (règles pures, service, intégration, cas d'attaquant — `docs/TESTING.md` §6).
5. Les décisions postérieures, sous le tableau, en paragraphe daté : « **Sujet (décision du AAAA-MM-JJ)** : … ».

> **À compléter** : une sous-section par ressource du projet.

## 6. Contrat et compatibilité

Le document de contrat (OpenAPI ou équivalent) est **généré** depuis les schémas de validation, jamais écrit à la main ;
sa référence est versionnée dans le dépôt. Son interface de consultation n'est servie que si une variable d'environnement
l'active.

| Garde-fou | Commande | Échoue quand |
| --- | --- | --- |
| Référence à jour | `<commande>` | la référence versionnée ne correspond plus au code |
| Régénérer la référence | `<commande>` | — (le fichier modifié se relit dans la revue de code) |
| Changement incompatible | `<commande>` | le contrat casse un client par rapport à la référence de la branche de base |

Toute modification du contrat apparaît donc dans le diff de la référence et se relit comme du code.

Règles de compatibilité (comparaison avec la branche de base, en CI) :

| Côté | Incompatible (bloque) | Compatible |
| --- | --- | --- |
| Requête | champ ou paramètre qui devient obligatoire, énumération réduite, contrainte durcie, type changé, objet qui devient strict | champ ou paramètre facultatif ajouté, énumération élargie, contrainte relâchée |
| Réponse | propriété retirée ou devenue facultative ou nulle, type changé, énumération élargie, réponse 2xx retirée | propriété ajoutée, réponse d'erreur retirée |
| Route | opération retirée, authentification ajoutée ou changée | opération ajoutée |

**Exception** : un changement incompatible assumé s'inscrit dans une liste d'exceptions versionnée — l'identifiant exact
affiché par le contrôle, et la raison (décision datée, client livré dans le même changement). Une entrée sans raison est
refusée ; une entrée devenue sans objet est signalée et se retire.

## 7. Ajouter ou modifier un endpoint

1. Schémas d'entrée et de sortie dans les contrats partagés (objets stricts), code d'erreur nouveau dans la liste des
   codes.
2. Route, service (autorisation incluse), dépôt : `docs/ARCHITECTURE.md` §2.
3. Tests : règle pure, service, intégration, et un cas d'attaquant par règle d'autorisation (`docs/TESTING.md` §6).
4. Régénérer la référence du contrat, puis relire son diff.
5. Mettre à jour la sous-section de la ressource dans ce document (ligne du tableau, limite de débit, ordre des
   contrôles).
