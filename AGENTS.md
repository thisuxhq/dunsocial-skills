# AGENTS.md

The public agent skill for the DunSocial CLI (`dun`, npm `dunsocial`). The skill is one file: `skills/dunsocial/SKILL.md`. The rest is docs about it. `CLAUDE.md` is a symlink to this file.

## Start

Nothing to install, build or deploy. There is no dev or staging copy: what is on `main` is what people get from `npx skills add thisuxhq/dunsocial-skills`.

## Rules

- **This repo is public.** No secrets, private repo paths, internal addresses, test environments or unreleased features. Not in commits or pull requests either.
- **Match the CLI on npm**, not newer code. The version the skill was written for is in `README.md`; change both together.
- List supported networks plainly. Don't label any of them "beta" or "on request".
- Every command in the skill must exist. Keep it short and command first.
- Add a line to `CHANGELOG.md` when the skill or the install steps change.

## Check your change

```bash
bunx skills add . --list          # the skill is still found
bunx dunsocial@latest --help      # commands and flags match, also `posts --help` and so on
```

Don't publish a real post to test a command. Use `dun posts validate`, which sends nothing.

Product facts (prices, networks, limits) live in [thisuxhq/dunsocial](https://github.com/thisuxhq/dunsocial). If a fact changes, update it there too. More for contributors: [CONTRIBUTING.md](CONTRIBUTING.md).
