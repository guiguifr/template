# Bonnes pratiques — inventaire et emplacement dans le template

Ce document recense les règles et les méthodes de travail que le template met en place pour mener un projet avec un
agent d'IA, et indique où chacune se trouve. On y cherche une pratique, on y trouve le fichier à lire ou à copier.

Le template ne contient que du Markdown (§14) : quand une pratique s'appuie sur un outil, il en donne **la règle**, et
le projet l'outille avec sa propre pile.

Les emplacements sont donnés à partir de `projet/`, le dossier qui se copie à la racine d'un projet : `README.md`
désigne donc ici le gabarit `projet/README.md`. Le « mode d'emploi » est le `README.md` placé à côté de ce fichier.

| Niveau | Sens |
| --- | --- |
| règle | le texte s'applique tel quel une fois copié : rien à écrire, seulement à respecter |
| gabarit | la forme est livrée (plan, tableaux, format d'une entrée) ; le contenu propre au projet reste à écrire dans les blocs « À compléter » |
| règle + gabarit | les deux : des règles à respecter, et des rubriques à remplir |

## 1. Règles permanentes et déroulé d'une session

| Pratique | Dans le template | Niveau |
| --- | --- | --- |
| Un seul fichier de règles permanentes, lu à chaque session ; il renvoie aux documents au lieu de les recopier | `CLAUDE.md` | règle + gabarit |
| Deux sources de vérité nommées en tête : les specs (fonctionnel) et la maquette (interface) | `CLAUDE.md` (en-tête) | règle |
| Démarrage d'une session : lire les règles, puis le haut de l'historique et du TODO ; la tâche est celle du message, sinon la première ligne non cochée | `CLAUDE.md` § Démarrage d'une session | règle |
| Ne lire que les fichiers nécessaires à la tâche ; ne pas parcourir tout le dépôt | `CLAUDE.md` § Démarrage d'une session | règle |
| Une seule tâche à la fois : la terminer, la tester, mettre à jour le suivi | `CLAUDE.md` § Démarrage d'une session | règle |
| Pile imposée, décrite en trois puces, à ne pas remplacer | `CLAUDE.md` § Stack | gabarit |
| Règle métier n°1 écrite en un paragraphe : condition, code de refus, état intermédiaire, fichiers qui la portent et qui la testent, décisions datées | `CLAUDE.md` § Règle métier n°1, `docs/SPECS.md` §1.1 | gabarit |
| Interdictions de modification : pas de refactorisation ni de changement de dépendance hors tâche, pas de fonctionnalité non demandée, pas de données fictives définitives, pas d'abstraction prématurée | `CLAUDE.md` § Modification du code — interdictions | règle |
| Après chaque tâche : tests et revue, maquette à jour, TODO, HISTORY, TOTEST, livraison des fichiers, résumé court | `CLAUDE.md` § Après chaque tâche (résumé) | règle |
| Avant chaque commit : zéro erreur de type, tests verts, revue de code centrée sur les autorisations ; une alerte de sécurité n'est jamais ignorée sans justification écrite | `CLAUDE.md` § Outils de l'agent | règle + gabarit |
| Ne jamais annoncer vert un test qui n'a pas tourné ; dire ce qui a réellement été exécuté | `CLAUDE.md` § Tests obligatoires (« Environnement de l'agent ») | règle |

## 2. Suivi d'avancement (`progress/`)

