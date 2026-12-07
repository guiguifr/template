# Sécurité — revue de {{PROJECT_NAME}}

Date : {{INIT_DATE}} · Périmètre : `<applications, paquets, fichiers Compose, proxy>` · Méthode : relecture du code et
de la configuration, contrôles automatiques (§13), test d'intrusion interne (§14).

Rôle : **ce document est le constat**. Les décisions vivent dans `docs/adr/`, les règles permanentes dans `CLAUDE.md`,
les secrets dans `docs/SECRETS.md`, les données personnelles dans `docs/RGPD.md`. Il se relit à chaque nouvelle règle
d'autorisation, à chaque nouveau service et avant chaque mise en production.

> **À compléter** : la colonne « État » de chaque tableau, après relecture du code. États possibles : **En place**
> (code et test), **Partiel**, **À faire**, **Sans objet**. Un état « En place » cite le fichier ou le test qui le
> prouve ; rien n'est déclaré en place sans avoir été vérifié.

## 1. Résumé

| Domaine | État | Détail |
| --- | --- | --- |
| Authentification, sessions, CSRF | `<état>` | §2 |
| Journaux | `<état>` | §3 |
| En-têtes HTTP et CSP | `<état>` | §4 |
| CORS | `<état>` | §5 |
| Secrets et configuration | `<état>` | §6 |
| Entrées utilisateur, envois de fichiers | `<état>` | §7 |
| Autorisations métier | `<état>` | §8 |
| Données personnelles | `<état>` | §9, `docs/RGPD.md` |
| Dépendances | `<état>` | §10 |
| Conteneurs, réseau, CI | `<état>` | §11 |
| Analyse automatique | `<état>` | §13 |
| Test d'intrusion interne | `<état>` | §14 |

## 2. Authentification, sessions, CSRF

| Règle | État | Où / test |
| --- | --- | --- |
| Mots de passe hachés par un algorithme coûteux en mémoire (Argon2id), jamais journalisés ni renvoyés | `<état>` | |
| Jeton d'accès de courte durée dans un cookie `httpOnly`, `SameSite=Strict`, `Secure` en production, sans attribut `Domain` | `<état>` | |
| Jeton jamais lisible par le JavaScript de la page (ni stockage local, ni corps de réponse) | `<état>` | |
| Réponse de connexion **uniforme** : même statut, même corps et durée comparable pour un e-mail inconnu et un mauvais mot de passe | `<état>` | |
| Limite de débit sur la connexion, par couple adresse IP + e-mail | `<état>` | |
| Compteurs de débit partagés dans le cache, jamais en mémoire du processus | `<état>` | |
| CSRF : contrôle de l'en-tête `Origin` sur toute modification authentifiée par cookie, en plus de `SameSite` | `<état>` | |
| Signature du jeton vérifiée à chaque requête ; algorithme `none`, mauvais secret, jeton expiré ou altéré refusés | `<état>` | |
| Jeton de rafraîchissement opaque, stocké haché, en rotation, avec détection de réutilisation | `<état>` | |
| Verrouillage progressif du compte après des échecs répétés, avec e-mail au titulaire | `<état>` | |
| Compte suspendu ou supprimé refusé **dès la requête suivante** (état relu, cache court invalidé) | `<état>` | |
| Jetons à usage unique (e-mail, réinitialisation) : 256 bits, hachés en base, durée de vie courte | `<état>` | |
| Aucune énumération de comptes à l'inscription ni à la réinitialisation du mot de passe | `<état>` | |
| Second facteur, codes de secours hachés, anti-rejeu | `<état>` | |

Chaque conséquence assumée est écrite ici (par exemple : durée d'une session sans jeton de rafraîchissement ;
comportement de la limite de débit quand le cache est injoignable).

> **À compléter** : chaque ligne « À faire » devient une tâche de `progress/TODO.md` quand les specs demandent la
> fonctionnalité ; elle arrive avec ses cas d'attaquant (§14).

