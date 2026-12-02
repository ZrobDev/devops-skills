# Changelog

All notable changes to this project are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions: [SemVer](https://semver.org/).

## [Unreleased]

### Added
- Lint: rule ids on every finding, and `scripts/lint-exempt.txt` exemptions that fail when stale.

### Fixed
- Lint bypasses: symlinks, `allowed-tools`/`tools` written as a YAML list (indented or not), quoted
  frontmatter keys, a download piped to `/bin/sh`, base64 wrapped over several lines, and tracked
  files inside skipped dirs.
- Lint: `Bash(:*)` and `Bash(**)` count as wildcards, and frontmatter with a BOM, CRLF line
  endings or a closing `---` at end of file is read; a block that never closes is a finding.
- Lint and validate: a column-0 `#` comment no longer ends the key above it, a duplicate
  frontmatter key is a finding, and an empty frontmatter block is valid.
- Lint reports a stale exemption only when it checks its own tree, not a fork's.
- Lint finds Bash grants by search, so a `)` in a comment after `allowed-tools: Bash` (indented
  line or inline) no longer hides it, and comment-only lines are skipped at any indent.
- Lint reads the URL allowlist and exemptions from its own checkout, so main's lint run on a
  fork PR's tree applies main's lists, not the PR's.
- Validate: multi-line and folded descriptions are measured against the 1024 cap, and an
  unterminated quoted value is reported.
- `CLAUDE.md` is a regular file (`@AGENTS.md`), not a symlink, so the new symlink rule passes.

## [0.1.0] - 2026-11-12

### Added
- Skills: `gha-author`, `ci-triage`, `release`, `deploy-vps`.
- References under `gha-author`: official actions by job, GitHub to AWS OIDC, Free-plan limits and the minutes query, lessons from the classic intro tutorial.
- Repo gates copied from `data-engineering-skills`: content lint, structural validator, break-the-guard tests, skill scanner, and the owner's reusable security gate.
