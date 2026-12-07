# CLAUDE.md — règles permanentes {{PROJECT_NAME}}

{{PROJECT_DESCRIPTION}} Sources de vérité : `docs/SPECS.md` (fonctionnel) et `docs/maquette.html` (UX/UI). Répondre et coder les libellés en {{UI_LANGUAGE}}.

## Démarrage d'une session

1. Lire ce fichier, puis les premières lignes de `progress/HISTORY.md` (actions faites, la plus récente en haut) et `progress/TODO.md` (à clarifier, à faire, problèmes connus). La tâche est celle que {{OWNER}} colle dans son message, sinon la première ligne non cochée de `TODO.md`. Ne pas relire `progress/TOTEST.md` (seulement y ajouter, voir plus bas).
2. Lire uniquement les fichiers nécessaires à la tâche (`docs/*.md` ciblés, puis le code concerné). Ne pas parcourir tout le dépôt.
3. Prendre une seule tâche de `progress/TODO.md`, la terminer, la tester, mettre à jour `progress/`.

## Stack (imposée, ne pas remplacer)

> **À compléter** : la pile du projet en trois puces au plus, puis supprimer ce bloc. Détails : `docs/ARCHITECTURE.md`.

- Applications et paquets : `<chemin>` (`<rôle, technologie>`), `<chemin>` (`<rôle, technologie>`), …
- Services : `<base de données>`, `<cache ou file de travaux>`, `<recherche>`, `<stockage de fichiers>`, `<proxy>`.
- Tests : `<outil de tests unitaires et d'intégration>`, `<outil de tests de bout en bout>`, autres suites dans `docs/TESTING.md`.

## Docker = contrainte d'architecture (`docs/DOCKER.md`)

