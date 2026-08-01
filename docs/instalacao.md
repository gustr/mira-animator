# Installation

## Requirements

- **Node.js 18.20.2+**
- An AI coding agent that reads skills. Mira is built for **Claude Code** (loads from `.claude/skills/`) and also works with **OpenCode** (`.opencode/skills/`), **Codex**, **Cursor** and other engines detected by the installer.

## Install

Create (or enter) a folder dedicated to your slides — **never** the project you want to present about — and run:

```bash
cd my-slides-folder
npx mira-animator install
```

The installer:

1. Copies the agents to the skills folder of each engine you select (`.claude/skills/`, `.opencode/skills/`, `.agents/skills/`, ...).
2. Copies the templates to `mira-templates/` (themes, slide blueprints, deck skeletons).
3. Creates the `decks/` folder, where all generated presentations live.
4. Writes `mira.config.json` (configuration and linked sources) and the entry file (`CLAUDE.md` for Claude Code, `AGENTS.md` for OpenCode/Codex).

After it finishes, the folder looks roughly like this:

```
my-slides-folder/
├── .claude/skills/  # or .opencode/skills/  -> the Mira agents
├── mira-templates/        # themes, slides, deck skeletons
├── decks/                 # your generated presentations (starts empty)
├── mira.config.json       # config + linked sources
└── CLAUDE.md / AGENTS.md  # agent entry instructions
```

> **OpenCode:** select the OpenCode engine at install time (or answer `npx mira-animator install` in a folder that has opencode available) and the skills go to `.opencode/skills/`. Invoke skills without the slash (`mira-new`, `mira-fast`). `mira-fast` uses the built-in subagent (`task`) tool for the parallel slide generation.

!!! warning "Install in a dedicated folder"
    Mira is **not** installed inside the project you want to present. It installs into its own working folder and reads from [linked sources](fontes.md). The agents read from sources but write only to `decks/`. Your source projects are never modified.

## Background videos (optional)

Some decks use video backgrounds in their headers. Those files are not bundled in the npm package to keep it small. To download them, run the `/mira-get-videos` skill in Claude — it fetches the background videos into `mira-templates/videos_header/`.

If a deck's header looks empty where a video should be, that is the fix.

## Updating

```bash
npx mira-animator update
```

This refreshes the agents and templates to the latest version.

## Uninstalling

```bash
npx mira-animator uninstall
```

This removes Mira from the current folder.

## Next step

Link the content you want to present about → [Linked sources](fontes.md).
