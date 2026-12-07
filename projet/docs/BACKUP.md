# Sauvegarde hors site et test de restauration — {{PROJECT_NAME}}

Rôle : ce qui est sauvegardé, où, à quelle fréquence, et comment on prouve que la restauration marche. Source de
vérité : les scripts et les tâches planifiées de sauvegarde du projet. Restauration pas à pas :
`docs/runbooks/restauration.md` ; cadre de crise : `docs/DISASTER-RECOVERY.md`.

## 1. Principe

**Une sauvegarde jamais restaurée n'est pas une sauvegarde.** La sauvegarde n'est déclarée en place que le jour où un
test de restauration automatique, chronométré, tourne chaque jour et alerte quand il échoue (§7).

Règles permanentes :

1. La copie de référence est **hors du serveur**, chez un **second fournisseur ou dans une autre région**.
2. Elle est **chiffrée côté client** avant de quitter le serveur ; la phrase secrète n'est pas sur le serveur.
3. Une réplique n'est pas une sauvegarde : elle recopie aussi les suppressions et les corruptions.
4. Le silence est une alerte : l'absence de sauvegarde se détecte, pas seulement son échec (§5).
5. Une sauvegarde est prise **avant chaque migration** (`docs/DEPLOY.md` §4).

## 2. Ce qui est sauvegardé

| Donnée | Où elle vit | Méthode | Reconstructible sans sauvegarde ? |
| --- | --- | --- | --- |
| Base de données | `<volume>` | export logique complet | non |
| Compteurs et caches | `<service>` | non sauvegardés | oui (repartent de zéro) |
| Fichiers envoyés | stockage objet | miroir du compartiment | non |
| Configuration et secrets du serveur | fichier d'environnement, coffre | kit de reprise (`docs/DISASTER-RECOVERY.md` §4) | non |
| Code, migrations, documentation | dépôt Git | dépôt distant | oui |

> **À compléter** : les données durables du projet et la commande de sauvegarde. Toute donnée durable ajoutée rejoint
> ce tableau dans la même tâche que le service (`docs/DOCKER.md` §5, règle des trois endroits).

## 3. Fréquence, rétention, chiffrement

| Paramètre | Valeur de départ | Pourquoi |
| --- | --- | --- |
| Fréquence | toutes les 30 minutes, avec un léger décalage aléatoire | tient un RPO d'une heure avec une marge d'une sauvegarde |
| Rétention | 24 horaires / 14 quotidiennes / 8 hebdomadaires / 12 mensuelles | revenir avant une corruption découverte tard |
| Nettoyage | quotidien, hors des heures d'activité | applique la rétention et libère l'espace |
| Contrôle d'intégrité | quotidien, lecture d'un échantillon | détecte un dépôt de sauvegardes abîmé avant d'en avoir besoin |
| Copies locales | 7 jours sur le serveur | restauration rapide d'une erreur récente |
| Chiffrement | côté client, phrase secrète hors du serveur | le fournisseur de stockage ne peut rien lire |
| Exécution | une seule à la fois (verrou), arrêt à la première erreur | pas de sauvegarde partielle déclarée réussie |

- La phrase secrète est conservée dans le gestionnaire de mots de passe de l'équipe **et** sur papier, en lieu sûr.
- La tâche planifiée rattrape une exécution manquée (serveur éteint) au redémarrage.
- Le coût se chiffre avant de choisir la fréquence : taille d'une sauvegarde × nombre de versions conservées, plus le
  volume des fichiers envoyés.

> **À compléter** : les valeurs retenues par {{OWNER}}, datées.

## 4. Manifeste

Chaque sauvegarde contient un manifeste qui permet de la vérifier sans la base d'origine :

| Champ | Sert à |
| --- | --- |
| date UTC, version applicative | choisir le point de restauration |
| empreinte de chaque fichier | prouver que le fichier restauré est celui qui a été écrit |
| nombre de lignes par table, avant et après l'export | détecter un export tronqué ou incohérent |
| nombre et volume des fichiers envoyés | vérifier le miroir du stockage objet |

Un manifeste absent ou incohérent rend la sauvegarde **inutilisable** : le test de restauration échoue (§7).

## 5. Alerte et battement de cœur

- **Échec** : le script envoie une alerte à la première erreur, avec l'étape en cause — jamais le contenu d'un secret.
- **Battement de cœur** : chaque sauvegarde réussie signale un service de surveillance externe. Si le signal manque,
  l'alerte part toute seule : un serveur éteint ou une tâche désactivée ne passent pas inaperçus.
