# Working on chanmeng-monkey-illustrations

Instructions for any coding agent in this repo. Claude Code reads it through the
`@../AGENTS.md` import in `.claude/CLAUDE.md`; a root `CLAUDE.md` fails
`claude plugin validate --strict`.

The skill is the inner folder `chanmeng-monkey-illustrations/`. To make or edit an
illustration, read its [SKILL.md](chanmeng-monkey-illustrations/SKILL.md) and follow it; no
install into a skills folder is needed. [README.md](README.md) is the public page.

## Rules

- **Never generate the monkey without the reference image** (`assets/monkey/monkey-reference.png`);
  the head is the logo, not a description. `tools/render-reference.cjs` rebuilds that PNG when the
  logo changes.
- Changes go through a pull request; Conventional Commits; a line under `## [Unreleased]` in
  `CHANGELOG.md`. A release bumps `.claude-plugin/plugin.json`'s `version` and is the owner's
  call. CI runs `claude plugin validate --strict` on both manifests.

## Cloud sessions

- **Attach with it:** nothing for the skill itself. The repo whose article or post is being
  illustrated, when the images go there.
- **Setup:** `python3 -m pip install -r chanmeng-monkey-illustrations/requirements.txt` (on
  Ubuntu 24.04 add `--break-system-packages`, or use a venv). Rebuilding the reference PNG also
  needs `sharp`: `npm i --no-save --prefix /tmp/sharp sharp`, then pass
  `/tmp/sharp/node_modules/sharp` to `tools/render-reference.cjs`.
- **Env var names:** `OPENAI_API_KEY` (required to generate); optional `OPENAI_BASE_URL`,
  `OPENAI_IMAGE_MODEL`, `OPENAI_IMAGE_SIZE`, `OPENAI_IMAGE_QUALITY`. Set them in the session's
  environment settings, never in a committed file.
- **Owner-gated:** every generation is a paid image-model call: generate only what the owner
  asked for in this session (a shot list is free). Releases too.
- **From another repo's session:** install the plugin
  (`/plugin marketplace add ChanMeng666/chanmeng-monkey-illustrations`, then
  `/plugin install chanmeng-monkey-illustrations@chanmeng-monkey-illustrations`), or clone this
  repo next to that one and read the inner `SKILL.md`; `chanmeng-linkedin-post` finds such a clone
  at `../chanmeng-monkey-illustrations`.
