# UI — correspondance maquette → application de {{PROJECT_NAME}}

Rôle : référence de l'interface. **Source de vérité : un seul fichier HTML, `docs/maquette.html`**, tenu à jour dans la
même tâche que toute modification d'interface (`CLAUDE.md` § Outils de l'agent). Ce document dit comment la maquette
se traduit en code (jetons, composants, pages) et consigne les décisions validées par {{OWNER}} (§3). En cas d'écart
entre ce document et la maquette, la maquette prime et ce document est corrigé.

## 1. Design system

Les jetons du code sont la **copie exacte** de ceux de la maquette. Aucun composant ne contient de valeur en dur
(couleur, espacement, rayon, durée) : il lit un jeton. Détail des familles et règles d'usage :
`docs/design/design-system.md`.

### 1.1 Jetons de couleur

Chaque jeton a une valeur claire et une valeur sombre ; le thème sombre s'applique automatiquement (préférence du
système) **et** explicitement (choix de l'utilisateur), le choix explicite l'emportant.

| Jeton | Clair | Sombre | Usage |
| --- | --- | --- | --- |
| `<jeton>` | `<valeur>` | `<valeur>` | `<où il sert ; contraste exigé s'il y en a un>` |

> **À compléter** : les jetons de fond, de surface, de texte, de bordure, d'accent, d'état (succès, avertissement,
> danger), de focus et d'ombre. Un jeton de texte ou de bordure de champ porte son contraste minimal dans « Usage ».

### 1.2 Jetons communs aux deux thèmes

| Famille | Jetons et valeurs |
| --- | --- |
| Espacement | `<échelle>` |
| Typographie | `<polices, tailles>` |
| Texte | `<interlignes, graisses>` |
| Rayons | `<échelle>` |
| Couches | `<en-tête, superposition, notification>` |
| Focus | `<épaisseur, décalage>` |
| Gabarit | `<hauteur minimale d'un contrôle, largeur maximale du contenu>` |

Points de rupture : `<valeurs>`. Les styles sont écrits pour le mobile d'abord ; les largeurs supérieures ajoutent des
colonnes.

### 1.3 Mouvement

| Jeton | Valeur | Usage |
| --- | --- | --- |
| `<durée ou courbe>` | `<valeur>` | `<survol, apparition, grande surface>` |

Règles :

- N'animer que la transformation et l'opacité ; jamais une dimension, une position ni une marge.
- Une durée plafond, écrite ici, hors boucles (squelette de chargement) ; pas de rebond, pas de rotation décorative ;
  une seule courbe pour tout le site.
- Une entrée ou une sortie glisse de quelques pixels au plus ; la position de défilement est conservée lors d'un
  changement d'état dans la page.
- **Réduction des animations** : la préférence du système **ou** celle du compte coupe transitions, animations et
  défilement fluide, et fige les boucles.

### 1.4 Composants réutilisables

Un composant partagé existe dès qu'il sert à deux endroits ; avant d'en créer un, réutiliser ceux de ce tableau.

| Composant | Classes de la maquette | Props principales |
| --- | --- | --- |
| `<Composant>` | `<classes>` | `<props>` |

> **À compléter** : les composants réellement présents (lien d'évitement, bouton, carte, badge, champ, alerte, état
> vide, état d'erreur, squelette, notification, fenêtre de dialogue, mise en page) ; retirer ceux que le projet
> n'utilise pas.

### 1.5 Règles d'interface

- **Trois états obligatoires** pour tout bloc qui charge des données : chargement (squelette), vide (message et action
  suivante), erreur (message et bouton « Réessayer »). La maquette les montre tous les trois pour chaque liste.
- **Mobile d'abord** : chaque écran est lisible à 320 px sans défilement horizontal ; les cibles tactiles ont la
  hauteur minimale d'un contrôle.
- **Libellés en {{UI_LANGUAGE}}**, identifiants de code en anglais.
- **Erreurs** : un message de l'API (`{ code, message }`) s'affiche près de l'action qui l'a provoqué ; une erreur de
  champ est reliée à son champ pour les technologies d'assistance.
- **Contrôles** : un test échoue dès qu'un jeton ou une classe diffère entre la maquette et le code ; la suite visuelle
  compare chaque page à ses images de référence (`docs/TESTING.md` §1). Après une modification voulue : régénérer les
  images, puis les **relire** avant de les committer.
- Accessibilité : `docs/ACCESSIBILITY.md`. Référencement : `docs/SEO.md`.

## 2. Correspondance des pages

Une sous-section par écran : `### 2.N Nom — <ancre dans la maquette> → <fichier de la page>`, avec ce tableau, puis une
phrase sur le rendu (serveur ou client), la protection de la page et la redirection éventuelle.

| Bloc maquette | Composants | Données | API |
| --- | --- | --- | --- |
| `<bloc>` | `<composants>` | `<champs affichés ou saisis>` | `<appel, code de retour>` |
| État : chargement | `<composant>` | — | — |
| État : vide | `<composant>` | `<message exact>` | `<réponse vide>` |
| État : erreur | `<composant>` | `<message exact>` | erreur réseau ou 5xx |

L'interface **reflète** la règle métier n°1, elle ne la porte pas : c'est le refus du serveur qui produit le message.

Dernière sous-section, les pages d'erreur :

| Code | Fichier | Déclenché par |
| --- | --- | --- |
| 401 | redirection vers la connexion | page protégée sans session, ou session expirée |
| 403 | message près de l'action | refus d'autorisation de l'API |
| 404 | `<fichier>` | route inconnue, ou ressource masquée |
| 429 | message près de l'action | limite de débit de l'API |
| 500 | `<fichier>` | erreur de rendu ou réponse 5xx de l'API |
| 502 / 503 | page statique servie par le proxy | service arrêté ou en cours de démarrage |

> **À compléter** : les écrans du projet, dans l'ordre de la maquette.

## 3. Écarts maquette ↔ specs

Tout ce que montre la maquette et tout ce que demandent les specs est classé dans l'une des trois listes. Rien n'est
construit s'il n'est pas dans `docs/SPECS.md` ou dans une décision validée ci-dessous.

- `PRESENT_DANS_LES_DEUX` : …
- `PRESENT_DANS_LA_MAQUETTE_UNIQUEMENT` : …
- `PRESENT_DANS_SPECS_UNIQUEMENT` : …

> **À compléter** : refaire ce classement à chaque évolution de `docs/SPECS.md` ou de la maquette ; chaque élément d'une
> liste « uniquement » devient une question dans `progress/TODO.md` § À clarifier, avec un choix provisoire.

### Journal des décisions

En ajout seul, la plus récente en bas. Une décision remplacée n'est jamais supprimée : elle est ~~barrée~~ et suivie de
« abrogée le AAAA-MM-JJ HH:MM, voir … ». Quand {{OWNER}} tranche une question de `progress/TODO.md` § À clarifier, la
décision fonctionnelle est reportée ici et une ligne « Décision validée : … » est ajoutée à `progress/HISTORY.md`.

Forme d'une entrée :

```markdown
### Décision validée par {{OWNER}} le AAAA-MM-JJ HH:MM — sujet

- Ce qui est décidé, en phrases courtes et vérifiables.
- Ce que cela change dans la maquette, les specs ou le code.
```

> **À compléter** : les décisions du projet, à partir de la première.
