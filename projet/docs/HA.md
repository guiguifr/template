# Haute disponibilité — {{PROJECT_NAME}}

Rôle : dire quand la haute disponibilité se justifie, ce qu'elle protège et ce qu'elle coûte. Elle est **optionnelle** :
par défaut, un seul exemplaire de chaque service (`docs/DOCKER.md` §2). La décision de l'activer se consigne dans un
ADR (`docs/adr/README.md`).

## 1. Quand l'activer

La haute disponibilité se décide **sur mesure**, jamais par précaution.

| Mesure (sur 7 jours, `docs/OBSERVABILITY.md`) | Seuil | Réponse |
| --- | --- | --- |
| Processeur de l'API aux heures d'activité | `<seuil>`, de façon durable | second exemplaire de l'API |
| p95 des requêtes | régression durable malgré l'optimisation | second exemplaire, puis profilage |
| Indisponibilité pendant les déploiements | visible des utilisateurs | déploiement progressif (`docs/DEPLOY.md`) |
| Indisponibilité acceptée par {{OWNER}} | inférieure au RTO de `docs/BACKUP.md` §8 | réplique de la base, serveur de reprise |

Sans mesure au-dessus d'un seuil, la bonne réponse est une sauvegarde testée et un retour arrière répété, pas une
seconde instance.

> **À compléter** : les seuils chiffrés retenus et la date de la décision.

## 2. Ce qu'elle protège, ce qu'elle ne protège pas

| Protège | Ne protège pas |
| --- | --- |
| l'arrêt ou le blocage d'un processus applicatif | la perte de l'hôte, si tous les exemplaires y tournent |
| la charge, en la répartissant | une suppression ou une corruption de données (une réplique la recopie) |
| l'interruption pendant un déploiement | un défaut du code, présent dans tous les exemplaires |
| la lecture, avec une réplique de la base | une panne du fournisseur ou du réseau |

**Une réplique n'est pas une sauvegarde.** La haute disponibilité s'ajoute à `docs/BACKUP.md`, elle ne le remplace
pas.

## 3. Ce que l'architecture doit déjà permettre

- L'API est **sans état** : aucune session, aucun compteur ni aucun fichier dans la mémoire ou le système de fichiers
  d'un conteneur. Deux exemplaires peuvent servir le même trafic.
- Les migrations « expand / contract » laissent l'ancienne et la nouvelle version cohabiter (`docs/DEPLOY.md` §5).
- Les contrôles de santé permettent au proxy de n'envoyer le trafic qu'à un exemplaire sain.

Ce qui devient obligatoire avec plusieurs exemplaires : toute tâche planifiée s'exécute **une seule fois** (verrou
partagé), toute mémoire de processus (cache, compteur) passe dans un stockage partagé, les travaux de fond sont
idempotents.

## 4. Comportement en panne

Ce tableau se remplit par un exercice (`docs/DISASTER-RECOVERY.md` §8), pas par déduction.

| Panne | Effet constaté | Reprise (automatique ou manuelle, délai) |
| --- | --- | --- |
| un exemplaire de l'API s'arrête | | |
| la base primaire s'arrête | | |
| le cache s'arrête | | |
| le proxy s'arrête | | |
| l'hôte s'arrête | | |

La promotion d'une réplique de base reste **manuelle** : une bascule automatique mal réglée crée deux bases primaires
et une perte de données pire que la panne.

## 5. Limites assumées

- Plusieurs exemplaires sur un même hôte ne protègent pas de la perte de cet hôte.
- La haute disponibilité ajoute des pièces à surveiller, à sauvegarder et à répéter en exercice : elle a un coût
  d'exploitation permanent.

> **À compléter** : ce qui est réellement en place (nombre d'exemplaires par service, tolérance de panne).
