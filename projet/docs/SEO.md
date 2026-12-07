# SEO — fichiers lus par les machines de {{PROJECT_NAME}}

Rôle : ce que le site expose aux moteurs de recherche et aux réseaux sociaux, et les règles qui évitent d'indexer ce
qui ne doit pas l'être. Source de vérité des routes publiques : **un seul module** du front (§2).

## 1. Fichiers

| URL | Fichier | Consommateur | Contenu | État |
| --- | --- | --- | --- | --- |
| `/robots.txt` | `<fichier>` | robots d'indexation | routes publiques autorisées, préfixes privés interdits, lien vers le plan | `<état>` |
| `/sitemap.xml` | `<fichier>` | moteurs de recherche | uniquement les routes publiques, en URL absolues | `<état>` |
| image de partage | `<fichier>` | réseaux sociaux, messageries | image 1200 × 630 générée à partir des jetons | `<état>` |
| balises d'en-tête | `<gabarit>` + chaque page | moteurs, navigateurs | titre propre à la page, description, URL canonique, consigne d'indexation | `<état>` |
| routes de santé | `<fichier>` | contrôles de santé | jamais indexées | `<état>` |

États admis : existe · à compléter · à créer. Un fichier se crée avec ses tests (§4), dans la tâche qui met le site à
disposition du public.

## 2. Règles

1. **Un seul module source** : il exporte la liste des pages indexables et celle des préfixes interdits. Le fichier des
   robots, le plan du site et les métadonnées de page le lisent ; aucune liste de routes n'est recopiée ailleurs.
2. **Page privée = interdite aux robots ET non indexable** : l'interdiction dans `/robots.txt` n'empêche pas
   l'indexation d'une URL connue par ailleurs ; chaque page privée porte aussi la consigne « ne pas indexer ». Aucune
   page privée dans le plan du site.
3. **URL canonique** sur chaque page publique : absolue, sans paramètre de suivi ni de pagination, construite à partir
   de l'adresse publique du site.
4. **Image de partage** 1200 × 630, générée à partir des jetons (`docs/UI.md` §1), avec le nom du site ; pas de texte
   illisible en miniature.
5. **Les environnements non publics ne sont jamais indexables** : hors production, `/robots.txt` interdit tout et le
   proxy ajoute l'en-tête « ne pas indexer ». La règle se teste (§4).
6. **Un titre et une description par page**, propres à la page, en {{UI_LANGUAGE}} ; un seul titre de niveau 1
   (`docs/ACCESSIBILITY.md` §2).
7. **Pas d'URL qui change de sens** : une route publique retirée renvoie 404 ou une redirection permanente, jamais une
   autre page avec le même chemin.
8. **Routes de l'API et de santé** : toujours dans les préfixes interdits.

Classement des routes :

| Route | Publique | Indexable | Dans le plan |
| --- | --- | --- | --- |
| `<route>` | oui / non | oui / non | oui / non |

> **À compléter** : une ligne par route ; toute route de l'application est classée.

## 3. Langues

> **À compléter** : la ou les langues du site. Si le projet est multilingue — une URL canonique par langue (jamais d'une
> langue vers l'autre), liens réciproques entre langues avec une valeur par défaut, aucune détection de langue pour un
> robot ni quand l'URL porte déjà la langue.

## 4. Vérifier

1. `/robots.txt` : hors production, tout est interdit ; en production, les préfixes privés et le lien vers le plan.
2. `/sitemap.xml` : uniquement les routes indexables, en URL absolues.
3. Une page protégée demandée sans session : redirection vers la connexion, jamais de contenu indexable.
4. Dans le code source d'une page publique : un seul titre, une description, une URL canonique absolue.
5. Tests : un test unitaire du module source (toute route de l'application est classée dans l'une des deux listes), un
   test du fichier des robots (tout interdit hors production).

## 5. Limites assumées

- Le rendu de l'image de partage n'est contrôlé qu'à l'œil.
- L'indexation réelle (délais, couverture) ne se vérifie que dans les outils des moteurs de recherche, hors dépôt.

> **À compléter** : ce que le projet ne fait pas (données structurées, suivi de positionnement).
