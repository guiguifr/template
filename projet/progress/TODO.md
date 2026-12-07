# TODO — {{PROJECT_NAME}}

Règles : `CLAUDE.md` § « Fichiers progress/ ».

**Sommaire** : [À clarifier](#à-clarifier) · [À faire](#à-faire) · [Problèmes connus](#problèmes-connus)

## À clarifier

Questions pour {{OWNER}}, la plus ancienne en haut.

- [ ] Documents sans objet pour ce projet ({{INIT_DATETIME}}) : le template fournit tous les documents de `docs/` ; certains peuvent ne pas concerner le projet (`docs/SEO.md` sans site public, `docs/HA.md`, `docs/LOAD-TESTS.md`). Choix provisoire : les garder tous et les compléter au fil des tâches ; à confirmer, ou lister ceux à supprimer.

## À faire

### 1. Mise en place de la méthode

- [ ] Compléter les règles permanentes ({{INIT_DATETIME}}) : dans `CLAUDE.md`, la pile (§ Stack), la règle métier n°1, le tableau des suites de tests avec leurs commandes exactes, les plugins ; critère : plus aucun bloc « À compléter » ni valeur entre chevrons dans `CLAUDE.md`.
- [ ] Écrire le cahier des charges ({{INIT_DATETIME}}) : `docs/SPECS.md` (vision, règle métier n°1, rôles et permissions, fonctionnalités, périmètre V1 / V2) ; critère : plus aucun « À compléter » dans le fichier, chaque fonctionnalité a ses critères d'acceptation.
- [ ] Fournir la maquette ({{INIT_DATETIME}}) : `docs/maquette.html` (un seul fichier HTML), puis reporter les jetons et les écrans dans `docs/UI.md` §1 et §2 ; critère : chaque écran des specs a sa sous-section, le classement des écarts de `docs/UI.md` §3 est fait.
- [ ] Décrire l'exécution ({{INIT_DATETIME}}) : `docs/DOCKER.md` (services, réseaux, volumes, variables) et `docs/COMMANDES.md` ; critère : chaque clé de `.env.example` a sa ligne dans `docs/DOCKER.md` §5, chaque commande de `docs/COMMANDES.md` a été lancée une fois.
- [ ] Décrire l'architecture, l'API et la base ({{INIT_DATETIME}}) : `docs/ARCHITECTURE.md`, `docs/API.md`, `docs/DATABASE.md` ; critère : chaque route et chaque entité existantes y figurent, plus aucun « À compléter » dans ces trois fichiers.
- [ ] Mettre en place les suites de tests ({{INIT_DATETIME}}) : familles de `docs/TESTING.md` §1, seuils de couverture, garde-fou de la base de test ; critère : première campagne complète, tableau de résultat consigné dans `progress/HISTORY.md`, aucune suite « Non exécutée » sans raison.
- [ ] Première revue de sécurité ({{INIT_DATETIME}}) : colonne « État » de `docs/SECURITY.md`, liste de contrôle du test d'intrusion (§14) ; critère : chaque ligne a un état et, selon le cas, un test ou une tâche.
- [ ] Première campagne de recette ({{INIT_DATETIME}}) : comptes de démonstration et catalogue de `docs/RECETTE.md` §2 et §5 ; critère : rapport PDF livré, tâches de correction créées.
- [ ] Compléter les documents d'exploitation avant toute mise en production ({{INIT_DATETIME}}) : `docs/DEPLOY.md`, `docs/BACKUP.md`, `docs/DISASTER-RECOVERY.md`, `docs/OBSERVABILITY.md`, `docs/SECRETS.md`, `docs/RGPD.md` ; critère : plus aucun « À compléter » dans ces fichiers, premier exercice de restauration consigné dans `docs/DISASTER-RECOVERY.md` §8.

## Problèmes connus

Le plus ancien en haut ; contournement en vigueur indiqué.
