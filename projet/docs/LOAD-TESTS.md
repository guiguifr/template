# Tests de charge — {{PROJECT_NAME}}

Rôle : dire ce que les tirs de charge mesurent, avec quels seuils, comment les lancer et comment lire un résultat.
Sources de vérité : les fichiers de scénarios, de profils et de seuils du dépôt. **Jamais contre la production.**

## 1. Ce qui est mesuré

| Scénario | Modèle de charge | Parcours | Séries | Ce qu'il prouve |
| --- | --- | --- | --- | --- |
| `<lecture publique>` | arrivées ouvertes (débit imposé) | `<pages et endpoints parcourus>` | `<une étiquette par endpoint>` | la lecture publique tient un débit d'arrivées donné |
| `<compte connecté>` | utilisateurs constants | `<écritures, refus attendu de la règle n°1>` | `<une étiquette par endpoint>` | les écritures et le contrôle d'autorisation tiennent sous charge |

Choix de conception :

- **Arrivées ouvertes pour le public** : le débit ne baisse pas quand le serveur ralentit, comme un vrai trafic ; un
  modèle à utilisateurs fixes masquerait la saturation.
- **Une série par endpoint**, par une étiquette, jamais par URL : chaque identifiant créerait sa série.
- **Les contrôles fonctionnels comptent** : une réponse rapide mais fausse fait échouer le tir.
- **Le refus attendu n'est pas une erreur** : le refus de la règle métier n°1 est déclaré attendu ; il n'entre pas dans
  le taux d'erreur, mais son code est vérifié.
- **Choix pseudo-aléatoires à graine** : deux tirs de même graine font les mêmes choix.

## 2. Mise en place

Prérequis :

1. Docker seulement : l'outil de tir tourne dans une image épinglée.
2. Cible démarrée et saine (route de santé à 200).
3. Comptes : ceux de démonstration, ou un jeu dédié. Le compte du scénario connecté n'a **pas** le droit que la règle
   n°1 réserve ; la préparation du tir le vérifie et s'arrête sinon.
4. Données : si le jeu de base est absent, la préparation du tir le crée, avec un préfixe reconnaissable (§7).
5. Limite de débit : le profil court reste sous la limite globale. Pour les profils plus forts, l'adresse de
   l'injecteur est exemptée sur la cible — hors production uniquement (`docs/SECURITY.md` §14).

Garde-fou de cible, appliqué deux fois (au lancement, puis dans le tir) :

| Cible | Verdict |
| --- | --- |
| poste local | acceptée |
| serveur de développement, reconnu par son nom ou par son fichier d'environnement | acceptée |
| toute autre adresse, dont la production | **refusée** |

> **À compléter** : les fichiers du tir (lancement, scénarios, profils, seuils) et la règle exacte du garde-fou.

## 3. Budgets

Un seuil franchi fait échouer le tir.

| Scénario | Série | p95 | p99 | Autre seuil |
| --- | --- | --- | --- | --- |
| `<scénario>` | `<série>` | `< <ms>` | `< <ms>` | — |
| `<scénario>` | toutes les requêtes du scénario | — | — | erreurs < 1 % |
| tous | contrôles fonctionnels | — | — | tenus > 99 % |
| tous | réponses « limite de débit » | — | — | aucune |

Règles :

1. Les valeurs de départ sont **provisoires** : elles se resserrent avec des mesures, jamais à l'estime, et toujours
   sur la même machine cible (nommée ci-dessous).
2. Une hausse de seuil suit la même règle que les budgets de performance (`docs/PERF-BUDGETS.md` §4) : décidée par
   {{OWNER}}, justifiée, accompagnée d'une tâche dans `progress/TODO.md`.
3. Un endpoint nouveau entre dans un scénario avec son étiquette et son seuil dans la même tâche.

> **À compléter** : la machine cible de référence (processeur, mémoire, base), la date et les p95 mesurés du premier
> tir nominal, puis les seuils recalibrés.

