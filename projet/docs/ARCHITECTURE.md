# Architecture — {{PROJECT_NAME}}

Rôle : comment le système est construit et pourquoi. Source de vérité : le code ; ce document ne recopie pas le cahier
des charges (`docs/SPECS.md`) et renvoie aux contrats détaillés (`docs/API.md`, `docs/DATABASE.md`, `docs/DOCKER.md`).
Il se met à jour dans la même tâche que tout changement de structure.

## 1. Vue d'ensemble

> **À compléter** : le schéma des flux (qui appelle qui, par quelle adresse) et l'arborescence commentée du dépôt, sous
> la forme ci-dessous. Une ligne par dossier, avec son rôle et ses points d'entrée.

```
navigateur
   │  <adresse locale>
   ▼
proxy ── <préfixe de l'API> ──► <api>
      └─ /*                 ──► <front>
<front> ── rendu serveur, adresse interne ──► <api>
<api>   ──► <base de données>       réseau de données, interne
<api>   ──► <cache>                 <ce qu'il porte>
<migration> (lancée une fois) ──► <base de données>      avant le démarrage de l'API
```

```
<applications>/
  <api>/         # <rôle, point d'entrée, dossiers par domaine>
  <front>/       # <rôle, pages, garde des pages protégées>
<paquets partagés>/
  <contrats>/    # schémas de validation, DTO, codes d'erreur — partagés par l'API et le front
  <base>/        # schéma, migrations, données de départ
  <interface>/   # jetons et composants partagés
docs/            # documents de référence
progress/        # suivi des tâches (règles dans CLAUDE.md)
```

## 2. Back-end

- **Couches** : `routes → controllers → services → repositories`, un dossier par domaine.
  - Les routes déclarent les schémas de validation (entrées **et** réponses) ; le contrat d'API en est généré.
  - Les services portent les règles métier, l'autorisation et les transactions ; ils ne voient jamais la requête ni la
    réponse HTTP.
  - Les dépôts sont la seule couche qui touche la base ; une fonction de conversion transforme l'entité en DTO.
  - Les règles pures vivent dans un fichier à part, par domaine : fonctions sans entrée-sortie, testables sans base,
    cibles des tests de mutation (`docs/TESTING.md` §5).
- **Assemblage** : une fonction construit l'application à partir de la configuration ; les tests d'intégration la
  réutilisent sans ouvrir de port.
- **Configuration** : toutes les variables d'environnement sont validées par un schéma au démarrage ; le processus
  affiche les erreurs et s'arrête si une variable manque ou est invalide. Le schéma sépare les règles par variable des
  règles croisées (interdits de production).
- **Erreurs** : une seule classe d'erreur applicative (statut, code, message, détails), sérialisée en
  `{ code, message, details? }`. Une erreur de validation devient `400 VALIDATION_ERROR` avec `details` par champ ; une
  erreur inattendue devient `500 INTERNAL_ERROR` avec un message fixe, la pile d'appels restant dans les journaux.
- **Authentification** : la décision et ses raisons sont dans un ADR (§10). Le compte est relu à chaque requête : un
  compte supprimé ou suspendu est refusé dès la requête suivante.
- **Autorisation** : toujours dans les services, **jamais uniquement dans les routes ou l'interface**, par des fonctions
  nommées (`assertX(…)`) qui lèvent une erreur applicative. Une ressource masquée à l'appelant répond `404`, comme un
  identifiant inconnu ; une ressource visible mais d'un autre répond `403`. La propriété est déduite de la session,
  jamais d'un identifiant envoyé par le client.
- **Limitation de débit** : globale (par minute et par adresse IP) et par route sensible ; compteurs dans un stockage
  partagé, jamais en mémoire du processus. Une liste d'exemption (tests de charge) est refusée au démarrage en
  production.
- **Journaux** : structurés, un identifiant par requête, champs sensibles masqués ; les corps de requête ne sont pas
  journalisés (`docs/OBSERVABILITY.md`).
