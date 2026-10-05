# 🛡️ Guard (`structupath.guard`)

> **The canonical, maintained guide is [herdr.structupath.ai/docs/guard](https://herdr.structupath.ai/docs/guard/).** This page is a short summary; if anything here disagrees with the guide or the repo [README](https://github.com/StructuPath/herdr-guard#readme), they win.

**Text-policy layer for Herdr.** Guard has two paths:
- an advisory **pane watcher** that audits, alerts, and attempts interrupts;
- an optional **harness reporter** that evaluates reported Bash commands before they run.

**Neither is a sandbox or a security boundary.** An agent running as the same user can disable the plugin or act outside the terminal text Guard observes.

Current release: **0.2.0** · Requires Herdr `>=0.7.5`, Node.js `>=20.10`, Python `>=3.11`, Bash · Repo: [StructuPath/herdr-guard](https://github.com/StructuPath/herdr-guard)

## Actions

| Action | What |
|---|---|
| `open` | Open the policy/activity dashboard |
| `pause` / `resume` | Pause policy actions for 15 minutes while still auditing / resume immediately |
| `test` | Dry-run text against the active policy without executing it |
| `reset-rules` | Back up and reseed the default rules |

Installing Guard does not configure a harness hook; set that up separately (see the guide).

## What it can and can't see

| Pane | Guard sees | Interrupt guarantee |
|---|---|---|
| Interactive zsh/bash | Typed, unsubmitted input | Best-effort `ctrl+c` request; prevention unknown |
| Raw/no-echo shell | No typed input | None; `stty -echo` can be alerted |
| Agent apps (Pi/Claude/Codex) | Rendered terminal text only | Usually none; native harness controls remain authoritative |
| Logs/builds | Printed output | None unless the pane is classified as a shell |
| Herdr popups | Nothing | Blind spot |

Guard records an interrupt request as accepted or failed; neither proves the command was prevented. This is text matching, not intent analysis. Use native agent hooks, sandboxing, and operating-system controls for authoritative enforcement.

## Policy

Rules live at `$HERDR_PLUGIN_CONFIG_DIR/rules.json` (severity `audit` / `alert` / `interrupt`; `regex` or `substring` matching). A workspace may add substring rules in `.herdr-guard.json`, capped at `alert`. Repository-controlled regex and interrupt rules are rejected, and workspace rules can't lower global ones unless you explicitly enable `allow_project_override`. Review the defaults before enabling interrupt rules.

See the [guide](https://herdr.structupath.ai/docs/guard/) for the harness reporter, setup checks, and the full contract.
