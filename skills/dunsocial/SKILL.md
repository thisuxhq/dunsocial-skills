---
name: dunsocial
description: Schedule, publish, and manage DunSocial posts, drafts, media, analytics, memory, and AI voice from the shell via the dun CLI (npm package dunsocial). Use when the user wants to post or schedule to X/LinkedIn/Bluesky/Threads/Reddit/Pinterest/Instagram/YouTube Shorts/TikTok/Discord/Slack/Facebook Pages through DunSocial, manage drafts or media uploads, check how posts performed, search workspace memory, start a DunSocial plan, or wire social publishing into CI/agent workflows.
---

# DunSocial CLI

Use the `dun` binary from the npm package `dunsocial` (Node.js 20+). This skill matches version `0.19.0`.

```bash
npm install -g dunsocial
```

Without a global install, or in CI:

```bash
npx --yes dunsocial@latest --help
```

Rules that always apply:

- Pass `--json` on every command so output is machine-parseable.
- Never invent account, media, board, channel, or flair ids. List them first.
- `drafts create` saves a draft. It is not a publish.
- Before you publish or schedule, tell the user which workspace and accounts it goes to, and get their OK on the text and time.

Remote chat hosts (ChatGPT web, Claude web) should use the DunSocial **MCP** server at `https://mcp.dunsocial.com/mcp` instead. This CLI is for local agents, terminals, and CI.

## Setup

Always: authenticate → select workspace → list accounts → act.

### Interactive auth

Opens a browser so the user can approve this machine. Add `--no-browser` to print the link instead:

```bash
dun auth login
```

### Headless auth (CI)

Create an access token in the app under **AI & tools → Terminal** (`dun_pat_…`, shown once), then:

```bash
export DUN_TOKEN="dun_pat_…"
export DUN_WORKSPACE_ID="…"
```

Token rules:

- Bound to one workspace. A missing scope or the wrong workspace gives exit `3`.
- Cannot manage other tokens, team, or an existing plan. It can start a plan with the `workspace:write` scope.
- Env vars override `~/.config/dunsocial/config.json`.

### Discovery order

```bash
dun auth status --json
dun workspace list --json
dun workspace use <id-or-slug> --json
dun accounts list --json
```

Skip `workspace use` when `DUN_WORKSPACE_ID` is set. To run one command in another workspace, add `--workspace <id>`.

Read from the results:

- `workspace list`: if `hasAccess` is `false`, the workspace has no active plan. Offer to start one (see below). Posts, drafts, media, and memory return exit `8` until it is on, so do not retry.
- `accounts list`: use `id`, not the handle. If an account needs reconnecting, ask the user to do it in the app under **Accounts**.

## Start a plan

Only when the workspace has no plan, or the user asks for one:

1. Ask the user: monthly or yearly? Do not choose for them.
2. Get the checkout link. This never charges anyone:

```bash
dun subscribe --yearly --json
```

3. Show them `message` (the price and free trial) and `checkoutUrl`. They pay on that page.
4. Pay for them only if they ask you to and say yes to that exact price.
5. Wait until the plan is on. The link is on stderr while it waits:

```bash
dun subscribe --yearly --wait --json
```

Use `--monthly` for monthly billing. `status: "active"` means there is already a plan. Exit `8` with "payment failed" means the card needs fixing at `billingUrl`. Only owners and admins can start a plan.

## Validate, then schedule or publish

Check a post first. Nothing is written:

```bash
dun posts validate --text "Shipped today." --accounts acc_x,acc_li --json
```

Schedule with a relative time (`30m`, `2h`, `1d`) or an exact one, not both:

```bash
dun posts schedule --text "Shipped today." --accounts acc_x,acc_li --in 1h --json
```

```bash
dun posts schedule --text "Shipped today." --accounts acc_x --at 2027-01-15T09:00:00Z --json
```

Publish now:

```bash
dun posts publish --text "Hello from dun" --accounts acc_x --wait --json
```

Without `--wait`, `publish` returns `status: scheduled`, which means queued. With `--wait` it returns once each post is `published` or `failed`. The default limit is 120 seconds; change it with `--wait-timeout 180`. If it times out, check `dun posts get <id> --json` instead of publishing again.

## Media

Upload first, then attach the returned asset id:

```bash
dun media upload ./shot.png --alt "Product screenshot" --json
```

```bash
dun posts schedule --text "…" --accounts acc_x --media <assetId> --in 30m --json
```

Change alt text later:

```bash
dun media alt <assetId> --text "Product screenshot, dark mode" --json
```

Upload limits: images 8 MB (JPEG, PNG, GIF, WebP), video 16 GB (MP4, MOV, WebM). Each network can be stricter.

## Platform rules

| Platform | What it needs |
|----------|---------------|
| X | Text, up to 4 images, or one video. Threads have their own commands |
| LinkedIn profile or Page | Text, with up to 20 images or exactly one MP4/MOV. Never mix |
| Bluesky | Text up to 300 characters, up to 4 images. No video |
| Threads | Text up to 500 characters, images or video |
| YouTube | Shorts only: one vertical or square video, 3 minutes or less |
| Facebook Page | Text, one link, or photos. No video |
| Instagram | `dun instagram`, media required |
| TikTok | `dun tiktok`, one video |
| Reddit, Pinterest, Discord, Slack | `--meta` JSON, see below |

Instagram, Threads, LinkedIn Pages, TikTok, and Facebook Pages are in beta. The user asks for access in the app before connecting them.

