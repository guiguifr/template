# RGPD — registre des traitements et conformité de {{PROJECT_NAME}}

Rôle : registre des traitements (article 30), droits des personnes et mesures techniques. Sources de vérité : le schéma
de la base (`docs/DATABASE.md`) pour les données, ce document pour les finalités et les durées. Mesures de sécurité :
`docs/SECURITY.md` ; secrets : `docs/SECRETS.md`.

> Ce document est un gabarit technique, pas un avis juridique : il se fait relire avant la mise en production.

## 1. À faire avant la production

Chaque point terminé est barré et daté.

1. Identité et coordonnées du responsable de traitement (§2).
2. Registre des traitements relu : finalité, base légale et durée pour **chaque** donnée (§3).
3. Durées de conservation appliquées par une tâche de purge, et testées (§5).
4. Export et suppression du compte disponibles et testés (§4).
5. Page publique de confidentialité publiée et alignée sur ce document (§10).
6. Sous-traitants listés, contrats signés, transferts hors de l'Union européenne vérifiés (§9).
7. Procédure de violation de données connue des personnes du `docs/DISASTER-RECOVERY.md` §3 (§6).

## 2. Responsable de traitement

| Rôle | Identité | Contact |
| --- | --- | --- |
| Responsable de traitement | | |
| Référent protection des données | | |
| Adresse de contact des personnes | | |

> **À compléter** : raison sociale, adresse, contact dédié aux demandes d'exercice des droits.

## 3. Traitements

Données collectées :

| Donnée | Base légale | Durée | Accès |
| --- | --- | --- | --- |
| `<donnée>` | `<exécution du contrat / intérêt légitime / consentement / obligation légale>` | `<durée, puis ce qu'elle devient>` | `<qui peut la lire>` |

Registre au sens de l'article 30 :

| Traitement | Finalité | Personnes concernées | Destinataires | Transfert hors UE | Mesures de sécurité |
| --- | --- | --- | --- | --- | --- |
| `<traitement>` | `<finalité>` | `<personnes>` | `<destinataires>` | `<aucun / pays et garantie>` | `docs/SECURITY.md` §N |

> **À compléter** : les traitements réels ; une donnée qui n'a ni finalité ni durée n'est pas collectée.

## 4. Droits des personnes

| Droit | Mise en œuvre attendue | État |
| --- | --- | --- |
| Accès et portabilité | export de toutes ses données depuis le compte, dans un format réutilisable ; limité en fréquence ; journalisé | `<état>` |
| Rectification | modification du profil par la personne | `<état>` |
| Effacement | suppression du compte confirmée par le mot de passe : **masquage immédiat**, puis **anonymisation après un délai** | `<état>` |
| Opposition, limitation | par l'adresse de contact du §2, réponse sous un mois | `<état>` |
| Retrait du consentement | aussi simple que de le donner (§8) | `<état>` |

Règles :

- Le délai entre masquage et anonymisation permet d'annuler une suppression faite par erreur ou par un tiers ; il est
  annoncé à la personne.
- L'anonymisation remplace les données d'identification par des valeurs neutres et conserve ce qui est nécessaire à
  l'intégrité (identifiants techniques, horodatages).
- Après une restauration de sauvegarde, les effacements demandés depuis le point de restauration sont **rejoués**
  (`docs/runbooks/restauration.md`).
- Chaque export et chaque suppression laissent une trace sans donnée personnelle libre.

## 5. Mesures techniques et conservation

Mesures techniques : DTO sans champ sensible, mots de passe hachés, session illisible par le code de la page, journaux
masqués, réseau de données interne (`docs/SECURITY.md`).

**Règle de conservation** : les durées vivent dans **une seule constante** du code, importée partout où une durée est
appliquée ou affichée ; une **tâche quotidienne** purge ce qui a dépassé sa durée ; un test vérifie la purge. Quand une
donnée a un fichier associé, **le fichier est supprimé avant la ligne en base** : un échec se rejoue simplement.

| Donnée | Durée | Appliquée par |
| --- | --- | --- |
| Compte supprimé | `<délai>`, puis anonymisation | tâche de purge |
| Jetons à usage unique | `<durée>` après expiration ou usage | tâche de purge |
| Sessions, adresses IP associées | `<durée>` | tâche de purge |
| Justificatifs transmis | `<durée>` après la décision | tâche de purge |
| Consentements des visiteurs | `<durée>` | tâche de purge |
| Journaux applicatifs | `<durée>` | collecte des journaux (`docs/OBSERVABILITY.md` §2) |
| Sauvegardes | `<durée>` | rétention des sauvegardes (`docs/BACKUP.md` §3) |

> **À compléter** : les durées décidées par {{OWNER}} ; ne garder que les lignes qui s'appliquent.

## 6. Violation de données

1. **Qualifier sous 24 heures** : quelles données, combien de personnes, depuis quand, quelle cause, quel risque.
2. **Notifier l'autorité de contrôle sous 72 heures** après en avoir eu connaissance (article 33), même si l'analyse
   n'est pas terminée ; compléter ensuite.
3. **Informer les personnes** sans délai si le risque pour elles est élevé (article 34) : ce qui s'est passé, ce
   qu'elles doivent faire.
4. Consigner la violation dans le registre interne, même quand elle n'est pas notifiée, avec la raison.
5. Enchaîner sur `docs/runbooks/rotation-secret.md` si un secret est en cause, puis sur le post-mortem
   (`docs/DISASTER-RECOVERY.md` §10).

## 7. Journal des consentements

- **Ajout seul** : une ligne par consentement donné ou retiré, jamais modifiée ni supprimée avant sa durée.
- Chaque ligne porte la **version du texte** accepté, la date et le sens (accepté, refusé, retiré) ; **pas d'adresse
  IP**.
- Une nouvelle version d'un texte légal s'annonce aux personnes ; l'ancienne version reste consultable.

## 8. Cookies et mesure d'audience

- **Aucun cookie non essentiel sans consentement.**
- Un bandeau n'apparaît que le jour où un traceur non essentiel existe ; **refuser est aussi simple qu'accepter**
  (deux boutons de même poids), rien n'est chargé avant le choix, et le choix est conservé pour une durée écrite ici.
- Un outil de mesure d'audience se choisit avec sa ligne au §9 avant d'être activé.

> **À compléter** : la liste des cookies posés, avec leur finalité et leur durée.

## 9. Sous-traitants et tiers

| Sous-traitant | Rôle | Données concernées | Localisation | Contrat et garanties |
| --- | --- | --- | --- | --- |
| | | | | |

> **À compléter** : hébergeur, stockage des sauvegardes, envoi d'e-mails, suivi d'erreurs, paiement… Aucun prestataire
> n'est activé sans sa ligne ici.

## 10. Synchronisation avec la page publique

Toute modification de ce document (nouvelle donnée, nouvelle durée, nouveau sous-traitant) est reportée **dans la même
tâche** sur la page publique de confidentialité, et inversement. Une divergence entre les deux est un défaut à corriger,
consigné dans `progress/TODO.md` (« Problèmes connus ») s'il ne peut l'être dans la foulée.
