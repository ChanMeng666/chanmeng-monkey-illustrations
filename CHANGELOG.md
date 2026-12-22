# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `AGENTS.md` (read by any coding agent; `.claude/CLAUDE.md` imports it): the repo's rules and a
  "Cloud sessions" section with setup, env var names and what stays owner-gated.

## [0.1.0] - 2026-11-04

### Added
- Claude Code plugin packaging: `.claude-plugin/plugin.json` and `marketplace.json`. Install with
  `/plugin install chanmeng-monkey-illustrations --marketplace ChanMeng666/chanmeng-monkey-illustrations`. The repo, marketplace, plugin and skill all
  use the name `chanmeng-monkey-illustrations`. The manual `git clone` install still works as before.
- CI runs `claude plugin validate --strict` on the manifests.
- A plugin icon, `.claude-plugin/icon.png`: the Chan Meng monkey on a Caldera palette colour, so catalogs show it instead of a letter.