## 3. Journaux

- Journaux structurés avec un identifiant de requête ; champs masqués : en-têtes d'authentification et de cookie, mots
  de passe, empreintes, jetons. Détail : `docs/OBSERVABILITY.md` §2.
- Le corps des requêtes n'est pas journalisé ; une donnée personnelle libre n'entre jamais dans un journal.
- Erreur interne : la pile d'appels reste côté serveur, le client reçoit `{ code, message }` avec un message fixe.
- Les métriques ne portent aucune donnée personnelle et ne sont jamais exposées par le proxy.
- Journal d'audit des actions sensibles (qui, quoi, quand), en ajout seul, dès qu'un rôle d'administration existe.

## 4. En-têtes HTTP et CSP

| Couche | En-tête ou réglage | État |
| --- | --- | --- |
| API | CSP la plus stricte (`default-src 'none'; frame-ancestors 'none'`) ; `X-Content-Type-Options: nosniff` | `<état>` |
| API | aucun en-tête qui révèle la technologie ; documentation de l'API servie seulement hors production | `<état>` |
| Proxy | version du serveur masquée ; `X-Frame-Options: DENY` ; `Referrer-Policy: strict-origin-when-cross-origin` | `<état>` |
| Proxy | `Permissions-Policy` fermée (caméra, micro, géolocalisation) ; taille maximale du corps bornée | `<état>` |
| Proxy | `X-Forwarded-For` **écrasé** par l'adresse réelle du client | `<état>` |
| Pages HTML | CSP à nonce par requête, sans `unsafe-inline` ni `unsafe-eval` en production ; `object-src 'none'`, `base-uri 'self'`, `form-action 'self'` | `<état>` |
| Proxy (production) | HSTS d'un an avec `includeSubDomains`, redirection 80 → 443, TLS 1.2 et 1.3 seulement | `<état>` |

Règles et pièges :

- Si le proxy laisse passer le `X-Forwarded-For` du client, toutes les limites par IP se contournent : l'en-tête est
  écrasé, jamais complété.
- La CSP est posée par l'application, pas dupliquée dans le proxy.
- Une page pré-rendue statiquement n'a pas de nonce : une page sous CSP à nonce est rendue dynamiquement.
- Dans la configuration du proxy, vérifier l'héritage des en-têtes : un bloc qui déclare ses propres en-têtes peut
  perdre ceux du niveau commun, qui doivent alors y être répétés.
- `preload` n'est ajouté à HSTS qu'après soumission du domaine.

## 5. CORS

- Liste blanche explicite d'origines, jamais `*` ; méthodes et en-têtes listés ; réponse de pré-vérification mise en
  cache.
- Si le site et l'API partagent une origine derrière le proxy, la liste ne contient que cette origine.
- Une origine tierce ne reçoit aucun `Access-Control-Allow-Origin`.

## 6. Secrets et configuration

- L'application **refuse de démarrer** si une variable manque ou est invalide (schéma de validation chargé au
  démarrage, `docs/DOCKER.md` §5).
- Longueur minimale imposée aux secrets de signature.
- Règles de production du schéma : cookies `Secure`, adresse publique en `https`, jeu de démonstration désactivé,
  documentation de l'API fermée, liste d'exemption de débit vide, aucune valeur d'exemple (`change-me`).
- Aucun secret dans le code, les Dockerfiles, les fichiers Compose ou Git ; le navigateur ne reçoit que des valeurs non
  sensibles.

Détail, rotation et marche à suivre pour les serveurs : `docs/SECRETS.md`.

## 7. Entrées utilisateur et envois de fichiers

- Chaque route déclare un schéma **strict** pour le corps, les paramètres et la chaîne de requête : entrée invalide ou
  champ inconnu → `400` avec le détail par champ.
- La sortie est sérialisée par un schéma : un champ absent du DTO ne peut pas fuir. Jamais d'entité de la base renvoyée
  telle quelle.
