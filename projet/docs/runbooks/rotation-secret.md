# Runbook — rotation d'un secret

Rôle : changer un secret après une fuite, ou à l'échéance annuelle, sans rien oublier. Conventions et raccourcis de
commande (`dc`, `sante`) : `docs/runbooks/README.md` §2. Inventaire et règles : `docs/SECRETS.md`. Dernière correction :
AAAA-MM-JJ · Dernier exercice : AAAA-MM-JJ.

> Ce runbook se répète sur l'environnement de développement avant d'être nécessaire en production
> (`docs/DISASTER-RECOVERY.md` §8, scénario T2).

**Durée visée** : 20 minutes par secret · **Gravité habituelle** : S1 en cas de fuite, sans gravité à l'échéance

## 1. Constater

| Ce qui a fuité | Secrets à changer | Urgence |
| --- | --- | --- |
| Un fichier `.env` de développement partagé (messagerie, capture, dépôt) | tous ceux du fichier, sur ce poste | dans la journée |
| Le fichier d'environnement d'un serveur | tous les secrets de cet environnement | immédiate |
| Un secret dans un journal, un ticket ou une sortie de CI | ce secret ; purger la trace | immédiate |
| Un secret poussé dans Git | ce secret ; **l'historique reste compromis**, même réécrit | immédiate |
| Un poste de l'équipe compromis ou perdu | tous les secrets que cette personne pouvait lire | immédiate |
| Le départ d'une personne | tous les secrets qu'elle pouvait lire (`docs/SECRETS.md` §6) | sous une semaine |
| Un serveur compromis | tout, après reconstruction (§4) | immédiate |
| Rien : échéance annuelle | chaque secret, un par un | planifiée |

1. Noter dans le registre ce qui a fuité, depuis quand, et qui a pu le lire — **jamais la valeur**, seulement son
   empreinte.
2. Une fuite de secret donnant accès à des données personnelles ouvre aussi la procédure de violation
   (`docs/RGPD.md` §6).
3. Révoquer d'abord, comprendre ensuite : la rotation n'attend pas l'analyse.

## 2. Secrets applicatifs (signature, chiffrement)

**Agir**

1. Générer la nouvelle valeur sur le serveur et l'écrire dans le fichier d'environnement avec un éditeur : elle ne
   passe ni en argument d'une commande, ni dans un message, ni dans le registre.
2. **Recréer** le conteneur pour qu'il relise son environnement (un simple redémarrage ne relit pas le fichier).
3. Attendre qu'il soit sain.

Effet attendu sans valeur précédente acceptée en lecture : **toutes les sessions sont coupées**, les utilisateurs se
reconnectent. C'est le comportement voulu après une fuite. Pour une rotation planifiée sans coupure : la rotation en
deux temps de `docs/SECRETS.md` §5.

**Vérifier**

1. `sante` renvoie `200`.
2. Un jeton émis avant la rotation est refusé.
3. Une nouvelle connexion réussit.
4. Empreinte du nouveau secret notée dans le registre, date de rotation enregistrée (`docs/SECRETS.md` §2).

## 3. Secrets d'infrastructure (mot de passe de la base)

Quelques secondes d'interruption : prévenir, ou choisir une heure creuse hors urgence.

**Agir**

1. `sante` renvoie `200` : on ne tourne pas un secret sur une pile malade.
2. Sauvegarder la base et le fichier d'environnement (copie lisible du seul utilisateur de déploiement).
3. Générer la nouvelle valeur — sans caractère à échapper — et changer le mot de passe dans le service, valeur
   transmise par l'entrée standard.
4. Écrire la nouvelle valeur dans le fichier d'environnement, **partout où elle figure**, valeurs dérivées comprises.
5. Recréer les services qui se connectent à la base.
6. Effacer la valeur de la session de travail.
7. En cas d'échec à l'étape 5 : remettre la copie du fichier d'environnement, rétablir l'ancien mot de passe dans le
   service, recréer les services, puis diagnostiquer à froid.

**Vérifier**

1. `sante` renvoie `200` et le contrôle de la base est sain.
2. Les journaux de l'API ne montrent aucun refus d'authentification à la base.
3. Le service de migration se connecte.
4. Supprimer la copie du fichier d'environnement et la sauvegarde une fois la vérification faite ; noter l'empreinte
   et la date.

> **À compléter** : les commandes exactes, et une sous-section par secret du projet (prestataire d'e-mail, stockage
> objet, paiement, clé de chiffrement applicative), avec son étape de révocation chez le prestataire.

## 4. Serveur compromis

1. **Isoler sans éteindre** : couper les accès entrants, garder la machine allumée — la mémoire et les disques sont des
   preuves.
2. **Ne rien réparer sur place** : un serveur compromis ne redevient pas sûr.
3. **Reconstruire** sur un serveur neuf, à partir du dépôt et d'une sauvegarde **antérieure** à la compromission
   (`docs/runbooks/restauration.md` §5).
4. **Changer tous les secrets avant de basculer le DNS** : §2, §3, clés d'accès au stockage des sauvegardes, clés de
   déploiement, secrets de la CI, clés du coffre.
5. Révoquer les accès des personnes et des machines qui se connectaient à l'ancien serveur, puis les recréer.
6. Qualifier la violation de données et notifier dans les délais (`docs/RGPD.md` §6).

## 5. Vérifier

L'incident n'est clos que lorsque tout ce qui suit est vrai.

1. Chaque secret du tableau du §1 a une nouvelle empreinte, notée dans le registre avec sa date.
2. L'ancienne valeur est refusée partout où elle servait (connexion à la base, jeton de session, accès distant).
3. `sante` renvoie `200` ; un parcours de fumée passe.
4. La trace de la fuite est purgée là où c'est possible (journal, ticket, artefact de CI) ; pour Git, le secret est
   considéré comme public à jamais.
5. Aucun fichier temporaire ne contient un secret : copies d'avant rotation supprimées, session de travail nettoyée.

## 6. Après

- Mettre à jour le kit de reprise (`docs/DISASTER-RECOVERY.md` §4) : il contient désormais d'anciennes valeurs.
- Post-mortem si la rotation suit une fuite : comment le secret est sorti, quel garde-fou l'aurait arrêté
  (`docs/SECURITY.md` §13).
- Corriger ce runbook si une étape était fausse ou ambiguë, avec la date.

## 7. Limites assumées

- Sans valeur précédente acceptée en lecture, la rotation d'un secret de signature coupe toutes les sessions.
- Sans coffre de secrets, la nouvelle valeur s'écrit à la main dans un fichier : le risque d'erreur de saisie est réel,
  d'où la copie du fichier avant modification.
- Ce runbook ne sait pas dire **si** un secret a été utilisé par un tiers : cette question relève des journaux et du
  post-mortem.
