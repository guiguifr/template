# Runbooks — {{PROJECT_NAME}}

Rôle : les gestes d'exploitation, pas à pas, pour une personne qui agit sous pression. Le cadre de décision (gravité,
rôles, communication) est dans `docs/DISASTER-RECOVERY.md` ; ce dossier ne contient que des procédures. Chaque runbook
se valide par un exercice (`docs/DISASTER-RECOVERY.md` §8).

## 1. Index

| Runbook | Quand |
| --- | --- |
| `docs/runbooks/panne-dependance.md` | le site répond mal, la route de santé est à 503, un service ne démarre plus |
| `docs/runbooks/restauration.md` | données perdues ou abîmées, volume corrompu, serveur perdu |
| `docs/runbooks/rotation-secret.md` | un secret a fuité ou a pu fuiter, un poste ou un serveur est compromis |
| `docs/runbooks/0000-modele.md` | gabarit pour écrire un nouveau runbook |

Le retour arrière d'un déploiement n'est pas un runbook : `docs/DEPLOY.md` §6.

## 2. Conventions

- Les commandes se lancent **sur le serveur de l'environnement, depuis le dossier du dépôt**.
- Les raccourcis de commande (Compose avec le bon fichier d'environnement, lecture de la route de santé) sont définis
  **une fois par session** ; les runbooks ne les redéfinissent pas :

```sh
E=<environnement>                  # environnement visé ; vide en local
dc() { <docker compose avec le fichier d'environnement de $E> "$@"; }
sante() { <code HTTP de la route de santé de l'environnement visé>; }
```

- Tout runbook suit **Constater → Agir → Vérifier**. **Ne pas sauter la vérification : c'est elle qui dit que
  l'incident est clos.**
- Chaque étape et chaque commande sont notées dans le **registre d'incident**, avec l'heure. Le registre ne contient
  **jamais de secret** : seulement des empreintes.
- Pendant un incident : pas de déploiement, pas de modification sans rapport, un service à la fois.
- Une commande destructive est précédée d'une sauvegarde de l'état courant, même abîmé.
- Un runbook **faux ou ambigu est corrigé dans la semaine**, avec la date de la correction en tête du fichier ; la
  correction est une tâche de `progress/TODO.md`.
- Un nouveau service de la pile arrive avec sa section dans `docs/runbooks/panne-dependance.md`, dans la même tâche.

> **À compléter** : la définition exacte des raccourcis `dc` et `sante` pour le projet.

## 3. Registre d'incident

Un fichier par incident, hors du dépôt (il peut contenir des données personnelles) :

```text
Incident : <titre> · Gravité : S1 | S2 | S3 · Responsable : <nom> · Début : AAAA-MM-JJ HH:MM
HH:MM  constat   …
HH:MM  commande  … (résultat en une ligne)
HH:MM  décision  … (qui décide)
HH:MM  vérifié   …
Fin : AAAA-MM-JJ HH:MM · Suite : post-mortem le AAAA-MM-JJ
```

## 4. Limites assumées

- Tant qu'un runbook n'a pas été joué en exercice, les effets qu'il décrit sont déduits, pas constatés : la date du
  dernier exercice figure en tête de chaque fichier.

> **À compléter** : les services couverts et ceux qui ne le sont pas encore.
