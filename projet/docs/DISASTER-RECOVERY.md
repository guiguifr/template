# Reprise après sinistre — {{PROJECT_NAME}}

Rôle : qui décide quoi, dans quel ordre, quand le service est perdu ou compromis. Ce document est le cadre ; les gestes
sont dans `docs/runbooks/`. Sauvegardes et objectifs chiffrés : `docs/BACKUP.md`.

**En cas d'urgence, aller directement à :**

| Situation | Runbook |
| --- | --- |
| Le site répond mal, un service est en panne | `docs/runbooks/panne-dependance.md` |
| Des données sont perdues, abîmées, ou le serveur est mort | `docs/runbooks/restauration.md` |
| Un secret a fuité, un serveur est compromis | `docs/runbooks/rotation-secret.md` |
| Une version déployée casse le service | `docs/DEPLOY.md` §6 (retour arrière) |

## 1. Périmètre

| Sinistre | Probabilité | Conséquence sans plan | Réponse |
| --- | --- | --- | --- |
| Panne d'une dépendance (base, cache) | `<niveau>` | service dégradé ou arrêté, diagnostic improvisé | `docs/runbooks/panne-dependance.md` |
| Déploiement fautif | `<niveau>` | erreurs en série, correction à chaud risquée | retour arrière, `docs/DEPLOY.md` §6 |
| Suppression ou corruption de données | `<niveau>` | perte définitive | `docs/runbooks/restauration.md` |
| Perte du serveur ou de son disque | `<niveau>` | arrêt de plusieurs jours, perte de toutes les données | restauration sur le serveur de reprise |
| Fuite d'un secret, compromission | `<niveau>` | accès illégitime durable, obligation de notification | `docs/runbooks/rotation-secret.md`, §6 |
| Indisponibilité d'un prestataire externe | `<niveau>` | fonctionnalité bloquée sans message clair | mode dégradé décrit dans le runbook de panne |

> **À compléter** : les probabilités selon l'hébergement réel, et les sinistres propres au projet.

## 2. Objectifs

| Donnée | RPO | RTO | Moyen |
| --- | --- | --- | --- |
| Base de données | `<durée>` | `<durée>` | sauvegarde hors site |
| Fichiers envoyés | `<durée>` | `<durée>` | miroir hors site |
| Compteurs et caches | sans objet | immédiat | repartent de zéro |
| Configuration et secrets | à chaque changement | dans le RTO | kit de reprise (§4) |

Le budget détaillé du RTO est dans `docs/BACKUP.md` §8. Ces objectifs ne valent que si le test de restauration
quotidien les mesure et les tient.

## 3. Rôles et contacts

| Rôle | Responsabilité | Personne | Suppléant |
| --- | --- | --- | --- |
| Responsable de l'incident | déclare, décide (restaurer, rouvrir), tient le registre | {{OWNER}} | |
| Technique | exécute les runbooks, mesure, rend compte | | |
| Communication | informe les utilisateurs, répond aux demandes | | |
| Protection des données | qualifie une violation, notifie l'autorité (§6) | | |

Une seule personne décide à un instant donné. Les coordonnées (téléphone, messagerie de secours) sont dans le kit de
reprise, pas dans le dépôt.

> **À compléter** : noms, suppléants et moyens de contact hors des outils qui peuvent être en panne.

## 4. Kit de reprise (hors du serveur)

| Élément | Sans lui |
| --- | --- |
| Phrase secrète des sauvegardes | aucune sauvegarde n'est lisible |
| Accès au stockage hors site | impossible de récupérer les sauvegardes |
| Clés du coffre de secrets, fichier d'environnement du serveur | la pile ne démarre pas sur un nouveau serveur |
| Accès à l'hébergeur, au registre de domaines et au DNS | impossible de créer un serveur ou de rediriger le trafic |
| Accès au dépôt Git et à la CI | impossible de reconstruire les images |
| Ce document, les runbooks et les contacts, en copie hors ligne | on improvise |

Le kit vit dans le gestionnaire de mots de passe de l'équipe, avec une copie papier scellée. Il est relu à chaque
exercice (§8) et à chaque arrivée ou départ (`docs/SECRETS.md` §6).

## 5. Gravité et déclenchement

