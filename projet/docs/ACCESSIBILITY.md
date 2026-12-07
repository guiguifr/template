# Accessibilité — règles, contrôles et audit de {{PROJECT_NAME}}

Rôle : ce qui est exigé dès la conception, ce que les tests contrôlent, et le compte rendu d'audit (constats, grille,
taux). La maquette `docs/maquette.html` applique ces règles ; `docs/UI.md` §1 en donne les jetons.

## 1. Cible et périmètre

- **Cible : WCAG 2.1 niveau AA** (équivalent RGAA 4.1), sur toutes les pages, en thème clair et en thème sombre.
- Une page nouvelle entre dans le périmètre dans la tâche qui la crée : elle est ajoutée à la liste des pages
  contrôlées (§4) et à la grille du §6.

> **À compléter** : la liste des pages du périmètre.

## 2. Règles de conception

Ces règles s'appliquent **avant** tout test : une interface qui les respecte passe les contrôles du §4.

| Règle | Critère WCAG | Où elle est tenue |
| --- | --- | --- |
| Contraste du texte ≥ 4,5:1 sur son fond réel (3:1 pour un grand texte) | 1.4.3 | paires de jetons, `docs/UI.md` §1.1 |
| Bordure d'un champ, d'une case, d'un bouton secondaire ≥ 3:1 | 1.4.11 | jeton dédié, distinct du séparateur décoratif |
| Un seul style de focus, visible partout, de contraste ≥ 3:1 | 2.4.7, 1.4.11 | règle globale, jeton de focus |
| Le premier arrêt de tabulation est un lien d'évitement vers le contenu principal | 2.4.1 | gabarit de page |
| Aucune barre de défilement horizontale à 320 px de large | 1.4.10 | styles écrits pour le mobile d'abord |
| Tailles de texte relatives ; la page reste utilisable avec le texte agrandi à 200 % | 1.4.4 | jetons de typographie |
| Un seul titre de niveau 1 par page, titres sans saut de niveau, un seul contenu principal, un titre de page propre à chaque page | 1.3.1, 2.4.2, 2.4.6 | gabarit de page |
| Chaque champ a une étiquette visible ; l'erreur est reliée à son champ | 1.3.1, 3.3.1, 3.3.2 | composant de champ |
| Message d'état annoncé comme un statut, erreur annoncée comme une alerte | 4.1.3 | composants de notification et d'alerte |
| Fenêtre modale : focus initial, fermeture par Échap, **retour du focus** au déclencheur | 2.1.2, 2.4.3 | composant de dialogue |
| La couleur ne porte jamais seule une information (un statut a toujours son texte) | 1.4.1 | badges, alertes |
| Cibles tactiles d'au moins 44 px de haut | 2.5.5 (AAA, retenu) | boutons, champs |
| Animations coupées par la préférence du système ou celle du compte | 2.3.3 | `docs/UI.md` §1.3 |
| Image décorative : texte de remplacement vide ; image porteuse d'information : texte qui la décrit | 1.1.1 | revue de code |
| Lien ouvrant une nouvelle fenêtre : annoncé dans son intitulé | 3.2.5 (retenu) | revue de code |

## 3. Méthode

| Contrôle | Outil | Où |
| --- | --- | --- |
| Contraste des paires de jetons (clair, sombre automatique, sombre explicite) | test unitaire (calcul du ratio) | `<suite>` |
| Règles d'accessibilité sur chaque page, dans un vrai navigateur | moteur de règles automatiques | `<suite>` |
| Clavier : lien d'évitement, focus visible, ordre | test de bout en bout | `<suite>` |
| Largeur de 320 px, réduction des animations | test de bout en bout | `<suite>` |
| Erreurs de balisage dans le code des composants | lint d'accessibilité, configuration stricte | `<configuration>` |
| Lecteur d'écran, zoom à 200 %, espacement du texte | revue manuelle | grille du §6 |

## 4. Contrôles automatiques

Réglages à ne pas assouplir pour faire passer une page :

- Niveaux contrôlés : A et AA de WCAG 2.0 et 2.1, plus les bonnes pratiques de l'outil.
- **Échec** sur toute violation d'impact sérieux ou critique ; les impacts mineurs et modérés sont joints au rapport du
  test, sans le faire échouer.
- Chaque page est contrôlée **en clair et en sombre**.
- La mesure est prise une fois le réseau au repos **et les animations finies** : un texte mesuré pendant un fondu donne
  un faux défaut de contraste, différent à chaque passage.
- **Exceptions connues** : la liste (règle → raison) est **vide au départ**. Une entrée sans raison écrite est refusée
  en revue ; une exception se retire dès que sa cause est corrigée.
- Une désactivation du lint porte sa raison sur la ligne et ne vise qu'un élément.

## 5. Constats et corrections

Défauts réels trouvés par les contrôles ou la revue, et leur correction. Un défaut non corrigé dans la tâche devient une
ligne de `progress/TODO.md` § Problèmes connus.

| # | Constat | Critère | Correction (fichier, date) |
| --- | --- | --- | --- |
| — | — | — | — |

Examinés et conservés (avec justification) :

> **À compléter** : ce qui a été signalé par un outil mais gardé volontairement, avec la raison.

## 6. Revue manuelle par thématique

Grille RGAA 4.1. « Contrôlé » décrit ce qui a réellement été vérifié, « Reste à vérifier » ce qu'aucun contrôle n'a
encore couvert. Une case vide veut dire « non contrôlé », jamais « conforme ».

| Thématique | Contrôlé | Reste à vérifier |
| --- | --- | --- |
| 1. Images | | |
| 2. Cadres | | |
| 3. Couleurs | | |
| 4. Multimédia | | |
| 5. Tableaux | | |
| 6. Liens | | |
| 7. Scripts | | |
| 8. Éléments obligatoires | | |
| 9. Structuration de l'information | | |
| 10. Présentation de l'information | | |
| 11. Formulaires | | |
| 12. Navigation | | |
| 13. Consultation | | |

> **À compléter** : remplir la grille au premier audit, page par page du périmètre (§1).

## 7. Taux de conformité

Par critère : **C** conforme, **NC** non conforme, **NA** non applicable, **NT** non testé.

| Thème | C | NC | NA | NT | Détail |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |

- Taux de conformité = **C / (C + NC)**.
- Variante prudente = C / (C + NC + NT) : un critère non testé y compte comme non conforme. Publier les deux tant qu'il
  reste des NT.

## 8. Relancer l'audit

1. Pile démarrée et saine (`docs/COMMANDES.md` §1).
2. Contraste des jetons, puis règles automatiques et clavier (`docs/COMMANDES.md` §2).
3. En cas d'échec instable (la page en défaut change d'un passage à l'autre) : chercher une animation en cours au
   moment de la mesure avant de toucher aux couleurs.
4. Reporter les défauts au §5, mettre à jour la grille du §6 et le taux du §7, dater le compte rendu.

## 9. Limites assumées

- Un outil automatique ne détecte qu'une partie des défauts : pertinence d'un texte de remplacement, ordre de lecture,
  compréhension d'un message d'erreur, parcours au **lecteur d'écran** ne sont vus que par la revue manuelle.
- Le zoom à 200 % et l'espacement du texte ne sont pas automatisés.

> **À compléter** : dater chaque audit, nommer qui l'a mené et ce qui n'a pas été audité.
