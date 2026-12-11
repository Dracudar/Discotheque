# Documentation

| Document | Contenu |
|---|---|
| `ARCHITECTURE.md` | Couches du code, règle de dépendance, circulation par la base, où ranger un nouveau module. |
| `ia-locale.md` | Besoin et matériel pour l'IA locale (cas ambigus uniquement). |
| `postgres/` | Notes du cours PostgreSQL, base principale (mode mentor), créées à l'étape 1. |
| `sqlite/` | Notes du cours SQLite, base locale des copies (mode mentor). |
| `qt/` | Notes du cours Qt (mode mentor), créées à l’étape 8. |

La spécification des fiches d'achat reste **hors dépôt**, parce qu'elle contient des exemples tirés de la discothèque. Elle se trouve à côté des fiches réelles (`[references] purchase_sheets`), avec une copie dans le projet Claude de l'auteur.

Le plan complet (décisions, phases, chiffrage, risques) est tenu dans un projet Claude privé. En voici le résumé.

## Étapes (jalons)

Le suivi se fait dans les jalons et issues GitHub (GitHub Project « Discothèque »). Les traitements passent avant l'interface : ce qui fait vivre la discothèque au quotidien (pistes analysées, propres, rangées, copiées) vient d'abord. Pas de dates fixes.

Les branches de livrable partent de `develop`, et leurs PR visent `develop`. `main` ne reçoit que les versions : `v0.1.0` à la fin de l'étape 3, puis une par étape ; `v1.0.0` sera la première vraie mise en production.

| Jalon | Contenu |
|---|---|
| Audit et tri | Travail préalable sur la discothèque (audit de septembre 2026, bascule, années et dossiers « année - album ») |
| 0. Socle | Dépôt, configuration, `disco doctor`, CI multiplateforme, architecture, langue du code, identité de l'installation |
| 1. Bases de données | PostgreSQL (base principale) : installation, connexion et rôles, schéma, migrations, exports, cache ; base locale SQLite des copies (en attente). Mode mentor |
| 2. Analyses | Scan, moteur en un seul décodage et mesures, exécution en arrière-plan, version compilée et installateur, lot ReplayGain |
| 3. Tri et vérification des pistes | Vérification des conventions, lots de correction ; **`v0.1.0`** |
| 4. Surveillance des données | Changements de la discothèque, quarantaine et transferts vérifiés, arrivées de `_sort` et rangement, purge automatique de la corbeille (si activée) |
| 5. Copies et archivage | Partie commune, copie vers le baladeur, synchronisation du baladeur, archivage, puis copie complète unique |
| 6. Catalogue, paroles et traductions | MusicBrainz, AcoustID, Wikidata, pages à la demande, franchises et œuvres, paroles, traductions (en arrière-plan) |
| 7. Sorties et achats | Nouvelles sorties, Qobuz et livrables d'achat, favoris, passes régulières, mise à jour du programme |
| 8. Interface Qt | Navigation, recherche, pages, écrans de gestion, configurateur |
| 9. Serveur et web | Serveur, API, interface web, VPN (base jamais exposée sur Internet), synchronisation des copies locales |
| 10. Lecteur | Partie « lecture » de l'application Qt, application Android, télécommande, copie locale ; Hi-Res sans perte |
| Projets secondaires | Sans ordre : déplacement de la discothèque, automatisation du Project… |

## Catégories (dossiers de premier niveau)

| Dossier | Type | Pages | ReplayGain album |
|---|---|---|---|
| Artists | artists | oui | oui |
| Classical music | classical | oui | oui |
| Compilations | compilations | oui | oui |
| Musicals, Soundtrack | projects | oui | oui |
| Bulk | bulk | non | non (piste seulement) |
| `_sort` | arrivées (surveillance) | non | après rangement |
| `_bot`, `_data`, `_workspace`, `_playlists` | dossiers système (tout `_…` non déclaré), ignorés | — | — |

Ce sont les catégories par défaut, intégrées au programme : la table fait foi dans `src/assets/config_default.toml`. Les catégories propres à un usage (une copie de `Soundtrack` pour un genre précis, une archive séparée de `Bulk` comme `Night`) s'ajoutent dans `<racine>/_bot/config.toml` ; une catégorie par défaut peut y être redéfinie clé par clé, ou retirée avec `type = "ignore"`.

## Dossiers système (racine)

