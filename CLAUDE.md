# CLAUDE.md : projet Discothèque

Consignes pour Claude (sessions cloud et Claude Code sur le PC). Elles priment sur le `CLAUDE.md` global de Dracudar pour ce dépôt.

## Le projet en bref
Indexer une discothèque personnelle (Windows) et la présenter par pages :
- **album** (analyses qualité par piste, récap) ;
- **artiste** (livrables d'achat Qobuz, voir la spécification hors dépôt, plus bas) ;
- **projet** (BO, OST, comédies musicales) ;
- **compositeur** (classique).

**La base PostgreSQL fait foi** (base principale, décision du 2026.12.09, #119) ; SQLite sert de base locale aux copies hors ligne (édition `light` et application Android, #5). Les pages s'affichent dans une **application de bureau en Qt** (PySide6) pour l'usage local (étape 8), avec la recherche globale et le configurateur. Le **web** (pages générées par un serveur à partir de la base, pour le téléphone et l'accès distant) vient à l'étape 9, avec le serveur. Le **lecteur** a son propre jalon (10) : partie « lecture » de l'application Qt et application Android dédiée. **Les traitements passent avant l'interface** : bases, analyses, tri et vérification des pistes, surveillance, copies, puis catalogue, paroles et traductions, sorties et achats (ordre des jalons, `docs/README.md`).

Le plan détaillé (étapes, décisions, risques) est dans le projet Claude « Discographie - Analyse & gestion », document `claude/plan-indexation-fiches.md`. Le résumé des décisions utiles au code est dans `docs/README.md`.

## Dépôt public : aucune donnée de la discothèque, aucun chemin du poste
Le dépôt est **public**. Il contient **uniquement** du code, des tests sur données **fictives** ou synthétiques, et la documentation de mise en place. N'y entrent jamais :
- les noms d'artistes, d'albums ou de pistes, les listes de dossiers, les chiffres de la discothèque ;
- les fiches d'achat, l'index, les extraits de scan, les journaux ;
- les paroles, les pochettes, les spectrogrammes, l'audio ;
- les chemins du poste (lecteurs, dossiers) : ils sont dans `config.toml`. Les exemples utilisent le lecteur fictif `X:`.

Le test `tests/test_clean_repo.py` bloque les types de fichiers concernés et les chemins de lecteur réels. Pour le reste, c'est une règle de relecture : un exemple dans le code ou la doc utilise un nom inventé.

Les références réelles restent sur le poste, et leurs emplacements dans `config.toml` (`[references]`) :
- **spécification des fiches d'achat** : à côté des fiches, avec une copie dans le projet Claude (`claude/specification-fiches.md`) ;
- **fiches réelles**, pour les tests locaux (`purchase_sheets`, ou la variable `DISCO_PURCHASE_SHEETS`) ;
- **résultats et scripts de l'audit** de septembre 2026 (`audit`), référence des algorithmes à réécrire.

Les emplacements réels du poste de Dracudar sont notés dans le document d'état du projet Claude, pas ici.

## Architecture du code
Détail dans `docs/ARCHITECTURE.md` (même convention que Morphoz_SnackApp, branche `Refactor`) :
- **`src/` est le paquet** (pas de sous-dossier `disco`) : `from src.backend.config import load`. La commande reste `disco`, `python -m src` en est l'équivalent ;
- **couches** aux noms anglais : `core/` (entrée : cli, doctor), `backend/` (services communs sans métier : config, oplog, mirror, puis accès à la base PostgreSQL, base locale SQLite et outils), `UI/` (interfaces : application Qt à l'étape 8, web à l'étape 9), `assets/` (fichiers intégrés), `mod/<nom>/` (métier : analysis, catalog, rules, ai, copies). À la racine de `src`, `__versions__.py` lit `assets/versions.toml` (versions du programme, puis des outils, dépendances et modèles) : lisible par toutes les couches, il n'importe que la bibliothèque standard ;
- **règle de dépendance** : un `mod` n'importe jamais un autre `mod` ni `core` ; `backend` n'importe ni `core`, ni `UI`, ni `mod`. Ce qui est partagé remonte dans `backend/` ou `UI/`. Vérifié par `tests/test_architecture.py` ;
- **les `mod` communiquent par la base** (PostgreSQL) : chacun lit ou écrit la base, aucun n'appelle les autres. Les interfaces (`UI/`) ne font qu'afficher ce que la base contient : la logique métier (qualité, complétude, livrables) reste dans les mods, pour que l'application Qt et le web montrent la même chose. Une demande faite depuis une interface (créer une page, marquer un favori) est écrite dans la base et traitée par le mod concerné ;
- **tests en miroir de `src/`** (`tests/backend/`, `tests/mod/<nom>/`…), sans deux fichiers de même nom.

## Règles absolues (sécurité de la discothèque)
1. **La discothèque (`paths.root` en production) est en lecture seule.** Exceptions :
   - les données générées (`_data`) : spectrogrammes et fichiers dérivés peuvent être effacés et régénérés à tout moment, **pas les exports de la base** (`_data/_base`), coûteuse à reconstruire ;
   - le travail du bot dans `_workspace` (copies en cours, résultats à valider, rapports, corbeille et sa purge, règle 5) ;
   - les **lots validés** (tags : ReplayGain, rangement de `_sort` ; remplacement d'un fichier par sa copie retravaillée, règle 2), **lancés par Dracudar depuis son PC**, jamais depuis une session cloud.
2. **L'audio d'un fichier n'est jamais modifié en place.** Un fichier retravaillé (conversion ALAC → FLAC, FLAC depuis un WAV, passage en mono, fusion d'éditions…) est une **copie** faite dans `_workspace`. Elle ne remplace l'original que par un **lot validé** (règle 3 ; pour une copie retravaillée, l'empreinte audio contrôlée est un décodage vérifié et une comparaison documentée), l'original partant à la corbeille. Les tags, eux, se modifient en place, par lots.
3. **Toute écriture sur la musique passe par un lot :**
   - une liste validée par Dracudar ;
   - une sauvegarde des tags avant ;
   - une empreinte audio vérifiée avant et après ;
   - un journal (`journal.csv`) ;
   - un script d'annulation.
4. **Le développement se fait sur une copie de travail (sandbox)** : en développement, `paths.root` pointe vers elle.
5. **Rien n'est supprimé directement.** Ce qui doit disparaître va dans `_workspace\_bin\<lot>\` (`paths.trash`). Un lot y reste jusqu'à ce que Dracudar vide la corbeille. La purge est **désactivée par défaut** (`trash.retention_days = 0`) : un nombre de jours l'active, et le bot supprime alors chaque lot ce nombre de jours après son entrée (`src.backend.trash` ; `disco purge` à la main, lancement automatique avec la surveillance des données, jalon 4). Chaque lot est noté dans le journal de la corbeille (`_bot\_log\bin_journal.jsonl`, qui fait foi et n'est jamais purgé) et dans un manifeste `_lot.json` dans son dossier. Un lot n'est purgé qu'une fois entré dans un snapshot de l'archive (#86). L'âge se compte depuis la date du journal, un lot est purgé en entier, et un lot absent du journal ou dont le manifeste ne correspond pas n'est jamais purgé : il est signalé.
6. Les catégories `bulk` (`Bulk` par défaut, `Night` déclaré dans `_bot`) ne sont jamais réorganisées : elles sont indexées et analysées, sans pages.

