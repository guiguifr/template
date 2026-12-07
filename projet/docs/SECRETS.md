# Secrets — gestion et rotation dans {{PROJECT_NAME}}

Rôle : où vivent les secrets, comment on les crée, les distribue et les renouvelle. Sources de vérité : `.env.example`
(noms et gabarits, sans valeur réelle) et le schéma de validation de l'environnement. Variables non secrètes :
`docs/DOCKER.md` §5 ; rotation en situation d'incident : `docs/runbooks/rotation-secret.md`.

## 1. Principe

1. **Aucun secret dans le code, les Dockerfiles, les fichiers Compose ou Git.** `.env` est ignoré par Git ; seul
   `.env.example`, sans valeur réelle, est versionné.
2. **L'application refuse de démarrer** si un secret manque ou est trop court.
3. Un secret a **un seul propriétaire** (le service qui s'en sert) : chaque conteneur ne reçoit que les secrets dont il
   a besoin ; le conteneur du front et le navigateur n'en reçoivent aucun.
4. Un secret ne s'affiche jamais : ni dans un journal, ni dans une sortie de script, ni dans un ticket. On ne montre
   que le début de son **empreinte**.
5. Un secret ne passe jamais en argument de commande (visible dans la liste des processus et l'historique) : il se lit
   sur l'entrée standard ou dans un fichier.
6. Un secret inutilisé se supprime ; il ne se renouvelle pas.

## 2. Inventaire

| Secret | Consommateurs | Format et longueur minimale | Génération | Dernière rotation |
| --- | --- | --- | --- | --- |
| `<SECRET>` | `<services>` | `<format, longueur>` | `<commande de génération>` | AAAA-MM-JJ |

Une valeur qui **contient** un secret (adresse de connexion à la base) se traite comme un secret et se **dérive** des
autres valeurs au lieu d'être stockée une seconde fois.

> **À compléter** : tous les secrets du projet. Toute nouvelle clé (prestataire d'e-mail, stockage objet, paiement,
> chiffrement applicatif) rejoint ce tableau dans la même tâche que la variable (`docs/DOCKER.md` §5, règle des trois
> endroits).

## 3. Développement

- Copier `.env.example` en `.env`, puis remplacer **toutes** les valeurs d'exemple par des valeurs générées (§2).
- `.env` ne quitte pas le poste : ni messagerie, ni capture d'écran, ni dépôt. Un `.env` partagé est une fuite (§5).
- Les valeurs de développement ne servent jamais sur un serveur, et inversement.
- Les mots de passe des comptes de démonstration sont publics par construction : ces comptes n'existent que si les
  données de démonstration sont activées, jamais en production.
- Les tests n'ont besoin d'aucun secret réel : un prestataire externe est simulé, jamais appelé.

## 4. Serveurs

Des secrets lus dans un fichier `.env` sont acceptables sur un poste, **pas sur un serveur**. Cible :

```
coffre chiffré versionné ──► rendu sur le serveur ──► un fichier par secret ──► monté dans le conteneur
 (un fichier par environnement)   (dossier protégé)      (lecture seule)           (variable NOM_FILE)
```

| Pièce | Règle |
| --- | --- |
| Coffre | un fichier chiffré par environnement, versionné ; les clés de déchiffrement ne sont jamais dans le dépôt |
| Destinataires | les clés des personnes habilitées et la clé du serveur de l'environnement, déclarées dans la configuration du coffre |
| Registre unique | un fichier liste chaque secret : nom, obligatoire ou non, générateur, contrôle (longueur, format), services consommateurs — ajouter un secret, c'est y ajouter une ligne |
| Rendu | un script écrit un fichier par secret dans un dossier protégé, supprime les fichiers périmés et assemble les valeurs dérivées |
| Montage | un fichier Compose dédié ne donne à chaque service que ses secrets |
| Convention `NOM_FILE` | le conteneur ne reçoit que le chemin du fichier ; un point d'entrée le lit, exporte `NOM`, puis lance la commande ; erreur si `NOM` et `NOM_FILE` sont tous deux définis |
| Fichier d'environnement | celui du serveur ne contient plus aucun secret |
| Déploiement | refusé tant que le coffre modifié n'est pas validé et poussé (`docs/DEPLOY.md` §4) |

Effet recherché : l'inspection d'un conteneur ou de la configuration Compose ne montre que des chemins, jamais une
valeur.

> **À compléter** : choix de l'outil (ADR), création des clés, coffre du premier environnement, script de rendu et son
> test, état de la mise en place. Tant que ce n'est pas fait, le fichier d'environnement du serveur n'est lisible que
> par l'utilisateur de déploiement.

## 5. Rotation

**Quand** : une fois par an pour chaque secret, et **immédiatement** après une fuite — `.env` partagé, secret dans un
journal ou une capture, poste ou serveur compromis, départ d'une personne, exposition de la CI.

**Secret applicatif** (signature, chiffrement), sans interruption, en deux temps :

1. **Début** : écrire la nouvelle valeur ; l'ancienne passe dans `<SECRET>_PREVIOUS`, acceptée **en lecture seule**
   (vérifier une signature, déchiffrer — jamais signer ni chiffrer) ; redémarrer les services un par un derrière
   leurs contrôles de santé.
2. **Fin** : après la durée de vie des jetons en circulation, vider `<SECRET>_PREVIOUS` et redémarrer. En cas de fuite
   avérée, fin immédiate : les sessions sont coupées, c'est voulu.

L'application refuse de démarrer si la valeur précédente est égale à la valeur courante.

**Mot de passe d'infrastructure** (base de données), en une étape, quelques secondes d'interruption :

1. Vérifier que l'API est saine ; sauvegarder le fichier d'environnement et la base.
2. Changer le mot de passe dans le service, valeur transmise par l'entrée standard.
3. Mettre à jour le secret et les valeurs dérivées, redémarrer les services qui s'y connectent.
4. Vérifier la route de santé ; en cas d'échec, revenir à la sauvegarde de l'étape 1.

Règles communes :

- Nouvelle valeur : 32 octets aléatoires au minimum, générés sur la machine qui les utilise.
- La date de dernière rotation de chaque secret est notée avec lui (§2) ; au-delà de 365 jours, il est « à
  renouveler ».
- Un **rappel annuel** automatique (ticket avec la liste de contrôle Avant / Pendant / Après) évite l'oubli ; il n'a
  aucun accès aux serveurs.
- La rotation complète se répète sur l'environnement de développement avant d'être nécessaire en production
  (`docs/DISASTER-RECOVERY.md` §8).

> **À compléter** : la commande de rotation et son test, le rappel annuel, la date de la première rotation.

## 6. Arrivée et départ d'une personne

| Événement | Gestes |
| --- | --- |
| Arrivée | créer sa clé, l'ajouter aux destinataires du coffre, rechiffrer ; donner les accès au strict nécessaire ; elle crée son propre `.env` de développement |
| Départ | retirer sa clé et ses accès (dépôt, hébergeur, CI, gestionnaire de mots de passe), rechiffrer le coffre, puis **renouveler tous les secrets qu'elle a pu lire** |

Retirer une clé n'efface pas ce qui a déjà été lu : seule la rotation protège.

## 7. Limites assumées

- Sur un serveur sans coffre, les secrets sont en clair dans un fichier : la protection repose sur les droits du
  fichier et l'accès au serveur.
- Même avec des secrets en fichiers, les valeurs restent lisibles dans l'environnement du processus pour qui a déjà
  la main sur le conteneur.
- Sans valeur précédente acceptée en lecture, la rotation d'un secret de signature coupe les sessions en cours.
- Les clés du coffre et la phrase secrète des sauvegardes n'ont pas de mécanisme de secours : leur perte est
  définitive (`docs/DISASTER-RECOVERY.md` §4).
