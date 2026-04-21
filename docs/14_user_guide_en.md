# User guide - JDR Campaigns

## What the plugin is for
JDR Campaigns helps you track a tabletop RPG campaign in Obsidian while keeping a simple Markdown-first workflow:
- an active campaign to scope the sidebar;
- sessions as the central campaign journal;
- linked notes for cross-session memory;
- a sidebar to navigate, create quickly, and recover context.

## Recommended flow
1. create a campaign;
2. create or reopen a session;
3. add the notes linked to that session;
4. recover them later through active context, suggestions, or search.

## V1 note types
- campaign;
- session;
- place;
- NPC;
- PC;
- item;
- quest;
- faction;
- relation.

## Sidebar

### Search
Sidebar search is primarily scoped to the active campaign.
You can search by:
- full or partial name;
- role;
- place;
- session;
- alias;
- some type keywords such as `npc`, `place`, `quest`, or `faction`.

### Quick actions
The sidebar exposes actions depending on context:
- create session;
- create NPC here;
- create place or sub-place;
- create item;
- create quest;
- create PC;
- create faction;
- create relation;
- add history;
- generate canvas.

### Active context
This block summarizes the current note:
- type;
- campaign;
- place or role when useful;
- previous session or participants for a session;
- detected links and linked elements when available.

### Suggestions
Suggestions are built from:
- frontmatter;
- detected links;
- recent history;
- campaign and session context.

### Player characters
When an active campaign has PCs, the sidebar can display:
- the current PC list;
- tracked resources;
- hide / restore controls;
- quick `- / +` resource edits.

## Data model and storage
- `.md` notes remain the source of truth;
- `data.json` is mostly used for settings, cache, and per-campaign PC sheet profiles;
- canvases are derived views;
- campaign storage can be migrated automatically according to the configured parent folder.

## V1 limits
- no multi-user collaboration;
- no GM/player sync layer;
- no automatic merge;
- no continuous canvas automation;
- no officially claimed mobile support for this release.