### Instagram

`--format` is required: `feed_image`, `carousel`, `reel`, or `story`.

```bash
dun instagram schedule --account acc_ig --format reel --media <assetId> --caption "Launch day" --in 2h --json
```

Optional: `--alt`, `--collaborators a,b`, `--cover <assetId>`, `--thumb-offset <ms>`, `--audio-name "…"`, `--no-feed`.

### TikTok

`--privacy` is required: `public`, `friends`, `followers`, or `private`. Ask the user; do not choose for them.

```bash
dun tiktok publish --account acc_tt --media <videoAssetId> --privacy private --title "Behind the scenes" --wait --json
```

Optional: `--no-comments`, `--no-duet`, `--no-stitch`, `--cover-ms <n>`. If the video promotes the user's own brand add `--your-brand`; for a paid partnership add `--branded-content`, which cannot be private. While TikTok reviews the DunSocial app, posts may be limited to private.

### Reddit

Look up the rules and flairs first. Many subreddits require a flair id:

```bash
dun reddit requirements <subreddit> --json
dun reddit flairs <subreddit> --json
```

```bash
dun posts publish \
  --accounts acc_reddit \
  --media <assetId> \
  --meta '{"reddit":{"subreddit":"example","kind":"video","title":"Your title","flairId":"<id>"}}' \
  --wait --json
```

| Field | Notes |
|-------|-------|
| `subreddit` | Required, without `r/` |
| `kind` | Required: `self`, `link`, `image`, or `video` |
| `title` | Required, up to 300 characters |
| `flairId` | Required when the subreddit requires flair |
| `flairText` | Only when that flair has `textEditable: true`, and only with `flairId` |
| `body`, `url`, `nsfw`, `spoiler` | Optional. `url` is for `link` posts |

### Pinterest

One image and a real board id:

```bash
dun pinterest boards --json
```

```bash
dun posts publish \
  --accounts acc_pin \
  --text "Spring lookbook" \
  --media <assetId> \
  --meta '{"pinterest":{"boardId":"<id>","title":"Spring lookbook","description":"Six new pieces"}}' \
  --wait --json
```

No board yet: `dun pinterest create-board --name "Landing pages" --json` (public unless you add `--private`).

### Discord and Slack

Both need a channel id:

```bash
dun discord channels --json
dun slack channels --json
```

```bash
dun posts publish --accounts acc_discord --text "v2 is out" --meta '{"discord":{"channelId":"<id>"}}' --wait --json
```

```bash
dun posts publish --accounts acc_slack --text "v2 is out" --meta '{"slack":{"channelId":"<id>"}}' --wait --json
```

Text limits: Discord 2,000 characters, Slack 4,000. Up to 10 attachments each.

## X threads

2 to 25 posts, one X account. File shape: `[{"content":"1"},{"content":"2"}]`

```bash
dun posts schedule-thread --account acc_x --file ./thread.json --in 2h --json
```

```bash
dun posts publish-thread --account acc_x --file ./thread.json --json
```

X has a monthly posting cap. Check it before a big batch with `dun posts x-cap --json`.

## Manage posts

```bash
dun posts list --status scheduled --sort scheduled_asc --json
dun posts list --status failed --json
dun posts get <id> --json
dun posts update <id> --text "Fixed a typo" --json
dun posts reschedule <id> --in 3h --json
dun posts cancel <id> --json
dun posts delete <id> --yes --json
```

`update` keeps the time. `reschedule` keeps the text and media, and also retries a failed post at a new time. A failed post includes its `error`: fix the cause before you retry.

## Analytics

Followers, totals, and the top 10 posts per account:

```bash
dun analytics --days 30 --json
```

Not every network shares its numbers. When `support.supported` is `false`, report the reason, not zeros.

## Drafts

```bash
dun drafts create --text "WIP" --platforms x,linkedin --json
dun drafts list --json
dun drafts update <id> --text "Better hook" --json
```

`list --team` shows every member's drafts. Only the author can change one.

## Memory and voice

Memory holds facts to write from. Search it before drafting copy:

```bash
dun memory collections list --json
dun memory search --prompt "pricing" --collections <id> --json
dun memory save --collection <id> --text "We launch on Fridays." --json
```

Voice is how the workspace sounds. Read it before drafting:

```bash
dun personalization get --json
```

`set` replaces the voice for everyone in the workspace. Do it only when the user asks. It needs an owner or admin and the `workspace:write` scope:

```bash
dun personalization set --file ./voice.md --json
```

## Destructive commands

`delete` needs `--yes`. `CI=1` skips that check, so confirm with the user first.

## Exit codes

| Code | Meaning | What to do |
|------|---------|------------|
| 0 | OK | |
| 1 | Usage | Read `dun <command> --help` |
| 2 | Auth | Sign in again or replace the token |
| 3 | Forbidden | Missing scope, wrong workspace, or role |
| 4 | Validation | Fix what `message` says |
| 5 | Not found | List again and use a real id |
| 6 | Rate limited | Wait, then retry |
| 7 | Network | Retry |
| 8 | Payment required | Offer to start a plan, or give the user `billingUrl`. Do not retry |

Success and failure use the same envelope:

```json
{ "ok": true, "data": {} }
```

```json
{ "ok": false, "error": { "code": "validation", "message": "…", "details": null } }
```

Results go to stdout. Progress and debug lines go to stderr.

## Help

The installed version is the authority for flags:

```bash
dun --help
dun posts --help
```
