# Contributing to DunSocial Skills

Thanks for helping improve this package. This repository publishes **agent skills** for the [DunSocial CLI](https://www.npmjs.com/package/dunsocial) (`dun`) — mostly Markdown under `skills/`.

## Ways to contribute

- Fix or clarify instructions in `skills/*/SKILL.md`
- Improve install / quick-start docs in `README.md`
- Raise bugs when a skill steers agents toward wrong CLI flags or flows
- Propose new skill content that stays scoped to the **public** `dun` CLI

## Scope rules

1. **Public CLI only** — skills must match the published `dunsocial` npm package.
2. **No private product internals** — do not reference private source repos, internal monorepo paths, release pipelines, or unpublished APIs.
3. **No secrets** — never commit tokens, PATs, workspace IDs from real accounts, or personal config.
4. **Agent Skills format** — each skill is a folder with a `SKILL.md` that has YAML frontmatter (`name`, `description`).

## Local check

```bash
# List skills the CLI will discover
npx skills add . --list

# Optional: install from this checkout
npx skills add .@dunsocial -g
```

Confirm examples still work against a real DunSocial account when you change command recipes:

```bash
npm install -g dunsocial
dun --help
dun posts --help
```

## Pull requests

1. Keep changes focused (one skill or one docs concern per PR when possible).
2. Update `CHANGELOG.md` for user-facing skill or install changes.
3. Match existing tone: short, command-first, agent-usable.
4. Do not commit `.DS_Store`, editor junk, or local auth files.

## Security

Do not open public issues for sensitive security reports. See [SECURITY.md](SECURITY.md).

## Code of conduct

Participation is governed by our [Code of Conduct](CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contributions are licensed under the same [MIT License](LICENSE) as the project, copyright THISUX Private Limited.