- Tout s'exécute dans Docker Compose : `docker compose up -d` / `docker compose down`. Ne jamais supposer le langage, la base ou le cache installés sur l'hôte ; les commandes (tests, migrations, ajout d'une dépendance) se lancent via `docker compose run --rm <service> …` / `docker compose exec …`.
- Une nouvelle dépendance de service (nouveau conteneur, port, volume, variable d'env) se justifie par les specs et se déclare dans les fichiers Compose **et** `.env.example` **et** `docs/DOCKER.md` dans la même tâche.
- Toute variable d'environnement passe par un schéma de validation chargé au démarrage (`<chemin du schéma>`) ; l'application doit refuser de démarrer si elle manque. Aucun secret dans le code, les Dockerfiles, les fichiers Compose ou Git (`.env` ignoré).
- Le conteneur n'est pas un stockage : fichiers envoyés → stockage objet, travaux et compteurs → file ou cache, données → base de données.
- Les services doivent tolérer un démarrage asynchrone (reconnexion avec backoff à leurs dépendances) et exposer une route de santé (`<route de santé de chaque service>`) utilisée par les healthchecks.
- Le navigateur appelle l'API en relatif (`<préfixe de l'API>`), le rendu serveur par une adresse interne au réseau Docker.

## Règle métier n°1 (toujours côté serveur)

> **À compléter** : la règle fondamentale du projet (`docs/SPECS.md` §1), en un paragraphe, sous cette forme — ce qui est autorisé **uniquement si** telle condition (rôle, statut de vérification, propriété) ; pour chaque refus, le code HTTP et le code d'erreur (`403 <CODE>`) ; l'état intermédiaire éventuel (brouillon visible du seul propriétaire, en attente de vérification) ; les fichiers qui portent la règle et ceux qui la testent ; la date de chaque décision validée et son renvoi (`docs/UI.md` §3).

L'UI ne fait que refléter. Toute modification touchant les entités de cette règle doit conserver ses tests.

## Architecture & conventions

- API : `routes → controllers → services → repositories`, préfixe versionné (`/api/v1`), validation de toutes les entrées par des schémas partagés avec le front, erreurs `{ code, message, details? }`. Jamais d'entité de la base exposée brute : DTOs.
- Front : formulaires validés avec les mêmes schémas que l'API. Composants partagés à un seul endroit, jetons CSS de la maquette conservés (`docs/UI.md`).
- Nommage : code/identifiants en anglais, libellés UI en {{UI_LANGUAGE}}. Casse des fichiers et des composants : `<convention du projet>`. Valeurs d'énumération en MAJUSCULES.
- Prévoir systématiquement les états loading / empty / error ; mobile first.

## Sécurité

- Toute autorisation est vérifiée côté serveur (propriétaire, rôle, statut de vérification, participant d'un échange), jamais seulement dans l'interface.
- Données jamais exposées via l'API : empreinte du mot de passe, e-mail d'un autre utilisateur, `<identifiants et documents sensibles du projet>` (sauf propriétaire ou administrateur, par URL signée courte).
- Fichiers envoyés : type réel (magic bytes), taille max, ré-encodage, suppression des métadonnées. Aucun secret dans le front ; variables d'env validées au démarrage.
- Entrées utilisateur non fiables : valider front **et** back ; rate limiting sur l'authentification et les envois de messages.
- Détail et revue : `docs/SECURITY.md` ; décisions : `docs/adr/`.

## Git

- Conventional Commits (`feat(api): …`, `fix(web): …`, `docs: …`, `test: …`). Une tâche = une branche `feat/<sujet>` = commits petits. Ne jamais committer `.env`, fichiers envoyés ou secrets.

## Modification du code — interdictions

- Ne pas refactoriser, renommer massivement, changer de dépendance ou d'architecture sans que la tâche l'exige.
- Ne pas toucher une fonctionnalité non concernée par la tâche ; ne pas supprimer une fonctionnalité existante sans justification.
- Ne pas créer de fonctionnalité non demandée par `docs/SPECS.md` ou par une décision validée consignée dans `docs/UI.md` §3 ; le hors-périmètre ne doit pas être implémenté.
- Pas de données fictives comme solution définitive (jeux de démonstration uniquement, désactivables en production).
- Code simple, pas d'abstraction prématurée, réutiliser les composants existants.

## Tests obligatoires

Après chaque modification : lancer les tests pertinents (`<commande de test ciblée sur une application>`), la vérification des types et le lint ; corriger uniquement ce qui concerne la tâche ; indiquer le résultat. Toute règle d'autorisation nouvelle ou modifiée a un test.

**Environnement de l'agent** : avant d'annoncer un résultat, vérifier ce qui est réellement exécutable (démon Docker joignable, dépendances installées). Si rien ne peut tourner, l'agent vérifie ce qu'il peut hors installation (syntaxe, cohérence des fichiers), écrit les commandes exactes dans `progress/TOTEST.md`, dit clairement dans sa réponse que rien n'a été exécuté, et {{OWNER}} valide. Ne jamais présenter comme vert un test qui n'a pas tourné.

**Campagne complète (« lance les tests », « exécute tous les tests » ou équivalent)** : l'agent lance **toutes** les suites ci-dessous, pas seulement celles de la tâche, puis répond par un **tableau** (une ligne par suite : commande, tests réussis, échoués, ignorés, durée, verdict) suivi du total et de l'analyse de chaque échec (cause, lié ou non à la tâche, correction faite ou tâche créée). Une suite impossible à lancer figure au tableau « Non exécutée » avec la raison, jamais omise ; une suite nouvelle ajoutée au dépôt rejoint cette liste. Ne modifier aucun fichier pendant les tests de bout en bout (le serveur de développement recompile et renvoie des erreurs).

> **À compléter** : une ligne par suite existant dans le projet, avec sa commande exacte ; supprimer les lignes sans objet, puis ce bloc. Les familles de suites sont décrites dans `docs/TESTING.md` §1.

| Suite                                              | Commande     |
| -------------------------------------------------- | ------------ |
| Tests unitaires et d'intégration                   | `<commande>` |
| Pen-tests d'API (inclus ci-dessus, détail à part)  | `<commande>` |
| Scripts                                            | `<commande>` |
| Bout en bout fonctionnels + pen-tests de la pile   | `<commande>` |
| Visuels                                            | `<commande>` |
| Performance (poids des pages, puis navigateur)     | `<commande>` |
| Charge (tir court, local uniquement)               | `<commande>` |
| Mutation                                           | `<commande>` |
| Vérification des types                             | `<commande>` |
| Lint / format                                      | `<commande>` |
| Contrat d'API, audit des dépendances               | `<commande>` |
| Code mort, duplication, variables d'env, migrations | `<commande>` |

Les pen-tests (`docs/SECURITY.md` §14) font partie de chaque campagne ; toute nouvelle règle d'autorisation y ajoute un cas d'attaquant. Seuils de couverture et de mutation : `docs/TESTING.md` — on les relève, on ne les baisse jamais pour faire passer la CI.

## Rapport PDF d'expérience utilisateur (recette)

Quand {{OWNER}} demande un **rapport PDF de l'expérience utilisateur** (tests utilisateurs, recette, UAT, « tests qui réussissent et qui ratent »), l'agent exécute les tests dans un navigateur sur le site réel et livre un PDF. Procédure détaillée (préparation, techniques, structure du PDF) : `docs/RECETTE.md` §1 à §4. Règles permanentes :

1. **Comptes et données** : comptes de démonstration uniquement (`docs/RECETTE.md` §2). Ne jamais saisir de vrais identifiants. Toute donnée créée est préfixée **« TEST-UAT »** ; ne rien supprimer définitivement, ne pas désactiver les comptes de démonstration, ne pas télécharger de fichier ni supprimer de compte sans accord.
2. **Scénarios** pour chaque rôle, **réussites ET échecs attendus** (mauvais mot de passe puis bon, page protégée sans session, soumission à vide, règle n°1 par appel API direct, ressource d'un autre, états vide et erreur).
3. **Catalogue de tests (`docs/RECETTE.md` §5)** : une campagne **rejoue tous les tests déjà exécutés**, puis une partie des « prévus » et tout nouveau scénario imaginé en route. Chaque nouveau test est ajouté au catalogue et le dernier résultat de chaque test mis à jour. Cette mise à jour est **automatique, sans que {{OWNER}} ait à la demander**.
4. **Consigner chaque résultat au fil de l'eau** : id, rôle, statut **Réussi / Partiel / Échec / Non testé**, titre, détails, capture. Un test non exécutable est « Non testé » avec la raison, jamais omis ; un test prévu mais non rejoué reste « Prévu » et n'est pas compté.
5. **PDF** (A4 paysage) : couverture, compte rendu général, une partie par surface (site, back-office), par sous-partie un compte rendu + tableau puis une page par test avec capture ou « preuve technique », anomalies classées + « corrigé depuis la recette précédente », annexes (tests prévus, périmètre, **données de test à nettoyer**, limites). Vérifier le rendu avant livraison ; fichier daté `{{PROJECT_SLUG}}-recette-utilisateur-AAAA-MM-JJ.pdf`.
6. **Tâches de correction dans `progress/TODO.md`** : pour **chaque test en Échec ou Partiel** (et chaque anomalie notée dans le PDF), ajouter une tâche dans « À faire », sous-section **« Corrections issues de la recette utilisateur »** (créée en fin de « À faire » si absente), au format `- [ ] Titre (AAAA-MM-JJ HH:MM) : constat, id du test, comportement attendu, fichiers ou cause probable, critère de validation (test à écrire ou à rejouer)`. Ne pas dupliquer une tâche déjà présente ; **ne pas corriger dans la foulée** (une correction est une tâche à part, sauf demande) ; un point « Non testé » devient une tâche seulement s'il révèle un manque de test à écrire. Indiquer dans la réponse le nombre de tâches créées.

## Outils de l'agent

- Outils et extensions installés pour l'agent : `<liste, avec leur source>` — par exemple une revue de code, une alerte de sécurité, les diagnostics du langage, une aide à la conception d'interface.
- **Avant chaque commit** : zéro erreur de type, tests verts (§ Tests obligatoires), puis revue de code de la branche, **centrée sur les règles d'autorisation** (règle métier n°1, propriétaire, rôle, statut de vérification). Corriger ce qui relève de la tâche ; le reste va dans « Problèmes connus ».
- Une alerte de sécurité n'est jamais ignorée sans justification écrite dans la réponse.
- L'aide à la conception d'interface : uniquement pour les tâches d'interface, toujours subordonnée à `docs/maquette.html` et aux jetons de `docs/UI.md` (la maquette prime).
- **Maquette tenue à jour** : toute amélioration ou modification de l'interface est reportée dans `docs/maquette.html` **dans la même tâche** (structure, composants, libellés, jetons), pour que la maquette reste le reflet exact du site. Une modification de jetons est aussi reportée dans `docs/UI.md`.

## Fichiers `progress/` — règles de tenue

Les règles ci-dessous sont les **seules** : les fichiers eux-mêmes ne contiennent que leur titre, **une ligne** de description (ordre de tri + renvoi à cette section, rien de plus) et leurs listes (jamais de consignes pour l'agent). Syntaxe commune : une ligne par point, `- [ ]` / `- [x]`, titre court, **date et heure** `(AAAA-MM-JJ HH:MM)` dans le fuseau du projet ({{TIMEZONE}}), puis le détail après « : ». **L'heure est obligatoire partout où il y a une date**, dans les trois fichiers : elle enregistre le moment de l'événement — question posée (À clarifier), demande de {{OWNER}} ou création de la tâche (À faire), découverte du problème (Problèmes connus), livraison de l'action (HISTORY), demande du test (TOTEST). Utiliser l'heure courante au moment de l'écriture (commande `date` dans le fuseau du projet), jamais une heure approximative ou inventée ; une ligne ancienne sans heure reste telle quelle. Ne pas dupliquer d'information entre fichiers : référencer. Ne modifier `docs/*.md` que si la tâche change réellement l'architecture, le schéma ou l'API.

### `progress/TODO.md` — questions, tâches, problèmes

- En tête : une ligne de renvoi vers ces règles et un **sommaire** (liens vers les trois sections). Trois sections, dans cet ordre : **« À clarifier »**, **« À faire »**, **« Problèmes connus »**. Jamais de section « fait » : une tâche terminée est **supprimée** du TODO et consignée dans `HISTORY.md`.
- **À clarifier** (la plus ancienne en haut, la nouvelle en fin de liste) : toute question fonctionnelle ou technique que l'agent ne peut pas trancher seul (ambiguïté des specs, choix d'architecture engageant, comportement à valider) y est ajoutée, avec date et heure, avec le **choix provisoire** retenu pour ne pas bloquer la tâche. Quand {{OWNER}} tranche : la ligne est retirée, une ligne « Décision validée : … » (date et heure) est ajoutée en haut de `HISTORY.md`, et la décision est reportée dans `docs/UI.md` §3 si elle est fonctionnelle.
- **À faire** (la plus ancienne en haut, la nouvelle en fin de liste) : sous-sections `### N. Titre` ; les demandes de {{OWNER}} vont dans la sous-section « À faire plus tard (demandes de {{OWNER}}) », avec date et heure de la demande (« demandé le AAAA-MM-JJ HH:MM »), ajoutées en fin de liste ; les corrections issues d'un rapport de recette vont dans la sous-section « Corrections issues de la recette utilisateur » (voir § Rapport PDF d'expérience utilisateur). Chaque tâche porte son **critère de validation** (test à écrire ou à rejouer). La prochaine tâche par défaut est la **première** ligne non cochée du fichier. Une sous-section vide est supprimée.
- **Problèmes connus** : tout problème rencontré pendant une tâche et non résolu dans la foulée (contournement, dette, point à vérifier chez {{OWNER}}) y est ajouté **en fin de liste** (le plus ancien en haut) avec la date et l'heure de sa découverte et le **contournement en vigueur** (`- [ ] Titre (AAAA-MM-JJ HH:MM) : problème ; contournement`), et nulle part ailleurs ; on le retire quand il est réglé.

### `progress/HISTORY.md` — actions réalisées

- Une seule liste sans titre de section, du plus récent (haut) au plus ancien (bas). Après chaque tâche, ajouter **en haut** une ligne `- [x] Titre (AAAA-MM-JJ HH:MM) : fichiers et tests concernés, résultat des tests ; **Chez {{OWNER}}** : rappel court` (le détail de ce qu'il doit faire va dans `TOTEST.md`).
- Rien d'autre : pas de « phase », « en cours », « prochaine tâche » ni de renvois (ces informations vivent dans `TODO.md` et `TOTEST.md`).

### `progress/TOTEST.md` — à vérifier par {{OWNER}}

- Liste de ce que {{OWNER}} doit **tester ou faire de son côté** (commande à lancer, parcours à vérifier, valeur à renseigner, décision opérationnelle), du plus ancien (haut) au plus récent (bas). {{OWNER}} y supprime lui-même les points vérifiés ; les agents n'y font qu'**ajouter en fin**.
- Avant d'y écrire : **repartir de la version actuelle du fichier sur la machine de {{OWNER}}** — jamais d'une copie antérieure, qui contient des points déjà supprimés. Cette règle vaut pour `TODO.md` aussi quand {{OWNER}} a pu l'éditer entre deux livraisons.
- Format d'un point (pas de titre de section dans le fichier) : un titre de niveau 3 `### Titre (AAAA-MM-JJ HH:MM)` — heure de la demande —, puis les étapes numérotées `1.` sans indentation. N'ajouter **que** les points de la tâche qui vient d'être livrée (ne jamais remettre d'anciens points) ; **une ligne vide entre chaque point** ; chaque point est **détaillé** en étapes numérotées, **autant que nécessaire** (1 à 10 : une par action à faire, ni remplissage ni regroupement artificiel) : commande exacte, résultat attendu à chaque étape (message, page, fichier, valeur), et quoi faire en cas d'échec.

### Autres fichiers de `progress/`

- `progress/TESTS-EN-ERREUR.md` : rapport daté (commit, branche, commandes exactes) des tests en échec, à coller tel quel dans un message pour les faire corriger ; par test : fichier, commande pour le rejouer seul, erreur telle quelle, cause, correction attendue (et ce qu'il ne faut pas toucher). Remplacé à chaque nouveau rapport.
- `progress/PERF.md` : compte rendu d'investigation de performance (verdict en une phrase, méthode, mesures avant / après, non fait avec raison). Les budgets et mesures courantes vivent dans `docs/PERF-BUDGETS.md`.

### Après chaque tâche (résumé)

1. Tests, vérification des types, lint verts (§ Tests obligatoires) et revue de code sur les autorisations (§ Outils de l'agent).
2. Si l'interface a changé : `docs/maquette.html` mise à jour en conséquence (§ Outils de l'agent).
3. `TODO.md` : retirer la ligne de la tâche ; ajouter les questions dans « À clarifier » et les problèmes non résolus dans « Problèmes connus ».
4. `HISTORY.md` : ligne `- [x]` en haut.
5. `TOTEST.md` : repartir de la version de {{OWNER}}, ajouter le point détaillé en fin.
6. Si l'agent a travaillé ailleurs que sur la machine de {{OWNER}} (bac à sable, session distante) : y livrer **tous** les fichiers modifiés (un fichier déjà livré puis modifié exige un nouvel envoi). Répondre en {{UI_LANGUAGE}} avec un résumé court (ce qui a été fait, résultat des tests réellement lancés, ce qui reste à vérifier chez {{OWNER}}).
