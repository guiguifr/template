# Design system — familles de jetons et règles d'usage de {{PROJECT_NAME}}

Rôle : **comment les jetons sont organisés et comment on s'en sert**. Les valeurs elles-mêmes sont dans `docs/UI.md`
§1 ; leur source est `docs/maquette.html`, recopiée à l'identique dans le code.

## 1. Direction

- **Sobre et lisible** : une couleur d'accent, des surfaces neutres, la hiérarchie portée par la taille et la graisse du
  texte plutôt que par la couleur.
- **Deux thèmes dès le premier jour** : chaque couleur est choisie par paire claire / sombre ; un jeton sans valeur
  sombre n'est pas livré.
- **Accessible par construction** : les contrastes sont une propriété des jetons, pas une vérification après coup
  (`docs/ACCESSIBILITY.md` §2).
- **Calme** : le mouvement confirme une action, il ne décore pas (`docs/UI.md` §1.3).

> **À compléter** : l'identité visuelle propre au projet en trois lignes (ton, couleur d'accent, typographie), dès
> qu'elle est arrêtée avec {{OWNER}}.

## 2. Jetons

| Famille | Règle |
| --- | --- |
| Couleurs de fond | trois niveaux, pas plus ; le texte courant doit tenir 4,5:1 sur chacun |
| Couleurs de texte | jamais de gris ad hoc ; un texte désactivé utilise l'opacité du composant, pas une nouvelle couleur |
| Bordures | un jeton décore, un autre délimite un contrôle (≥ 3:1) : ne pas les échanger |
| Accent | un texte posé sur l'accent utilise toujours le jeton prévu pour cela |
| États | la couleur ne porte jamais seule l'information : toujours un texte ou une icône nommée |
| Focus | un seul style de focus pour tout le site |
| Espacement | une échelle régulière ; le nom du jeton est le multiple ; aucune valeur intermédiaire |
| Typographie | tailles relatives, jamais fixes (zoom du texte à 200 %) |
| Texte | un interligne pour les titres, un pour le texte ; trois graisses au plus |
| Rayons | un par usage : détails, contrôles, cartes et fenêtres, badges |
| Ombres | trois niveaux d'élévation ; teintées en clair, plus denses en sombre |
| Couches | aucun ordre d'empilement numérique dans un composant |
| Mouvement | trois durées, une courbe ; transformation et opacité seulement |
| Gabarit | hauteur minimale d'un contrôle (44 px) ; largeur maximale du contenu |

Les points de rupture sont consignés dans `docs/UI.md` §1.2 : cela évite d'en inventer d'autres.

> **À compléter** : le nom des jetons de chaque famille.

## 3. Règles d'usage

1. **Aucune valeur en dur dans un composant** : couleur, espacement, rayon, ombre, durée et ordre d'empilement passent
   par un jeton. Une valeur manquante se règle en ajoutant un jeton (maquette, code, `docs/UI.md` §1 dans la même
   tâche), pas en écrivant la valeur sur place.
2. **Ajouter un jeton** : valeur claire **et** sombre, usage décrit dans `docs/UI.md` §1, contrastes vérifiés
   (`docs/ACCESSIBILITY.md` §3). Un jeton inutilisé est supprimé.
3. **Nommer par le rôle, pas par la teinte** : « danger », jamais « rouge ». Le nom doit rester juste dans les deux
   thèmes.
4. **Ne pas lire un jeton pour autre chose que son rôle** : la bordure d'un champ n'est pas un séparateur, l'accent
   n'est pas une couleur d'état.
5. **Les mêmes jetons côté script** : une animation pilotée par du code lit les durées et la courbe des jetons ; elle
   ne les recopie pas.
6. **Mobile d'abord** : styles de base pour 320 px, puis les largeurs supérieures ; jamais de règle écrite pour
   « réparer » le mobile après coup.

## 4. Vérifier

- Chercher les valeurs en dur dans les styles des composants (couleurs, dimensions, durées) : le résultat attendu est
  vide hors du fichier de jetons.
- Ouvrir `docs/maquette.html` en clair, en sombre et à 320 px : c'est l'état de référence de chaque composant.

> **À compléter** : le contrôle automatique des valeurs en dur (règle de lint ou test), avec sa commande.
