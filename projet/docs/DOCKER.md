# Docker — exécution, services et variables de {{PROJECT_NAME}}

Rôle : référence unique de l'exécution. **Docker est le seul mode d'exécution** : rien ne s'installe sur l'hôte hormis
Docker et Git. Sources de vérité : les fichiers Compose, `.env.example` et le schéma de validation de l'environnement ;
ce document en donne l'intention et les règles. Aide-mémoire du quotidien : `docs/COMMANDES.md`.

## 1. Architecture des conteneurs

> **À compléter** : le schéma de la pile (qui appelle qui, par quel port), les réseaux et leurs membres, les services
> lancés une seule fois (migration, tests). Garder la forme ci-dessous.

```
hôte ── 127.0.0.1:<port> ──► proxy
                               ├── /           ──► <front>  (:<port interne>)
                               └── /<api>      ──► <api>    (:<port interne>)
                                                     ├──► <base de données>
                                                     └──► <cache>

réseau front : <membres>
réseau data  : <membres>            (interne : aucune sortie vers Internet)
one-shot     : <migration> (à chaque démarrage) · <services de test> (profils, jamais lancés par `up`)
```

Le navigateur n'a qu'une origine : il appelle l'API en relatif à travers le proxy ; le rendu serveur passe par une
adresse interne.

| Fichier | Rôle |
| --- | --- |
| fichier Compose de base | commun à tous les environnements : images, environnement, réseaux, volumes, healthchecks |
| surcharge de développement | chargée automatiquement : sources montées, ports sur `127.0.0.1`, services de test à profil |
| fichier Compose d'un serveur | redémarrage automatique, limites mémoire, aucune source montée, ports 80/443 sur le proxy |
| fichier Compose des secrets | secrets montés en fichiers (`docs/SECRETS.md` §4) |
| Dockerfiles | images multi-étapes : une cible de développement et une cible de production (§8) |
| `.env.example` | gabarit des variables (§5), copié en `.env` (ignoré par Git) |

Sur un serveur, la sélection des fichiers Compose se fait dans le fichier d'environnement (`COMPOSE_FILE`,
`COMPOSE_PROJECT_NAME={{PROJECT_SLUG}}-<env>`), passé explicitement par `--env-file`.

## 2. Services et justification

Un service n'entre dans la pile que si les specs le demandent (`docs/SPECS.md`) ; chaque image est épinglée.

| Service | Image épinglée | Pourquoi | Réseaux | Persistance |
| --- | --- | --- | --- | --- |
| `<service>` | `<image:version>` | `<besoin des specs auquel il répond>` | `<réseaux>` | `<volume ou « aucune »>` |

> **À compléter** : une ligne par service, puis la liste des services **écartés volontairement** (à ajouter le jour
> où les specs le demandent, selon la règle des trois endroits du §5).

## 3. Réseaux

- Un réseau de façade (proxy, front, API) et un réseau de données déclaré interne : aucune sortie vers Internet, aucun
  accès depuis le front ou le proxy. Seul le proxy publie un port sur l'hôte.
- Les services se parlent toujours par **nom de service et port standard**, jamais par `localhost` ni par un port de
  l'hôte.
- Un nouveau service rejoint le réseau le plus fermé qui lui suffit ; la liste des membres (§1) est mise à jour dans la
  même tâche.
- Les tests de bout en bout joignent le site par la même origine que le navigateur d'un utilisateur : c'est celle
  qu'attendent le contrôle d'origine, CORS et les cookies.

## 4. Volumes

| Volume | Contenu | Perdu si… |
| --- | --- | --- |
| `<volume de la base>` | données | `docker compose down -v` : **irrécupérable** sans sauvegarde (`docs/BACKUP.md`) |
| `<volumes de dépendances>` | dépendances installées dans les conteneurs de développement | `down -v` : réinstallées au démarrage suivant |

- `docker compose down` conserve les volumes nommés ; `down -v` les détruit tous.
- Les volumes sont préfixés par `COMPOSE_PROJECT_NAME` : deux environnements sur la même machine ne se marchent pas
  dessus.
