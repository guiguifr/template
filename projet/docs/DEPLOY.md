# Déploiement et retour arrière — {{PROJECT_NAME}}

Rôle : comment une version arrive sur un serveur et comment on revient en arrière. Sources de vérité : les scripts de
déploiement et de retour arrière du projet. Exécution et images : `docs/DOCKER.md`.

## 1. État

| Élément | État | Où |
| --- | --- | --- |
| Contrôle « expand / contract » des migrations | `<état>` | §5 |
| CI : qualité, sécurité, construction des images | `<état>` | `docs/DOCKER.md` §11 |
| Images de production | `<état>` | `docs/DOCKER.md` §8 |
| Contrôles de santé | `<état>` | `docs/DOCKER.md` §9 |
| Fichier Compose et fichier d'environnement du serveur | `<état>` | `docs/DOCKER.md` §1 |
| Scripts de déploiement et de retour arrière | `<état>` | §4 et §6 |
| Sauvegarde avant migration | `<état>` | `docs/BACKUP.md` |

États admis : en place · partiel · à faire. Rien n'est déclaré en place sans avoir été exécuté ; un premier passage
réel se consigne dans `progress/TOTEST.md`.

## 2. Principes

1. **Une étiquette d'image par version**, jamais `latest` : revenir en arrière, c'est redémarrer l'étiquette
   précédente.
2. **Tout échec arrête le déploiement avant le premier geste irréversible** (sauvegarde, migration, arrêt d'un
   conteneur) et laisse l'ancienne version en service.
3. **Sauvegarde de la base avant toute migration**, vérifiée (taille non nulle, empreinte notée).
4. **Les migrations passent avant le nouveau code**, pendant que l'ancienne version sert encore le trafic : chaque
   migration est donc compatible avec l'ancien **et** le nouveau code (§5).
5. **On attend les contrôles de santé** : une version n'est déclarée en service que lorsque ses services sont sains ;
   au-delà d'un délai écrit ici, le déploiement est en échec.
