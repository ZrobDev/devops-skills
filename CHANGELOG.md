# Changelog

All notable changes to this project are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions: [SemVer](https://semver.org/).

## [Unreleased]

### Added
- Lint: rule ids on every finding, and `scripts/lint-exempt.txt` exemptions that fail when stale.

### Fixed
- Lint bypasses: symlinks, `allowed-tools`/`tools` written as a YAML list (indented or not), quoted
  frontmatter keys, a download piped to `/bin/sh`, base64 wrapped over several lines, and tracked
  files inside skipped dirs.
- Validate: multi-line and folded descriptions are measured against the 1024 cap, and an
  unterminated quoted value is reported.
- `CLAUDE.md` is a regular file (`@AGENTS.md`), not a symlink, so the new symlink rule passes.

## [0.1.0] - 2026-11-12

### Added
- Skills: `gha-author`, `ci-triage`, `release`, `deploy-vps`.
- References under `gha-author`: official actions by job, GitHub to AWS OIDC, Free-plan limits and the minutes query, lessons from the classic intro tutorial.
- Repo gates copied from `data-engineering-skills`: content lint, structural validator, break-the-guard tests, skill scanner, and the owner's reusable security gate.
