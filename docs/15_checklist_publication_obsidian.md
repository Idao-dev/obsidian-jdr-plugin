# Checklist de publication Obsidian - JDR Campaigns 1.0.0

## Metadonnees figees
- id plugin: `jdr-campaigns`
- nom public: `JDR Campaigns`
- version: `1.0.0`
- repo public source cible: `Idao-dev/obsidian-jdr-plugin`
- repo de travail actuel: `Idao-dev/obsidian-jdr-plugin-dev`
- minAppVersion: `1.9.0`
- release tag GitHub: `1.0.0`
- `isDesktopOnly`: `true`

## Verification rapide d'unicite
- une recherche web rapide le `2026-04-20` n'a pas fait remonter de plugin Obsidian evident sur `jdr-campaigns`;
- cette verification reste non autoritaire;
- la verification reelle se fait au moment de la soumission store.

## Checklist pre-release GitHub
1. verifier `manifest.json`, `package.json`, `package-lock.json`, `versions.json`;
2. verifier le `README.md`, `CHANGELOG.md` et `release/release-notes-1.0.0.md`;
3. executer `npm.cmd run check`;
4. executer `npm.cmd run test`;
5. executer `npm.cmd run build`;
6. executer `npm.cmd run prepare:release`;
7. verifier le contenu de `release/dist/1.0.0/`;
8. publier la release GitHub `1.0.0` avec au minimum:
   - `manifest.json`
   - `main.js`
   - `styles.css`
   - `versions.json`

## Checklist pre-PR store
1. verifier que la release GitHub `1.0.0` est publique et telechargeable;
2. verifier que le repo public cible contient bien `README.md`, `manifest.json`, `versions.json`, `LICENSE`;
3. verifier le rendu GitHub du `README.md` avec les captures `assets/screenshots/...`;
4. verifier que les captures restent des assets de repo et ne sont pas requises dans `release/dist/1.0.0/`;
5. reverifier les disclosures:
   - local only
   - no network access
   - no telemetry
   - no external account
   - mobile support not claimed for `1.0.0`
6. rejouer la recette manuelle minimale sur vault propre en FR puis en EN.

## Liens a fournir dans la PR store
- repo: `https://github.com/Idao-dev/obsidian-jdr-plugin`
- manifest: `https://raw.githubusercontent.com/Idao-dev/obsidian-jdr-plugin/main/manifest.json`
- versions: `https://raw.githubusercontent.com/Idao-dev/obsidian-jdr-plugin/main/versions.json`
- release `1.0.0`: `https://github.com/Idao-dev/obsidian-jdr-plugin/releases/tag/1.0.0`
- README: `https://github.com/Idao-dev/obsidian-jdr-plugin#readme`

## Verifications manuelles finales
- creation ou selection d'une campagne;
- creation d'une session depuis la campagne active;
- creation contextuelle de `PNJ`, `Lieu`, `Objet`, `Quete`, `Faction`, `Relation`;
- recherche laterale avec resultats plausibles;
- contexte actif et suggestions sur une session puis sur un PNJ;
- historique ajoute depuis une fiche JDR;
- bloc `Personnages joueurs` si une campagne contient des PJ;
- generation de canvas a la demande;
- lecture du README FR/EN sans lien casse ni image manquante.

## Texte exact a coller dans la PR de soumission Obsidian

### Resume court
JDR Campaigns is an Obsidian plugin for tracking tabletop RPG campaigns with session-first workflows, contextual note creation, and Markdown-first data.

### Description longue
JDR Campaigns helps GMs and players follow a campaign through sessions, linked notes, contextual creation, sidebar search, active context, lightweight categories, duplicate detection, and on-demand canvases while keeping Markdown notes as the source of truth.

### Bloc metadata
- Name: `JDR Campaigns`
- ID: `jdr-campaigns`
- Repo: `https://github.com/Idao-dev/obsidian-jdr-plugin`
- Release tag: `1.0.0`
- Minimum Obsidian version: `1.9.0`

### Disclosures
- local only
- no network access
- no telemetry
- no external account
- MIT / open source
- desktop-only for `1.0.0` (`isDesktopOnly: true`)

### Note a ajouter si besoin dans la discussion
This `1.0.0` release intentionally does not claim mobile support yet. The plugin is currently submitted as desktop-only while the first mobile smoke test remains pending.

## Liens utiles
- https://docs.obsidian.md/Plugins/Releasing/Submit%20your%20plugin
- https://docs.obsidian.md/Reference/Manifest
- https://docs.obsidian.md/Reference/Versions
- https://docs.obsidian.md/oo/plugin