- **Le conteneur n'est pas un stockage** : données → base, travaux et compteurs → file ou cache, fichiers envoyés →
  stockage objet. Rien d'utile ne s'écrit dans le système de fichiers d'un conteneur applicatif.

## 5. Variables d'environnement

Un fichier par environnement : `.env` en local (copie de `.env.example`, ignoré par Git), un fichier par serveur.

Un tableau par famille (Compose, application, secrets applicatifs, base et cache, données de démonstration et limites),
toujours avec ces colonnes :

| Variable | Rôle | Valeur de développement | Production |
| --- | --- | --- | --- |
| `<VARIABLE>` | `<à quoi elle sert>` | `<valeur>` | `<valeur ou « secret généré »>` |

Les variables **fournies par Compose** (adresse de la base assemblée, noms de service, ports internes) n'ont pas de
ligne dans `.env.example` : leur valeur découle de la pile et non du poste. Elles ont leur propre tableau (variable,
fichier qui la fixe, valeur).

> **À compléter** : les tableaux de variables du projet. Chaque clé de `.env.example` a une ligne ici.

### Règles

1. **Règle des trois endroits** : un nouveau service, port, volume ou une nouvelle variable se déclare dans les
   fichiers Compose **et** `.env.example` **et** ce document, dans la même tâche.
2. Toute variable passe par le schéma de validation chargé au démarrage : l'application **refuse de démarrer** si une
   variable manque ou est invalide, et l'erreur se lit dans ses journaux.
3. Aucun secret dans le code, les Dockerfiles, les fichiers Compose ou Git. Rien de sensible dans une variable exposée
   au navigateur ; le conteneur du front ne reçoit aucun secret.
4. **Pas de commentaire en fin de ligne** dans un fichier `.env` (`CLE=valeur  # …`) : Compose prend le commentaire
   pour la valeur. Les commentaires vont au-dessus de la variable.
5. Une valeur d'exemple (`change-me`) est un gabarit : elle est remplacée en local et **refusée au déploiement**
   (`docs/DEPLOY.md` §4).
6. Une variable facultative reste vide (« vide = désactivé ») ; le schéma traite la chaîne vide comme absente.
7. Une valeur figée à la construction d'une image (adresse publique compilée dans le front, par exemple) impose **une
   image par environnement**.

Contrôle de cohérence, à automatiser en CI : chaque variable interpolée par Compose est déclarée dans `.env.example` ;
chaque clé du schéma figure dans `.env.example` ou est fournie par Compose ; chaque clé de `.env.example` est
documentée ici et utilisée quelque part.

## 6. Commandes

> **À compléter** : les commandes exactes du projet, sous cette forme (une ligne, un commentaire).

```bash
cp .env.example .env                 # première fois, puis remplacer TOUTES les valeurs d'exemple
docker compose up -d                 # construire, installer, migrer, démarrer
docker compose ps                    # état et healthchecks
docker compose logs -f <service>     # journaux
docker compose restart <service>     # après un changement des schémas partagés ou des dépendances
docker compose up -d --build         # après un changement de Dockerfile ou du fichier de verrouillage
docker compose down                  # arrêt, données conservées
docker compose down -v               # TOUT effacer (base comprise)
```

Tests et contrôles : `docs/COMMANDES.md` et `docs/TESTING.md`.

## 7. Environnement de développement

- La surcharge de développement monte les sources et relance les serveurs à chaud ; les images de développement ne
  contiennent pas le code.
- **Ne jamais supposer le langage, la base ou le cache installés sur l'hôte** : tests, migrations et ajouts de
  dépendances passent par `docker compose run --rm <service> …` ou `docker compose exec <service> …`.
- Une dépendance s'ajoute **dans le conteneur** : une installation depuis l'hôte désynchronise le fichier de
  verrouillage.
- Les ports de développement ne sont publiés que sur `127.0.0.1`. Port occupé : changer la variable du port dans
  `.env`, rien d'autre.
