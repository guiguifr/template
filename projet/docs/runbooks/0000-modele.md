# Runbook — <situation en quelques mots>

Rôle : <ce que ce runbook permet de faire, en une phrase>. Conventions et raccourcis de commande :
`docs/runbooks/README.md` §2. Dernière correction : AAAA-MM-JJ · Dernier exercice : AAAA-MM-JJ.

Gabarit : copier ce fichier sous un nom parlant (`<situation>.md`), remplir chaque section, l'ajouter à l'index de
`docs/runbooks/README.md` §1, puis le jouer une fois en exercice.

**Durée visée** : <minutes> · **Gravité habituelle** : S1 | S2 | S3 · **Qui peut le lancer** : <rôle>

## 1. Constater

Ce qui prouve qu'on est dans cette situation, et pas dans une autre.

| Signe | Commande ou endroit où le lire | Valeur qui confirme |
| --- | --- | --- |
| <alerte, message, code de retour> | `<commande>` | <valeur> |

1. `<commande de constat>` — attendu : <résultat>.
2. Noter l'heure et le constat dans le registre d'incident.
3. Si le constat ne correspond pas : s'arrêter et revenir à `docs/runbooks/panne-dependance.md` §1.

## 2. Agir

Une action par étape, avec le résultat attendu et quoi faire s'il n'arrive pas.

1. **Sauvegarder l'état courant** avant tout geste destructif : `<commande>` — attendu : <fichier, taille>.
2. `<commande>` — attendu : <résultat>. En cas d'échec : <geste suivant, ou arrêt>.
3. `<commande>` — attendu : <résultat>.

Ce qu'il ne faut **pas** faire dans cette situation : <gestes dangereux, et pourquoi>.

## 3. Vérifier

L'incident n'est clos que lorsque tout ce qui suit est vrai.

1. `sante` renvoie `200`.
2. <parcours de fumée : action d'un utilisateur et résultat attendu>.
3. <donnée ou volume à contrôler> conforme à <référence>.
4. Les alertes liées sont revenues au vert.

## 4. Après

- Compléter le registre d'incident (heure de fin, durée d'impact).
- Tâches de rattrapage : <ce qui a été différé pendant l'incident>.
- Post-mortem pour un incident S1 ou S2 (`docs/DISASTER-RECOVERY.md` §10).
- Corriger ce runbook si une étape était fausse ou ambiguë, avec la date.

## 5. Limites assumées

- <ce que ce runbook ne couvre pas, et vers quel autre document se tourner>.
