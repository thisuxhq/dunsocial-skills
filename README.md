# DunSocial Skills

Agent skill for the **[DunSocial CLI](https://www.npmjs.com/package/dunsocial)** (`dun`) — schedule and publish social posts from coding agents (Claude Code, Codex, Cursor, Pi, OpenCode, and more).

**Product:** [dunsocial.com](https://dunsocial.com) · **CLI:** [dunsocial.com/cli](https://dunsocial.com/cli) · **App:** [app.dunsocial.com](https://app.dunsocial.com)

## Install

### Via skills.sh (recommended for agents)

```bash
npx skills add thisuxhq/dunsocial-skills
# or one skill only:
npx skills add thisuxhq/dunsocial-skills@dunsocial
```

### Via the DunSocial CLI (already ships with npm)

```bash
npm install -g dunsocial
dun skill install all          # Claude, Codex, Cursor, Pi, OpenCode, …
# or one agent:
dun skill install claude
```

## What’s inside

| Skill | Description |
|-------|-------------|
| [`dunsocial`](./skills/dunsocial/SKILL.md) | Auth, workspaces, accounts, schedule/publish, media, drafts, memory, exit codes |

## Quick start after install

```bash
npm install -g dunsocial   # if you don't have `dun` yet
dun auth login
dun workspace list
dun accounts list --json
dun posts schedule --text "Shipped from an agent." --accounts <id> --in 1h --json
```

CI / headless: set `DUN_TOKEN` + `DUN_WORKSPACE_ID` (Settings → CLI in the app).

## Links

- CLI landing: [dunsocial.com/cli](https://dunsocial.com/cli)
- [skills.sh](https://skills.sh/thisuxhq/dunsocial-skills)
- npm: [`dunsocial`](https://www.npmjs.com/package/dunsocial)
- Web app: [app.dunsocial.com](https://app.dunsocial.com)

## License

MIT © DunSocial / THISUX
