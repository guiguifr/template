# Runbook — panne d'une dépendance

Rôle : diagnostiquer et rétablir le service quand un composant de la pile ne répond plus. Conventions et raccourcis de
commande (`dc`, `sante`) : `docs/runbooks/README.md` §2. Dernière correction : AAAA-MM-JJ · Dernier exercice :
AAAA-MM-JJ.

**Durée visée** : 15 minutes pour le diagnostic · **Gravité habituelle** : S2

## 1. Premier diagnostic (toujours le même)

1. **État des conteneurs** : `dc ps` — repérer tout service en mauvaise santé, en redémarrage ou absent.
2. **Route de santé de l'API** : lire l'état global et celui de chaque dépendance ; c'est elle qui désigne le composant
   en cause.
3. **Journaux récents** : `dc logs --since 15m <service>` pour le service désigné, puis pour l'API.
4. **Hôte** : disque plein ? mémoire ? images et volumes ? processus tué faute de mémoire ?
5. **Registre** : noter l'heure, le constat et la gravité (`docs/DISASTER-RECOVERY.md` §5).

Règles pendant la panne : **ne pas déployer** ; agir **service par service** (`dc up -d --no-deps <service>`), jamais
un redémarrage global à l'aveugle ; ne jamais supprimer les volumes.

| Constat à l'étape 2 | Aller à |
| --- | --- |
| le contrôle de la base est en échec | §2 |
| le contrôle du cache est en échec | §3 |
| l'API ne répond pas du tout | §4 |
| l'API est saine mais le site ne s'affiche pas | §5 |

## 2. Base de données

- **Alertes** : cible absente, taux d'erreurs 5xx, route de santé à 503.
- **Effet** : toute requête qui lit ou écrit des données échoue ; les pages rendues côté serveur affichent leur état
  d'erreur ; aucune donnée n'est perdue tant que le volume est intact.
- **Agir** :
  1. Journaux de la base : disque plein, fichier corrompu, mot de passe refusé, trop de connexions ?
  2. Disque plein : libérer de l'espace **sans toucher aux volumes**, puis redémarrer le service seul.
  3. Conteneur arrêté sans erreur de données : le redémarrer seul, attendre qu'il soit sain.
  4. Trop de connexions : redémarrer l'API, puis chercher la fuite de connexions à froid.
  5. Erreur de fichiers de données ou volume illisible : **s'arrêter**, ne rien recréer, passer à
     `docs/runbooks/restauration.md`.
- **Après** : l'API se reconnecte seule (délai croissant) ; sinon la redémarrer. Vérifier qu'aucune migration n'est
  restée à moitié jouée.

## 3. Cache

- **Alertes** : route de santé à 503 sur le contrôle du cache.
- **Effet** : `<ce qui cesse de fonctionner et ce qui continue — décision consignée dans docs/SECURITY.md §2>` ; aucune
  donnée durable n'est touchée. La route de santé reste à 503 tant que le cache manque : c'est un signal, pas
  forcément une coupure du service.
- **Agir** :
  1. Journaux du cache : mémoire, arrêt par l'hôte ?
  2. Le redémarrer seul, attendre qu'il soit sain.
  3. Si l'arrêt se répète : mémoire de l'hôte (§1, étape 4), puis limite mémoire du conteneur.
- **Après** : les compteurs repartent de zéro ; surveiller les tentatives de connexion pendant l'heure qui suit.

## 4. API

- **Alertes** : cible absente, sonde externe en échec.
- **Effet** : le site s'affiche partiellement mais toute action échoue ; le proxy renvoie 502 sur les routes de l'API.
- **Agir** :
  1. Journaux de l'API : **variable d'environnement manquante ou invalide** (le message nomme la variable), dépendance
     injoignable au démarrage, mémoire.
  2. Variable en cause : corriger le fichier d'environnement, puis recréer le service seul.
  3. Apparu juste après un déploiement : retour arrière (`docs/DEPLOY.md` §6), diagnostic ensuite.
  4. Sinon : recréer le service seul, attendre qu'il soit sain.
- **Après** : si la cause est un déploiement, annuler le commit fautif dans Git.

## 5. Front et proxy

- **Alertes** : sonde externe en échec alors que l'API est saine.
- **Effet** : pages en 502 ou blanches ; l'API répond encore sur le réseau interne.
- **Agir** :
  1. État puis journaux du proxy et du front.
  2. Front arrêté ou en mauvaise santé : le recréer seul, attendre qu'il soit sain.
  3. Proxy qui vise un ancien conteneur après un redémarrage : le redémarrer.
  4. Erreur de configuration du proxy : la valider avec la commande de l'outil, corriger, redémarrer.
- **Après** : recharger le site dans une fenêtre de navigation privée.

## 6. Services externes

| Service | Effet de sa panne | Action |
| --- | --- | --- |
| | | |

Règle : une panne externe dégrade une fonctionnalité, elle ne fait pas tomber le site ; l'appel a un délai maximal et
l'utilisateur reçoit un message clair.

> **À compléter** : une ligne par prestataire (e-mail, paiement, stockage objet, suivi d'erreurs), et une section
> numérotée par service ajouté à la pile (file de travaux, recherche), sur le modèle des §2 à §5 : alertes, effet,
> agir, après.

## 7. Clore

1. `sante` renvoie `200`, tous les contrôles sont sains.
2. Un parcours de fumée passe : connexion, affichage d'une liste, une écriture.
3. Les alertes sont revenues au vert.
4. Les tâches de rattrapage sont faites ou consignées dans `progress/TODO.md`.
5. Le registre est complété ; post-mortem pour un incident S1 ou S2 (`docs/DISASTER-RECOVERY.md` §10).

## 8. Limites assumées

- Sans alerte en place (`docs/OBSERVABILITY.md` §4), ce runbook ne démarre que sur un signalement d'utilisateur.
- Avec un seul exemplaire par service, toute panne de la base ou de l'API est visible des utilisateurs.
- Ce runbook ne couvre ni la perte de données ni la compromission : `docs/runbooks/restauration.md` et
  `docs/runbooks/rotation-secret.md`.
