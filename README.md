# Discothèque

Outils pour indexer et documenter une discothèque personnelle (fichiers FLAC, ALAC, MP3, AAC, Opus), avec une règle avant tout : **la musique est en lecture seule**. Le programme travaille sur des copies : toute écriture sur la musique (tags, remplacement d'un fichier par sa copie retravaillée) passe par un lot validé, journalisé et réversible, et ce qui est retiré part dans une corbeille.

> **État : étape 0 terminée** (socle) ; étape 1 (bases de données : PostgreSQL comme base principale) en cours. La feuille de route complète est dans [`docs/README.md`](docs/README.md).

## Fonctionnalités

**Disponibles**
- **Diagnostic** (`disco doctor`) : Python, modules, SQLite, ffmpeg, fpcalc, chemins longs et configuration, sans rien modifier.
- **Journaux et rapports** : chaque opération s'affiche dans la console, écrit un journal détaillé et produit un rapport lisible.
- **Corbeille par lots** : rien n'est supprimé directement ; chaque lot retiré est noté dans un journal et un manifeste, pour pouvoir l'annuler. Purge facultative après un nombre de jours.

**Prévues**
- **Analyses qualité par piste, en un seul décodage** : intégrité, spectre (faux lossless, faux Hi-Res, faux 24 bits), ReplayGain 2 avec crête vraie ×8, plage dynamique, écrêtage, empreinte AcoustID.
- **Application de bureau (Qt)** : pages par album, artiste, projet (BO, OST, comédies musicales) et compositeur, recherche globale, artistes favoris, et configurateur pour régler le programme sans éditer de fichier. Plus tard, une interface web servie par un serveur local.
- **Suivi** des achats (Qobuz) et des nouveautés (MusicBrainz), paroles synchronisées, traductions.
- **Plusieurs appareils** : base principale PostgreSQL, copies locales hors ligne (portable, baladeur) synchronisées, transferts vérifiés et arrivées externes contrôlées en quarantaine.
- **Lecteur** articulé autour de la base, en Hi-Res sans perte : dans l'application de bureau et sur Android, avec télécommande.

## Organisation de la discothèque

Tout part d'un dossier racine. Les dossiers de musique y sont rangés par catégorie. Les dossiers système commencent par `_` ; seuls `_playlists` et la musique sont copiés sur le baladeur.

```
<racine>/
├── Artists/, Compilations/, Soundtrack/…   musique, par catégorie (voir docs/README.md)
├── _quarantine/            arrivées externes, contrôlées avant _sort (à venir)
├── _sort/                  arrivées : baladeur, RIP de CD ou achats numériques (à trier)
├── _playlists/             playlists du baladeur
├── _bot/                   installation de production (version compilée)
│   ├── disco.exe           programme
│   ├── _internal/          Python et dépendances embarqués
│   ├── tools/              ffmpeg.exe, ffprobe.exe, fpcalc.exe
│   ├── _log/               journal de toutes les actions du bot
│   └── config.toml         réglages personnels, facultatif (la racine s'en déduit)
├── _data/                  données générées (spectrogrammes…), régénérables
│   └── _base/              exports quotidiens de la base PostgreSQL (jamais effacés)
└── _workspace/             travail du bot, toujours sur des copies
    ├── _process/           copies en cours de traitement, jetables
    ├── _in_review/         résultats en attente de validation
    ├── _pending/           cas que le bot ne sait pas trancher
    ├── _reports/           rapports lisibles des opérations
    └── _bin/               corbeille : ce que les opérations retirent (purge facultative)
```

Cette structure et les catégories standard sont intégrées au programme : aucun `config.toml` n'est nécessaire. Chaque emplacement peut être changé dans `config.toml`, qui ne contient que ce qui diffère du défaut ; `disco config` affiche l'origine de chaque valeur (`défaut`, `_bot`, `clone`, `déduit`). Détails dans [`docs/configuration.md`](docs/configuration.md).

## Installation (production, Windows)

> À partir de la première version installable (`v0.1.0`, fin de l'étape 3). D'ici là, le programme ne tourne que depuis le clone de développement (voir plus bas).

La production est une **version compilée**, publiée dans les releases GitHub à chaque version de `main`. Elle contient tout : le programme, Python et ses dépendances, ffmpeg, ffprobe et fpcalc. Rien à installer à côté, pas même Python, et aucune configuration obligatoire : la structure de la racine est fixe et les catégories standard sont intégrées.

1. **Lancer l'installateur** téléchargé depuis la [dernière release](https://github.com/Dracudar/Discotheque/releases/latest) (Windows signale un programme non signé : « Informations complémentaires », puis « Exécuter quand même »).
2. **Choisir le dossier de la discothèque.** Le programme s'installe dans `<racine>\_bot` et crée les dossiers système. Une case permet de créer aussi l'arborescence de musique (`Artists`, `Compilations`…), et un choix permet d'installer un modèle d'IA adapté à la machine.
3. **Personnaliser si besoin** `<racine>\_bot\config.toml` : catégories en plus, autres outils. Le modèle [`config.example.toml`](src/assets/config.example.toml), livré avec le programme, est entièrement commenté : il suffit de décommenter ce qui doit différer.
4. **Chemins longs** (plus de 260 caractères) : une fois, dans PowerShell lancé en administrateur :
   ```
   New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name LongPathsEnabled -Value 1 -PropertyType DWORD -Force
   ```
5. **Vérifier** : `<racine>\_bot\disco.exe doctor`. Tout doit être `[OK]`. Le diagnostic ne modifie rien.

**Mise à jour** : relancer l'installateur de la nouvelle version ; la configuration est conservée. **Désinstallation** : retire le programme seulement, jamais la musique, `_data`, `_workspace`, les journaux (`_bot\_log`) ni la configuration.

Sous Linux (dont Raspberry Pi), une archive à décompresser dans `<racine>/_bot`, puis `disco init`.

## Commandes

| Commande | Rôle |
|---|---|
| `disco doctor` | Vérifie Python, les modules, SQLite (FTS5, JSON), ffmpeg, fpcalc (y compris par l'entrée standard), les chemins longs et la configuration |
| `disco config` | Affiche la configuration chargée et l'emplacement de chaque dossier |
| `disco purge` | Supprime les lots de la corbeille plus vieux que `trash.retention_days` (désactivé par défaut) ; signale les lots suspects sans y toucher |

Les copies vers le baladeur et l'archive (anciennes commandes `disco dap` et `disco sauvegarde`) sont en cours de refonte (issue #54). L'ancienne version est archivée dans `legacy/dap/`.

## Développement

### Branches

| Branche | Rôle |
|---|---|
| `develop` | **Branche par défaut**, intégration. Chaque livrable part d'elle (`etape-2/analyses`…) et y revient par une PR reliée à son issue. |
| `main` | **Production uniquement.** Elle ne reçoit que `develop`, quand une version est mise en service, avec un tag (`v0.1.0`…). Chaque tag produit la version compilée installée dans `_bot`. |

Le suivi se fait dans les issues, les jalons et le GitHub Project du dépôt. Les commits suivent les Conventional Commits, en français (`feat(analyse): …`).

### Mise en place

Le développement se fait sur une **copie de travail de la discothèque** (sandbox), jamais sur la vraie.

1. **Préparer la sandbox** comme une installation de production, sans le programme :
   - `_bot\tools` : `ffmpeg.exe` et `ffprobe.exe` (build Windows *essentials* ou *full* sur [gyan.dev](https://www.gyan.dev/ffmpeg/builds/), dossier `bin`), `fpcalc.exe` ([Chromaprint 1.6.1](https://github.com/acoustid/chromaprint/releases/tag/v1.6.1), `chromaprint-fpcalc-1.6.1-windows-x86_64.zip`). Ils sont trouvés sans configuration ; un autre emplacement peut être donné dans `[tools]` ;
   - `_bot\config.toml` (facultatif) : seulement les réglages personnels, voir [`src/assets/config.example.toml`](src/assets/config.example.toml).
2. **Installer Python 3.14** (ou 3.13) depuis [python.org](https://www.python.org/downloads/), cloner le dépôt (la branche `develop` est prise par défaut) et créer l'environnement de développement :
   ```
   git clone https://github.com/Dracudar/Discotheque
   cd Discotheque
   py -3.14 -m venv .venv
   .venv\Scripts\activate
   pip install -e .[dev]
   ```
3. **Créer `config.toml` dans le clone** (jamais versionné), à partir de [`config.dev_example.toml`](config.dev_example.toml), avec au minimum la racine de la sandbox :
   ```toml
   [paths]
   root = 'X:\Sandbox\Musique'
   ```
   Le reste vient de la configuration par défaut, puis du `_bot\config.toml` de la sandbox s'il existe. Ce qui est écrit dans le clone l'emporte.
4. **Vérifier** avec `disco doctor`, puis lancer les vérifications à passer avant toute PR :
   ```
   ruff check . && ruff format src tests
   pytest
   ```
   La CI les relance sous Windows (Python 3.14) et Linux (Python 3.13).

**Réinstaller après un changement de structure.** `pip install -e` n'installe pas une copie du code : il pose dans `.venv` la commande `disco` et un lien vers le clone, figés au moment de l'installation. Modifier un fichier `.py` ne demande rien, mais après un changement de `pyproject.toml` (commande `disco`, paquets, dépendances) ou un déplacement de paquet, l'environnement pointe encore vers l'ancien état : `disco` échoue par exemple avec `ModuleNotFoundError`. Il suffit de relancer, environnement activé, à la racine du clone :
```
pip install -e .[dev]
```

Le dépôt ne contient aucune donnée réelle : les tests utilisent des données fictives ou synthétiques. Sur sa propre machine, on peut en plus vérifier les fiches d'achat réelles, lues hors dépôt via `[references] purchase_sheets` dans le `config.toml` du clone (ou la variable `DISCO_PURCHASE_SHEETS`).

### Structure du dépôt

```
Discotheque/
├── src/                        le paquet lui-même (commande « disco », « python -m src »)
│   ├── __versions__.py         lecteur des versions (assets/versions.toml)
│   ├── core/                   entrée : commandes (cli), diagnostic (doctor)
│   ├── backend/                services communs : configuration, journaux, corbeille, moteur de copie
│   ├── assets/                 configuration par défaut et son modèle commenté, versions
│   └── mod/                    le métier, un dossier par mod
├── tests/                      tests pytest, sur données fictives, rangés en miroir de src/
│   ├── fixtures/               fiche d'achat fictive
│   ├── test_architecture.py    garde-fou : règle de dépendance entre couches
│   ├── test_clean_repo.py      garde-fou : aucune donnée réelle ni chemin du poste
│   └── test_headers.py         garde-fou : en-têtes et docstrings
├── legacy/                     l'existant, archivé pour référence (non importé)
│   ├── fiches/                 ancien gabarit des fiches d'achat (gen.py, _head.html)
│   └── dap/                    ancienne synchro du baladeur et sauvegarde froide (refonte : #54)
├── docs/
│   ├── README.md               feuille de route (jalons) et catégories
│   ├── ARCHITECTURE.md         couches du code et règle de dépendance
│   ├── configuration.md        couches, dossiers système, catégories, origines des valeurs
│   └── ia-locale.md            besoin et matériel pour l'IA locale
├── .github/workflows/ci.yml    CI : ruff, pytest, disco doctor (Windows et Linux)
├── config.dev_example.toml     modèle du config.toml du clone (chemins fictifs)
├── pyproject.toml              paquet, dépendances, ruff
├── CLAUDE.md                   consignes pour Claude
└── LICENSE
```

## Confidentialité

Le dépôt est public. Il ne contient ni données de la discothèque (noms, fiches, index, paroles, pochettes, audio), ni chemins de la machine : tout ce qui est propre au poste vit dans `config.toml`, non versionné. Un test bloque l'entrée de ces fichiers et des chemins de lecteur réels.

## Historique des versions

| Version | Date | Description |
|---|---|---|
| — | — | Pas encore de version. `v0.1.0` à la fin de l'étape 3 (première version de développement appliquée), puis une version par étape ; `v1.0.0` sera la première vraie mise en production. |

## Auteur et licence

Dracudar. Projet sous licence MIT.
