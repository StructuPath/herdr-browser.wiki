# 🌐 Browser (`structupath.browser`)

> **The canonical, maintained guide is [herdr.structupath.ai/docs/browser](https://herdr.structupath.ai/docs/browser/).** This page is a short summary; if anything here disagrees with the guide or the repo [README](https://github.com/StructuPath/herdr-browser#readme), they win.

**A browser you can see and drive inside a Herdr pane.** Launch Chrome/Chromium in the pane, attach to an existing automation browser, or share a coding agent's [agent-browser](https://github.com/vercel-labs/agent-browser) session. agent-browser is only required for shared sessions, recording, and the standalone QA runner.

Current release: **0.8.0** · Requires Herdr `>=0.7.0` and Node.js `>=20` (Node 22+ for local launch, CDP attach, and streaming) · Repo: [StructuPath/herdr-browser](https://github.com/StructuPath/herdr-browser)

## Choose a connection

| Goal | How | Needs |
|---|---|---|
| Browse without an agent | Press `l` to launch local Chromium | Node 22+, installed Chrome/Chromium |
| Watch an existing automation run | Press `a` to attach to its CDP endpoint | Node 22+, an accessible debugging endpoint |
| Share a coding agent's browser | Use the agent-browser session shown in the pane header | agent-browser with its engine installed |
| A separate terminal browser | The **Browse** action | Carbonyl |

## Actions

| Action | What |
|---|---|
| `open` | Open the viewer; a URL-less open stays idle until a session exists or you launch/attach |
| `close` | Close browser panes and end the workspace session |
| `browse` | Open a separate interactive Carbonyl browser |
| `record-start` / `record-stop` | Record the workspace agent-browser session (agent-browser sessions only) |

## Viewer keys

`u` address prompt · click to interact · `i` enter or paste text · `t` tab picker (attach/launch modes) · `o` stop forwarding pane input (watch only) · `b` / `f` back/forward · `r` reload · `q` close the viewer.

**Repeatable QA:** a standalone runner executes a saved desktop/mobile scenario against a committed project, producing a `result.json` that Swarm's PR handoff can import as evidence. See the guide.

**Troubleshooting:** action failures are in `herdr plugin log list --plugin structupath.browser`. For "no Chromium found", attach failures, text-only rendering, and a closed tab, see the [guide](https://herdr.structupath.ai/docs/browser/).