## Racine et configuration (`config.toml`, non versionné)
Tout part de la racine de la discothèque (`paths.root`) : la sandbox en développement, la discothèque elle-même en production. Les dossiers système sont à la racine et commencent par `_` ; chacun peut être déplacé dans la config.

La configuration se superpose en trois couches, la plus haute l'emportant clé par clé (une catégorie peut être ajoutée ou redéfinie clé par clé) :
1. **défaut**, intégrée au programme (`src/assets/config_default.toml`) : réglages d'analyse et catégories standard. **Aucun `config.toml` n'est obligatoire** ;
2. **`<racine>/_bot/config.toml`**, facultatif : seulement ce qui diffère (catégories en plus, outils). Modèle tout commenté : `src/assets/config.example.toml`, livré avec le programme ;
3. **le `config.toml` du clone** (développement) : `root = …` (la sandbox), `[references]` et toute surcharge. Modèle : `config.dev_example.toml`.

Sans `root` écrite, la racine se déduit de `_bot` (son dossier parent) : emplacement de la config, ou, sans aucun fichier, dossier du programme (exe compilé ou `.venv`). `disco config` indique l'origine de chaque valeur.

Ordre de recherche (`src.backend.config.find`) : option `--config`, variable `DISCO_CONFIG` (le fichier doit alors exister), `config.toml` à côté du programme (`_bot` en production, le clone en développement), puis `./config.toml`.

