# Observabilité — {{PROJECT_NAME}}

Rôle : ce qu'on journalise, ce qu'on mesure, ce qui alerte et qui est prévenu. Sources de vérité : la configuration des
journaux de l'application et les fichiers de règles d'alerte. Diagnostic d'une panne :
`docs/runbooks/panne-dependance.md`.

## 1. État

| Élément | État | Où |
| --- | --- | --- |
| Journaux structurés avec identifiant de requête | `<état>` | §2 |
| Masquage des champs sensibles dans les journaux | `<état>` | §2 |
| Rotation des journaux de conteneur | `<état>` | fichiers Compose |
| Routes de santé et contrôles de santé | `<état>` | `docs/DOCKER.md` §9 |
| Collecte centralisée des journaux, rétention | `<état>` | §2 |
| Métriques et tableaux de bord | `<état>` | §3 |
| Alertes et notification | `<état>` | §4 |
| Suivi d'erreurs | `<état>` | §5 |

États admis : en place · partiel · à faire. La pile d'observabilité est **optionnelle** : elle ne démarre pas avec la
pile de développement, et ses interfaces ne sont publiées que sur la machine elle-même.

## 2. Journaux

- Format **structuré, une ligne par événement**, sur la sortie standard ; niveau réglé par une variable
  d'environnement.
- Chaque requête porte un **identifiant de requête**, repris dans toutes les lignes qu'elle produit : une erreur se
  retrouve en filtrant sur cette valeur.
- **Champs masqués** : en-têtes d'authentification et de cookie, tout champ de mot de passe, de condensat ou de jeton.
  Toute nouvelle donnée personnelle ou secrète rejoint cette liste dans la même tâche.
- **Le corps des requêtes n'est pas journalisé.**
- Sur une erreur 5xx, la pile d'appels est journalisée **côté serveur seulement** ; le client reçoit un code et un
  message fixes (`docs/SECURITY.md` §3).
- Pas d'écriture directe sur la console dans le code applicatif (règle de lint) : on passe par le journal de la
  requête.

| Niveau | Usage |
| --- | --- |
| `error` | échec qui demande une action : 5xx, dépendance injoignable |
| `warn` | anomalie tolérée : tentative refusée, reconnexion, limite atteinte |
| `info` | événement normal utile au diagnostic : démarrage, requête terminée |
| `debug` | détail de développement, jamais activé durablement en production |

> **À compléter** : la liste exacte des champs masqués, la collecte centralisée (**sans** donner au collecteur la main
> sur le démon Docker) et la durée de rétention, à reporter dans `docs/RGPD.md` §5.

## 3. Métriques

Règles à respecter dès la première métrique :

- Les étiquettes utilisent le **gabarit de route**, **jamais** un identifiant, un e-mail ou une adresse IP : pas de
  donnée personnelle, pas d'explosion du nombre de séries.
- La route des métriques vit **hors de l'API publique** et **n'est jamais exposée par le proxy** : elle n'est lue que
  depuis le réseau interne.
- Une métrique sans alerte ni tableau de bord n'est pas ajoutée.

| Métrique de départ | Source | Répond à |
| --- | --- | --- |
| requêtes par gabarit de route et par code | API | le service répond-il, et comment ? |
| durée des requêtes | API | est-il lent, sur quelle route ? |
| saturation du processus | API | le processus est-il débordé ? |
| état des contrôles de santé | API | quelle dépendance manque ? |
| connexions et taille de la base | base de données | approche-t-on d'une limite ? |
| disque, mémoire, processeur | hôte | la machine tient-elle ? |
| expiration du certificat TLS | sonde externe | le site sera-t-il encore joignable ? |

> **À compléter** : outil de collecte, rétention, tableaux de bord versionnés.

## 4. Alertes

Chaque alerte renvoie au runbook qui dit quoi faire.

| Alerte | Condition | Gravité |
| --- | --- | --- |
| Cible absente | une cible ne répond plus, ou n'existe plus | critique |
| Sonde externe en échec | le site ne répond pas de l'extérieur | critique |
| Taux d'erreurs 5xx | au-dessus d'un seuil sur quelques minutes | critique |
| Latence | p95 au-dessus d'un seuil, durablement | avertissement |
| File bloquée | des tâches en attente et aucune traitée | critique |
| Disque | espace libre sous un premier seuil / sous un second | avertissement / critique |
| Certificat | expire bientôt / expire très bientôt | avertissement / critique |
| Sauvegarde silencieuse | aucun battement de cœur (`docs/BACKUP.md` §5) | critique |

Règles :

- Une alerte critique réveille quelqu'un et se répète ; un avertissement se traite en journée.
- Les alertes de conséquence (5xx, latence) sont **inhibées** quand la cause est déjà signalée (cible absente).
- Les règles d'alerte sont des fichiers versionnés, vérifiés par un test.
- Une alerte sans objet dans le projet (pas de file de travaux, par exemple) est retirée du tableau.

> **À compléter** : outil, seuils chiffrés, canal de notification, personnes d'astreinte
> (`docs/DISASTER-RECOVERY.md` §3) ; seuils revus après un mois de mesures réelles.

## 5. Suivi d'erreurs

- Désactivé tant qu'aucune adresse de collecte n'est configurée : aucune requête sortante par défaut.
- **Aucune donnée personnelle** envoyée : pas de corps de requête, pas de cookie, pas d'e-mail ; l'utilisateur n'est
  désigné que par un identifiant technique.
- La version déployée accompagne chaque erreur, pour relier une régression à un déploiement.
- Le prestataire figure dans la liste des sous-traitants (`docs/RGPD.md` §9) avant d'être activé.

> **À compléter** : choix de l'outil et variable d'activation, déclarée selon la règle des trois endroits
> (`docs/DOCKER.md` §5).

## 6. Vérifier

1. Journaux de l'API : chaque ligne est un objet structuré avec son niveau, son heure, son message et, pour une
   requête, son identifiant.
2. Se connecter avec un mauvais mot de passe, puis relire les journaux : ni le mot de passe, ni le cookie, ni
   l'en-tête d'authentification n'apparaissent en clair.
3. Route de santé : 200 et tous les contrôles ; arrêter une dépendance, relancer : 503 et le contrôle en échec ;
   redémarrer la dépendance.
4. Une fois les métriques en place : leur route renvoie 404 à travers le proxy.
5. Une fois les alertes en place : arrêter un service sur l'environnement de développement et vérifier que l'alerte
   arrive à la bonne personne, dans le délai prévu.

## 7. Limites assumées

- Sans collecte centralisée, les journaux ne survivent pas au-delà de la rotation locale et disparaissent avec le
  conteneur.
- Sans alerte, une panne n'est connue que lorsqu'un utilisateur la signale : la sonde externe et l'alerte « cible
  absente » sont les deux premières à mettre en place.
- Les contrôles de santé disent qu'un service répond, pas qu'il répond juste : les tests de bout en bout et la recette
  couvrent le reste.
