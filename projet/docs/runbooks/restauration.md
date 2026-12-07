# Runbook — restauration des données

Rôle : retrouver des données perdues ou abîmées, jusqu'à la reconstruction complète sur un autre serveur. Conventions
et raccourcis de commande (`dc`, `sante`) : `docs/runbooks/README.md` §2. Sauvegardes : `docs/BACKUP.md`. Dernière
correction : AAAA-MM-JJ · Dernier exercice : AAAA-MM-JJ.

> Ce runbook ne peut pas rendre ce qui n'a pas été sauvegardé : il suppose `docs/BACKUP.md` §9 en place.

| Situation | Aller à | Durée visée |
| --- | --- | --- |
| Quelques données supprimées ou modifiées à tort, la base fonctionne | §3 (A) | `<durée>` |
| Base illisible, volume corrompu, migration destructrice | §4 (B) | `<durée>` |
| Serveur perdu ou à abandonner | §5 (C) | `<durée sur un serveur de reprise prêt ; durée sinon>` |

## 1. Choisir le point de restauration

| Source | Où | Fraîcheur |
| --- | --- | --- |
| Sauvegarde prise avant le dernier déploiement | serveur | date du déploiement |
| Copies locales | serveur | `<fréquence, durée de rétention>` |
| Sauvegarde hors site | second fournisseur ou autre région | `<fréquence, historique>` |

- Prendre la sauvegarde **la plus récente antérieure au dégât**, pas la plus récente tout court.
- **Tout ce qui a été écrit après ce point est perdu** : le dire au responsable de l'incident, qui décide.
- Vérifier l'empreinte de la sauvegarde contre son manifeste avant de s'en servir (`docs/BACKUP.md` §4).

## 2. Étapes de sûreté (dans tous les scénarios)

1. **Sauvegarder d'abord l'état abîmé** : il sert de preuve et de dernier recours.
2. **Arrêter les écritures** avant de toucher à la base : arrêter l'API et le front.
3. **Conserver un volume corrompu en lecture seule** avant de le recréer.
4. **Ne jamais relancer toute la pile sur une base vide** : la migration créerait un schéma vide qui masque la perte
   et que l'application servirait comme si de rien n'était.
5. Restaurer service par service, dans l'ordre : données, migrations, API, front.
6. Après la restauration : **rejouer les effacements** demandés depuis le point de restauration (`docs/RGPD.md` §4) et
   **révoquer les sessions** (un compte supprimé ou un mot de passe changé depuis sont revenus à leur ancien état).
7. **Supprimer les artefacts en clair** (sauvegardes déchiffrées, exports de travail) une fois la vérification faite.

## 3. Scénario A — données supprimées ou modifiées à tort

**Constater**

1. Délimiter le dégât : quelles tables, quelles lignes, depuis quand (journaux de l'API, heure du geste fautif).
2. Vérifier que le reste de la base est sain : `sante` renvoie `200`.

**Agir** — restaurer à côté, comparer, réinjecter ; ne jamais écraser la base en service.

1. Sauvegarder l'état actuel.
2. Restaurer la sauvegarde choisie dans une **base de travail** distincte.
3. Comparer les lignes concernées entre la base de travail et la base en service.
4. Écrire le script de réinjection, le faire relire, le jouer dans une transaction, contrôler les volumes avant de
   valider.
5. Supprimer la base de travail.

**Vérifier** : §6, plus le contrôle des lignes réinjectées par la personne qui a signalé la perte.

## 4. Scénario B — base illisible ou volume corrompu

**Constater**

1. Journaux de la base : erreur de fichiers de données, démarrage impossible, ou schéma détruit par une migration.
2. Choisir le point de restauration (§1) et annoncer la perte de données correspondante.

**Agir**

1. Arrêter l'API et le front : plus d'écriture.
2. Si la base répond encore, sauvegarder l'état abîmé ; sinon, archiver le volume en lecture seule avant de le
   recréer.
3. Recréer le volume et démarrer **la base seule**, vide ; attendre qu'elle soit saine.
4. Restaurer la sauvegarde dans la base vide, en s'arrêtant à la première erreur.
5. Appliquer les migrations postérieures au point de restauration, puis lire leur sortie en entier.
6. Redémarrer l'API seule, attendre qu'elle soit saine, contrôler `sante`.
7. Redémarrer le front.

Si la base est seulement abîmée par une migration et répond encore, on saute la suppression du volume : on vide puis
on recrée la base avant l'étape 4.

**Vérifier** : §6.

## 5. Scénario C — serveur perdu

**Préparer**

1. Déclarer un incident S1 ; afficher le message d'indisponibilité si le proxy répond encore.
2. Sortir le kit de reprise (`docs/DISASTER-RECOVERY.md` §4) : sans lui, s'arrêter et le reconstituer d'abord.
3. Sur le serveur de reprise : Docker, dépôt cloné à la version en service, fichier d'environnement et secrets
   restitués depuis le kit.
4. Construire ou tirer les images de la version en service.

**Restaurer les données**

1. Récupérer la sauvegarde hors site choisie (§1), la déchiffrer, vérifier son empreinte.
2. Démarrer la base seule, attendre qu'elle soit saine, puis restaurer comme au §4, étapes 4 et 5.
3. Démarrer le cache (les compteurs repartent de zéro).
4. Restaurer les fichiers envoyés, s'ils existent, depuis leur miroir.

**Ouvrir**

1. Démarrer l'API, puis le front, puis le proxy ; contrôler chaque contrôle de santé.
2. Vérifier (§6) **avant** de basculer le DNS.
3. Basculer le DNS (durée de vie courte fixée à l'avance) et le certificat TLS.
4. Renouveler tous les secrets si le serveur perdu a pu être lu par un tiers (`docs/runbooks/rotation-secret.md` §4).

## 6. Vérifier

L'incident n'est clos que lorsque tout ce qui suit est vrai.

1. `sante` renvoie `200`, tous les contrôles sont sains.
2. Le nombre de lignes des tables principales correspond au manifeste de la sauvegarde.
3. Un parcours de fumée passe : connexion, affichage d'une liste, une écriture, relecture de cette écriture.
4. Les journaux de l'API ne montrent aucune erreur de schéma (colonne ou table manquante).
5. Les effacements demandés depuis le point de restauration sont rejoués ; les sessions sont révoquées.
6. Les artefacts en clair sont supprimés ; la sauvegarde de l'état abîmé est rangée, chiffrée, pour le post-mortem.

## 7. Après

- Informer les utilisateurs de la période de données perdue, s'il y en a une.
- Compléter le registre : point de restauration choisi, durée réelle, données perdues.
- Post-mortem (`docs/DISASTER-RECOVERY.md` §10) ; reporter la durée mesurée dans `docs/BACKUP.md` §8.
- Corriger ce runbook si une étape était fausse ou ambiguë, avec la date.

> **À compléter** : les commandes exactes de chaque étape (sauvegarde, base de travail, restauration, migration), une
> fois jouées en exercice.

## 8. Limites assumées

- Sans sauvegarde hors site, le scénario C n'a pas de solution.
- Sans révocation session par session, « révoquer les sessions » revient à changer le secret de signature
  (`docs/runbooks/rotation-secret.md` §2).
- Une restauration ramène aussi les données supprimées à la demande des personnes : l'étape de rejeu des effacements
  dépend d'une trace de ces demandes, à tenir hors de la base restaurée.
- Une restauration à l'instant près demande l'archivage continu des journaux de transactions (`docs/BACKUP.md` §8).