```
<racine>
├─ _quarantine     arrivées externes, contrôlées avant _sort (à venir)
├─ _sort           arrivées : boîte de dépôt de l'opérateur
├─ _playlists      playlists du baladeur
├─ _bot            installation de production, config, outils
│  └─ _log         journal de toutes les actions du bot (dont celui de la corbeille)
├─ _data           données générées (régénérables), sauf la base
│  └─ _base        exports quotidiens de la base PostgreSQL, jamais effacés
└─ _workspace      tout le travail du bot, sur des copies
   ├─ _process     copies en cours de traitement, jetables
   ├─ _in_review   résultats tranchés par le bot, en attente de validation (lot)
   ├─ _pending     cas que le bot ne sait pas trancher
   ├─ _reports     rapports lisibles du travail effectué
   └─ _bin         corbeille (purge facultative : trash.retention_days)
```

Le bot ne travaille jamais sur les fichiers bruts. Un fichier suit le cycle `_sort` → `_process` → `_in_review` (décision à valider) ou `_pending` (pas encore de décision) → lot validé : le résultat entre dans la discothèque, ce qu'il remplace part dans `_bin`. Une arrivée externe passe d'abord par `_quarantine`. Chaque dossier a sa clé dans `[paths]` (voir `configuration.md`) ; les sous-dossiers de `_workspace` suivent `paths.workspace`.

## Bases, appareils et synchronisation (décision du 2026.12.09)

- **PostgreSQL est la base principale** et la seule référence : d'abord sur la tour, puis sur le serveur. Elle n'est jamais exposée sur Internet : accès par le réseau privé (local, ou VPN en déplacement), avec un rôle par usage. Le bot l'exporte chaque jour dans `_data/_base`.
- **SQLite est la base locale des copies hors ligne** : édition `light` (portable) et application Android (baladeur, téléphone). Une copie ne contient que ce que ses rôles demandent (profil léger, données de l'utilisateur, lots à valider) et se synchronise quand elle le peut.
- **Une seule définition pour les deux bases** (2026.12.11, #152) : chaque table est décrite une fois, en Python (SQLAlchemy Core), avec la ou les bases où elle va. Les migrations de PostgreSQL (Alembic) et les scripts de création de SQLite en sont tirés, et des tests vérifient que les deux bases y correspondent : une table commune ne peut pas avoir un nom ou des colonnes différents d'une base à l'autre.
- **Deux sortes de données** : les données de référence (catalogue, analyses, pages) descendent vers les copies, en lecture seule ; les données de l'utilisateur (playlists, favoris, files de lecture, écoutes, demandes, décisions) se modifient partout et se synchronisent par opérations, fusionnées à partir de la dernière version commune.
- **Appareils** : chaque appareil est connu de la base (type, confiance, système, architecture, rôles, édition et version du logiciel). Journaux, rapports, tâches et transferts notent l'état de l'appareil concerné.
- **Transferts vérifiés** : empreinte et manifeste à l'origine, quarantaine et vérification à l'arrivée, accusé de réception, puis seulement l'original part à la corbeille d'origine. Les analyses se font toujours sur le serveur.
- **Éditions** : `full` (tout), `light` (sans moteur d'analyse ni outils lourds) et l'application Android.

## Archivage, historique, comptes et droits (décision du 2026.12.10)

- **Archivage par snapshots** : après chaque lot validé, un snapshot dédupliqué (restic) de la musique, des playlists, de la configuration, des journaux et de l'export de la base. Conservation sans limite de durée ; suppression seulement par un lot de purge validé, sur place. Une restauration se fait toujours dans un dossier à part ; revenir à une version est un nouveau lot.
- **Historique** : le journal des changements de la base donne, pour chaque page, ce que chaque lot a changé, et une version simulée du catalogue à un lot donné, sans restaurer d'audio.
- **Deux historiques séparés** : la discothèque (par lots) et les données de chaque utilisateur (schémas `library` et `userdata`). Une restauration de l'une ne touche jamais l'autre ; une piste absente d'une version devient « indisponible » pour l'utilisateur, sans quitter ses favoris.
- **Comptes** : `owner` (Master, unique, non transmissible, sans données d'utilisateur), `admin` (valide les lots), `user`. Options `contributor` (apporter des données, avec délai et droit de veto) et `delegate` (agir en tant que Master). Second facteur obligatoire pour Master et les admins. Réduire des droits se fait à distance ; en ajouter ou détruire se fait sur place.
- **Demandes, signalements et liste d'achats** : au niveau de la discothèque, avec leur journal d'événements (qui, quand, pourquoi) ; rien n'est supprimé, une demande refusée peut être rouverte.