| Niveau | Définition | Délai de prise en charge | Exemple |
| --- | --- | --- | --- |
| S1 | service indisponible, données perdues ou compromises | immédiat | serveur perdu, fuite d'un secret |
| S2 | fonctionnalité majeure dégradée, pas de perte de données | dans l'heure | connexion impossible, dépendance en panne |
| S3 | gêne limitée, contournement connu | jour ouvré suivant | lenteur, erreur sur une page secondaire |

Arbre de décision d'un S1 :

1. Des données sont-elles exposées ou un secret a-t-il fuité ? Oui → `docs/runbooks/rotation-secret.md`, puis §6.
2. Le serveur répond-il ? Non → restauration sur le serveur de reprise (`docs/runbooks/restauration.md`).
3. La base est-elle saine ? Non → restauration de la base seule.
4. Sinon → `docs/runbooks/panne-dependance.md`.

## 6. Communication et obligations

- **Utilisateurs** : message d'indisponibilité dès la déclaration d'un S1, sans cause supposée ni délai promis ;
  message de retour à la normale après la vérification.
- **Violation de données personnelles** : qualification sous 24 heures ; notification à l'autorité de contrôle **sous
  72 heures** après en avoir eu connaissance ; information des personnes si le risque est élevé (`docs/RGPD.md` §6).
- **Registre d'incident** : chaque décision et chaque commande y sont horodatées ; aucun secret, seulement des
  empreintes.
- Pendant un incident, pas de déploiement, pas de modification non liée.

## 7. Déroulé d'un sinistre

1. **Déclarer** : niveau de gravité, responsable, heure de début ; ouvrir le registre.
2. **Contenir** : empêcher l'aggravation (couper un accès, arrêter une écriture) sans détruire les preuves.
3. **Qualifier** : ce qui est touché, depuis quand, quelles données ; décider de restaurer ou de réparer.
4. **Réparer ou restaurer** : suivre le runbook, service par service, sans sauter d'étape.
5. **Vérifier avant de rouvrir** : route de santé à 200, parcours de fumée, volumes de données cohérents.
6. **Rouvrir** : lever le message d'indisponibilité, surveiller une heure, clore le registre.
7. **Post-mortem** dans les 5 jours ouvrés (§10) ; les actions deviennent des tâches dans `progress/TODO.md`.

## 8. Exercice trimestriel

### 8.1 Calendrier

Un exercice par trimestre, premier mois du trimestre ; un rappel automatique évite l'oubli. Chaque trimestre vérifie
aussi le kit de reprise et relance un test de restauration.

### 8.2 Scénarios

| Id | Scénario | Ce qu'on joue | Ce qu'on mesure |
| --- | --- | --- | --- |
| T1 | Perte du serveur | restauration complète sur le serveur de reprise, à partir du kit seul | RTO réel, étapes manquantes |
| T2 | Fuite d'un secret | rotation complète sur l'environnement de développement | durée, sessions coupées |
| T3 | Panne d'une dépendance | arrêt de la base puis du cache, observation, redémarrage | effet réel, délai de reprise |
| T4 | Données abîmées | restauration de la base seule à un point choisi | RPO réel, données perdues |

Un service arrêté pour un exercice est **toujours** redémarré, même si l'exercice est interrompu.

### 8.3 Registre

| Date | Env. | Scénario | Résultat | Mesures | Écarts et actions |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

## 9. Limites connues

- Tant que `docs/BACKUP.md` §9 n'est pas terminé, les objectifs du §2 sont des cibles, pas des engagements.
- Tant qu'aucun exercice n'a été joué, les effets décrits dans les runbooks sont déduits, à confirmer par le
  scénario T3.
- Sans serveur de reprise prêt, le RTO réel se compte en heures.
- Le plan suppose qu'au moins une personne du §3 est joignable et possède le kit.

## 10. Modèle de post-mortem

Sans blâme : on cherche ce qui, dans le système, a rendu l'erreur possible. Le post-mortem s'écrit hors du dépôt si son
contenu est sensible.

```markdown
# Post-mortem — <titre> (AAAA-MM-JJ)

Gravité : S1 | S2 | S3 · Durée d'impact : … · Responsable de l'incident : …

## Résumé (3 lignes)

## Impact (qui, quoi, combien de temps, quelles données)

## Chronologie (heures locales du projet, depuis le registre)

## Cause (technique, puis ce qui l'a rendue possible)

## Ce qui a marché

## Ce qui a manqué

## Actions

- [ ] action — responsable — échéance
```
