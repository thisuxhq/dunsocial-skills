# DunSocial Skills

Agent skill for the [DunSocial CLI](https://www.npmjs.com/package/dunsocial) (`dun`).

Schedule and publish social posts from coding agents — Claude Code, Codex, Cursor, Pi, OpenCode, and more.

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

## Skill

| Name | What it teaches |
|------|-----------------|
| [`dunsocial`](./skills/dunsocial/SKILL.md) | Auth, workspaces, accounts, schedule, publish, media, drafts, memory, exit codes |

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

In the app: **Settings → CLI**

Set:

```bash
export DUN_TOKEN=…
export DUN_WORKSPACE_ID=…
```

## Links

- [CLI landing](https://dunsocial.com/cli)
- [Product](https://dunsocial.com)
- [Web app](https://app.dunsocial.com)
- [npm package](https://www.npmjs.com/package/dunsocial)
- [skills.sh](https://skills.sh/thisuxhq/dunsocial-skills)

## License

MIT © DunSocial / THISUX
