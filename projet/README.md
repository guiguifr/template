# {{PROJECT_NAME}}

{{PROJECT_DESCRIPTION}}

> **À compléter** : deux ou trois phrases — à qui sert le projet, ce qu'il fait, ce qu'il ne fait pas — puis l'**état**
> de la livraison en cours (version, ce qui est vérifié, ce qui ne l'est pas). Le détail fonctionnel vit dans
> `docs/SPECS.md`, pas ici.

## 1. Démarrage

Seuls Docker et Git sont nécessaires sur le poste : tout le reste tourne dans les conteneurs.

```bash
cp .env.example .env        # puis remplacer chaque valeur d'exemple
docker compose up -d        # construit, installe, migre, démarre
docker compose ps           # attendre que tous les services soient sains
```

> **À compléter** : l'adresse du site une fois la pile démarrée et les comptes de démonstration. Commandes courantes et
> diagnostic : `docs/COMMANDES.md`.

## 2. Fonctionnalités livrées

> **À compléter** : une puce par domaine fonctionnel livré, tenue à jour à chaque livraison.

## 3. Structure

> **À compléter** : l'arborescence commentée (une ligne par dossier) et la pile en une phrase ; le détail est dans
> `docs/ARCHITECTURE.md` §1.

## 4. Documentation

| Document | Contenu |
| --- | --- |
| `CLAUDE.md` | Règles permanentes pour toute contribution, humaine ou agent (à lire en premier) |
| `progress/TODO.md` | Questions ouvertes, tâches à faire, problèmes connus |
| `progress/HISTORY.md` | Actions réalisées, de la plus récente à la plus ancienne |
| `progress/TOTEST.md` | Ce que {{OWNER}} doit vérifier de son côté |
| `docs/SPECS.md` | Cahier des charges : vision, rôles, fonctionnalités, périmètre |
| `docs/maquette.html`, `docs/UI.md` | Maquette (source de vérité de l'interface), jetons, pages, décisions validées (§3) |
| `docs/design/design-system.md` | Familles de jetons et règles d'usage |
| `docs/ARCHITECTURE.md` | Vue d'ensemble, couches, environnements, index des décisions |
| `docs/API.md` | Contrat de l'API : routes, codes d'erreur, compatibilité |
| `docs/DATABASE.md` | Schéma, règles portées par la base, stratégie de migration |
| `docs/DOCKER.md`, `docs/COMMANDES.md` | Conteneurs, variables d'environnement, commandes, diagnostic |
| `docs/TESTING.md` | Suites, seuils, pen-tests, campagne complète |
| `docs/RECETTE.md` | Recette utilisateur : procédure, rapport PDF, catalogue des tests |
| `docs/SECURITY.md`, `docs/SECRETS.md`, `docs/RGPD.md` | Revue de sécurité, gestion des secrets, données personnelles |
| `docs/ACCESSIBILITY.md`, `docs/SEO.md` | Accessibilité (règles, audit), fichiers lus par les moteurs de recherche |
| `docs/PERF-BUDGETS.md`, `docs/LOAD-TESTS.md`, `docs/DOUBLONS.md` | Budgets de performance, tirs de charge, duplication et code mort |
| `docs/DEPLOY.md`, `docs/BACKUP.md`, `docs/OBSERVABILITY.md`, `docs/HA.md` | Déploiement et retour arrière, sauvegardes, journaux et alertes, haute disponibilité |
| `docs/DISASTER-RECOVERY.md`, `docs/runbooks/README.md` | Reprise après sinistre, procédures d'incident |
| `docs/adr/README.md` | Décisions d'architecture |

## 5. Tests et qualité

La campagne complète lance toutes les suites et se conclut par un tableau (une ligne par suite) ; une suite impossible
à lancer y figure « Non exécutée » avec sa raison, jamais omise ni annoncée verte. Commandes : `docs/COMMANDES.md` §2 ;
suites et seuils : `docs/TESTING.md`.

## 6. Environnements

> **À compléter** : les environnements (poste local, serveurs), leur adresse et leur fichier d'environnement ; la
> personne à prévenir en cas d'incident (`docs/DISASTER-RECOVERY.md` §3).

## 7. Contribuer

Une tâche = une ligne de `progress/TODO.md`, terminée, testée et consignée (`CLAUDE.md`, « Après chaque tâche »).
Conventional Commits, une branche par tâche. Toute question fonctionnelle non tranchée va dans « À clarifier », en tête
de `progress/TODO.md`.

## 8. Licence

> **À compléter** : la licence du projet.
