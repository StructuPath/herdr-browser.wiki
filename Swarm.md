# 🐝 Swarm (`structupath.swarm`)

> **The canonical, maintained guide is [herdr.structupath.ai/docs/swarm](https://herdr.structupath.ai/docs/swarm/).** This page is a short summary; if anything here disagrees with the guide or the repo [README](https://github.com/StructuPath/herdr-swarm#readme), they win.

**Mental model:** try one coding task several ways in parallel, then keep the best. Each agent works in its own git worktree and branch, forked from a recorded base SHA. Agents commit locally and never push; you choose what merges.

Current release: **0.5.0** · Requires Herdr `>=0.7.4` (the conflict resolver and in-agent slot variables need `0.7.5+`) · Repo: [StructuPath/herdr-swarm](https://github.com/StructuPath/herdr-swarm)

## The flow

| Step | What happens |
|---|---|
| **Fan out** | One task, or a different task per slot, into N worktrees. Each slot gets cloned dependencies and its own ports. Fan-out warns when two slots' tasks name the same files. |
| **Status** | Per-slot committed/uncommitted counts and elapsed time; slots are marked `finished` when the agent is done. |
| **Check** | Your `validate.sh` runs against each slot's exact commit. |
| **Compare** | A ranked table of the slots and a diff of any two. |
| **Land** | Merge the winner at the exact commit you compared; the other finished slots are skipped, and every branch is kept. |
| **Resolve** | A conflicting merge can go to a resolver agent. You review its result before anything lands. |
| **Clean up** | Abort keeps branches; prune is a dry run unless explicitly confirmed. |

Five actions: `structupath.swarm.fanout`, `.status`, `.harvest`, `.abort`, `.prune`. Fan-out cannot be action-invoked with environment overrides; scripted runs call the pane script directly (see the guide).

**Install:** `herdr plugin install StructuPath/herdr-swarm`

Nothing merges without your explicit selection or confirmation. For keys, scripting, the GitHub PR handoff, and the safety model, use the [guide](https://herdr.structupath.ai/docs/swarm/).
