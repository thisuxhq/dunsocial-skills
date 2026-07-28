---
name: dunsocial
description: Schedule, publish, and manage DunSocial posts, drafts, media, and memory from the shell via the dun CLI (npm package dunsocial). Use when the user wants to post or schedule to X/LinkedIn/Bluesky/Threads/Reddit/Pinterest/Instagram/YouTube through DunSocial, manage drafts or media uploads, search workspace memory, or wire social publishing into CI/agent workflows.
---

# DunSocial CLI skill

Use the **`dun`** binary from the **`dunsocial`** npm package.

```bash
npm install -g dunsocial
# or
npx dunsocial …
```

Prefer **`--json`** on every command so output is machine-parseable.

Remote hosts (ChatGPT web, Claude web) should keep using DunSocial **MCP**. This CLI is for **local agents, terminals, and CI**.

## Auth + workspace

Set up in this order. Pick **one** auth path, then select a workspace, then verify.

Env vars override `~/.config/dunsocial/config.json`.

### 1. Authenticate (pick one)

**Interactive** — local machine / browser approve at `app.dunsocial.com/cli/authorize`:

```bash
dun auth login
```

**CI / headless** — PAT from app **Settings → CLI** (`dun_pat_…`):

```bash
export DUN_TOKEN="dun_pat_…"
# optional API override:
export DUN_API_URL=https://api.dunsocial.com
```

PAT notes:

- Workspace-bound; missing scope → exit `3` / forbidden
- Cannot manage other tokens, billing, or team
- Prefer PAT over full browser session tokens in CI

### 2. Select workspace

After auth (or together with the PAT in CI):

```bash
# interactive — list then pin current workspace
dun workspace list --json
dun workspace use <id-or-slug> --json

# CI / headless — set once (required with PAT)
export DUN_WORKSPACE_ID="…"
```

### 3. Verify

```bash
dun auth status --json
dun workspace current --json
```

## Discovery order (always)

1. `dun auth status --json`
2. `dun workspace current --json` (or `list` + `use`)
3. `dun accounts list --json` — capture social account **ids**
4. Act (schedule / publish / draft / media / memory)

Do **not** invent account IDs. Do **not** treat `drafts create` as a successful publish.

## Schedule a post

```bash
dun posts schedule \
  --text "Shipped from the DunSocial CLI." \
  --accounts acc_x,acc_li \
  --in 1h \
  --json
```

Absolute time: `--at 2026-06-01T09:00:00Z`.

## Publish now

```bash
dun posts publish --text "Hello from dun" --accounts acc_x --json
```

## Upload media then post

```bash
dun media upload ./shot.png --alt "Product screenshot" --json
dun posts schedule --text "…" --accounts acc_x --media <assetId> --in 30m --json
```

## Drafts / memory / threads

```bash
dun drafts create --text "WIP" --platforms x,linkedin --json
dun memory collections list --json
dun memory save --collection <id> --text "…" --json
dun memory search --prompt "…" --collections <id> --json

# thread.json: [ {"content":"1"}, {"content":"2"} ]
dun posts schedule-thread --account acc_x --file ./thread.json --in 2h --json
```

## Destructive ops

Require `--yes` (or `CI=1`) for `delete`.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | ok |
| 1 | usage |
| 2 | auth |
| 3 | forbidden / missing scope |
| 4 | validation |
| 5 | not found |
| 6 | rate limited |
| 7 | network |

Failure JSON:

```json
{ "ok": false, "error": { "code": "validation", "message": "…", "details": null } }
```

## Pitfalls

- Need workspace: `workspace use` or `--workspace` / `DUN_WORKSPACE_ID`
- `--accounts` = DunSocial social account **ids**, not handles
- Upload local files with `media upload` before attaching
- Platform-specific options via `--meta '{"reddit":{…}}'` when needed
- MCP OAuth and CLI tokens are different systems

## Help

```bash
dun --help
dun posts --help
```