| Pratique | Dans le template | Niveau |
| --- | --- | --- |
| Les règles de tenue sont à un seul endroit ; les fichiers de suivi ne contiennent que leur titre, une ligne de description et leurs listes | `CLAUDE.md` § Fichiers `progress/` — règles de tenue | règle |
| Syntaxe commune : une ligne par point, `- [ ]` / `- [x]`, titre court, `(AAAA-MM-JJ HH:MM)`, détail après « : » | `CLAUDE.md` § Fichiers `progress/` | règle |
| L'heure est obligatoire partout où il y a une date : heure réelle de l'événement, jamais inventée ; une ligne ancienne sans heure reste telle quelle | `CLAUDE.md` § Fichiers `progress/` | règle |
| Ne pas dupliquer une information entre fichiers : renvoyer | `CLAUDE.md` § Fichiers `progress/` | règle |
| TODO en trois sections dans cet ordre, avec sommaire : À clarifier, À faire, Problèmes connus ; jamais de section « fait » | `CLAUDE.md` § `progress/TODO.md`, `progress/TODO.md` | règle + gabarit |
| À clarifier : toute question que l'agent ne peut pas trancher seul, avec le **choix provisoire** qui évite de bloquer ; une fois tranchée, « Décision validée » dans l'historique et report dans le journal des décisions | `CLAUDE.md` § `progress/TODO.md`, `docs/UI.md` §3 | règle |
| À faire : sous-sections numérotées, demandes du responsable à part avec l'heure de la demande, **critère de validation** sur chaque tâche | `CLAUDE.md` § `progress/TODO.md`, `progress/TODO.md` | règle + gabarit |
| Problèmes connus : problème non résolu dans la foulée, avec son **contournement en vigueur** ; retiré quand il est réglé | `CLAUDE.md` § `progress/TODO.md` | règle |
| HISTORY : une seule liste, la plus récente en haut, format `- [x] Titre (date heure) : fichiers, tests, résultat ; **Chez …** : rappel court` ; ni « phase » ni « prochaine tâche » | `CLAUDE.md` § `progress/HISTORY.md`, `progress/HISTORY.md` | règle + gabarit |
| TOTEST : ce que le responsable doit vérifier, `### Titre (date heure)` puis étapes numérotées (commande exacte, résultat attendu, quoi faire en cas d'échec) ; l'agent n'ajoute qu'en fin, le responsable supprime | `CLAUDE.md` § `progress/TOTEST.md`, `progress/TOTEST.md` | règle + gabarit |
| Repartir de la version actuelle du fichier chez le responsable avant d'y écrire | `CLAUDE.md` § `progress/TOTEST.md` | règle |
| Rapport des tests en erreur : daté, commit et branche, commandes exactes ; par test : fichier, commande pour le rejouer seul, erreur telle quelle, cause, correction attendue ; défauts réels distingués des échecs d'environnement | `progress/TESTS-EN-ERREUR.md`, `docs/TESTING.md` §12 | gabarit |
| Compte rendu d'investigation de performance : verdict en une phrase, méthode, mesures avant / après, pistes écartées avec leur raison | `progress/PERF.md` | gabarit |

## 3. Documentation (forme des documents)

| Pratique | Dans le template | Niveau |
| --- | --- | --- |
| Un document par sujet, avec son rôle et sa source de vérité en première ligne | tous les fichiers de `docs/` | règle |
| Sections numérotées, citées ailleurs sous la forme « document §N » ; on ne renumérote pas | tous les fichiers de `docs/` | règle |
| Ne modifier un document que si la tâche change réellement l'architecture, le schéma ou l'API | `CLAUDE.md` § Fichiers `progress/` | règle |
| README du projet : démarrage en trois commandes, fonctionnalités livrées, structure, table de la documentation, tests, contribution | `README.md` | gabarit |
| Cahier des charges : vision, règle fondamentale, rôles et permissions, fonctionnalités, périmètre par version, définition de « terminé » | `docs/SPECS.md` §1 à §9 | gabarit |
| Décision d'architecture (ADR) : un fichier par décision, titre qui énonce la décision, valeurs exactes, alternatives écartées avec leur raison, conséquences qui nomment les tests | `docs/adr/README.md` §3, `docs/adr/0000-modele.md` | règle + gabarit |
| Un ADR accepté ne s'édite pas : précision en « Addendum du … », changement de cap dans un nouvel ADR | `docs/adr/README.md` §3 et §4 | règle |
| Index des décisions tenu dans le document d'architecture | `docs/ARCHITECTURE.md` §10, `docs/adr/README.md` §1 | gabarit |
| « Limites assumées » en fin de document : ce qui n'est pas couvert est écrit | dernière section des documents de qualité et d'exploitation | règle + gabarit |
| Un état n'est déclaré acquis qu'après vérification ; ce qui reste à faire avant la production est listé | `docs/SECURITY.md` §1 et §12, `docs/DEPLOY.md` §1 | règle + gabarit |

## 4. Docker comme contrainte d'architecture

| Pratique | Dans le template | Niveau |
| --- | --- | --- |
| Tout s'exécute dans Docker Compose ; rien n'est supposé installé sur le poste ; les commandes passent par un conteneur | `CLAUDE.md` § Docker, `docs/DOCKER.md` §1 et §6 | règle |
| Une dépendance de service nouvelle se justifie par les specs et se déclare à trois endroits dans la même tâche : fichiers Compose, `.env.example`, document Docker | `CLAUDE.md` § Docker, `docs/DOCKER.md` §2 et §5 | règle |
| Variables d'environnement validées par un schéma au démarrage ; l'application refuse de démarrer s'il en manque une | `CLAUDE.md` § Docker, `docs/DOCKER.md` §5 | règle + gabarit |
| Aucun secret dans le code, les images, les fichiers Compose ou Git | `CLAUDE.md` § Docker, `docs/SECRETS.md` §1 | règle |
| Le conteneur n'est pas un stockage : fichiers, travaux et données vivent dans des services dédiés | `CLAUDE.md` § Docker, `docs/DOCKER.md` §4 | règle |
| Démarrage asynchrone toléré (reconnexion avec attente croissante) et route de santé par service, lue par les contrôles de santé | `CLAUDE.md` § Docker, `docs/DOCKER.md` §9 | règle + gabarit |
| Chaque service est justifié ; réseaux et volumes décrits ; images de production distinctes du développement | `docs/DOCKER.md` §2, §3, §4, §7, §8 | gabarit |
| Services de test séparés, avec leur propre base | `docs/DOCKER.md` §10, `docs/TESTING.md` §9 | règle + gabarit |
| Aide-mémoire des commandes : lancer, tester, diagnostiquer | `docs/COMMANDES.md` §1 à §3 | gabarit |

## 5. Architecture et code

| Pratique | Dans le template | Niveau |
| --- | --- | --- |
| API en couches `routes → controllers → services → repositories`, préfixe versionné | `CLAUDE.md` § Architecture & conventions, `docs/ARCHITECTURE.md` §2 | règle |
| Toutes les entrées validées par des schémas partagés entre l'API et le front | `CLAUDE.md` § Architecture & conventions, `docs/API.md` §1 | règle |
| Format d'erreur unique `{ code, message, details? }` et table des codes d'erreur | `CLAUDE.md` § Architecture & conventions, `docs/API.md` §1 et §2 | règle + gabarit |
| Jamais d'entité de la base exposée brute : objets de transfert | `CLAUDE.md` § Architecture & conventions, `docs/API.md` §1 | règle |
| Chaque route documentée avec ses règles d'accès, dans l'ordre où elles sont vérifiées | `docs/API.md` §5 | gabarit |
| Contrat d'API contrôlé ; un changement incompatible suit une règle écrite | `docs/API.md` §6 et §7, `docs/TESTING.md` §7 | règle + gabarit |
| Nommage : code en anglais, libellés dans la langue de l'interface, énumérations en majuscules | `CLAUDE.md` § Architecture & conventions | règle + gabarit |
| États chargement / vide / erreur prévus partout ; mobile d'abord | `CLAUDE.md` § Architecture & conventions, `docs/UI.md` §1.5 | règle |
| Composants partagés à un seul endroit ; code simple, réutiliser l'existant | `CLAUDE.md` § Architecture & conventions et § Modification du code | règle |
| Duplication et code mort mesurés ; doublons acceptés écrits avec leur raison | `docs/DOUBLONS.md` §2 à §5 | règle + gabarit |

## 6. Sécurité

| Pratique | Dans le template | Niveau |
| --- | --- | --- |
| Toute autorisation vérifiée côté serveur (propriétaire, rôle, statut, participant) ; l'interface ne fait que refléter | `CLAUDE.md` § Sécurité, `docs/SECURITY.md` §8 | règle |
| Liste écrite des données jamais exposées par l'API | `CLAUDE.md` § Sécurité, `docs/SECURITY.md` §9 | règle + gabarit |
| Fichiers envoyés : type réel, taille maximale, ré-encodage, métadonnées supprimées | `CLAUDE.md` § Sécurité, `docs/SECURITY.md` §7 | règle |
| Entrées validées côté front **et** côté serveur ; limitation de débit sur l'authentification et les envois | `CLAUDE.md` § Sécurité, `docs/SECURITY.md` §2 et §7 | règle |
| Revue de sécurité tenue par thème (sessions, journaux, en-têtes, CORS, secrets, entrées, autorisations, dépendances, conteneurs), chaque point avec son état | `docs/SECURITY.md` §1 à §11 | gabarit |
| Analyse automatique à chaque poussée (dépendances, secrets, analyse statique, configuration, images), chaque contrôle avec son seuil bloquant et ses exceptions justifiées | `docs/SECURITY.md` §13 | règle + gabarit |
| Test d'intrusion interne selon OWASP ASVS niveau 2 ; chaque règle d'autorisation nouvelle ajoute un cas d'attaquant | `CLAUDE.md` § Tests obligatoires, `docs/SECURITY.md` §14, `docs/TESTING.md` §6 | règle + gabarit |
| Secrets : inventaire, coffre par environnement, rotation avec période de recouvrement (ancienne valeur acceptée un temps), arrivée et départ d'une personne | `docs/SECRETS.md` §2, §4, §5, §6 | règle + gabarit |
| Données personnelles : registre des traitements, droits des personnes, durées de conservation, violation de données, sous-traitants | `docs/RGPD.md` §1 à §10 | gabarit |

## 7. Tests

| Pratique | Dans le template | Niveau |
| --- | --- | --- |
| Après chaque modification : tests pertinents, vérification des types, lint ; ne corriger que ce qui concerne la tâche ; annoncer le résultat | `CLAUDE.md` § Tests obligatoires | règle |
| Toute règle d'autorisation nouvelle ou modifiée a un test | `CLAUDE.md` § Tests obligatoires | règle |
| Campagne complète : **toutes** les suites, réponse en tableau (commande, réussis, échoués, ignorés, durée, verdict), total, analyse de chaque échec | `CLAUDE.md` § Tests obligatoires, `docs/TESTING.md` §11 | règle |
| Une suite impossible à lancer figure « Non exécutée » avec sa raison, jamais omise ; une suite nouvelle rejoint la liste | `CLAUDE.md` § Tests obligatoires, `docs/TESTING.md` §11 | règle |
| Liste des suites avec leur commande exacte | `CLAUDE.md` § Tests obligatoires (tableau), `docs/TESTING.md` §1 | gabarit |
| Seuils de couverture par palier ; on les relève, on ne les baisse jamais pour faire passer la CI | `CLAUDE.md` § Tests obligatoires, `docs/TESTING.md` §4 | règle + gabarit |
| Tests de mutation : la couverture dit ce qui est exécuté, la mutation dit ce qui est vérifié | `docs/TESTING.md` §3 et §5 | règle + gabarit |
| Garde-fou de la base de test : la suite refuse de tourner si la base visée ne se termine pas par `_test` | `docs/TESTING.md` §9 | règle |
| Règles contre l'instabilité (ne rien modifier pendant le bout en bout, horloge figée, comptes uniques par test, nettoyage) ; un test instable n'est ni relancé jusqu'au vert ni désactivé en silence | `docs/TESTING.md` §10 | règle |
| Budgets de performance par route, calibrés sur une mesure réelle (+8 % la première fois, +3 % ensuite), resserrés après chaque gain, jamais relevés pour faire passer la CI | `docs/PERF-BUDGETS.md` §2 à §5 | règle + gabarit |
| Tirs de charge : profils, budgets, lecture d'un résultat, nettoyage | `docs/LOAD-TESTS.md` §3 à §7 | règle + gabarit |
| Conventions de nommage et d'emplacement des tests ; les scripts ont leurs tests | `docs/TESTING.md` §2 et §8 | gabarit |

## 8. Recette utilisateur

| Pratique | Dans le template | Niveau |
| --- | --- | --- |
| Sur demande : tests dans un navigateur sur le site réel, livrés en rapport PDF | `CLAUDE.md` § Rapport PDF d'expérience utilisateur, `docs/RECETTE.md` §1 à §4 | règle |
| Comptes de démonstration uniquement ; données créées préfixées « TEST-UAT » ; rien de supprimé définitivement sans accord | `CLAUDE.md` § Rapport PDF, `docs/RECETTE.md` §2 | règle + gabarit |
| Scénarios par rôle, réussites **et** échecs attendus (mauvais mot de passe, page protégée sans session, soumission à vide, règle n°1 par appel direct, ressource d'un autre) | `CLAUDE.md` § Rapport PDF, `docs/RECETTE.md` §3.1 | règle + gabarit |
| Catalogue : chaque campagne rejoue les tests déjà exécutés et met à jour le dernier résultat, sans qu'on le demande | `CLAUDE.md` § Rapport PDF, `docs/RECETTE.md` §5 | règle + gabarit |
| Statuts Réussi / Partiel / Échec / Non testé, consignés au fil de l'eau ; « Non testé » porte sa raison | `CLAUDE.md` § Rapport PDF, `docs/RECETTE.md` §3.3 | règle |
| Structure imposée du PDF (couverture, compte rendu, une partie par surface, une page par test, anomalies, annexes) et vérification du rendu avant livraison | `CLAUDE.md` § Rapport PDF, `docs/RECETTE.md` §4.1 et §4.2 | règle |
| Chaque test en Échec ou Partiel devient une tâche du TODO ; pas de correction dans la foulée | `CLAUDE.md` § Rapport PDF, `docs/RECETTE.md` §4.3 | règle |

## 9. Base de données

| Pratique | Dans le template | Niveau |
| --- | --- | --- |
| Schéma documenté : conventions, énumérations, entités, relations | `docs/DATABASE.md` §1 à §4 | gabarit |
| Règles métier portées par la base ou le service, chacune avec l'endroit où elle est appliquée | `docs/DATABASE.md` §5 | gabarit |
| Données sensibles et durées de conservation | `docs/DATABASE.md` §6, `docs/RGPD.md` §5 | gabarit |
| Migrations en deux temps (« expand / contract ») : chaque migration reste compatible avec le code déjà déployé | `docs/DATABASE.md` §7, `docs/DEPLOY.md` §5 | règle |
| Décisions de schéma validées et datées | `docs/DATABASE.md` §8 | gabarit |

## 10. Interface, accessibilité, référencement

| Pratique | Dans le template | Niveau |
| --- | --- | --- |
| La maquette est la source de vérité de l'interface ; toute modification d'interface y est reportée dans la même tâche | `CLAUDE.md` § Outils de l'agent, `docs/UI.md` | règle |
| Jetons de la maquette conservés (couleurs, communs aux thèmes, mouvement) ; une modification de jetons est reportée dans le document | `docs/UI.md` §1.1 à §1.3, `docs/design/design-system.md` §2 et §3 | règle + gabarit |
| Correspondance des pages : chaque page de la maquette et sa route | `docs/UI.md` §2 | gabarit |
| Écarts maquette ↔ specs classés en trois listes ; chaque écart devient une question | `docs/UI.md` §3 | règle + gabarit |
| Journal des décisions validées, daté, en ajout seul ; une décision remplacée reste visible, barrée | `docs/UI.md` §3 (« Journal des décisions ») | règle + gabarit |
| Accessibilité : cible WCAG 2.1 AA, règles de conception, contrôles automatiques, revue manuelle par thématique (grille RGAA), taux de conformité | `docs/ACCESSIBILITY.md` §1 à §8 | règle + gabarit |
| Référencement : fichiers lus par les moteurs, règles d'indexation, langues, vérification | `docs/SEO.md` §1 à §4 | gabarit |

## 11. Exploitation

| Pratique | Dans le template | Niveau |
| --- | --- | --- |
| Déploiement par version identifiée, avec retour arrière décrit et testé | `docs/DEPLOY.md` §3, §4, §6 | règle + gabarit |
| Sauvegardes chiffrées avec fréquence et rétention écrites, manifeste de chaque sauvegarde | `docs/BACKUP.md` §2 à §4 | règle + gabarit |
| Une sauvegarde silencieuse est une alerte (battement de cœur) | `docs/BACKUP.md` §5, `docs/OBSERVABILITY.md` §4 | règle |
| Restauration réellement testée et chronométrée ; RPO et RTO mesurés, pas supposés | `docs/BACKUP.md` §6 à §8 | règle + gabarit |
| Journaux structurés sans donnée personnelle ni secret ; métriques, alertes, suivi d'erreurs | `docs/OBSERVABILITY.md` §2 à §5, `docs/SECURITY.md` §3 | règle + gabarit |
| Haute disponibilité : quand l'activer, ce qu'elle protège et ne protège pas | `docs/HA.md` §1 à §4 | gabarit |
| Reprise après sinistre : rôles et contacts, kit de reprise hors du serveur, niveaux de gravité, exercice trimestriel avec registre | `docs/DISASTER-RECOVERY.md` §3, §4, §5, §8 | règle + gabarit |
| Post-mortem sans blâme, écrit hors du dépôt si son contenu est sensible : résumé, impact, chronologie, cause, ce qui a marché, ce qui a manqué, actions | `docs/DISASTER-RECOVERY.md` §10 | gabarit |
| Procédures d'incident (runbooks) : Constater → Agir → Vérifier ; registre d'incident horodaté et sans secret ; une procédure fausse est corrigée dans la semaine | `docs/runbooks/README.md` §2 et §3, `docs/runbooks/0000-modele.md` | règle + gabarit |
| Procédures écrites pour la panne d'une dépendance, la restauration et la rotation d'un secret | les trois fichiers du même nom dans `docs/runbooks/` | gabarit |

## 12. Git, revue, livraison

| Pratique | Dans le template | Niveau |
| --- | --- | --- |
| Conventional Commits ; une tâche = une branche = des commits petits | `CLAUDE.md` § Git | règle |
| Ne jamais committer le fichier d'environnement, des fichiers envoyés ou des secrets | `CLAUDE.md` § Git | règle |
| Intégration continue : ce qu'elle contrôle est décrit dans les documents, pas seulement dans sa configuration | `docs/DOCKER.md` §11, `docs/SECURITY.md` §13, `docs/ARCHITECTURE.md` §9 | gabarit |
| Travail hors de la machine du responsable : livrer **tous** les fichiers modifiés, puis résumé court de ce qui a été fait, testé, et de ce qui reste à vérifier | `CLAUDE.md` § Après chaque tâche (résumé) | règle |

## 13. Conventions propres au template

Ces conventions rendent les pratiques réutilisables d'un projet à l'autre.

| Convention | Où | Pourquoi |
| --- | --- | --- |
| Huit jetons `{{…}}` remplacés une fois à la mise en place | mode d'emploi §2 | séparer ce qui est commun de ce qui est propre au projet (nom, responsable, fuseau, langue) |
| Blocs `> **À compléter** : …` | tous les fichiers de `projet/` | dire quoi écrire et sous quelle forme, sans rien affirmer sur le projet |
| Valeurs entre chevrons `` `<…>` `` | tableaux et commandes | montrer la forme d'une ligne sans imposer un outil |
| Cinq couches d'adoption et la règle « ne jamais écraser » | mode d'emploi §3 | appliquer le template à un projet existant, par étapes |
| Sections numérotées dans tous les documents | `projet/docs/` | les renvois « §N » restent stables d'un document à l'autre |
| Un modèle pour chaque famille de documents répétés | `docs/adr/0000-modele.md`, `docs/runbooks/0000-modele.md` | une décision ou une procédure nouvelle part toujours de la même forme |
| Tâches de mise en place déjà inscrites | `progress/TODO.md`, `progress/TOTEST.md` | un projet neuf sait par où commencer |
| Règles écrites pour « l'agent », sans nommer d'outil | tous les fichiers de `projet/` | elles valent pour n'importe quel agent d'IA ; seul le nom du fichier `CLAUDE.md` suit la convention de l'outil qui le charge (mode d'emploi §4) |

## 14. Ce que le template ne contient pas

| Élément | Pourquoi | Ce que fait le projet |
| --- | --- | --- |
| Scripts, code, tests, fichiers Compose, configuration de l'intégration continue | le template ne contient que du Markdown et ne dépend d'aucune pile | il outille les règles avec ses propres outils |
| Noms d'outils, commandes exactes, chemins de fichiers de code | ils dépendent de la pile | il remplace les valeurs entre chevrons |
| Nom d'application, de personne ou d'organisation | le template est générique | il remplace les jetons (mode d'emploi §2) |
| Contenu propre au projet : règle métier n°1, specs, schéma, routes, mesures, décisions | il n'existe pas avant le projet | il remplit les blocs « À compléter » |
| La maquette `docs/maquette.html` | ce n'est pas du Markdown | il la fournit (mode d'emploi §6) |
| Documents propres à un domaine (facturation, obligations légales d'un secteur, etc.) | leur plan dépend du domaine | il les ajoute sous `docs/` en suivant les conventions du mode d'emploi §5 |

## 15. État des vérifications

Ce template ne s'exécute pas : il n'y a rien à lancer. Ce qui a été contrôlé le 2026-12-07 porte sur la forme.

| Contrôle | Résultat |
| --- | --- |
| Le dossier ne contient que du Markdown | 39 fichiers `.md`, aucun autre fichier |
| Renvois entre les 37 fichiers de `projet/` (chemins `docs/…` et `progress/…`, numéros « §N », sections nommées de `CLAUDE.md`) | 160 renvois numérotés et 11 renvois nommés contrôlés : tous désignent un fichier et une section qui existent ; aucun chemin de code cité |
| Renvois de cet inventaire vers `projet/` | tous les chemins et tous les numéros de section cités existent |
| Fichiers cités mais non fournis | `docs/maquette.html` et `.env.example`, que le projet apporte (mode d'emploi §6) |
| Jetons | seuls les huit jetons du mode d'emploi §2 sont utilisés |
| Essai « créer un projet » sur une copie hors du template | après remplacement des huit jetons, il n'en reste aucun |
| Termes propres à une pile dans `projet/` | aucun nom d'outil ni chemin de code ; une recommandation d'algorithme de hachage est conservée dans `docs/SECURITY.md` §2 |
| Noms d'application, de personne ou d'organisation | aucun dans les 39 fichiers ; le seul nom lié à un outil d'IA est celui du fichier `CLAUDE.md` |
| Blocs « À compléter » | 111, dans 30 fichiers de `projet/` : c'est le travail de rédaction qui reste au projet |

Non vérifié :

- Le template n'a pas encore été appliqué à un vrai projet.
- Les contrôles ci-dessus ont été faits avec des outils extérieurs au template ; il n'en embarque aucun (le mode
  d'emploi §7 dit quoi revérifier à la main après une modification).
