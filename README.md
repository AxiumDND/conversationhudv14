![Conversation HUD Logo](https://user-images.githubusercontent.com/51834117/224548529-6781a471-fed8-4d36-9119-f0df11b4d839.png)

# ConversationHUD v14

This is a Foundry VTT v14 fork of [ConversationHUD](https://github.com/CristianVasile23/conversation-hud) by [Saervicus (Cristian Vasile)](https://github.com/CristianVasile23). The upstream module was last verified on Foundry v13. This repository keeps that work available on v14 under its own module id.

| | |
|---|---|
| Module id | `conversationhudv14` |
| Title | ConversationHUD v14 |
| Version | `14.0.3` (`module.json`) |
| Foundry | 14 only (`minimum`, `verified`, and `maximum` are all `"14"`) |
| License | [MIT](LICENSE) — Copyright (c) 2023 Cristian Vasile |

The leading `14.` in the version is the target Foundry major. The first fork release was `14.0.0`; later tags (`14.0.1`, `14.0.2`, `14.0.3`) are fixes on that line. Naming and manifest differences from upstream are listed in [FORK_NOTES.md](FORK_NOTES.md). The compatibility findings are in [v14 audit](#v14-audit) below.

# About

Have you ever had scenes with multiple NPCs talking to each other but due to your limited voice acting capabilities the players got confused on who is speaking?
Or do you simply wish to display the portrait of all the characters participating in a conversation?
If the answer is yes to any of those two questions, then this might be the module for you.

ConversationHUD is a module that allows the GM to display a window containing portraits of all the NPCs that are participating in a conversation.
Additionally, you can also show the players the currently active participant so as to inform them on who exactly is talking at any moment.
These conversations can then be saved, edited, and even embedded into other journal entries for quick access.

# Demo

https://user-images.githubusercontent.com/51834117/223569960-3a119bb8-1a5f-4ad8-8f5d-d6a0b2d07e4f.mp4

The upstream quick start still describes the v13-era flow this fork inherits: [Quick Start](https://github.com/CristianVasile23/conversation-hud/wiki/Quick-Start).

# Installation

Install from the manifest URL in `module.json`:

```
https://raw.githubusercontent.com/AxiumDND/conversationhudv14/main/module.json
```

In Foundry's **Setup** screen (or the in-world module manager):

1. Open **Add-on Modules** and choose **Install Module**.
2. Paste the manifest URL into the manifest field and install.
3. Foundry reads `download` from that manifest and fetches the current release zip:

   `https://github.com/AxiumDND/conversationhudv14/releases/download/14.0.3/module.zip`

4. Install and enable the required modules, then enable **ConversationHUD v14**.

The module id is `conversationhudv14`, so this fork can be installed next to upstream `conversation-hud`. Foundry resolves the runtime folder, socket namespace, settings namespace, and template paths from that id. A manual install belongs in `Data/modules/conversationhudv14`.

### Required modules

Declared in `module.json` `relationships.requires`:

| Module id | Role | Compatibility in this manifest |
|---|---|---|
| [`lib-wrapper`](https://github.com/ruipin/fvtt-lib-wrapper) | Wraps journal content-link clicks so Ctrl+click can start a saved conversation | minimum `1.12.4.0`, verified `1.12.13.1` |
| [`socketlib`](https://github.com/manuelVo/foundryvtt-socketlib) | Syncs the active conversation to other clients | minimum `1.0.10`, verified `1.0.13` |
| [`lib-dfreds-ui-extender`](https://github.com/DFreds/dfreds-ui-extender) | Hosts the **Conversation** sidebar tab | no range declared |

If `lib-wrapper` is missing, GMs see an error notification when the world is ready, and Ctrl+click activation is unavailable. The sidebar tab is registered on `uiExtender.init`, so the UI extender has to be active for that tab to appear.

# Setup

1. Enable `lib-wrapper`, `socketlib`, `lib-dfreds-ui-extender`, and `conversationhudv14`, then load the world.
2. Open the sidebar tab with the theater-masks icon (**Conversation**). The GM sees **Create Conversation** at the bottom of that tab when nothing is running.
3. Open **Configure Settings** and find **ConversationHUD v14**. Settings are world-scoped. Most of them ask for a reload.

Switching from upstream `conversation-hud` does not copy settings. They are stored under `conversationhudv14`, so set them again on this fork. Saved conversation and faction journals from a v13 world do carry over; see [Data compatibility](#data-compatibility).

### Settings

| Setting | Default | Effect |
|---|---|---|
| Portrait Style | Vertical | How the active portrait is framed: Vertical, Horizontal, Square, or Auto (Auto follows the image size) |
| Portrait Anchor — Vertical / Horizontal | Center | Which part of the image stays in frame. Each participant can override this |
| Display Participants List | On | Players see every participant. Off, they only see the active speaker. The GM always sees the list |
| Show No Active Participant UI | On | Shows a placeholder when nobody is the active speaker |
| Enable Speak As | On | Adds the control that sends chat as the active participant |
| Enable Minimize | On | Lets users collapse the HUD and keep using the map |
| Remember Minimization | Off | A new conversation starts maximized. On, it reuses the last minimized state until reload |
| Clear Active Participant on Visibility Change | Off | Clears the active speaker when visibility is turned off |
| Enable Scene Conversations | On | Shows the scene-link fields on the Scene Config **Ambience** tab |
| Blur Amount | 5 (range 0–15) | Backdrop blur in pixels. `0` turns the blur off |
| Participant Font Size / Participant Faction Font Size | Regular | Very Small through Very Large |
| Migration Wizard | — | GM-only menu. Updates older conversation and faction journals to the current data shape. Back up the world first; affected journal pages are overwritten |

Languages shipped with the module: English (`lang/en.json`) and French (`lang/fr.json`).

# Usage

Only a GM can create, edit, save, or close a conversation. Players see the HUD and, depending on settings, the participant list.

### Create a conversation

1. On the **Conversation** tab, choose **Create Conversation**.
2. Pick a type. **GM Controlled** is the supported type: only the GM chooses who is speaking. **Collective** (each player picks their own speaker) is shown in the picker and left disabled, marked coming soon.
3. Add participants any of these ways:
   - **Add Participant** in the sidebar header.
   - Drag an Actor, a Journal Entry, or another participant onto the sidebar. Image journal pages are treated as portraits. Hold Ctrl while dropping to replace the current participants.
   - **Pull Participants from Scene**, then review the pulled tokens before they are added. Tokens marked **Exclude From Being Pulled Into a Conversation** (Token Config, Identity) are left out. A token with a **Linked Conversation** can open that conversation instead of being copied in.
4. Edit a participant from the pencil button, or while creating the conversation. **Participant Config** covers name, whether the name is shown, portrait (images or video), scale, anchors, a linked journal, and a linked actor. **Faction Config** covers the faction name, symbol, and an optional banner (shape and color), or a faction saved earlier.

Click a participant in the sidebar to make them the active speaker. Drag the handle to reorder. The trash button removes them (the GM confirms if a conversation is already active). Book and user buttons open a linked journal or actor.

### Run the HUD

While a conversation is active, portraits render in the middle of the screen (`#ui-conversation-hud`). Controls sit above the macro hotbar:

| Control | What it does |
|---|---|
| Close | Ends the active conversation. Unsaved changes are discarded after a confirmation |
| Minimize | Collapses the HUD. Players can minimize on their own unless the GM locks it |
| Lock Minimization | Players follow the GM's minimized or expanded state |
| Toggle Visibility | Shows or hides the conversation for everyone |
| Speak As | Chat messages go out as the active participant. Hidden when **Enable Speak As** is off |
| Toggle Background | Turns the blurred (or image) backdrop on or off |
| Change Conversation Background | Picks an image. With no image, the HUD uses the dark translucent backdrop |
| Save | Writes the active conversation to a journal entry |

### Save, reopen, and link

**Save** asks for a name and a journal folder, then creates a Journal Entry that uses the **Conversation Entry** sheet. Open that entry later and use **Activate Conversation**, or Ctrl+click a content link that points at it. A normal click still opens the sheet. Ctrl+click needs `lib-wrapper` and at least Limited permission on the journal.

Other places a saved conversation can be attached:

- **Scene Config → Ambience → Scene Conversation.** Activating the scene starts the linked conversation. **Start Conversation With Visibility Off** keeps it hidden until the GM shows it. The feature follows the **Enable Scene Conversations** setting.
- **Token Config → Identity → Linked Conversation.** Pulling that token uses the linked conversation. The same tab has **Exclude From Being Pulled Into a Conversation**.
- **Factions.** From a participant's Faction Config tab, export the faction to a Journal Entry that uses the **Conversation Faction** sheet. Drop that entry onto a participant, or pick it from the Faction Selector, to reuse the same name, symbol, and banner.

The compendium **ConversationHUD v14 Macros** (`packs/chud-macro-compendium`) is a Macro pack locked to the `dnd5e` system. Assistants own it, trusted players can observe it, and other players have no access. Upstream 6.0.0 changed the macro API; use the macros in that pack with this fork, and treat older macros as needing a check. The runtime object is `game.ConversationHud`.

# Project structure

There is no build step. Foundry loads `js/init.js` as an ES module and the two stylesheets listed in `module.json`.

```
conversationhudv14/
├── module.json              Manifest: id, version, compatibility, manifest URL, dependencies
├── README.md                This file
├── FORK_NOTES.md            Naming and manifest differences from upstream
├── CHANGELOG.md             Upstream history through 6.0.0 (Foundry v13 rework)
├── LICENSE                  MIT, Copyright (c) 2023 Cristian Vasile
├── types.d.ts               JSDoc typedefs for the editor
├── js/
│   ├── init.js              Entry point: hooks, settings, sheets, socketlib, sidebar
│   ├── conversation.js      game.ConversationHud lifecycle (create, save, visibility)
│   ├── settings.js          World settings and the migration-wizard menu
│   ├── constants/           Module id, conversation types, sheet class names, events
│   ├── conversation-types/  GM-controlled HUD and the unfinished collective type
│   ├── forms/               Creation, participant edit, pull-from-scene, background
│   ├── sheets/              Conversation Entry and Conversation Faction journal sheets
│   ├── sheet-handlers/      GM-controlled sheet behavior
│   ├── sidebar/             Conversation sidebar tab
│   ├── hooks/               Scene, token, chat, settings, and layout hooks
│   ├── helpers/             Handlebars helpers, drag-and-drop, portraits
│   ├── migration/           Migration wizard for older conversation and faction data
│   ├── types/               Conversation, participant, and faction data shapes
│   └── utils/
├── templates/               Handlebars: conversations, forms, sheets, sidebar, banners
├── css/                     main.css plus common, conversation-ui, forms, drag-and-drop, v2
├── font/                    Bundled icon font (font.css)
├── img/                     Portrait silhouette, UI icons, macro icons
├── lang/                    en.json, fr.json
├── packs/
│   └── chud-macro-compendium/   LevelDB macro compendium (system: dnd5e)
└── docs/                    Icon and cover art used by the manifest media fields
```

`js/constants/generic.js` exports `MODULE_NAME` as `conversationhudv14`. Document flags on journals, scenes, and tokens stay under the upstream key `conversation-hud` (for example `flags.conversation-hud.type`). CSS class names, the icon font family, the DOM ids `ui-conversation-hud` and `ui-conversation-controls`, the sheet scopes `conversation-sheet` and `faction-sheet`, and the compendium pack name were left as upstream named them. [FORK_NOTES.md](FORK_NOTES.md) is the full list.

# Current status

**ConversationHUD v14 `14.0.3` is a Foundry v14 fork of upstream ConversationHUD.** It is pinned to Foundry 14 and uses the module id `conversationhudv14` so it can sit beside the original.

What is in place:

- Manifest, title, version, and compatibility metadata target v14. The install URL is the raw manifest on this repository's `main` branch.
- The GM-controlled flow from the upstream v13 rework is the supported way to run a conversation: sidebar tab, portraits, active speaker, save to a journal, scene and token links, factions, and the migration wizard.
- Three v14 breakages found after the fork baseline are fixed in `14.0.1`–`14.0.3`. They are written up in [v14 audit](#v14-audit).
- v13 conversation and faction journals open on this fork without a flag migration. World settings do not transfer.

What is still open:

- A full pass over the runtime for remaining v14 API breakage is not finished. Metadata compatibility is not that pass. See [v14 audit](#v14-audit).
- The Collective conversation type is implemented far enough to appear in the type picker, and the picker leaves it disabled.
- The Monk's Enhanced Journal limitation below is unchanged from upstream.

# v14 audit

[FORK_NOTES.md](FORK_NOTES.md) points here for the current v14 status. The notes describe the fork baseline: manifest metadata is v14-compatible, and the runtime still needs an audit for v14 API breakage. That split is still accurate. The items below are the findings recorded since the fork, plus the data-compatibility rules from those notes.

### Metadata

`module.json` is the v14 surface of the module:

- `id` is `conversationhudv14` (upstream is `conversation-hud`).
- `title` is `ConversationHUD v14`.
- `version` is `14.0.3`.
- `compatibility.minimum`, `compatibility.verified`, and `compatibility.maximum` are `"14"`.
- `url` is `https://github.com/AxiumDND/conversationhudv14`.
- `manifest` is `https://raw.githubusercontent.com/AxiumDND/conversationhudv14/main/module.json`.
- `download` is `https://github.com/AxiumDND/conversationhudv14/releases/download/14.0.3/module.zip`.
- `license` and `readme` are the local paths `LICENSE` and `README.md`.
- The macro pack label is `ConversationHUD v14 Macros`. Its `name` and `path` are still `chud-macro-compendium`, so the bundled LevelDB does not need a re-pack.

### Data compatibility

Foundry does not require a document-flag namespace to match the module id. This fork keeps the upstream flag namespace `conversation-hud` (`flags.conversation-hud.type`, scene conversation fields, token linked-conversation fields, and the same shape on faction pages). A journal created by upstream `conversation-hud` opens here without a data migration.

These were left unchanged for the same reason:

- Sheet registration scopes `conversation-sheet` and `faction-sheet`, and the stored `flags.core.sheetClass` values `conversation-sheet.ConversationSheet` and `faction-sheet.FactionSheet`.
- CSS classes, the icon-font file names, and the DOM ids `ui-conversation-hud` and `ui-conversation-controls`.

Module settings, the socketlib registration (`socketlib.registerModule("conversationhudv14")`), template paths under `modules/conversationhudv14/`, and settings-menu DOM ids use the new module id. After moving a world from upstream to this fork, open **Configure Settings** and set **ConversationHUD v14** again.

If both modules were enabled in one world they would share the `conversation-hud` flag namespace. The stored shape is the same; running both at once is an unusual setup.

The Migration Wizard is the upstream 6.0.0 schema migration (pre-v13 conversation and faction documents). It is separate from the v13-to-v14 flag compatibility above. Back up the world before running it.

### Runtime findings fixed in this fork

| Version | Finding |
|---|---|
| `14.0.1` | Reading pages via `flags.conversationhudv14.*` missed v13 journals and crashed `ConversationSheet` context prep. Document flags were put back on `conversation-hud`. Module id, templates, settings, and sockets stayed on `conversationhudv14`. |
| `14.0.2` | Sidebar templates call the Handlebars helper `(isGm)`. Foundry v13 registered that helper; v14 does not. The helper was missing, so the participant list fell through to the hidden-list branch. `registerIsGmHelper` registers it again as `game.user.isGM`. |
| `14.0.3` | The sidebar tab button uses `aria-controls="conversation"` (the static `tabName`), while the app id was `conversation-sidebar`, and ApplicationV2 in v14 appends rendered apps to `document.body`. The tab never matched an element inside `#sidebar`. The app id is now `conversation`, and `_insertElement` places it in `#sidebar`. Styling still uses the `conversation-sidebar` class. |

### Still needs an audit

The three fixes above are the v14 breakages this fork has confirmed and patched. They are not a complete API review. Anything not in that table — ApplicationV2 part/context hooks, document-sheet config, scene and token config injection, chat hooks, drag-and-drop data, and socketlib — still needs a pass against Foundry v14 before this fork should be treated as fully audited.

Also unchanged, and not v14 regressions:

- Collective conversations can be selected in code paths and templates, and the creation form disables that choice.
- Monk's Enhanced Journal cannot convert an existing note into a conversation entry. See [Known issues](#known-issues).

# Known issues

If you encounter any issues, feel free to report them on [this fork](https://github.com/AxiumDND/conversationhudv14).

- There is a small issue caused by Monk's Enhanced Journal and the way it handles notes. Unlike the regular journal, if you have Monk's Enhanced Journal, you cannot change the type of the note after its creation, which means a regular journal entry cannot be converted to a conversation entry. Since the conversation entry is not in the list of document types provided by Monk's Enhanced Journal, the way to create a conversation entry is to start a conversation and then save it. The saved entry then works as a conversation sheet.

# Credits

ConversationHUD was written by **Saervicus (Cristian Vasile)** and is developed upstream at [CristianVasile23/conversation-hud](https://github.com/CristianVasile23/conversation-hud). This repository is an independent Foundry v14 fork (`conversationhudv14`). It is not a release of the upstream project.

- License: [MIT](LICENSE), Copyright (c) 2023 Cristian Vasile.
- French translation and several portrait and UI contributions are recorded in [CHANGELOG.md](CHANGELOG.md) (MastaGooz, Mystler, and others on the upstream project).
- Setup and cover images in `module.json` are still served from the upstream repository.
