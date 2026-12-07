# Commandes — {{PROJECT_NAME}} (dev local et tests)

Rôle : aide-mémoire des commandes courantes, à copier telles quelles. Sources de vérité : `docs/DOCKER.md` (services,
variables), `docs/TESTING.md` (suites, seuils). Une commande nouvelle ou modifiée est reportée ici dans la même tâche.

Tout tourne dans Docker Compose, depuis la racine du dépôt. L'hôte n'a besoin que de Docker et de Git.

## 1. Lancer en local

```bash
cp .env.example .env                 # première fois, puis remplacer TOUTES les valeurs d'exemple
docker compose up -d                 # construit les images, installe les dépendances, migre, démarre la pile
docker compose ps                    # état et contrôles de santé ; attendre que le proxy soit sain
docker compose logs -f <service>     # journaux d'un service
```

Variables de `.env` qui pilotent le poste de développement :

| Variable | Valeur de développement | Effet |
| --- | --- | --- |
| `<VARIABLE>` | `<valeur>` | `<données de démonstration, documentation de l'API, port publié, préfixe des conteneurs>` |

Adresses une fois la pile saine :

| Service | URL |
| --- | --- |
| Site | `<adresse locale>` |
| API | `<adresse locale + préfixe>` |
| Santé de l'API | `<route de santé>` |

```bash
docker compose restart <service>                # après un changement des schémas partagés ou des dépendances
docker compose up -d --build                    # après un changement de Dockerfile ou du fichier de verrouillage
docker compose run --rm <service> <commande>    # nouvelle migration (ajouter l'en-tête de phase, docs/DATABASE.md §7)
docker compose exec <service> <commande>        # ajouter une dépendance : toujours dans le conteneur
docker compose exec <service> sh                # shell dans un conteneur
docker compose down                             # arrêt, données conservées
docker compose down -v                          # TOUT effacer (base comprise)
```

> **À compléter** : les variables, les adresses et les commandes exactes du projet.

## 2. Lancer les tests

Une sous-section par famille de suites, dans l'ordre de `docs/TESTING.md` §1 ; pour chacune : la commande de la suite
entière, celle d'un seul fichier ou dossier, et ce qu'il faut avoir démarré avant.

```bash
<commande>      # campagne complète : toutes les suites, puis le tableau de résultat
<commande>      # tests unitaires et d'intégration (base de test créée et migrée, docs/TESTING.md §9)
<commande>      # un seul paquet, un seul dossier
<commande>      # couverture, seuils par fichier
<commande>      # pen-tests d'API
<commande>      # mutation
<commande>      # types, lint, format
<commande>      # contrat d'API, audit des dépendances, code mort, duplication, variables d'env, migrations
<commande>      # bout en bout (pile démarrée et saine ; ne modifier aucun fichier pendant la campagne)
<commande>      # visuels ; régénérer les images de référence, puis les relire
<commande>      # performance, charge (tir court, local)
```

> **À compléter** : remplacer chaque ligne par la commande exacte ; les mêmes commandes figurent au tableau des suites
> de `CLAUDE.md` § Tests obligatoires.

## 3. Diagnostic rapide

```bash
docker compose ps                        # un service en mauvaise santé ou arrêté ?
curl -s <route de santé>                 # état de chaque dépendance ; 503 si un contrôle échoue
docker compose logs --since 10m proxy    # 502 ou page blanche
docker compose logs <service>            # variable d'environnement manquante, erreur au démarrage, migration en échec
```

| Symptôme | Cause probable et action |
| --- | --- |
| L'application ne démarre pas, message sur une variable | variable absente ou invalide : comparer `.env` à `.env.example` |
| `502` sur le site | un service redémarre ou recompile : `docker compose ps`, puis les journaux |
| Port déjà utilisé au démarrage | changer la variable du port dans `.env` |
| Tests refusés : « pas une base de test » | tests lancés hors du service de test (`docs/TESTING.md` §9) |
| `429` à la connexion pendant des essais répétés | limite de débit de la connexion : attendre la fin de la fenêtre |
| Tests de bout en bout en échec après un changement de contrat | redémarrer les services qui chargent les schémas, puis relancer |

> **À compléter** : les commandes propres au projet (tâches de fond, réindexation, import de données) et les symptômes
> rencontrés, au fil de l'eau.
