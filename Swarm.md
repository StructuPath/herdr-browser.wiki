# 🐝 Swarm (`structupath.swarm`)

**Mental model:** "Try this task N different ways in parallel, then keep the best." Each agent works in its **own git worktree + branch** off a recorded base SHA, so agents never collide and `main` stays clean until *you* merge. Agents commit locally and never push — you are the merge gate.

Repo: [StructuPath/herdr-swarm](https://github.com/StructuPath/herdr-swarm) · Full reference: the repo [README](https://github.com/StructuPath/herdr-swarm#readme)

## The 5 actions, in order

| # | Action | You do | It does |
|---|---|---|---|
| 1 | **Fan out** | how many agents (N), preset per slot, the task | N worktrees + `swarm/<run>/<slot>` branches, task → `.swarm-task.md`, launches agents, opens Status |
| 2 | **Status** | watch; `1`–`9` jump into a slot, `q` quit | per-slot state + **committed/uncommitted counts** vs the fork point |
| 3 | **Harvest** | review + merge, one slot at a time | merges good slots back `--no-ff`; removes worktree after (branch kept) |
| 4 | **Prune** | confirm via env flags | deletes fully-merged `swarm/*` branches (dry-run lists first) |
| — | **Abort** | bail anytime | stops agents, removes clean worktrees, **keeps branches** |

**Everyday flow:** TUI menu → **Fan out** (answer prompts) → **Status** (watch) → **Harvest** (keep winners) → **Prune** (tidy).

## Harvest keys (per slot)

- `1`–`9` select slot · `r` re-preview · `q` quit
- Clean slot → merged automatically (base drift-checked before every merge)
- Dirty slot → `w` commit WIP · `s` skip · `d` discard (typed confirm, snapshot ref saved first)
- Conflict → `s` shell into merge tree · `a` abort merge · `b` back out

## Prune is gated on purpose (destructive)

```bash
HERDR_SWARM_PRUNE_CONFIRM=yes         # delete listed merged swarm/* branches
HERDR_SWARM_PRUNE_ACK_REVERTED=yes    # also needed for merged-then-reverted
HERDR_SWARM_PRUNE_BACKUPS=yes         # delete discard-snapshot backup refs
```

Prune uses safe `git branch -d` semantics (never force), refuses branches still checked out in a worktree, and never touches snapshots belonging to the active run.

## Scripted / headless fan-out

`fanout` can **not** be action-invoked — panes spawned by the herdr server don't inherit the caller's environment. Call the pane script directly with env overrides:

```bash
HERDR_SWARM_SLOTS=3 \
HERDR_SWARM_PRESETS=claude,claude,codex \   # one name = applies to all slots
HERDR_SWARM_TASK_FILE=/path/brief.md \
HERDR_SWARM_DETRITUS=rename \               # delete | rename | abort (leftover branches)
HERDR_WORKSPACE_ID=<repo workspace id> \
  bash "$(herdr plugin list --json | jq -r '.plugins[]|select(.id=="structupath.swarm").root')/scripts/fanout-pane.sh"
```

Harvest (`scripts/harvest-step.sh`), abort, and prune are also zero-TTY scriptable — an agent can drive the whole plugin. Presets live in `presets.conf` (`name|kind|args`); defaults are `claude` and `codex`.

## Three things to remember

1. **Isolation is the point** — own worktree + branch each; `main` untouched until harvest.
2. **You are the merge gate** — agents commit locally, never push; you decide what lands.
3. **Cleanup is layered + safe** — abort keeps branches, prune won't force-delete, discards snapshot first.

## Sharp edges

- **Fresh worktrees lack your env** — `.env`, `node_modules`, build caches are absent; the most likely cause of "all my agents failed instantly." Drop a `setup.sh` in the plugin config dir to prep each worktree automatically.
- **Squash merges are invisible** — a slot you squash-merged yourself still shows as pending; skip it by hand.
- **Closing the parent repo workspace kills swarm agents silently** — committed work survives and stays harvestable.
- **0.7.5 cosmetic quirk** — a finished slot shows `working` in Status until you open Harvest; committed work is harvestable regardless.