- L'alerte arrive à une personne nommée (`docs/DISASTER-RECOVERY.md` §3), pas dans une boîte que personne ne lit.

## 6. Restauration réelle

La procédure est dans `docs/runbooks/restauration.md`. Rappels qui ne se négocient pas :

1. Sauvegarder d'abord l'état abîmé.
2. Ne jamais relancer toute la pile sur une base vide : la migration créerait un schéma vide qui masquerait la perte.
3. Tout ce qui a été écrit après le point de restauration est perdu : le dire avant de décider.
4. Rejouer les effacements demandés par des personnes depuis ce point (`docs/RGPD.md` §4).

## 7. Test de restauration automatique et chronométré

Chaque jour, sur une machine qui n'est pas le serveur de production (elle sert aussi de serveur de reprise) :

1. Récupérer la dernière sauvegarde et vérifier ses empreintes contre le manifeste.
2. Restaurer dans une base jetable, sur un réseau sans accès extérieur.
3. Comparer le nombre de lignes par table au manifeste (tolérance de quelques lignes pour les tables écrites pendant
   l'export).
4. Mesurer : **âge de la sauvegarde** (RPO constaté) et **durée de la restauration** (part mesurée du RTO).
5. Écrire un rapport daté (les derniers sont gardés) et signaler le résultat.

| Résultat | Sens |
| --- | --- |
| succès | restauration réussie, objectifs tenus |
| objectifs non tenus | restauration réussie mais RPO ou RTO **dépassé** |
| échec | la sauvegarde est à considérer absente |

Le miroir du stockage objet, plus volumineux, peut n'être restauré qu'une fois par semaine.

## 8. RPO et RTO

| Objectif | Valeur de départ | Définition |
| --- | --- | --- |
| RPO | ≤ 1 h | quantité maximale de données perdues : âge de la dernière sauvegarde saine |
| RTO | ≤ 1 h | délai entre la décision de restaurer et la réouverture du service |

Budget du RTO, sur un serveur de reprise **déjà prêt** :

| Étape | Budget |
| --- | --- |
| Décision et déclaration du sinistre | `<durée>` |
| Mise en route du serveur de reprise | `<durée>` |
| Restauration de la base (durée mesurée au §7) | mesurée |
| Fichiers envoyés, caches, index reconstruits | `<durée>` |
| DNS (durée de vie courte fixée à l'avance) et certificat | `<durée>` |
| Vérification avant réouverture | `<durée>` |

- Sur un serveur neuf, un RTO d'une heure n'est pas tenable : annoncer la durée réaliste.
- Quand l'export devient trop gros ou trop long pour la fréquence visée, passer à l'archivage continu des journaux de
  transactions plutôt qu'à des exports plus fréquents.

> **À compléter** : objectifs validés par {{OWNER}} (date et heure de la décision), durée de restauration mesurée,
> volume et coût mensuel constatés.

## 9. Mise en place (par environnement)

Dans l'ordre ; chaque étape se termine par une ligne dans `progress/HISTORY.md` et, pour ce qui se vérifie à la main,
un point dans `progress/TOTEST.md`.

1. Choisir le stockage hors site (second fournisseur ou autre région) et l'outil de sauvegarde chiffrée ; consigner
   le choix dans un ADR (`docs/adr/README.md`).
2. Créer la phrase secrète, la ranger hors du serveur (§3), l'ajouter au kit de reprise.
3. Écrire le script de sauvegarde (export, manifeste, envoi, alerte, battement de cœur) et son test.
4. Planifier la sauvegarde (§3), puis le nettoyage et le contrôle d'intégrité quotidiens.
5. Écrire le test de restauration (§7), le planifier, brancher son alerte.
6. Faire une restauration réelle complète sur le serveur de reprise et la chronométrer.
7. Déclarer les nouvelles variables selon la règle des trois endroits ; aucun secret dans le dépôt.

> **À compléter** : l'état de chaque étape (à faire / fait le AAAA-MM-JJ), par environnement.

## 10. Limites assumées

- Tant que le §9 n'est pas terminé, la perte du volume de la base est **définitive**.
- Un export logique ne donne pas de restauration à l'instant près : entre deux sauvegardes, les écritures sont perdues.
- Le test de restauration prouve que la base se recharge et que les volumes concordent, pas que chaque donnée est
  juste.
- La phrase secrète perdue rend toutes les sauvegardes illisibles : c'est le seul élément sans plan B.
