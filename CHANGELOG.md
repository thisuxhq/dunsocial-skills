# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Platform rules list every supported network the same way
- TikTok videos can be public; the private-only note is gone

## [1.2.0] — 2026-12-27

Matches `dunsocial` 0.19.0 on npm.

### Added

- Start a plan with `dun subscribe`: ask monthly or yearly, share the checkout link, never pay without a clear yes

## [1.1.0] — 2026-12-27

Matches `dunsocial` 0.18.0 on npm.

### Added

- TikTok, Discord, Slack, and Facebook Pages
- `dun instagram` and `dun tiktok` commands
- Reddit rules and flair lookup, Pinterest boards, Discord and Slack channels
- `posts validate`, `posts update`, `posts publish --wait`, and post list filters
- Analytics, alt text editing, and workspace voice
- Exit code `8` (payment required) and what to do for each exit code
- README: example prompts, supported agents, requirements, pricing, and the MCP URL for chat apps

### Changed

- Access tokens are now created under **AI & tools → Terminal** (was **Settings → CLI**)
- Agents confirm the workspace, accounts, text, and time before posting
- Auth + workspace section hierarchy: authenticate → select workspace → verify (no flat mixed block)
- Rewrite skill Markdown so skills.sh no longer promotes bash `#` comments into giant headings

## [1.0.0] — 2026-07-28

### Added

- Public `dunsocial` agent skill (`skills/dunsocial/SKILL.md`) for skills.sh / `npx skills add`
- Install paths via skills.sh and `dun skill install`
- MIT License (copyright THISUX Private Limited)
- Community health files: contributing guide, code of conduct, security policy, issue/PR templates, citation metadata

[Unreleased]: https://github.com/thisuxhq/dunsocial-skills/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/thisuxhq/dunsocial-skills/releases/tag/v1.0.0