- Pagination bornée, curseur opaque et validé.
- SQL uniquement par la couche d'accès aux données ; requête construite par concaténation interdite.
- Pas de HTML injecté sans échappement côté front ; validation côté front **et** côté serveur avec les mêmes schémas.
- **Envoi de fichier** : taille maximale par usage, type réel vérifié par les premiers octets contre une liste fermée,
  ré-encodage des images et suppression des métadonnées, stockage privé et accès par URL signée courte, analyse
  antivirus avant toute mise à disposition, limite de taille côté proxy.
- **Appel sortant vers un tiers** : adresse tirée de la configuration seulement, `https` exigé en production,
  redirections refusées, délai et taille de réponse bornés, réponse validée par un schéma.

## 8. Autorisations métier

Règles permanentes : toute autorisation est vérifiée **dans le service**, jamais seulement dans la route ou
l'interface ; le propriétaire se déduit de la session, jamais d'un identifiant envoyé par le client ; une ressource
masquée répond 404 avec un corps identique à celui d'un identifiant inconnu ; une ressource visible mais non possédée
répond 403 avec un code ; toute règle nouvelle ou modifiée a un test et un cas d'attaquant.

| Règle | Où | Test |
| --- | --- | --- |
| `<règle métier n°1 : condition et code d'erreur du refus>` | `<fichier de règles>` | `<tests unitaires, id du pen-test>` |
| `<visibilité d'une ressource non publiée>` | | |
| `<seul le propriétaire modifie ou supprime>` | | |
| `<champs que le client ne choisit jamais (propriétaire, statut)>` | | |

> **À compléter** : une ligne par règle d'autorisation du projet ; chaque ligne garde ses trois colonnes.

## 9. Données personnelles

- Jamais exposés par l'API : l'empreinte du mot de passe, l'e-mail d'un autre utilisateur, tout champ absent des DTO.
- Registre des traitements, durées de conservation, droits des personnes, violation de données : `docs/RGPD.md`.

> **À compléter** : les données personnelles du projet et l'endroit où chacune est stockée ou journalisée.

## 10. Dépendances

- L'audit des dépendances (niveau élevé et critique) est **bloquant** en CI.
- Un correctif transitif passe par une surcharge de version commentée (avis concerné, paquet parent, condition de
  retrait) ; un avis accepté est listé avec sa raison et une **date de revue**.
- Mises à jour proposées chaque semaine, groupées (mineures et correctifs ensemble), **jamais fusionnées
  automatiquement**.
- Une dépendance dont l'étiquette `latest` pointe sur une préversion est épinglée à une version exacte.
- Une nouvelle dépendance se justifie par la tâche ; elle s'installe dans le conteneur (`docs/DOCKER.md` §7).

## 11. Conteneurs, réseau, CI

- Images de production sous utilisateur non root, sans outil de build, avec contrôle de santé (`docs/DOCKER.md` §8).
- Réseau des données interne ; seul le proxy publie un port ; en développement, les ports ne sont publiés que sur
  `127.0.0.1`.
- Images tierces épinglées ; pas d'étiquette `latest`.
- Workflows avec permissions minimales ; **actions tierces épinglées par empreinte de commit**, car une étiquette peut
  être déplacée par un attaquant. En cas d'exposition, les secrets de la CI sont changés.
- Un secret de CI s'ajoute avec sa procédure de rotation (`docs/SECRETS.md` §5).
- Côté serveur : pare-feu, ports 80 et 443 seulement, accès SSH par clé, mises à jour de sécurité de l'hôte,
  environnement hors production non indexé et à accès restreint.

## 12. À faire avant une vraie production

Un élément terminé est barré et daté (`~~…~~ — fait le AAAA-MM-JJ`), jamais supprimé.

