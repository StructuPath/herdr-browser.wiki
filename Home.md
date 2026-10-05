# StructuPath Herdr Plugins

Four plugins for [Herdr](https://herdr.dev), the terminal agent multiplexer — built and maintained by [StructuPath](https://github.com/StructuPath). They are public on GitHub. Each plugin has its own minimum and tested Herdr versions; see the **canonical guide at [herdr.structupath.ai](https://herdr.structupath.ai)** for the current, pinned details.

| Plugin | ID | Repo | Purpose |
|---|---|---|---|
| [Browser](Browser) | `structupath.browser` | [herdr-browser](https://github.com/StructuPath/herdr-browser) | A live, drivable web browser inside a Herdr pane |
| [Guard](Guard) | `structupath.guard` | [herdr-guard](https://github.com/StructuPath/herdr-guard) | Cross-agent command policy: audit, alert, interrupt |
| [Swarm](Swarm) | `structupath.swarm` | [herdr-swarm](https://github.com/StructuPath/herdr-swarm) | Try one task several ways in parallel (worktree per agent), compare, and land the winner |
| [Conductor](Conductor) | `structupath.conductor` | [herdr-conductor](https://github.com/StructuPath/herdr-conductor) | Orchestrate a *role-differentiated* feature team as visible agent panes |

**Swarm vs Conductor:** Swarm fans out agents into its own git worktrees and you keep the best result. Conductor runs a *team of different roles* (builder, validator, reviewer…), each a real attachable pane, driven by an orchestrating agent.

The plugins can be installed together, but they do **not** form one automatic runtime pipeline: Conductor creates and reconciles its own worktrees and does not delegate to Swarm, and each plugin runs independently.

## Install

```bash
herdr plugin install StructuPath/herdr-browser
herdr plugin install StructuPath/herdr-guard
herdr plugin install StructuPath/herdr-swarm
herdr plugin install StructuPath/herdr-conductor
```

For development, clone a repo and `herdr plugin link .` — disk edits stay live.

## Health checks (all four)

```bash
herdr plugin list          # installed + enabled? shows source path
herdr plugin action list   # proves the action scripts actually registered
herdr plugin log list      # per-command logs: exit codes / stderr from failed actions
herdr status server        # is the herdr server up
```

`enabled` in `plugin list` means the manifest parsed; `action list` means the scripts are wired in. Both green = healthy. A plugin pane shows a **label** in `herdr pane list` (plain terminals show none) — that's the tell it's plugin-owned and rendering.

Invoke any action manually:

```bash
herdr plugin action invoke <action_id> --plugin <plugin_id>
```

> Exception: `swarm fanout` can **not** be action-invoked — panes spawned by the herdr server don't inherit the caller's environment. Use the TUI menu, or run the fan-out pane script directly (see [Swarm](Swarm)).

## Common ground

- **Config:** `~/.config/herdr/` (`config.toml`; `plugins.json` is the package registry).
- **Keybindings:** Herdr plugins cannot ship default keybindings — add your own `[[keys.command]]` entries in `config.toml` (examples on each plugin page).
- **Docs:** the canonical guide is [herdr.structupath.ai](https://herdr.structupath.ai), and each repo's `README.md` is the detailed reference. These wiki pages are short summaries and may lag behind.
- **License:** MIT © StructuPath, all four.
