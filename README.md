# Template de méthode — règles, suivi et documents d'un projet

Ce dossier ne contient **que des fichiers Markdown**. Il réunit des bonnes pratiques pour mener un projet avec un agent
d'IA : la **syntaxe** de chaque fichier (`CLAUDE.md`, `progress/*.md`, `docs/**/*.md`, `README.md`) et les **méthodes
de travail** qu'ils imposent à l'agent comme aux personnes. Il est générique : il ne contient ni script, ni code, ni
fichier de configuration, ni nom d'application ; il ne dépend d'aucune pile technique et ne s'exécute pas.

Il sert à **créer un projet** (§2) ou à **améliorer un projet existant** (§3). L'inventaire des pratiques et de leur
emplacement est dans `BONNES-PRATIQUES.md`.

Ce fichier et `BONNES-PRATIQUES.md` sont le mode d'emploi du template : ils ne se copient pas dans un projet. Tout ce
qui se copie est dans `projet/`.

## 1. Ce que contient le template

```
README.md                 ce mode d'emploi (non copié)
BONNES-PRATIQUES.md       inventaire : pratique → emplacement → niveau (non copié)
projet/                   ce qui se copie à la racine d'un projet
  CLAUDE.md               règles permanentes, lues à chaque session
  README.md               gabarit du README du projet
  progress/
    TODO.md               à clarifier · à faire · problèmes connus
    HISTORY.md            actions réalisées, la plus récente en haut
    TOTEST.md             ce que le responsable doit vérifier, en étapes numérotées
    TESTS-EN-ERREUR.md    gabarit du rapport des tests en échec
    PERF.md               gabarit du compte rendu d'investigation de performance
  docs/
    SPECS.md  UI.md  design/design-system.md                                  le produit et son interface
    ARCHITECTURE.md  API.md  DATABASE.md  DOCKER.md  COMMANDES.md  adr/       la technique et ses décisions
    TESTING.md  SECURITY.md  RECETTE.md  ACCESSIBILITY.md  SEO.md
    PERF-BUDGETS.md  LOAD-TESTS.md  DOUBLONS.md                               la qualité
    DEPLOY.md  BACKUP.md  SECRETS.md  OBSERVABILITY.md  HA.md
    DISASTER-RECOVERY.md  RGPD.md  runbooks/                                  l'exploitation
```

