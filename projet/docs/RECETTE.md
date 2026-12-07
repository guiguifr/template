# Recette utilisateur — {{PROJECT_NAME}}

Rôle : procédure d'une campagne de recette (tests utilisateurs joués dans un navigateur, sur le site réel, puis rapport
PDF) et **catalogue** des tests rejoués à chaque campagne (§5). Règles permanentes : `CLAUDE.md` § Rapport PDF
d'expérience utilisateur. Ce document est mis à jour à chaque campagne, sans que {{OWNER}} ait à le demander.

## 1. Préparer

1. Pile démarrée et saine (`docs/COMMANDES.md` §1), données de démonstration présentes.
2. Dossier de travail daté pour la campagne (résultats, captures), hors de Git.
3. Navigateur piloté, fenêtre de 1440 × 900, thème clair ; une capture par test.
4. Ne modifier aucun fichier du dépôt pendant la campagne : le serveur de développement recompile et renvoie des
   erreurs passagères.
5. Relire le catalogue (§5) : c'est lui qui fixe ce qui est rejoué.

## 2. Comptes et données

| Rôle | Identifiant | Mot de passe | Ce que le compte permet de jouer |
| --- | --- | --- | --- |
| `<rôle>` | `<identifiant de démonstration>` | `<mot de passe de démonstration>` | `<parcours>` |

> **À compléter** : un compte de démonstration par rôle (créés par les données de départ, absents de la production), les
> adresses du site et du back-office, et les prérequis propres au projet (boîte de courriels de test, jeu de données
> attendu).

- Comptes de démonstration **uniquement** ; ne jamais saisir de vrais identifiants.
- Toute donnée créée est préfixée « TEST-UAT<n> » (n = numéro de la campagne).
- Ne rien supprimer définitivement ; ne pas modifier ni désactiver les comptes de démonstration ; ne pas télécharger
  de fichier ni supprimer de compte sans accord.
- Un fichier à envoyer est fabriqué dans la page (§3.2), jamais pris sur le poste.

## 3. Scénarios et techniques

### 3.1 Scénarios attendus

Pour chaque rôle, des réussites **et** des échecs attendus.

| Famille | Ce qu'on joue |
| --- | --- |
| Connexion | mauvais mot de passe, puis le bon |
| Page protégée | accès sans session, retour à la page demandée après connexion |
| Formulaire | soumission à vide, valeur limite, message sous le champ |
| Règle métier n°1 | refus dans l'interface, **puis par appel direct de l'API** |
| Ressource d'un autre compte | lecture et écriture refusées, sans fuite d'existence |
| États de chaque liste | chargement, vide, erreur avec « Réessayer » |
| Parcours nominal de chaque rôle | créer, modifier, valider, supprimer avec confirmation |
| Transversal | clavier, mobile 320 px, thème sombre |

> **À compléter** : les familles propres au projet (paiement, messagerie, back-office, courriels reçus…), chacune avec
> ses échecs attendus.

### 3.2 Techniques utiles dans le navigateur

- **Champ d'un formulaire piloté par un cadre applicatif** : passer par le setter natif de la valeur
  (`Object.getOwnPropertyDescriptor(HTMLInputElement.prototype, 'value').set`), puis émettre un événement `input` ; une
  affectation directe n'est pas vue par l'application.
- **Règle serveur par appel direct** : `fetch('<route>', { method, credentials: 'include' })` dans la page ; noter le
  code HTTP et le `code` de l'erreur. C'est la **preuve technique** d'un test sans capture.
- **Fichier d'exemple** pour un champ d'envoi : image générée par `canvas`, convertie en `File`, posée sur le champ par
  `DataTransfer`.
- **Document produit par le site** (PDF, export) : le vérifier par `fetch` (code, type, taille), sans le télécharger.
- **Changer de rôle** : se déconnecter, puis se reconnecter avec l'autre compte de démonstration.
- **Limite de connexion** : jouer les échecs de connexion avec parcimonie ; sur un 429, attendre la fin de la fenêtre.
- **Une capture par étape**, prise quand la page est stable (animation terminée, message affiché).

### 3.3 Consigner au fil de l'eau

