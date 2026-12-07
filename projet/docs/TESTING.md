# Tests — {{PROJECT_NAME}}

Rôle : stratégie de test, suites, seuils et règles de tenue. Les règles permanentes de l'agent (quand tester, quoi
répondre) sont dans `CLAUDE.md` § « Tests obligatoires » ; ce document en donne le détail.

## 1. Suites

Une suite nouvelle rejoint ce tableau **et** celui de `CLAUDE.md` dans le même changement. Une famille sans objet pour
le projet est supprimée des deux tableaux, pas laissée vide.

| Suite | Ce qu'elle couvre | Commande |
| --- | --- | --- |
| Unitaire et intégration | règles, services, routes, composants, schémas | `<commande>` |
| Pen-tests d'API | cas d'attaquant sur chaque point d'accès protégé (§6) | `<commande>` |
| Scripts | outils et garde-fous du dépôt (§8) | `<commande>` |
| Bout en bout | parcours complets, accessibilité, pen-tests de la pile démarrée | `<commande>` |
| Visuels | captures de référence (clair, sombre, mobile) | `<commande>` |
| Performance : poids | poids du code envoyé au navigateur, par page (`docs/PERF-BUDGETS.md`) | `<commande>` |
| Performance : navigateur | indicateurs de rendu sur le build de production | `<commande>` |
| Charge | tir court, local uniquement (`docs/LOAD-TESTS.md`) | `<commande>` |
| Mutation | solidité des assertions sur les règles pures (§5) | `<commande>` |
| Vérification des types | tous les paquets et les tests de bout en bout | `<commande>` |
| Lint, format | règles de code et mise en forme | `<commande>` |
| Contrat d'API | référence à jour, changements incompatibles (§7) | `<commande>` |
| Audit des dépendances | vulnérabilités de niveau élevé et critique | `<commande>` |
| Code mort | fichiers, exports et dépendances inutilisés | `<commande>` |
| Duplication | mesure, non bloquante (`docs/DOUBLONS.md`) | `<commande>` |
| Variables d'environnement | les trois endroits concordent (`docs/DOCKER.md` §5) | `<commande>` |
| Migrations | compatibles avec le code déjà déployé (`docs/DATABASE.md` §7) | `<commande>` |

> **À compléter** : la commande exacte de chaque suite du projet, telle qu'elle se lance depuis la racine du dépôt.

Les captures de référence de la suite visuelle se génèrent dans une image épinglée (les polices et le rendu changent
d'une machine à l'autre), se relisent, puis se versionnent.

Détails par domaine : accessibilité `docs/ACCESSIBILITY.md`, performance `docs/PERF-BUDGETS.md`, charge
`docs/LOAD-TESTS.md`, sécurité `docs/SECURITY.md`, recette utilisateur `docs/RECETTE.md`.

## 2. Nommage et emplacement

Un test vit **à côté du code qu'il vérifie** ; son nom dit son niveau.

| Niveau | Ce que le test utilise | Convention de nom |
| --- | --- | --- |
| Unitaire, règle pure | rien : ni base ni réseau | `<convention>` |
| Unitaire, service | dépendances injectées et simulées | `<convention>` |
| Intégration | l'application réelle, la base de test (§9) | `<convention>` |
| Pen-test d'API | l'application réelle, la base de test | `<convention>` |
| Bout en bout | la pile démarrée, un navigateur | `<convention>` |
| Visuel | l'image épinglée des tests de bout en bout | `<convention>` |
| Performance navigateur | la pile seule : jamais en parallèle d'une autre suite | `<convention>` |

Le titre d'un test est une phrase qui énonce le comportement attendu, en {{UI_LANGUAGE}} (« un tiers reçoit 403
NOT_OWNER, rien ne change »). Un test d'autorisation vérifie le code HTTP, le code d'erreur **et** que la base n'a pas
changé.

## 3. Pourquoi couverture et mutation

- **La couverture** dit quelles lignes sont exécutées par les tests. Elle ne dit pas si les tests _vérifient_ quelque
  chose : une ligne exécutée sans assertion utile compte pour couverte.
- **La mutation** modifie le code (inverse une comparaison, remplace un « et » par un « ou », supprime une branche) et
  relance les tests : un mutant qu'aucun test ne fait échouer révèle une assertion manquante. Elle est appliquée là où
  une erreur coûte le plus cher : les règles d'autorisation pures.

## 4. Seuils de couverture

Les seuils sont contrôlés **fichier par fichier** : la commande de couverture échoue dès qu'un fichier passe sous le
seuil de son palier. Périmètre : les services et les règles.

