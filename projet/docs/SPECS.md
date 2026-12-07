# Spécifications — {{PROJECT_NAME}}

Rôle : cahier des charges fonctionnel et technique. Source de vérité : ce fichier pour le fonctionnel (texte de
{{OWNER}}, non reformaté par les outils), `docs/maquette.html` pour l'interface.

> Ce document est écrit pour un agent de code et pour {{OWNER}} : il dit **quoi** construire, pas comment
> (`docs/ARCHITECTURE.md`). Rien n'est construit hors de ce document ou d'une décision validée consignée dans
> `docs/UI.md` §3. Un écart entre ce document et la maquette devient une question dans `progress/TODO.md`
> « À clarifier », avec un choix provisoire ; la décision de {{OWNER}} est ensuite datée et reportée ici.

## 1. Vision produit

{{PROJECT_DESCRIPTION}}

> **À compléter** : le public visé, le problème résolu, ce que le produit n'est **pas** (trois à six phrases).

### 1.1 Règle métier fondamentale

> **À compléter** : la règle n°1 du projet, en gras, rédigée ainsi : l'action, « uniquement si » et la condition exacte,
> les rôles concernés, le code HTTP et le code d'erreur de **chaque** refus, l'état intermédiaire s'il y en a un. La
> terminer par : « Cette règle est **toujours vérifiée côté serveur** ; l'interface ne fait que la refléter. » La
> reporter dans `CLAUDE.md` § « Règle métier n°1 ».

## 2. Rôles & permissions

Matrice capacité × rôle. ✅ autorisé · ❌ refusé · ⚠️ autorisé sous condition (voir Notes).

| Capacité | Visiteur | `<RÔLE>` | `<RÔLE>` |
| --- | :-: | :-: | :-: |
| `<capacité, un verbe et son objet>` | ❌ | ✅ | ⚠️ |

Notes :

- Une note par ⚠️ : la condition exacte, avec renvoi à la règle qui la porte.
- Un refus ne révèle jamais l'existence d'une ressource masquée (404 identique à un identifiant inconnu).

> **À compléter** : les rôles réels du projet, une ligne par capacité, et une note pour chaque ⚠️.

## 3. Fonctionnalités détaillées

Chaque fonctionnalité suit le même gabarit, numéroté `3.N` ; une précision décidée plus tard devient une sous-section
datée (`#### 3.N.1 Titre (décision du AAAA-MM-JJ)`), l'ancienne règle restant visible, marquée « abrogée le … ».

| Rubrique | Contenu attendu |
| --- | --- |
| Objectif | une phrase : ce que l'utilisateur obtient |
| Acteurs | rôles concernés (renvoi à la matrice §2) |
| Parcours nominal | étapes numérotées, écran par écran |
| Règles | conditions vérifiées **côté serveur**, valeurs exactes (durées, tailles, limites) |
| Erreurs attendues | code HTTP, code d'erreur, message affiché en {{UI_LANGUAGE}} |
| États d'interface | chargement, vide, erreur ; comportement mobile |
| Critères d'acceptation | phrases vérifiables par un test (elles deviennent les tests et le catalogue de recette) |
| Hors périmètre | ce qui n'est volontairement pas fait |

> **À compléter** : les fonctionnalités du projet, une sous-section `### 3.N` chacune, avec le gabarit ci-dessus.

## 4. Modèle de données (indicatif)

Le contrat du schéma est `docs/DATABASE.md` ; cette section ne donne que les entités et leurs liens.

> **À compléter** : les entités du projet (nom, à quoi elle sert, liens), sans détailler les colonnes.

## 5. Architecture technique

La pile est imposée (`CLAUDE.md` § « Stack ») et décrite dans `docs/ARCHITECTURE.md` ; tout s'exécute dans Docker
Compose (`docs/DOCKER.md`).

> **À compléter** : les contraintes propres au projet (services externes, volumes de données attendus, hébergement).

## 6. Sécurité

Exigences minimales, détaillées et vérifiées dans `docs/SECURITY.md` :

- toute autorisation est vérifiée côté serveur et couverte par un test, dont un cas d'attaquant ;
- aucune donnée sensible exposée par l'API (condensat du mot de passe, coordonnées d'un autre utilisateur) ;
- entrées validées côté client **et** côté serveur ; limitation de débit sur l'authentification ;
- aucun secret dans le code, les images ou Git.

> **À compléter** : les données sensibles du projet et qui a le droit de les voir.

## 7. RGPD

Registre des traitements, durées de conservation et droits des personnes : `docs/RGPD.md`.

> **À compléter** : les données personnelles collectées, leur finalité et leur durée de conservation.

## 8. Qualité & livraison

- Tests : paliers de couverture, mutation sur les règles pures, campagne complète (`docs/TESTING.md`).
- Intégration continue : lint, types, format, tests, contrat d'API, migrations, sécurité (`docs/SECURITY.md` §13).
- Git : Conventional Commits, une tâche = une branche (`CLAUDE.md` § Git).
- Décisions d'architecture consignées en ADR (`docs/adr/README.md`).

## 9. Périmètre & priorités

### 9.1 V1 (ordre de réalisation)

> **À compléter** : la liste ordonnée des étapes de la V1 ; chaque étape devient des tâches de `progress/TODO.md`.

### 9.2 V2 (hors périmètre immédiat, à ne pas bloquer par l'architecture)

> **À compléter** : ce qui est repoussé. Une fonctionnalité avancée depuis la V2 est notée ici avec la date de la
> décision.

### 9.3 Définition de « terminé »

Une fonctionnalité est terminée quand : ses règles serveur sont testées (dont les refus), l'interface est accessible et
responsive (mobile d'abord), les états chargement / vide / erreur existent, les erreurs sont gérées avec des messages en
{{UI_LANGUAGE}}, `docs/API.md` et `docs/maquette.html` sont à jour, et `progress/` est tenu (`CLAUDE.md`).
