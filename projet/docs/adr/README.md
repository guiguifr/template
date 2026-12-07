# Décisions d'architecture (ADR) — {{PROJECT_NAME}}

Rôle : index des décisions d'architecture et règles pour en écrire une. Source de vérité : les fichiers de ce dossier ;
les règles permanentes qui en découlent vivent dans `CLAUDE.md`, le constat de sécurité dans `docs/SECURITY.md`.

## 1. Index

| N° | Décision | Date | Statut |
| --- | --- | --- | --- |
| NNNN | `<la décision, en une phrase, avec le lien vers son fichier>` | AAAA-MM-JJ | `<statut>` |

> **À compléter** : une ligne par ADR ajouté, dans l'ordre des numéros. Reporter aussi la ligne dans
> `docs/ARCHITECTURE.md` §10.

## 2. Quand écrire un ADR

Un ADR consigne un choix **engageant**, c'est-à-dire coûteux à défaire ou qui contraint le reste du système :

- mécanisme d'authentification, de session ou d'autorisation ;
- nouveau service ou nouvelle dépendance d'infrastructure (base, file de messages, stockage objet, moteur de
  recherche) ;
- protocole ou format d'échange (temps réel, format de fichier, version d'API) ;
- compromis de sécurité ou de disponibilité assumé (ce qu'on accepte de perdre, et pourquoi) ;
- algorithme métier dont le résultat se voit (calcul, classement, arrondi).

Pas d'ADR pour un choix local et réversible (nom de fichier, découpage d'un composant) : le code et la revue suffisent.
Une question que l'agent ne peut pas trancher seul va d'abord dans `progress/TODO.md` « À clarifier », avec un choix
provisoire ; l'ADR est écrit quand {{OWNER}} a décidé.

## 3. Règles

1. **Un fichier par décision**, numéroté sur quatre chiffres dans l'ordre de création : `NNNN-sujet-court.md`, copié
   depuis `docs/adr/0000-modele.md`.
2. **Le titre énonce la décision**, pas la question : « Sujet : décision en une phrase ».
3. **Valeurs exactes** dans la section « Décision » (durées, tailles, noms de variables, codes d'erreur).
4. **Les alternatives écartées sont écrites**, avec la raison du rejet : c'est ce qui évite de rouvrir le débat.
5. **Les conséquences nomment les tests** qui couvrent la décision et la façon de l'étendre.
6. **On n'édite pas un ADR accepté.** Une précision s'ajoute en `## Addendum du AAAA-MM-JJ — sujet` ; un changement de
   cap fait l'objet d'un **nouvel ADR**, et l'ancien passe au statut « remplacé par NNNN » (seule sa ligne d'en-tête
   change).
7. La décision est aussi datée dans `progress/HISTORY.md` (« Décision validée : … ») ; l'ADR en donne le détail.

## 4. Statuts

| Statut | Sens |
| --- | --- |
| proposé | rédigé, en attente de la décision de {{OWNER}} |
| accepté | décision en vigueur ; le code et les tests s'y conforment |
| remplacé par `NNNN` | historique : la décision en vigueur est dans l'ADR cité |
| abandonné | décision jamais mise en œuvre ; raison indiquée dans un addendum |