- Les fichiers exécutés dans un conteneur gardent des fins de ligne LF, quel que soit le système du poste.
- Les comptes de démonstration ne servent qu'au développement et à la recette : jamais de données fictives comme
  solution définitive.

## 8. Images de production

- **Multi-étapes** : une cible de développement (outils, sources montées) et une cible de production qui ne contient
  que le résultat de la construction et les dépendances de production, sans outil de build.
- La cible de production tourne sous un **utilisateur non root**, déclare un contrôle de santé et ne reçoit ses secrets
  qu'à l'exécution.
- Le contexte de construction écarte le dépôt Git, les fichiers d'environnement, les documents, les dépendances, les
  sorties de build et les rapports.
- **Pas d'étiquette `latest`** : une étiquette par version (ce qui rend le retour arrière possible, `docs/DEPLOY.md`
  §3) ; les images de développement ont leur propre étiquette et ne sont jamais écrasées par une construction de
  production.
- Les images tierces sont épinglées (§2) ; leur montée de version passe par une tâche et une campagne de tests.

## 9. Démarrage, dépendances et diagnostic

Ordre garanti par les dépendances déclarées et leurs conditions :

```
<base> (saine) ─► <migration> (terminée avec succès) ─► <api> (saine) ─► <front> (sain) ─► proxy
```

- Chaque service a un contrôle de santé ; celui du proxy n'appelle aucun service en amont.
- La route de santé de l'API renvoie l'état de chaque dépendance et **503 dès qu'un contrôle échoue** : c'est le
  premier réflexe de diagnostic.
- Quand un service en amont ne répond pas, le proxy sert lui-même une réponse 503 avec `Retry-After` : une page
  statique pour le site, un corps `{ code, message }` pour l'API.
- Une dépendance **dure** (sans elle le service ne peut rien faire) est déclarée ; une dépendance **souple** ne l'est
  pas : le service démarre sans elle et **se reconnecte avec un délai croissant**. Dans tous les cas, un service tolère
  la perte puis le retour d'une dépendance sans redémarrage manuel.

| Symptôme | Premier geste |
| --- | --- |
| un service en mauvaise santé ou qui boucle | `docker compose ps`, puis `docker compose logs <service>` |
| l'application ne démarre pas | ses journaux : variable manquante ou invalide (§5, règle 2) |
| la migration échoue | ses journaux ; ne pas relancer la pile avant d'avoir compris |
| 502 ou page blanche | journaux du proxy, puis la santé du front et de l'API |
| 503 sur la route de santé | lire le détail des contrôles : `docs/runbooks/panne-dependance.md` |
| port déjà utilisé au démarrage | changer la variable du port dans `.env` |

## 10. Services de test

- Les services de test portent un **profil** : `docker compose up` ne les démarre jamais.
- Le service de test crée et migre une base jetable dont le nom finit par `_test` ; la base de développement n'est
  jamais touchée (`docs/TESTING.md` §9).
- L'image des tests de bout en bout est épinglée sur la version de l'outil : les captures de référence des tests
  visuels ne se comparent que dans cette image.
- Avant une campagne de bout en bout : attendre que la pile soit saine et remettre à zéro les compteurs de débit.
- Ne modifier aucun fichier pendant une campagne de bout en bout.

> **À compléter** : un tableau Service | Commande | Ce qu'il fait.

## 11. CI

- Les workflows ont une source unique dans le dépôt ; toute modification y est faite, puis installée.
- Côté Docker, la CI valide la configuration Compose avec `.env.example`, contrôle la cohérence des variables (§5),
  construit les images de production, vérifie qu'elles démarrent et analyse leurs vulnérabilités (`docs/SECURITY.md`
  §13).
- La CI attend que la pile soit saine avant de lancer les tests de bout en bout.

## 12. Limites assumées

> **À compléter** : ce que la pile ne fait pas encore et pourquoi (TLS, secrets en fichiers, tolérance de panne,
> persistance du cache, lenteurs connues sur certains postes). Une limite levée quitte la liste.
