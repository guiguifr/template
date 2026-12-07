# Budgets de performance — {{PROJECT_NAME}}

Rôle : dire ce qui est mesuré, avec quel plafond, et garder l'historique des mesures. Source de vérité des valeurs : le
fichier de budgets du dépôt (en cas d'écart avec ce document, le fichier fait foi). Une enquête de performance se
raconte dans `progress/PERF.md`, pas ici.

## 1. Ce qui est contrôlé

| Budget | Ce qu'il borne | Outil | Commande | Bloquant |
| --- | --- | --- | --- | --- |
| Poids par route | code de première visite d'une page, compressé | `<outil>` | `<commande>` | oui, en pull request |
| Socle partagé | code commun à toutes les routes | `<outil>` | `<commande>` | oui |
| Rendu dans le navigateur | affichage du contenu principal, stabilité, temps de blocage, par page | `<outil>` | `<commande>` | oui, contre un build de production |
| Poids transférés | scripts, total, plus grosse ressource | `<outil>` | `<commande>` | oui, contre un build de production |
| Cohérence du fichier | budget de route ≤ plafond commun, clés présentes | `<outil>` | `<commande>` | oui |

La charge (temps de réponse de l'API sous trafic) a ses propres budgets : `docs/LOAD-TESTS.md` §3.

## 2. Budget de poids

La mesure se fait après une construction de production, sans pile à démarrer : c'est le contrôle le moins cher, donc
le premier à casser.

| Route | Budget | Mesure du AAAA-MM-JJ | Marge |
| --- | --- | --- | --- |
| socle partagé | `<plafond>` | `<mesure>` | `<écart>` |
| `<route>` | `<plafond>` | `<mesure>` | `<écart>` |

Règles :

- un budget dont la route n'existe plus est une **erreur** : il ne protège plus rien, on le retire dans la même tâche
  que la page ;
- une route nouvelle hérite du plafond commun ; elle reçoit son budget propre dès sa première mesure ;
- une colonne par nouvelle mesure, datée, la plus récente à droite.

## 3. Budgets navigateur

Conditions de mesure, fixées dans le fichier de budgets pour que deux passages soient comparables :

| Réglage | Valeur | Pourquoi |
| --- | --- | --- |
| Ralentissement du processeur | `<facteur>` | approche un téléphone de milieu de gamme |
| Nombre de visites par page | `<n>` | cache vide à chacune |
| Synthèse des temps | médiane | une visite lente isolée ne fait pas échouer le budget |
| Synthèse de la stabilité et des poids | pire cas | un décalage ou une ressource lourde ne doit jamais passer, même une fois |
| Serveur de développement | budgets de temps et de poids ignorés, raison affichée | le code n'y est pas minifié : la mesure n'a pas de sens |
| Parallélisme | aucun | la suite ne tourne jamais en même temps qu'une autre |

| Indicateur | Budget | Ce qu'il protège |
| --- | --- | --- |
| Affichage du contenu principal (LCP) | `<ms>` | le contenu principal s'affiche vite |
| Décalage cumulé (CLS) | `<valeur>` | rien ne saute pendant le chargement |
| Temps de blocage (TBT) | `<ms>` | la page répond aux gestes pendant qu'elle charge |
| Scripts transférés | `<poids>` | le code réellement téléchargé |
| Poids total | `<poids>` | la page entière |
| Plus grosse ressource | `<poids>` | aucune ressource isolée démesurée (image, police, script) |

| Page | LCP | CLS | TBT | Scripts | Total | Date de la mesure |
| --- | --- | --- | --- | --- | --- | --- |
| `<route>` | `<mesure>` | `<mesure>` | `<mesure>` | `<mesure>` | `<mesure>` | AAAA-MM-JJ |

> **À compléter** : une ligne par page et par mesure datée, contre un build de production ; ajouter au fichier de
> budgets chaque page publique nouvelle. Une page derrière une session n'est mesurée que si la suite sait s'y connecter.

## 4. Règles de calibrage

1. **Première calibration = première mesure réelle + 8 %.** Un budget posé sans mesure ne protège rien.
2. **Ensuite, mesure + 3 %** : la marge couvre le bruit de mesure, pas une régression.
3. **On resserre après chaque gain** : une optimisation livrée abaisse le budget dans la même tâche, sinon le gain se
   reperd sans alerte.
4. **Toute hausse est décidée par {{OWNER}}**, justifiée et datée dans le fichier de budgets, et accompagnée d'une tâche
   d'allègement dans `progress/TODO.md`. Jamais de hausse « pour faire passer la CI ».
5. **Un budget par route, pas un budget global** : une page lourde ne doit pas se cacher derrière les légères.
6. **Chaque mesure est datée** dans les tableaux des §2 et §3 ; on ajoute une colonne ou une ligne, on n'écrase pas.
7. **Les conditions de mesure ne changent pas** sans recalibrer tous les budgets navigateur le même jour.

## 5. Quand un budget casse

| Symptôme | Cause fréquente | Action |
| --- | --- | --- |
| Une route dépasse son budget de poids | dépendance importée côté client, composant devenu client sans raison | chercher l'import, repasser au rendu serveur, charger à la demande |
| Le socle partagé dépasse | dépendance ajoutée à la mise en page racine | la déplacer dans la page qui s'en sert |
| « Route introuvable » | page supprimée ou renommée | retirer ou renommer son budget |
| Affichage du contenu principal trop lent | image ou police bloquante, requêtes en cascade côté client | précharger, rendre côté serveur, dimensionner les images |
| Décalage cumulé trop élevé | image sans dimensions, bandeau inséré après coup | réserver la place (largeur, hauteur, squelette) |
| Temps de blocage trop long | gros script exécuté au chargement | différer, découper, retirer |
| Résultat instable d'un passage à l'autre | autre suite ou autre charge en cours sur la machine | relancer seul ; ne pas relever le budget |

Une cause non triviale fait l'objet d'un compte rendu dans `progress/PERF.md` (symptôme, mesure avant, correction,
mesure après).

## 6. Intégration continue

Le budget de poids est joué sur chaque pull request, puis les budgets navigateur contre un build de production. Les
deux suites font partie de la campagne complète (`docs/TESTING.md` §11) ; contre la pile de développement, la seconde
signale les budgets ignorés au lieu de les déclarer tenus.

## 7. Limites assumées

- Mesures de laboratoire : elles détectent une régression, elles ne disent pas ce que vivent les utilisateurs réels.
- Le ralentissement du processeur est une approximation.
- Les pages derrière une session et les états rares (liste très longue, erreur) ne sont pas budgétés par défaut.
- Une mesure prise contre un serveur de développement reste indicative et n'entre pas dans les tableaux des §2 et §3.

> **À compléter** : nommer la machine de référence des mesures ; deux machines différentes ne se comparent pas.
