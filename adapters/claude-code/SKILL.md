---
name: update-deps
description: Update one or more projects' dependencies to the latest versions (including major), auto-run test + build, adapt code to breaking changes, and commit + push only the projects that stay green. Use when the user asks to update/bump dependencies across one or several repos, mentions "/update-deps", "更新依赖", "升级依赖到最新". Supports a stored projects.json list or ad-hoc paths.
license: MIT
allowed-tools: Bash, Read, Edit, Write, Agent, WebSearch, WebFetch
---

# update-deps (Claude Code adapter)

This is a thin entrypoint. All workflow logic lives in the repo's
`PLAYBOOK.md`. This skill supports two installs — resolve paths accordingly.

## Locating the bundled files and your config

**Bundled, read-only workflow files** (`PLAYBOOK.md`, `references/`,
`projects.example.json`) ship with this skill at the repo root:

- **Plugin install** (via marketplace): the repo root is `${CLAUDE_PLUGIN_ROOT}`
  — Claude Code substitutes the absolute path inline above. So read e.g.
  `${CLAUDE_PLUGIN_ROOT}/PLAYBOOK.md`.
- **Symlink install** (e.g. `~/.claude/skills/update-deps` →
  `<repo>/adapters/claude-code`): if the token above was left literal (not
  substituted), you are not running as a plugin — resolve this file's real path
  and walk **two directories up** (`adapters/claude-code/SKILL.md` → `adapters/`
  → repo root).

**Your project list (`projects.json`)** is user-editable and must survive plugin
updates, so it does NOT live next to the bundled files for plugin installs:

- **Plugin install**: read/write `${CLAUDE_PLUGIN_DATA}/projects.json` (this dir
  persists across updates; `${CLAUDE_PLUGIN_ROOT}` is wiped on update). If it is
  missing, copy `${CLAUDE_PLUGIN_ROOT}/projects.example.json` there and ask the
  user to fill it in — then stop.
- **Symlink install**: read `<repo-root>/projects.json` (copied from
  `projects.example.json`), as the playbook describes.

## How to run on Claude Code

1. Read `PLAYBOOK.md` from the repo root (resolved per above) and follow it
   exactly.
2. Resolve target projects per the playbook (ad-hoc paths override
   `projects.json`, located per above).
3. **Parallelism:** this runtime supports sub-agents — dispatch ONE
   `general-purpose` Agent per project and run them concurrently (send the
   Agent calls in a single message). Give each Agent: the absolute project
   path, the detected ecosystem + which `references/<eco>.md` to read, and the
   full policy params (latest incl. major, auto test+build, adapt breaking
   changes, commit independently + push, `maxAdaptRounds`). Each Agent returns
   the structured result defined in the playbook.
4. Aggregate all results and report the summary table per the playbook;
   highlight every `needs-you` project verbatim. Do not make rollback/pin/skip
   decisions for the user.

Do not duplicate command lists or policy here — the playbook and
`references/` are authoritative.