Chaque fichier de `projet/` est à la fois une **règle du jeu** (ce qui est écrit s'applique tel quel) et un
**gabarit** (les blocs « À compléter » disent ce que le projet doit y écrire, et sous quelle forme).

## 2. Créer un projet

1. Copier **le contenu** de `projet/` à la racine du dépôt du projet (`CLAUDE.md`, `README.md`, `progress/`, `docs/`).
2. Remplacer les huit jetons dans tous les fichiers copiés :

   | Jeton | Remplacer par | Exemple |
   | --- | --- | --- |
   | `{{PROJECT_NAME}}` | le nom du projet | Mon Projet |
   | `{{PROJECT_SLUG}}` | son identifiant en minuscules, sans espace | mon-projet |
   | `{{PROJECT_DESCRIPTION}}` | une phrase qui dit ce que fait le projet | Plateforme de … |
   | `{{OWNER}}` | le prénom de la personne qui décide et valide | Alex |
   | `{{TIMEZONE}}` | le fuseau des dates du suivi | Europe/Paris |
   | `{{UI_LANGUAGE}}` | la langue des libellés et des réponses | français |
   | `{{INIT_DATETIME}}` | la date et l'heure de la mise en place | 2026-12-07 14:30 |
   | `{{INIT_DATE}}` | la date de la mise en place | 2026-12-07 |

3. Compléter `CLAUDE.md` en premier : la pile (§ Stack), la règle métier n°1, le tableau des suites de tests avec
   leurs commandes exactes, les plugins. C'est le seul fichier lu à chaque session.
4. Écrire `docs/SPECS.md`, puis déposer la maquette `docs/maquette.html` (§6).
5. Suivre ensuite `progress/TODO.md` : il contient déjà les tâches de mise en place, dans l'ordre, chacune avec son
   critère de validation. `progress/TOTEST.md` dit ce que le responsable doit relire.
6. Supprimer les documents sans objet pour le projet (question déjà inscrite dans « À clarifier »), et les renvois qui
   les citent.

Un bloc « À compléter » se retire quand son contenu est écrit. Tant qu'il en reste, le document n'affirme rien sur le
projet : il décrit une cible.

## 3. Améliorer un projet existant

Règle : **ne jamais écraser**. Le contenu du projet est la vérité sur le projet ; le template n'apporte que la forme et
les règles qui manquent.

| Cas | Geste |
| --- | --- |
| Le fichier n'existe pas dans le projet | le copier depuis `projet/`, remplacer les jetons, le compléter à partir du code |
| Le fichier existe déjà | le garder ; y ajouter, section par section, ce qui manque (règle absente, rubrique absente) ; ne pas renuméroter une section déjà citée ailleurs |
| Un document du projet traite le même sujet sous un autre nom | garder le nom du projet ; corriger les renvois des fichiers copiés |
| Une règle du template contredit une habitude du projet | ne pas trancher seul : question dans `progress/TODO.md` « À clarifier », avec un choix provisoire |
| Le projet ne respecte pas une règle adoptée | ne pas corriger en silence : tâche dans `progress/TODO.md`, avec son critère de validation |

Adoption par couches, dans cet ordre ; on peut s'arrêter après n'importe laquelle :

| Couche | Fichiers | Ce qu'elle apporte |
| --- | --- | --- |
| 1. Règles et suivi | `CLAUDE.md`, `progress/` | le déroulé d'une session, la tenue du suivi, la campagne de tests, l'après-tâche |
| 2. Produit | `docs/SPECS.md`, `docs/UI.md`, `docs/design/` | ce qu'on construit, la maquette comme source de vérité, les décisions validées |
| 3. Technique | `docs/ARCHITECTURE.md`, `docs/API.md`, `docs/DATABASE.md`, `docs/DOCKER.md`, `docs/COMMANDES.md`, `docs/adr/` | la référence écrite de l'existant, à remplir **à partir du code** |
| 4. Qualité | `docs/TESTING.md`, `docs/SECURITY.md`, `docs/RECETTE.md`, `docs/ACCESSIBILITY.md`, `docs/SEO.md`, `docs/PERF-BUDGETS.md`, `docs/LOAD-TESTS.md`, `docs/DOUBLONS.md` | les suites, les seuils, la revue de sécurité, la recette |
| 5. Exploitation | `docs/DEPLOY.md`, `docs/BACKUP.md`, `docs/SECRETS.md`, `docs/OBSERVABILITY.md`, `docs/HA.md`, `docs/DISASTER-RECOVERY.md`, `docs/RGPD.md`, `docs/runbooks/` | la mise en production et la tenue en service |

Précautions propres à un projet existant :

- Le suivi déjà tenu ailleurs (liste de tâches, journal) est **repris** dans `progress/` au format de `CLAUDE.md`, pas
  recopié à côté. Une ligne ancienne sans heure reste telle quelle.
- Une colonne « État » ne passe à « en place » qu'après vérification dans le code ou par un test ; sinon elle reste
  « à faire » et devient une tâche.
- La première entrée de `progress/HISTORY.md` dit quelles couches ont été adoptées et ce qui reste à fusionner.

## 4. Demander à un agent d'IA de l'appliquer

Formulations qui suffisent :

- « Crée le projet `<nom>` dans `<dossier>` à partir du template `<chemin de ce dossier>`. »
- « Applique les couches 1 et 2 du template `<chemin de ce dossier>` au projet `<dossier>`. »
- « Compare `CLAUDE.md` de `<dossier>` au template et propose ce qui manque, sans rien modifier. »

Ce que l'agent fait alors : il lit ce fichier, puis le projet ; il copie ce qui est absent, fusionne ce qui existe sans
l'écraser, remplace les jetons, remplit les documents techniques à partir du code, inscrit les questions et les écarts
dans `progress/TODO.md`, consigne l'action dans `progress/HISTORY.md` et ce qu'il faut relire dans
`progress/TOTEST.md`. Il ne modifie pas le code du projet : appliquer le template est une tâche de documentation.

Les règles sont écrites pour n'importe quel agent : le texte dit « l'agent », sans nommer d'outil. Seul le nom du
fichier `CLAUDE.md` suit la convention de l'outil qui le charge à chaque session ; avec un autre agent, renommer ce
fichier selon sa convention et corriger les renvois qui le citent.

## 5. Conventions d'écriture

| Élément | Forme | Sens |
| --- | --- | --- |
| Titre | `# Sujet — nom du projet` | un document par sujet |
| Première ligne | « Rôle : … » puis la source de vérité | à quoi sert le document, et qui a raison en cas d'écart |
| Sections | `## N. Titre`, numérotées sans trou | elles sont citées ailleurs : ne pas les renuméroter |
| Renvoi | `` `docs/X.md` §N `` | jamais de copie d'un document dans un autre |
| Contenu à écrire | `> **À compléter** : …` | dit quoi écrire et sous quelle forme ; retiré une fois fait |
| Valeur à remplacer | `` `<…>` `` entre chevrons | ligne d'exemple d'un tableau, commande ou chemin du projet |
| Jeton | `{{NOM}}` | remplacé une fois, à la mise en place (§2) |
| Date | `(AAAA-MM-JJ HH:MM)` | date **et heure** réelles, dans le fuseau du projet |
| État | en place · partiel · à faire · sans objet | rien n'est « en place » sans avoir été vérifié |
| Décision | paragraphe ou ligne datée, en ajout seul | une décision remplacée reste visible, barrée ou « abrogée le … » |
| Fin de document | « Limites assumées » | ce que le document ne couvre pas, écrit noir sur blanc |

## 6. Ce que le projet fournit lui-même

Le template cite ces fichiers sans les contenir, parce qu'ils ne sont pas du Markdown ou dépendent de la pile :

- `docs/maquette.html` : la maquette de l'interface, en un seul fichier HTML ;
- `.env.example` et les fichiers Compose : l'exécution dans Docker ;
- le code, les tests, les scripts et la configuration de l'intégration continue.

Les contrôles décrits dans les documents (campagne de tests, garde-fou de la base de test, contrôle des migrations,
cohérence des variables) sont des **règles à outiller par le projet**, avec les outils de sa pile.

## 7. Faire évoluer le template

- Une pratique nouvelle entre par deux endroits : sa règle dans `projet/` (dans `CLAUDE.md` si elle est permanente,
  sinon dans le document du sujet) et sa ligne dans `BONNES-PRATIQUES.md`.
- Rien de propre à un projet n'entre dans `projet/` : ni nom de fichier de code, ni commande d'un outil, ni mesure.
- Après une modification : vérifier que chaque renvoi `` `docs/X.md` §N `` désigne une section qui existe, et que le
  dossier ne contient toujours que des `.md`.
