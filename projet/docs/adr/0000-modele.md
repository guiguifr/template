# ADR NNNN — Sujet : décision en une phrase

Date : AAAA-MM-JJ (décision prise le AAAA-MM-JJ, formalisée ici) · Statut : proposé · Périmètre : `<fichiers ou modules
touchés>`, `<document et section concernés>`.

> Gabarit : copier ce fichier en `NNNN-sujet-court.md`, remplacer chaque rubrique, puis ajouter la ligne à l'index de
> `docs/adr/README.md` et à `docs/ARCHITECTURE.md` §10. Règles d'écriture : `docs/adr/README.md` §3.

## Contexte

Un paragraphe : le problème à résoudre et les contraintes qui pèsent sur la solution (plusieurs instances, absence
d'état, mode dégradé, volume attendu, exigence de sécurité ou de conformité). Ce qui est déjà en place et ne doit pas
changer.

## Décision

1. **Premier choix**, avec ses valeurs exactes (durée, taille, nom de variable, code d'erreur).
2. **Deuxième choix**, formulé de façon vérifiable.
3. …

## Alternatives écartées

- **Option A** : pourquoi elle est rejetée (coût, risque, contrainte non tenue).
- **Option B** : pourquoi elle est rejetée.

## Conséquences

- Effets sur l'exploitation (nouveau service, variable d'environnement, sauvegarde, surveillance).
- Limites assumées et ce qui déclencherait une révision de la décision.
- Comment étendre la décision (ajouter un cas, changer une valeur).
- Tests qui couvrent la décision : `<fichiers de test>`.

<!-- Rubrique facultative, ajoutée plus tard sans toucher au reste ; se place entre « Décision » et
     « Alternatives écartées » :

## Addendum du AAAA-MM-JJ — sujet

Ce qui est précisé ou ajusté, pourquoi, et les fichiers concernés.
-->
