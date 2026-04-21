# JDR Campaigns

[Français](#francais) | [English](#english)

## Francais

JDR Campaigns est un plugin Obsidian pour suivre une campagne JDR avec des notes Markdown lisibles, structurees et faciles a retrouver en partie.

### Ce que fait la V1
- campagne active avec reprise rapide du contexte;
- sessions pensees comme journal central de campagne;
- creation contextuelle de fiches `PNJ`, `PJ`, `Lieu`, `Objet`, `Quete`, `Faction` et `Relation`;
- recherche laterale rapide dans la campagne active;
- suggestions et contexte actif a partir du frontmatter, de l'historique et des liens detects;
- historique structure dans les notes;
- gestion minimale des categories et synonymes;
- detection douce des doublons PNJ avec fusion manuelle;
- hierarchie de lieux et rangement automatique par campagne;
- canvases simples generes a la demande.

### Philosophie
- Markdown-first: les notes `.md` restent la source de verite.
- YAML court et stable: le frontmatter sert le contexte, pas une base opaque.
- Session-first: la campagne se suit d'abord par ses sessions.
- Local-first: aucune dependance a un service externe pour utiliser le plugin.

### Installation

#### Community Plugins
Quand la fiche Community Plugins sera publiee, cherche `JDR Campaigns` dans Obsidian puis active le plugin.

#### Release GitHub
1. Telecharge `manifest.json`, `main.js` et `styles.css` depuis la release `1.0.0`.
2. Cree le dossier `Vault/.obsidian/plugins/jdr-campaigns/`.
3. Copie les fichiers dedans.
4. Recharge les plugins communautaires dans Obsidian.
5. Active `JDR Campaigns`.

#### BRAT
1. Installe le plugin communautaire BRAT.
2. Ajoute le depot GitHub `Idao-dev/obsidian-jdr-plugin`.
3. Installe la derniere release proposee.
4. Active `JDR Campaigns`.

### Quick start
1. Ouvre le panneau JDR.
2. Cree ou choisis une campagne.
3. Cree une session pour ton prochain temps de jeu.
4. Ajoute ou cree les fiches utiles depuis le contexte actif.
5. Reviens ensuite par la session, la recherche ou les suggestions.

### Captures
![Choix de campagne](assets/screenshots/campaigns.png)
Choix et entree dans une campagne depuis le panneau lateral.

![Panneau lateral actif](assets/screenshots/panel-01.png)
Campagne active, actions rapides, contexte et suggestions.

![Creation de campagne](assets/screenshots/create-campaign.png)
Creation initiale de campagne avec session et lieu de depart.

![Creation de session](assets/screenshots/create-session.png)
Creation rapide d'une session a partir de la campagne active.

### Structure des donnees
- `.md`: fiches et source de verite metier;
- `.canvas`: vues derivees a la demande;
- `data.json`: settings, cache reconstruit et profils PJ par campagne.

### Disclosures
- local only: oui;
- acces reseau: non;
- telemetrie / analytics: non;
- compte externe requis: non;
- licence: MIT;
- code source: [Idao-dev/obsidian-jdr-plugin](https://github.com/Idao-dev/obsidian-jdr-plugin)

### Limites connues de la V1
- les actions PNJ `Ajouter relation` et `Changer lieu courant` restent hors V1;
- la fusion manuelle est limitee aux doublons PNJ;
- les canvases restent volontairement simples;
- la compatibilite mobile n'est pas revendiquee dans cette release `1.0.0` faute de smoke test mobile rejoue avant publication.

### Documentation
- Guide utilisateur FR: [docs/13_guide_utilisateur_fr.md](docs/13_guide_utilisateur_fr.md)
- Guide utilisateur EN: [docs/14_user_guide_en.md](docs/14_user_guide_en.md)
- Guide developpement: [docs/04_readme_dev.md](docs/04_readme_dev.md)
- Changelog: [CHANGELOG.md](CHANGELOG.md)
- Checklist store / release: [docs/15_checklist_publication_obsidian.md](docs/15_checklist_publication_obsidian.md)

## English

JDR Campaigns is an Obsidian plugin for tracking tabletop RPG campaigns with readable, structured, Markdown-first notes that stay useful during play.

### What V1 ships
- active campaign scope with quick context recovery;
- session-first campaign flow;
- contextual creation of `NPC`, `PC`, `Place`, `Item`, `Quest`, `Faction`, and `Relation` notes;
- fast sidebar search scoped to the active campaign;
- active context and suggestions built from frontmatter, recent history, and detected links;
- structured history written directly into notes;
- lightweight category and synonym management;
- soft NPC duplicate detection with manual merge;
- place hierarchy and campaign-based storage migration;
- simple on-demand canvases.

### Principles
- Markdown-first: `.md` notes remain the source of truth.
- Short stable YAML: frontmatter supports context instead of becoming a hidden database.
- Session-first: campaigns are primarily followed through sessions.
- Local-first: no external service is required to use the plugin.

### Installation

#### Community Plugins
Once the store listing is live, search for `JDR Campaigns` inside Obsidian Community Plugins and enable it.

#### GitHub release
1. Download `manifest.json`, `main.js`, and `styles.css` from release `1.0.0`.
2. Create `Vault/.obsidian/plugins/jdr-campaigns/`.
3. Copy the files into that folder.
4. Reload community plugins in Obsidian.
5. Enable `JDR Campaigns`.

#### BRAT
1. Install the BRAT community plugin.
2. Add the GitHub repository `Idao-dev/obsidian-jdr-plugin`.
3. Install the latest release offered by BRAT.
4. Enable `JDR Campaigns`.

### Quick start
1. Open the JDR sidebar.
2. Create or select a campaign.
3. Create a session for your next play block.
4. Add or create linked notes from the active context.
5. Resume later through sessions, search, or suggestions.

### Screenshots
![Campaign picker](assets/screenshots/campaigns.png)
Select and enter a campaign from the sidebar.

![Active sidebar](assets/screenshots/panel-01.png)
Active campaign scope with quick actions, context, and suggestions.

![Create campaign](assets/screenshots/create-campaign.png)
Initial campaign creation with an optional first session and starting place.

![Create session](assets/screenshots/create-session.png)
Quick session creation from the active campaign.

### Data layout
- `.md`: notes and main source of truth;
- `.canvas`: derived views generated on demand;
- `data.json`: settings, rebuildable cache, and per-campaign PC sheet profiles.

### Disclosures
- local only: yes;
- network access: no;
- telemetry / analytics: no;
- external account required: no;
- license: MIT;
- source code: [Idao-dev/obsidian-jdr-plugin](https://github.com/Idao-dev/obsidian-jdr-plugin)

### Known V1 limits
- NPC quick actions `Add relation` and `Change current place` are still outside V1;
- manual merge is limited to NPC duplicates;
- canvases intentionally stay simple;
- mobile compatibility is not claimed for `1.0.0` because a mobile smoke test has not been replayed before release.

### Documentation
- User guide FR: [docs/13_guide_utilisateur_fr.md](docs/13_guide_utilisateur_fr.md)
- User guide EN: [docs/14_user_guide_en.md](docs/14_user_guide_en.md)
- Development guide: [docs/04_readme_dev.md](docs/04_readme_dev.md)
- Changelog: [CHANGELOG.md](CHANGELOG.md)
- Store / release checklist: [docs/15_checklist_publication_obsidian.md](docs/15_checklist_publication_obsidian.md)