Un test à la fois, dès qu'il est joué : identifiant, rôle, statut, titre, détails (message exact, code HTTP, état
final), capture ou preuve technique.

| Statut | Sens |
| --- | --- |
| ✅ Réussi | le constat attendu est observé |
| 🟠 Partiel | le parcours aboutit, avec un défaut à corriger |
| ❌ Échec | le constat attendu n'est pas observé |
| ⬜ Non testé | impossible à jouer : la raison est consignée, le test n'est jamais omis |
| 🔜 Prévu | au catalogue, jamais exécuté : n'est pas compté dans les résultats |

Rejouer un test remplace son résultat.

## 4. Rapport PDF

### 4.1 Structure (A4 paysage)

| Pages | Contenu |
| --- | --- |
| Couverture | projet, numéro de campagne, date, environnement |
| Compte rendu général | compteurs par statut, résultat par partie et sous-partie, bilan |
| Partie (une par surface : site, back-office) | sous-parties jouées, compteurs, compte rendu de la partie |
| Sous-partie | compte rendu, tableau des tests avec leur statut |
| Un test par page | attendu, observé, capture dans un cadre de navigateur ou « preuve technique » |
| Anomalies | classées Majeur, Moyen, Mineur, Observation ; « corrigé depuis la recette précédente » |
| Annexe : tests prévus | tests du catalogue non joués, avec leur dernier résultat |
| Annexe : périmètre | couvert, non couvert, **données de test à nettoyer**, limites |

Fichier livré : `{{PROJECT_SLUG}}-recette-utilisateur-AAAA-MM-JJ.pdf`.

> **À compléter** : avec quoi le rapport est construit (page HTML imprimée en PDF, outil) et où il est déposé.

### 4.2 Vérifier avant de livrer

Le nombre de pages annoncé, chaque capture entière et lisible, chaque « Échec » et « Partiel » repris dans les
anomalies, les compteurs égaux à ceux du catalogue.

### 4.3 Tâches de correction

Pour chaque test en Échec ou Partiel et chaque anomalie : une tâche dans `progress/TODO.md`, sous-section « Corrections
issues de la recette utilisateur », avec l'identifiant du test et le critère de validation (format : `CLAUDE.md`). Ne
pas dupliquer une tâche existante ; **ne pas corriger dans la foulée**. Un « Non testé » ne devient une tâche que s'il
révèle un test à écrire.

### 4.4 Livrer

Le PDF daté, ce document à jour (§5), et dans la réponse : le nombre de tests par statut et le nombre de tâches créées.

### 4.5 Limites assumées

- Un seul navigateur, l'environnement de développement, les données de démonstration : la recette ne remplace ni les
  tests de charge ni l'audit d'accessibilité.
- Les statuts sont posés par celui qui joue le test ; un parcours stable doit devenir un test de bout en bout
  (`docs/TESTING.md`), la recette gardant les parcours qui demandent un regard.

## 5. Catalogue

Dernière campagne : aucune pour l'instant.

**Règle d'enrichissement** : à chaque campagne, rejouer **tous** les tests ✅ / 🟠 / ❌ / ⬜ ci-dessous, puis exécuter une
partie des 🔜 et tout nouveau scénario imaginé en cours de route ; ajouter chaque nouveau test au catalogue et mettre à
jour le dernier résultat de chacun.

Identifiants : une lettre par série, puis un numéro (`M01`). Un identifiant n'est jamais réattribué, même si le test est
retiré.

| Série | Sens |
| --- | --- |
| `<lettre>` | `<rôle ou surface : membre, professionnel, administrateur, transversal>` |

Une partie par surface (`### 5.N Site`, `### 5.N Back-office`), une sous-partie par domaine fonctionnel
(`#### Authentification et accès`), et un tableau par sous-partie :

| Id | Rôle | Test | Dernier résultat | Constat attendu / observé |
| --- | --- | --- | --- | --- |
| `<Id>` | `<rôle>` | `<ce qui est testé, en une ligne>` | 🔜 Prévu | `<message exact, code HTTP, état final>` |

> **À compléter** : les premiers tests, tirés des critères d'acceptation de `docs/SPECS.md` §3 et des familles du
> §3.1 ; ils restent 🔜 jusqu'à la première campagne.
