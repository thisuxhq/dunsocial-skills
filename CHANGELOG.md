# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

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