1. Lignes « À faire » du §2 que les specs exigent (rafraîchissement, verrouillage, compte suspendu).
2. CSP à nonce sur les pages HTML ; TLS, HSTS, redirection 80 → 443, en-têtes de production du proxy (§4).
3. Secrets en fichiers issus d'un coffre chiffré, première rotation répétée (`docs/SECRETS.md` §4 et §5).
4. Sauvegarde hors site et test de restauration (`docs/BACKUP.md` §9).
5. Registre des traitements rempli, durées de conservation appliquées (`docs/RGPD.md`).
6. Journal d'audit des actions sensibles (§3).
7. Jeu de démonstration et documentation de l'API désactivés, aucune valeur d'exemple (§6).
8. Alertes et sonde externe en place (`docs/OBSERVABILITY.md` §4).
9. Test d'intrusion rejoué en entier, liste « Non couvert » traitée ou acceptée par {{OWNER}} (§14).
10. Analyse des images sans vulnérabilité corrigible de niveau élevé (§13).

> **À compléter** : adapter la liste au projet ; elle ne se vide pas, elle se barre.

## 13. Analyse automatique (CI)

À chaque poussée et demande de fusion, plus un passage hebdomadaire. Chaque contrôle produit un rapport complet (toutes
gravités, conservé en artefact) **et** une étape bloquante.

| Contrôle | Portée | Bloque quand | Exception |
| --- | --- | --- | --- |
| Dépendances | audit du fichier de verrouillage | avis de niveau élevé ou critique | avis listé avec raison et date de revue |
| Secrets | **tout l'historique** Git | tout secret détecté | empreinte ignorée, justifiée |
| Analyse statique | règles publiques et règles locales du dépôt | tout constat de gravité bloquante | commentaire d'exception suivi de la raison |
| Configuration | Dockerfiles et fichiers Compose | défaut de niveau élevé ou critique | fichier d'exceptions |
| Images | images de production | vulnérabilité **corrigible** élevée ou critique | fichier d'exceptions |

Règles locales d'analyse statique à écrire pour le projet (exemples) : requête SQL brute construite avec une valeur non
littérale ; exécution de commande par un interpréteur ; code évalué dynamiquement ; vérification TLS désactivée ;
variable exposée au navigateur dont le nom évoque un secret ; aléa non cryptographique pour un jeton ; jeton décodé sans
vérification de signature ; HTML injecté à partir d'une valeur non littérale.

Politique d'exception :

- **Corriger d'abord** : mise à jour, surcharge de version, correction du code, révocation.
- Une exception n'est admise que si le défaut est inatteignable ou si le correctif casse l'image ; elle porte une
  **raison et une date de revue**, dans le fichier d'exception et dans la demande de fusion.
