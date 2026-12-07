# PERF — compte rendu d'investigation de performance — {{PROJECT_NAME}}

> Gabarit : rempli lors d'une investigation de performance (lenteur signalée, budget dépassé), remplacé à l'investigation suivante. Les budgets et les mesures courantes vivent dans `docs/PERF-BUDGETS.md` ; ce fichier raconte une enquête : symptôme → cause mesurée → correction → résultat.

Investigation demandée le AAAA-MM-JJ HH:MM (`progress/TODO.md`), menée le AAAA-MM-JJ sur `<machine, type de build, jeu de données>`. Un chiffre sans son contexte ne vaut rien.

**Verdict en une phrase** : à écrire (ce qui était lent, pourquoi, ce qui a été corrigé).

Cibles demandées : `<cible>` ✅ ou ❌, avec le chiffre mesuré.

## 1. Méthode et outils

Machine, type de build (développement ou production), nombre de passages, outils (chronométrage serveur, plan d'exécution des requêtes, traces du navigateur), ce qui n'a pas pu être mesuré et pourquoi.

## 2. API et base de données

| Route | Avant p50 / p95 (ms) | Après p50 / p95 (ms) | Requêtes par appel | Cause | Correction |
| --- | --- | --- | --- | --- | --- |

Une sous-section par cause trouvée : `### Sujet : ce qui était perdu, et où (corrigé | non corrigé)`.

## 3. Rendu des pages

| Page | Temps de première réponse avant (ms) | Après (ms) | Cause | Correction |
| --- | --- | --- | --- | --- |

## 4. Transitions et interactions

Ce que l'utilisateur ressent entre deux écrans : rechargements inutiles, absence de squelette, rendu complet à chaque frappe.

## 5. Poids des pages

| Route | Avant | Après | Ce qui a été retiré |
| --- | --- | --- | --- |

## 6. Environnement de développement

Ce qui n'est lent qu'en développement (compilation à la demande, sources montées) et qu'il ne faut pas confondre avec une lenteur du site.

## 7. À mesurer chez {{OWNER}}

Ce que l'agent n'a pas pu mesurer lui-même (détail des étapes dans `progress/TOTEST.md`).

## 8. Non fait, pistes écartées (avec raison)

- Piste : pourquoi elle n'a pas été retenue.