6. **Le retour arrière tient en une commande**, ne joue aucune migration et **ne défait pas les données** (§6).
7. **Un seul déploiement à la fois** : verrou côté serveur, et côté CI un groupe de concurrence sans annulation (on
   n'interrompt jamais une migration).
8. **Le dépôt reste la vérité** : après un retour arrière, le commit fautif est annulé dans Git, sinon le prochain
   déploiement le remet en service.

## 3. Versions et images

| Déclencheur | Version déployée | Étiquette d'image |
| --- | --- | --- |
| fusion sur la branche d'intégration | empreinte courte du commit | `<empreinte>` |
| version publiée | `X.Y.Z` (étiquette Git `vX.Y.Z`) | `X.Y.Z` |
| retour arrière | version précédente de l'historique | étiquette déjà construite |

- Les deux dernières versions restent sur le serveur ; les plus anciennes sont supprimées après un déploiement réussi.
- Chaque déploiement ajoute une ligne (date, version, auteur, résultat) à un historique local au serveur, ignoré par
  Git.

> **À compléter** : registre d'images ou construction sur le serveur, nom de la branche d'intégration, variable
> d'étiquette d'image (à déclarer selon la règle des trois endroits, `docs/DOCKER.md` §5).

## 4. Déploiement

Étapes enchaînées par le script de déploiement, dans cet ordre :

0. **Contrôles préalables, sans effet de bord** : environnement attendu, adresse publique en `https`, cookies
   sécurisés, données de démonstration désactivées, aucune exemption de débit, **aucune valeur d'exemple
   (`change-me`)**, configuration Compose valide, dépôt propre et poussé.
1. **Images** : construire ou tirer l'étiquette de la version ; échec = arrêt, rien n'a changé.
2. **Sauvegarde** de la base (`docs/BACKUP.md`) ; échec = arrêt.
3. **Migrations** ; échec = arrêt, l'ancienne version tourne toujours (les migrations « expand » ne la gênent pas).
4. **Démarrage** des nouveaux conteneurs ; attente des contrôles de santé ; bascule du proxy ; arrêt des anciens
   conteneurs avec un délai de grâce.
5. **Vérification et trace** : route de santé à 200 à travers le proxy, parcours de fumée, ligne ajoutée à
   l'historique.

> **À compléter** : la commande de déploiement, son déclenchement par la CI (accès au serveur limité à cette seule
> commande, verrou, groupe de concurrence sans annulation) et sa simulation dans les tests des scripts (§8).

## 5. Migrations « expand / contract »

Chaque migration porte un en-tête de phase, contrôlé en CI (règles complètes : `docs/DATABASE.md` §7).

```sql
-- migration-phase: expand
ALTER TABLE "<Table>" ADD COLUMN "<colonne>" TEXT;
```

```sql
-- migration-phase: contract
-- contract-after: X.Y.Z
ALTER TABLE "<Table>" DROP COLUMN "<ancienne colonne>";
```

| Phase | Autorisé | Quand |
| --- | --- | --- |
| `expand` | ajouts : table, colonne nulle ou avec valeur par défaut, index, valeur d'enum | avec la version qui commence à utiliser l'objet |
| `contract` | suppressions, renommages, changement de type, passage à `NOT NULL` | au plus tôt une version **après** celle dont le code a cessé de l'utiliser (`contract-after`) |

Règles complémentaires :

- Ne jamais modifier une migration déjà appliquée quelque part : en écrire une nouvelle.
- Renommer = ajouter (`expand`), remplir par lots, basculer le code, puis supprimer (`contract`) une version plus tard.
- Une nouvelle valeur d'enum a sa propre migration.
- Un remplissage de données volumineux se fait par lots, hors de la migration de schéma.

## 6. Retour arrière

- Le script de retour arrière redémarre l'étiquette précédente de l'historique (ou celle passée en argument), attend
  les contrôles de santé et ajoute une ligne à l'historique. **Aucune migration, aucune sauvegarde.**
- Il ne **défait pas les données** : c'est la discipline du §5 qui garantit que l'ancien code fonctionne sur le schéma
  migré. Des données abîmées relèvent de `docs/runbooks/restauration.md`.
- Ensuite : annulation du commit fautif sur la branche d'intégration, tâche de correction dans `progress/TODO.md`,
  post-mortem si la panne a été visible (`docs/DISASTER-RECOVERY.md` §10).
- Le retour arrière se répète **avant** d'en avoir besoin (§7).

> **À compléter** : la commande de retour arrière et sa simulation dans les tests des scripts.

## 7. Mise en service (une fois par environnement)

1. Serveur : Docker, utilisateur de déploiement sans mot de passe, pare-feu (80, 443, SSH), dépôt cloné.
2. Fichier d'environnement du serveur et secrets (`docs/SECRETS.md` §4) ; aucune valeur d'exemple.
3. DNS et certificat TLS ; redirection 80 → 443 ; en-têtes de production (`docs/SECURITY.md` §4).
4. Premier déploiement, puis **premier retour arrière à blanc** vers la même version.
5. Sauvegarde et premier test de restauration (`docs/BACKUP.md` §7) avant toute donnée réelle.
6. Environnement hors production : non indexé par les moteurs de recherche (`docs/SEO.md`), accès restreint.

> **À compléter** : hébergeur, nom de domaine, procédure TLS, date et résultat de la première mise en service.

## 8. Tests

| Ce qui est testé | Comment | État |
| --- | --- | --- |
| Règles « expand / contract » | tests du contrôle des migrations | `<état>` |
| Migrations du dépôt conformes | contrôle en CI | `<état>` |
| Configuration Compose et variables | validation de la configuration, contrôle de cohérence (`docs/DOCKER.md` §5) | `<état>` |
| Images de production construites et démarrables | CI | `<état>` |
| Scripts de déploiement et de retour arrière | simulation avec une fausse commande `docker`, dans un dossier jetable | `<état>` |

Une simulation prouve l'enchaînement et les arrêts sur échec ; elle ne prouve ni le comportement réel de Compose ni
celui du proxy : le premier passage réel se consigne dans `progress/TOTEST.md`.

## 9. Dépannage

| Symptôme | Cause probable / action |
| --- | --- |
| Refus à l'étape 0 | valeur d'exemple ou réglage de production incorrect : corriger le fichier d'environnement |
| Migration en échec | lire ses journaux ; l'ancienne version tourne ; corriger par une nouvelle migration |
| Nouveaux conteneurs jamais sains | lire leurs journaux (variable manquante) ; les anciens servent toujours ; pas de bascule |
| 502 après la bascule | le proxy vise encore les anciens conteneurs : le recharger, vérifier la santé du front |
| Erreurs applicatives après un déploiement « vert » | retour arrière (§6), puis diagnostic à froid |
| Déploiement bloqué par le verrou | un autre déploiement est en cours ou s'est interrompu : vérifier avant de lever le verrou |

## 10. Limites assumées

- Tant que les scripts ne sont pas écrits **et répétés**, ce document décrit la cible, pas l'existant.
- Le contrôle des migrations lit le SQL, pas l'intention : il ne détecte pas un remplissage de données incompatible
  avec l'ancien code.
- Le retour arrière ne couvre pas une migration `contract` déjà jouée : elle se joue une version plus tard précisément
  pour cela.
- Une seule instance par service : la bascule comporte une courte fenêtre où une requête longue peut être coupée.