## 4. Profils

| Profil | Débit et utilisateurs | Durée | Usage |
| --- | --- | --- | --- |
| court | `<valeurs>` | ≈ 1 min | prouve que le tir tourne ; campagne de tests, en local |
| nominal | `<valeurs>` | `<durée>` | charge attendue ; serveur de développement, planifiable |
| rupture | `<paliers>` | `<durée>` | recherche du point de rupture ; manuel uniquement, jamais planifié |

> **À compléter** : ajuster les débits au trafic attendu du projet (pic visé × marge) et noter d'où vient le chiffre.

## 5. Lancer un tir

```sh
<commande>      # profil court, en local (suite de la campagne complète)
<commande>      # profil nominal, serveur de développement
<commande>      # afficher la commande sans la lancer
```

| Option | Valeurs | Défaut | Effet |
| --- | --- | --- | --- |
| `<option>` | `<valeurs>` | `<défaut>` | `<cible, profil, scénarios joués, dossier du résumé>` |

Les mots de passe ne passent jamais sur la ligne de commande : seul le **nom** de la variable est transmis, la valeur
reste dans l'environnement. En local, l'injecteur joint le site par la même origine que le navigateur.

## 6. Lire un résultat

| Résultat | Sens | Suite à donner |
| --- | --- | --- |
| succès | tous les seuils tenus | noter la mesure si elle sert de référence (§3) |
| seuil franchi | au moins un seuil dépassé | lire les lignes en échec du résumé, puis le tableau ci-dessous |
| cible refusée | le garde-fou a parlé | corriger la commande ; ne jamais contourner le garde-fou |
| autre erreur | cible injoignable, jeu de données absent, connexion refusée | lire le message de la préparation du tir |

| Signal | Lecture | Action |
| --- | --- | --- |
| connexion refusée à la préparation (429) | limite de connexion atteinte par une campagne récente | attendre la fin de la fenêtre |
| réponses « limite de débit » > 0 | toutes les mesures sont faussées | profil trop fort pour la cible, ou injecteur non exempté |
| contrôles fonctionnels < 99 % | réponses fausses sous charge | lire le contrôle en échec ; c'est un bogue, pas une lenteur |
| p95 tenu, p99 franchi | lenteurs isolées (ramasse-miettes, verrou, connexion) | journaux et métriques sur la période (`docs/OBSERVABILITY.md`) |
| p95 franchi sur une seule série | requête ou index en cause | plan d'exécution de la requête, index (`docs/DATABASE.md`) |
| tout franchi en fin de profil de rupture | point de rupture atteint | noter le débit atteint ; ce n'est pas un échec |
| itérations abandonnées par l'injecteur | l'injecteur n'a pas tenu le débit demandé | tirer depuis une machine plus forte |

Une investigation se consigne dans `progress/PERF.md`.

## 7. Nettoyage

Tout ce que le tir crée porte un préfixe reconnaissable (`LT|`). Le scénario connecté supprime ce qu'il a créé ; le jeu
de base reste en place pour les tirs suivants. Sur un serveur : nettoyer après le tir, puis retirer l'exemption de
l'injecteur.

> **À compléter** : la commande qui retire les données du tir.

## 8. Limites assumées

- **La connexion n'est pas tirée** : sa limite de débit propre interdit une connexion par utilisateur virtuel ; la
  préparation se connecte une fois et partage la session. Un tir d'authentification demande un jeu de comptes dédié.
- Un profil plus long que la durée d'une session doit la renouveler.
- En local, injecteur et cible partagent la machine : le profil court prouve que le tir fonctionne, il ne mesure pas
  une capacité.
- Un seul injecteur, une seule adresse IP : pas de trafic réparti, pas de test d'endurance.
- Les seuils sont provisoires tant que le §3 ne nomme pas de machine de référence.