| Dossier | Clé | Rôle |
|---|---|---|
| `_quarantine` | `paths.quarantine` | **À venir (#131).** Zone cloisonnée des arrivées externes (baladeur, clé USB, autres appareils), contrôlées avant `_sort` |
| `_sort` | `paths.incoming` | Arrivées : boîte de dépôt de l'opérateur (dossiers `@source`), que le bot libère |
| `_playlists` | `paths.playlists` | Playlists du baladeur |
| `_bot` | `paths.bot` | Installation de production : environnement, version publiée depuis `main`, `config.toml`, outils externes (`tools`). **Distinct du clone de développement** |
| `_bot/_log` | `paths.logs` | Journal de toutes les actions du bot (aussi affiché dans la console), dont le journal de la corbeille |
| `_data` | `paths.output` | Données générées (spectrogrammes, puis fichiers du web à l'étape 9), régénérables ; ses dossiers internes commencent par `_` |
| `_data/_base` | `paths.db` | Exports quotidiens de la base PostgreSQL (`pg_dump`, #125). **Jamais effacé** |
| `_data/_cache` | `paths.cache` | Réponses des services en ligne. **Retiré avec #126** : le cache passe dans PostgreSQL (schéma `cache`) |
| `_workspace` | `paths.workspace` | Tout le travail du bot, **sur des copies** (jamais sur les fichiers bruts) |
| `_workspace/_process` | `paths.process` | Copies en cours de traitement, jetables |
| `_workspace/_in_review` | `paths.in_review` | Résultats tranchés par le bot, en attente de validation (lot) |
| `_workspace/_pending` | `paths.pending` | Cas que le bot ne sait pas trancher (pas encore de décision) |
| `_workspace/_reports` | `paths.reports` | Rapports lisibles des résultats, avec lien vers le journal (Markdown, puis intégrés à l'interface) |
| `_workspace/_bin` | `paths.trash` | Corbeille : ce que les opérations retirent, purge facultative (`trash.retention_days`, désactivée par défaut) |

Les sous-dossiers de `_workspace` se déduisent de `paths.workspace`, et `_log` de `paths.bot`, s'ils ne sont pas écrits. Cycle d'un fichier : `_sort` → `_process` → `_in_review` (ou `_pending`) → lot validé, ce qui est remplacé partant dans `_bin`. Une arrivée externe passe d'abord par `_quarantine` (#131). `_workspace`, `_bot` et `_data` ne sont jamais copiés vers le baladeur. `disco doctor` signale les anciens dossiers encore présents à la racine (`_to_delete`, `_reports`, `_log`, `_audit`).

Autres clés : `references.*` (données hors dépôt, dans le config du clone), `tools.*`, `analysis.*`, `trash.retention_days`, `categories.*`. Les anciens noms français (`[chemins]`…) et les sections retirées (`[dap]`, `[sauvegarde]`) sont refusés avec le nouveau nom (`src.backend.config.reject_old_names`). Tout dossier `_…` non déclaré dans `categories` est ignoré par l'indexation.

Toute opération du bot écrit un journal dans `_bot/_log` et un rapport dans `_workspace/_reports` (`src.backend.oplog`).

On n'écrit jamais un chemin en dur dans le code ni dans la doc : tout passe par la configuration.

## Décisions techniques à respecter
- **Python ≥ 3.13** (3.14 sur le PC). Dépendances limitées à **numpy, scipy, mutagen**, plus **psycopg** pour PostgreSQL (à ajouter avec #121), **SQLAlchemy et Alembic** pour la définition unique du schéma et les migrations de l'édition `full` (à ajouter avec #152 ; l'édition `light` n'en dépend pas). Toute nouvelle dépendance se justifie dans la PR. Pas de pyloudnorm.
- **Outils externes :** ffmpeg / ffprobe, fpcalc (Chromaprint 1.6.1). fpcalc lit le PCM sur l'entrée standard (vérifié par `disco doctor`).
- **Un seul décodage par piste.** Toutes les mesures (intégrité, ReplayGain 2, crêtes échantillon et vraie ×8, DR, écrêtage, spectre, spectrogramme, AcoustID) se nourrissent du même flux.
- **L'index d'abord.** On lit la fiche de la piste avant toute analyse et on ne décode que si :
  - le fichier est nouveau ;
  - l'audio a changé ;
  - une mesure manque ;
  - ou la **version** de l'algorithme d'une mesure a changé.

  Chaque résultat est stocké avec sa version.
- **ReplayGain 2 :**
  - référence −18 LUFS ;
  - crête vraie ×8, écrite dans les tags de crête ;
  - gain album calculé par addition des histogrammes de sonie des pistes, sans re-décoder ;
  - pas de gain album pour les catégories `bulk` (`Bulk`, `Night` ; voir `rg_album` dans la config) ;
  - tag générique `REPLAYGAIN_*` partout, plus `R128_*` pour les Opus si retenu ;
  - on ne réécrit un fichier que si la valeur change.
- **Bases (décision du 2026.12.09, remplace « SQLite fait foi ») :**
  - **PostgreSQL, base principale et seule référence** (#119) : service sur la tour d'abord (bases `disco_sandbox` et `disco`), puis le serveur ; **jamais exposée sur Internet**, accès direct depuis le réseau privé (local, ou VPN en déplacement, #135), un rôle par usage ; migrations générées par Alembic et relues, table `alembic_version` (#123, #152) ; export `pg_dump` quotidien dans `_data/_base` (#125) ; cache des services en ligne dans un schéma `cache` aux tables `UNLOGGED`, exclu des exports (#126) ; recherche tolérante par `pg_trgm` et `unaccent` ; file de tâches partagée entre machines (`SELECT … FOR UPDATE SKIP LOCKED`) ;
  - **trois schémas** (2026.12.10) : `library` (la discothèque), `userdata` (données de l'utilisateur), `cache` ; un export par schéma ; **les migrations ne se suppriment jamais** (un ancien export se met à jour en les rejouant) ;
  - **définition unique du schéma** (2026.12.11, #152) : toutes les tables sont décrites **une seule fois**, dans un module Python (SQLAlchemy Core), pour qu'une table commune aux deux bases ne puisse pas y avoir un nom ou des colonnes différents. Chaque table indique sa ou ses bases (`info={"targets": {"pg", "sqlite"}}`). Ce qui est propre à PostgreSQL (schémas, `UNLOGGED`, index GIN, `JSONB`) y est déclaré et ignoré pour SQLite ; ce que l'outil ne gère pas (extensions, fonctions, déclencheurs) s'écrit en SQL à la main dans une migration. On n'écrit jamais une table directement en SQL à côté de cette définition. SQLAlchemy peut se limiter au schéma : les requêtes restent en SQL (`psycopg`, `sqlite3`). Des tests vérifient que les scripts générés sont à jour, qu'aucune table SQLite ne dépend d'une table réservée à PostgreSQL et que les deux bases réelles correspondent à la définition ;
  - **SQLite, base locale des copies** `light` et APK (#5, en attente) : mode WAL, `busy_timeout`, un seul écrivain (la synchronisation). Jamais base de référence. Son schéma vient de **scripts `.sql` numérotés générés** depuis la définition unique (pendant le développement, versionnés dans le dépôt), appliqués avec `sqlite3` et `PRAGMA user_version` : ni l'édition `light` ni l'APK n'embarquent SQLAlchemy ;
  - **synchronisation des copies** (#136) : les données de référence (catalogue, analyses, pages) descendent, en lecture seule ; les données de l'utilisateur (playlists, favoris, files de lecture, écoutes, demandes, décisions) se synchronisent **par opérations** et se fusionnent. Un identifiant créé sur une copie est provisoire jusqu'à confirmation par le serveur.
- **Appareils et transferts (décision du 2026.12.09) :**
  - tables `device` (`kind` : `desktop`, `laptop`, `phone`, `dap`, `server`, `nas`, `removable` ; `trust` ; `os`, `os_version`, `arch`), `device_state` (état daté), `software_kind` et `device_software` (rôles par appareil), `transfer`, `sync` (#122) ;
  - les journaux et rapports notent l'état de l'appareil : système, version, architecture, édition et version du logiciel (#129) ;
  - un transfert : empreinte et manifeste à l'origine, quarantaine et vérification à l'arrivée, accusé de réception, puis seulement l'original part à la corbeille de la machine d'origine (#132). Les analyses se font toujours sur le serveur ;
  - les dossiers `@…` de `_sort` sont des **sources**, jamais des machines.
- **Archivage (décision du 2026.12.10, #86) :** un snapshot dédupliqué (restic) après chaque lot validé, avec l'export de la base au même moment (SQL brut non compressé, un par schéma) ; conservation sans limite de durée ; suppression seulement par lot de purge validé, sur place (#149) ; restauration toujours dans un dossier à part ; revenir à une version est un nouveau lot, l'historique ne se réécrit jamais. Le journal des changements (anciennes et nouvelles valeurs) donne l'historique par page (#147).
- **Comptes et droits (décision du 2026.12.10, #144) :**
  - rôles fixes, définis dans le code : `owner` (Master : unique, non transmissible, sans données d'utilisateur), `admin` (un `user` qui valide les lots et administre), `user` ;
  - options : `contributor` (apporter des données ; délai et droit de veto), `delegate` (agir en tant que Master ; accordée par Master sur place) ;
  - délégation : `admin` + `delegate` + mot de passe et second facteur de Master ; second facteur obligatoire pour Master et les admins (#145) ;
  - **réduire des droits se fait à distance, en ajouter ou détruire se fait sur place** (#146) ;
  - aucun compte nominatif dans le code : `disco init` crée Master puis le premier utilisateur avec le nom tapé ;
  - demandes, signalements et liste d'achats sont au niveau de la discothèque, avec leur journal d'événements, jamais supprimés.
- **Éditions (#130) :** `full` (tout), `light` (interface, lecteur, émetteur, décisions, base locale ; sans moteur d'analyse ni outils lourds), APK (jalon 10). Le lanceur ne démarre que les rôles activés sur l'appareil.
- **Interfaces (décision du 2026.10.13) :**
  - **application Qt** (PySide6, LGPL) pour l'usage local : lecture directe de la base, un paquet à deux points d'entrée (navigation et configurateur), fiches riches dans un `QTextBrowser` (pas de QtWebEngine). Plus de pages HTML statiques ni d'export `.js` pour `file://` ;
  - **web** à l'étape 9 : pages générées par le serveur à partir de la base. Le choix Qt / web pourra être proposé à l'installation ;
  - **une seule application par compte** (2026.12.10) : le volet latéral n'affiche que les onglets permis par le rôle ; les onglets d'administration demandent de retaper son mot de passe et le second facteur (#145) ; l'affichage des analyses est un réglage par appareil, avec cache local (#148) ;
  - **lecteur** au jalon 10 (#138) : critère non négociable, le Hi-Res sans perte de bout en bout ; moteur existant ou maison, à comparer ; télécommande façon HiBy Link (#139).

## Mode mentor
- **Désactivé par défaut** dans ce dépôt : Claude écrit le code, Dracudar relit les PR. Les descriptions de PR expliquent les choix.
- **Activé pour tout ce qui touche aux bases de données** : PostgreSQL (base principale) et SQLite (base locale des copies). Schéma, requêtes, migrations, rôles, concurrence, recherche, exports, maintenance. Dracudar veut savoir mettre en place une base pour d'autres projets :
  - on avance en guidant, en expliquant le pourquoi ;
  - Dracudar écrit lui-même le code des bases (connexion, définitions des tables, requêtes), relit les migrations et le SQL généré (`alembic upgrade --sql`) et écrit à la main ce qui sort de l'outil ;
  - **Claude écrit les tests** et leur mise en place (fixtures, base temporaire), ainsi que le générateur des scripts SQLite et l'environnement Alembic (#152), puis les explique ;
  - les notes de cours vont dans `docs/postgres/` (#127) et `docs/sqlite/` (#7).
- **Activé pour l'application Qt** (étape 8) :
  - Dracudar écrit **au moins la base** de l'application (squelette, fenêtre principale, navigation) avec l'aide de Claude ;
  - il confie certaines parties à Claude, qui les écrit en expliquant les notions nouvelles au fil des PR ;
  - **Claude écrit les tests** ;
  - les notes de cours vont dans `docs/qt/` (#73) ;
  - pas d'échéance ferme : on prend le temps d'expliquer.
- **Cours HTML / CSS / JS** à l'étape 9, à partir de l'interface web (#74).
- **Activable à la demande** pour toute autre partie : « en mode mentor ».

## Conventions
- **Langue :** identifiants (modules, fonctions, variables, tables et colonnes SQL, clés de configuration, sous-commandes) **en anglais** (`reference_lufs`, `rg_album`, `open_db`). Docstrings, commentaires, messages affichés, journaux et rapports **en français**, avec accents.
- **En-tête des fichiers Python :** chaque nouveau fichier `.py` de `src/` et de `tests/` commence par le bloc d'en-tête commun aux projets de Dracudar (voir un module existant, par ex. `src/backend/mirror.py`) :
  ```
  """
  <fichier>.py - <titre court>

  Description:
      <rôle du module>

  Auteur :
      Claude (Anthropic)

  Version :
      1.0

  Date de création :
      aaaa.mm.jj

  Date de modification :
      aaaa.mm.jj
  """
  ```
  **Auteur : ceux qui ont réellement écrit le code du fichier**, un par ligne, dans l'ordre de leur contribution : `Claude (Anthropic)` pour le code écrit par Claude, `Dracudar` quand il écrit ou modifie lui-même du code (mode mentor, corrections sur son PC). Donner des instructions ou relire une PR ne fait pas d'un auteur. Un fichier existant qui porte encore `Dracudar` seul est corrigé à sa prochaine modification.

  **Chaque fichier a sa propre version**, au format `majeur.mineur` (pas de correctif au niveau du fichier), indépendante de celle du programme. Un nouveau fichier commence à `1.0`. **À chaque modification d'un fichier**, on met à jour sa `Date de modification` (date du jour). Sa `Version` ne change que si son **code** change : le mineur pour une modification (`1.0` → `1.1`), une seule fois par PR ; le majeur pour une réécriture ou un changement de son interface (`1.4` → `2.0`). Une modification qui ne touche pas au code (docstrings, commentaires, en-tête, numéro de version du programme) change la date, pas la version du fichier. Chaque fonction, méthode et classe a une docstring, avec les rubriques `Args:`, `Returns:`, `Raises:` ou `Attributes:` quand elles apportent quelque chose. `tests/test_headers.py` vérifie la présence de l'en-tête (`src` et `tests`, sous-dossiers compris) et des docstrings (`src`) et le format de la version, mais pas que la date et la version sont à jour : c'est une règle de relecture.
- **Version du programme :** au format `majeur.mineur.correctif`, dans `src/assets/versions.toml` (`[program] version`), sa **seule** source : `src/__versions__.py` l'expose (`__version__`), `pyproject.toml` la lit à l'installation (`dynamic`), et `disco --version` l'affiche. La changer ne modifie que ce fichier de données : aucune version de fichier Python à changer.
- **Git :**
  - **`main` = production uniquement.** Rien n'y est poussé ni proposé directement. Seul Dracudar y fusionne `develop` quand il met une version en service.
  - **`develop` = intégration.** Chaque branche de livrable part de `develop` (`etape-2/analyses`), et sa PR vise `develop`. Dracudar la relit et la fusionne.
  - **Chaque PR est reliée à une issue** (`Closes #n` en tête de description). Les PR ne vont pas dans le GitHub Project et n'ont pas de jalon : c'est l'issue liée qui porte le suivi. Chaque issue a un jalon (les jalons sont les étapes du projet, plus « Audit et tri » et « Projets secondaires » ; pas de jalon « à détailler » : chaque jalon porte de vraies issues) ; on pose les relations utiles (sous-issues, « bloqué par »). Les issues suivent la même règle que le code : aucune donnée de la discothèque ;
  - **une issue qui demande une action à Dracudar lui est assignée.** Pas d'étiquette pour ça ;
  - **priorité dans le champ `Priority` du GitHub Project** (`Urgent`, `High`, `Normal`, `Low`) ; sans valeur, une issue est `Normal`. Pas d'étiquette de priorité. Depuis une session cloud, le Project n'est pas modifiable : Claude indique la priorité proposée en tête de la description de l'issue (``**Priorité : `High`.**``) ;
  - Conventional Commits en français (`feat(analyse): …`, `fix(scan): …`, `docs: …`) ;
  - un tag Git par version sur `main` : `v0.1.0` à la fin de l'étape 3 (première version de développement appliquée), puis une version par étape ; `v1.0.0` sera la première vraie mise en production ;
  - ne jamais travailler en même temps sur la même branche depuis le cloud et depuis le PC.
- **Qualité :** `ruff check .`, `ruff format src tests` et `pytest` doivent passer avant toute PR. La CI le vérifie sous Windows (Python 3.14) et Linux (Python 3.13) ; à venir : Linux ARM64 (#128) et un service PostgreSQL (#124).
- **Tests :** pas de fichiers audio réels dans le dépôt. Les fixtures audio sont synthétiques, générées par ffmpeg pendant les tests. Les fiches réelles, référence de l'étape 7 (achats), restent hors dépôt et sont lues par les tests locaux (`references.purchase_sheets` ou `DISCO_PURCHASE_SHEETS`).
- **`legacy/` :** l'existant archivé, jamais importé par `src/` : `fiches/` (ancien gabarit des fiches d'achat, gardé pour référence et testé) et `dap/` (ancienne synchro du baladeur et sauvegarde froide, non testée, à réécrire dans `mod/copies/`, #54). Un code qui n'est plus d'actualité y est déplacé plutôt que supprimé. Les scripts de l'audit restent hors dépôt (`references.audit`) : on s'en inspire pour réécrire proprement dans `src/`.

## Commandes utiles
```
py -3.14 -m venv .venv && .venv\Scripts\activate && pip install -e .[dev]
disco doctor          # vérifie l'environnement (ne modifie rien)
disco config          # affiche la configuration chargée
pytest                # tests
ruff check . && ruff format src tests
```

Après un changement de `pyproject.toml` (point d'entrée, paquets, dépendances) ou un déplacement de paquet, relancer `pip install -e .[dev]` : l'installation éditable fige la commande `disco` et le chemin du paquet (sinon `ModuleNotFoundError` au lancement). Le signaler dans la description de la PR.
