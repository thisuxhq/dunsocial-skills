# DunSocial Skills

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Copyright](https://img.shields.io/badge/©-THISUX%20Private%20Limited-111111.svg)](LICENSE)

Agent skill for the [DunSocial CLI](https://www.npmjs.com/package/dunsocial) (`dun`).

Schedule and publish social posts from Claude Code, Codex, Cursor, and other coding agents. One skill covers X, LinkedIn, Bluesky, Threads, Reddit, Pinterest, Instagram, YouTube Shorts, TikTok, Discord, Slack, and Facebook Pages.

Try asking your agent:

- "Read the changelog and schedule a launch post for X and LinkedIn tomorrow at 9."
- "Why did my last post fail? Fix it and try again."
- "Which posts did best this month? Draft three more like them."

## Install

**skills.sh**

```bash
npx skills add thisuxhq/dunsocial-skills
```

One skill only:

```bash
npx skills add thisuxhq/dunsocial-skills@dunsocial
```

**CLI** (ships with npm)

```bash
npm install -g dunsocial
dun skill install all
```

One agent only:

```bash
dun skill install claude
```

Supported: `claude`, `codex`, `cursor`, `pi`, `opencode`, `agents`, `copilot`, `windsurf`, `goose`, `gemini`, `amp`, `grok`, `continue`, `antigravity`.

`dun skill install` uses the copy inside your installed npm version. This repo can be newer. Start a new agent session after installing.

## Skill

| Name | What it teaches |
|------|-----------------|
| [`dunsocial`](./skills/dunsocial/SKILL.md) | Sign-in, workspaces, starting a plan, accounts, validate, schedule, publish, threads, media, rules for each network, analytics, drafts, memory, voice, exit codes |

Written for `dunsocial` 0.19.0.

## Quick start

```bash
npm install -g dunsocial
dun auth login
dun workspace list
dun accounts list --json
dun posts schedule \
  --text "Shipped from an agent." \
  --accounts <id> \
  --in 1h \
  --json
```

### CI / headless

Create an access token in the app under **AI & tools → Terminal**, then set:

```bash
export DUN_TOKEN=…
export DUN_WORKSPACE_ID=…
```

## What you need

- Node.js 20 or newer
- A DunSocial workspace with a plan or a trial: $24 a month or $230 a year per workspace, unlimited team members, 14-day free trial ([pricing](https://www.dunsocial.com/pricing))
- At least one connected social account

## ChatGPT, Claude, and other chat apps

Those use the hosted MCP server instead of this skill. Add this URL as a custom connector and approve access in the browser:

```text
https://mcp.dunsocial.com/mcp
```

Setup for each app: [Connect your assistant](https://www.dunsocial.com/docs/mcp/connect/connect-your-assistant).

## Links

- [CLI landing](https://dunsocial.com/cli)
- [CLI docs](https://www.dunsocial.com/docs/cli)
- [Product facts and guides](https://github.com/thisuxhq/dunsocial)
- [Product](https://dunsocial.com)
- [Web app](https://app.dunsocial.com)
- [npm package](https://www.npmjs.com/package/dunsocial)
- [skills.sh](https://skills.sh/thisuxhq/dunsocial-skills)
- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)

## License

Copyright © 2026 [THISUX Private Limited](https://github.com/thisuxhq).

Released under the [MIT License](LICENSE). You may use, modify, and distribute
this project for personal and commercial purposes, provided the copyright and
permission notice are retained.