- **Une fuite réelle se révoque** (`docs/runbooks/rotation-secret.md`) ; elle ne se met jamais en liste blanche. Seules
  les fausses valeurs documentées (valeurs d'exemple, mots de passe de démonstration) y sont autorisées.
- Une règle locale nouvelle arrive avec son cas positif et son cas négatif.

> **À compléter** : l'outil retenu pour chaque contrôle et le fichier de configuration correspondant.

## 14. Test d'intrusion interne (OWASP ASVS, niveau 2)

### Méthode

- **Chaque test est la requête d'un attaquant ; un test qui échoue est une vulnérabilité.** Les tests font partie de
  chaque campagne (`docs/TESTING.md` §6), à deux niveaux : l'API seule, puis la pile complète à travers le proxy.
- Chaque point a un identifiant (lettre de catégorie + numéro) qui figure **dans le titre du test** : on retrouve la
  preuve en cherchant l'identifiant dans les fichiers de tests.
- Trois variantes par point de contrôle d'accès : **tiers** → 403 et base inchangée ; **ressource masquée** → 404
  identique à un identifiant inconnu ; **anonyme** → 401.
- Chaque famille a un **témoin positif** (la requête légitime réussit) : sans lui, un refus peut être un faux
  positif.
- Les données de test utilisent un domaine d'e-mail réservé aux tests et une plage d'adresses IP propre à chaque
  fichier, pour ne pas partager les compteurs de débit ; chaque suite nettoie derrière elle.
- **Toute nouvelle règle d'autorisation ajoute un cas d'attaquant** dans la même tâche.

| Lettre | Catégorie |
| --- | --- |
| A | contrôle d'accès aux ressources (références directes) |
| E | énumération de comptes et force brute |
| J | jeton de session forgé |
| M | affectation de masse |
| X | réponses d'erreur |
| P | pile complète, à travers le proxy |

> **À compléter** : les catégories du projet (une lettre par ressource sensible ou par type d'attaque).

### Liste de contrôle

Les lignes ci-dessous montrent la forme attendue ; elles se remplacent par les points du projet.

| Id | Exigence ASVS | Attaque | Attendu | Niveau |
| --- | --- | --- | --- | --- |
| A-01 | 4.2.1 | un tiers modifie la ressource publiée d'un autre | 403 avec le code du refus, base inchangée | API |
| A-02 | 4.2.1, 4.1.5 | lecture ou modification de la ressource masquée d'un autre | 404, corps identique à celui d'un identifiant inconnu | API |
| A-03 | 4.1.1 | chaque modification sans session | 401 | API |
| A-04 | témoin positif | le propriétaire modifie sa ressource | 200 | API |
| E-01 | 2.2.1 | connexion avec un e-mail inconnu, puis un e-mail connu et un mauvais mot de passe | même statut, même corps | API |
| E-02 | 2.2.1 | tentative au-delà de la limite pour le même couple IP + e-mail | 429 | API |
| J-01 | 3.5.3 | jeton annonçant l'algorithme `none`, signé d'un autre secret, expiré ou à la charge modifiée | 401 | API |
| M-01 | 5.1.2 | création ou modification avec un champ interdit dans le corps (propriétaire, statut) | 400, rien n'est écrit | API |
| X-01 | 7.4.1 | erreur interne provoquée | 500 `{ code, message }`, ni pile d'appels ni chemin de fichier | API |
| P-01 | 14.5.3 | requête portant une origine tierce | aucun en-tête `Access-Control-Allow-Origin` | Pile |
| P-02 | 13.2.3, 4.2.2 | modification par cookie avec un en-tête `Origin` tiers | 403 ; la même requête depuis l'origine du site réussit (témoin) | Pile |
| P-03 | 3.4.1 à 3.4.3 | lecture des attributs du cookie de session après connexion | `HttpOnly`, `SameSite=Strict`, absent de `document.cookie` | Pile |
| P-04 | 14.4.4, 14.4.7 | lecture des en-têtes d'une page et de l'API à travers le proxy | `nosniff` partout, aucune version de serveur, cadre interdit | Pile |

### Constats

| Id | Gravité (Faible, Moyenne, Haute, Info) | Constat | État (Corrigé, Accepté) | Décision (date et heure) |
| --- | --- | --- | --- | --- |
| F-01 | | | | |

Un constat accepté porte la décision de {{OWNER}}, datée ; un constat corrigé garde sa ligne et cite le test qui le
couvre désormais.

### Non couvert

À tester ensuite ; un point quitte cette liste quand il a un identifiant et un test.

- Fichiers sensibles servis par le proxy (fichier d'environnement, dossier Git), traversée de chemin.
- En-têtes de production : HSTS, TLS, CSP à nonce des pages.
- Injection dans les filtres et le tri des listes, dès qu'une recherche existe.
- Envois de fichiers et appels sortants, dès qu'ils existent.
- Isolation de deux sessions simultanées dans le navigateur.
- Épuisement de ressources : corps volumineux, pagination extrême, requêtes lentes.

### Exemption de débit pour les tirs de charge

Une liste d'adresses exemptées de la limite de débit n'est acceptée que hors production : l'application refuse de
démarrer si elle est renseignée en production (§6). Détail des tirs : `docs/LOAD-TESTS.md`.