| Palier | Fichiers | Lignes | Instructions | Fonctions | Branches |
| --- | --- | ---: | ---: | ---: | ---: |
| 1 — règles d'autorisation pures | `<fichiers>` | 100 | 100 | 100 | 100 |
| 2 — services appliquant une autorisation | `<fichiers>` | `<mesure>` | `<mesure>` | `<mesure>` | `<mesure>` |
| Global — tous les autres services et règles | le reste du périmètre | 80 | 80 | 80 | 80 |

Règles de gestion :

- Les seuils du palier 2 se fixent **juste sous la valeur mesurée** : ils empêchent la régression, ils ne sont pas un
  objectif. **On les relève quand les tests progressent, on ne les baisse jamais pour faire passer la CI.**
- Un fichier de règle ou d'autorisation **nouveau** entre dans le palier global ; s'il porte une décision d'accès, il
  est ajouté au palier 1 ou 2 **dans le même changement**.
- Le rapport de couverture se produit même quand des tests échouent (option de l'outil) : c'est là qu'on en a besoin.
- Les rapports sont ignorés par Git et publiés en artefact par la CI.

> **À compléter** : à chaque module ajouté, inscrire ses fichiers de règles et de services dans le bon palier, puis
> relever les seuils du palier 2 juste sous la première mesure réelle (noter la date de la mesure).

## 5. Tests de mutation

- Périmètre muté : les fichiers de règles pures (règle métier n°1 en premier).
- Tests exécutés : uniquement les tests unitaires de ces règles, **sans base de données ni préparation** : la suite est
  rapide et ne dépend d'aucun service.
- Seuil bloquant : la commande échoue sous `<seuil>` % de mutants tués. Le score mesuré est noté ici avec sa date.

Quand la mutation échoue :

1. Ouvrir le rapport, repérer le mutant survivant (ligne et transformation).
2. Écrire le test qui échoue avec ce mutant (cas limite, message d'erreur exact, valeur de bord).
3. Si le mutant est réellement **équivalent** (il ne change aucun comportement observable), le désactiver par un
   commentaire qui nomme la transformation et la raison, sur une ligne qui ne porte qu'une condition (sinon séparer la
   condition). **Jamais en baissant le seuil.**

Étendre le périmètre : ajouter le fichier de règles et son test unitaire sans base. Un service qui exige la base ne s'y
prête pas (trop lent) : sa protection reste le palier 2 et les pen-tests.

> **À compléter** : fichiers mutés, seuil bloquant, dernier score mesuré (date), mutants désactivés et leur raison.

## 6. Pen-tests

Référentiel : OWASP ASVS, niveau 2. **Chaque test est la requête d'un attaquant ; un test qui échoue est une
vulnérabilité.** Les pen-tests font partie de chaque campagne, et **toute règle d'autorisation nouvelle ou modifiée y
ajoute un cas d'attaquant**. Deux niveaux : l'API seule, puis la pile complète derrière le proxy (en-têtes, cookies,
origines).

Chaque point d'accès protégé est attaqué en **trois variantes** :

1. **Tiers** (connecté, non propriétaire) → `403` avec le code attendu, **et la base est inchangée**.
2. **Ressource masquée** (brouillon d'un autre, supprimée) → `404` dont le corps est **identique** à celui d'un
   identifiant inconnu.
3. **Anonyme** → `401`.

Règles :

- Chaque point porte un identifiant (lettre de famille + numéro, repris dans le titre du test) et le numéro de
  l'exigence ASVS qu'il vérifie.
- Chaque famille contient un **témoin positif** (la requête légitime réussit), pour qu'un refus général ne passe pas
  pour une protection.
- Les routes qui modifient des données sont décrites par un tableau (identifiant, méthode, chemin, corps) parcouru par
  un seul test paramétré : ajouter une route, c'est ajouter une ligne.
- Un constat est numéroté (`F-01`…), avec sa gravité et son état (corrigé, accepté avec la date de la décision), dans
  `docs/SECURITY.md` §14.
- La liste **« Non couvert »** de `docs/SECURITY.md` dit honnêtement ce qui n'est pas encore attaqué.

> **À compléter** : les familles de pen-tests du projet (une lettre par ressource ou par type d'attaque : accès,
> jetons forgés, affectation de masse, énumération de comptes, pile complète…) et les exigences ASVS couvertes.

## 7. Contrat d'API

La référence de l'API est générée depuis les schémas de validation et **versionnée**. Le contrôle échoue si elle n'est
plus à jour ou si un changement casse un client (`docs/API.md` §6). Ces tests n'ont pas besoin de base.

## 8. Tests des scripts

Les scripts du dépôt (garde-fous, déploiement, sauvegarde) sont du code : ils ont leurs tests. La logique est écrite en
fonctions pures (analyse d'un fichier, comparaison à un budget) et la ligne de commande n'est qu'une enveloppe : c'est
ce qui les rend testables sans pile. Un script d'exploitation se teste **par simulation** : les commandes externes sont
remplacées par des doublures, le script réel est exécuté, son effet est vérifié. La suite tourne dans une image
outillée et sans réseau ; elle s'arrête en nommant l'outil manquant, au lieu d'échouer sans explication.

## 9. Garde-fou de la base de test

Les tests d'intégration écrivent en base. Au démarrage de la suite, un contrôle **refuse le run** si l'adresse de la
base vise une base dont le nom ne finit pas par `_test`, et affiche la commande à utiliser. La base de test est créée
et migrée par le service de test ; la base de développement n'est jamais touchée. Ne pas lancer les tests d'intégration
depuis le conteneur de l'application : il vise la base de développement.

## 10. Règles contre l'instabilité

| Règle | Pourquoi |
| --- | --- |
| Ne modifier aucun fichier pendant les tests de bout en bout | le serveur de développement recompile et le proxy renvoie des erreurs |
| Redémarrer les services après un changement des schémas partagés, avant le bout en bout | sinon la pile sert l'ancien contrat |
| Attendre la fin des animations (ou émuler « mouvement réduit ») avant le contrôle d'accessibilité | un texte à moitié transparent donne de faux défauts de contraste |
| Figer l'horloge, ou calculer la date attendue avec la fonction du code | un test qui compare une date locale à une date UTC échoue une heure par jour |
| Une plage d'adresses IP propre à chaque fichier de test | les compteurs de limitation de débit ne se partagent pas entre fichiers |
| Des comptes uniques créés par chaque test, jamais les comptes de démonstration | pas de dépendance à l'ordre ni à l'état laissé par un autre test |
| Suites d'intégration fichier après fichier | elles partagent une base ; plus lent, mais reproductible |
| Chaque test nettoie ses données | la base de test reste utilisable d'un run à l'autre |
| La suite de performance navigateur ne tourne jamais en même temps qu'une autre | les mesures de temps seraient faussées |

Un test instable n'est ni relancé jusqu'au vert ni désactivé en silence : sa cause est cherchée, et s'il ne peut pas
être corrigé dans la tâche, il est inscrit dans `progress/TODO.md` « Problèmes connus » avec son contournement. Un test
ignoré volontairement l'est avec sa condition écrite dans le code.

## 11. Campagne complète

À la demande « lance les tests », **toutes** les suites du §1 sont lancées, pas seulement celles de la tâche. La
réponse est ce tableau :

| Suite | Commande | Réussis | Échoués | Ignorés | Durée | Verdict |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| … | … | … | … | … | … | Réussie / Échec / Non exécutée (raison) |

Il est suivi du total et, pour chaque échec, de sa cause, de son lien ou non avec la tâche, et de la correction faite
ou de la tâche créée. **Une suite impossible à lancer figure au tableau « Non exécutée » avec la raison, jamais
omise.** Un résultat n'est annoncé vert que si la suite a réellement tourné : un résultat rejoué depuis un cache de
build ne compte pas.

## 12. Rapport des tests en erreur

`progress/TESTS-EN-ERREUR.md` est un rapport daté, à coller tel quel dans un message pour faire corriger les tests. Il
est remplacé à chaque nouveau rapport. Plan :

1. En-tête (citation) : date et heure ({{TIMEZONE}}), commit, branche, tâche de correction dans `progress/TODO.md`.
2. `## Environnement et commandes exécutées` : où les tests ont tourné, bloc des commandes exactes.
3. `## Résultat en une phrase` : défauts réels, distingués des échecs dus à l'environnement.
4. `## Tests en échec` : un `### N. fichier — « nom du test »` par échec, avec **Fichier** (chemin et ligne),
   **Rejouer seul** (commande), **Erreur** (bloc tel quel), **Cause**, **Correction attendue** (et ce qu'il ne faut pas
   toucher).
5. `## Ignorés volontairement`, `## Avertissements (non bloquants)`.
6. `## Récapitulatif par paquet` : tableau Paquet | Tests | Types | Lint, total, passages de bout en bout.
7. `## Corrigé depuis le rapport du …`.