- **Contrat d'API** : généré depuis les schémas ; référence versionnée et contrôle de compatibilité : `docs/API.md` §6.
- **Sécurité HTTP** : en-têtes, CORS (liste d'origines, jamais `*`), contrôle d'origine sur les mutations :
  `docs/SECURITY.md`.

> **À compléter** : le nom des fichiers de chaque couche, et les briques ajoutées par le projet (fichiers envoyés,
> tâches de fond, e-mails, recherche, paiement), chacune avec sa règle d'idempotence et de reprise.

## 3. Front-end

| Route | Fichier | Accès | Données |
| --- | --- | --- | --- |
| `<route>` | `<fichier de la page>` | public / protégée / `<rôle>` | `<appels à l'API>` |

> **À compléter** : une ligne par page. Une page nouvelle entre dans ce tableau dans la même tâche.

- Rendu côté serveur par défaut ; un composant client seulement pour l'interaction.
- Le navigateur appelle l'API en relatif, à travers le proxy ; le rendu serveur passe par une adresse interne.
- Une page protégée demandée sans session renvoie vers la connexion, qui ramène ensuite à la page demandée.
- Les formulaires sont validés avec **les mêmes schémas que l'API** ; les erreurs du serveur
  (`{ code, message, details }`) sont affichées champ par champ.
- États chargement / vide / erreur systématiques, mobile d'abord ; aucune valeur d'apparence en dur (jetons du design
  system) ; aucun secret dans le front.
- Interface, accessibilité, référencement : `docs/UI.md`, `docs/ACCESSIBILITY.md`, `docs/SEO.md`.

## 4. Base de données

Le contrat du schéma, les conventions et la stratégie de migration _expand / contract_ sont dans `docs/DATABASE.md`.
Les migrations sont jouées **avant** le démarrage de l'API ; elles doivent donc rester compatibles avec le code
précédent (`docs/DATABASE.md` §7).

## 5. API

Préfixe versionné, format d'erreur unique, pagination par curseur, DTO partagés : `docs/API.md`.

## 6. Docker

Tout s'exécute dans Docker Compose ; l'hôte n'a besoin que de Docker et de Git. Services, réseaux, volumes, variables
d'environnement et ordre de démarrage : `docs/DOCKER.md`. Les services tolèrent un démarrage asynchrone (reconnexion
avec délai croissant à leurs dépendances) et exposent une route de santé utilisée par les contrôles de santé.

## 7. Développement local

- `docker compose up -d` démarre la pile ; les sources sont montées, le code se recharge à chaud.
- Les dépendances s'ajoutent **dans le conteneur**, jamais sur l'hôte.
- Après un changement des schémas partagés ou des dépendances : redémarrer les services qui les chargent.
- Commandes courantes et diagnostic : `docs/COMMANDES.md`.

## 8. Tests

- **Suites, seuils et règles** : `docs/TESTING.md`.
- **Isolation des tests d'intégration** : un service de test crée et migre une base distincte, dont le nom finit par
  `_test` ; la base de développement n'est jamais touchée. Les suites d'intégration partagent cette base : elles
  s'exécutent fichier après fichier et nettoient leurs données à la fin.
- **Garde-fou** : les tests refusent de démarrer si l'adresse de la base ne vise pas une base `_test`, et affichent la
  bonne commande (`docs/TESTING.md` §9).
- **De bout en bout** : contre la pile démarrée, comptes créés par chaque test ; ne modifier aucun fichier pendant la
  campagne.

## 9. Environnements et intégration continue

| Environnement | Fichier d'environnement | Base | Données |
| --- | --- | --- | --- |
| local | `.env` (non versionné) | `<base>` | données de démonstration |
| test | service de test | `<base>_test` | créées et nettoyées par les tests |
| `<serveur>` | `<fichier>` | `<base>` | `<origine des données>` |

> **À compléter** : les environnements serveur (fichier, base, données, URL) : `docs/DEPLOY.md`.

Intégration continue : les workflows ont une source unique dans le dépôt (`docs/DOCKER.md` §11) ; ce qu'ils contrôlent
est décrit dans `docs/TESTING.md` §1 et `docs/SECURITY.md` §13.

## 10. Index des décisions d'architecture

| ADR | Décision |
| --- | --- |
| `docs/adr/NNNN-<sujet>.md` | `<la décision, en une ligne>` |

> **À compléter** : une ligne par ADR accepté ; un ADR remplacé reste dans l'index, marqué « remplacé par NNNN ».

Quand et comment écrire un ADR : `docs/adr/README.md`.
