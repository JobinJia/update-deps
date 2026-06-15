---
name: update-deps
description: Update one or more projects' dependencies to the latest versions (including major), auto-run test + build, adapt code to breaking changes, and commit + push only the projects that stay green. Use when the user asks to update/bump dependencies across one or several repos, mentions "/update-deps", "更新依赖", "升级依赖到最新". Supports a stored projects.json list or ad-hoc paths.
license: MIT
allowed-tools: Bash, Read, Edit, Write, Agent, WebSearch, WebFetch
---

# update-deps (Claude Code adapter)

This is a thin entrypoint. All workflow logic lives in the repo's
`PLAYBOOK.md` at the repo root — i.e. **two directories up** from this file
(`adapters/claude-code/SKILL.md` → `adapters/` → repo root).

This adapter is usually installed as a symlink (e.g.
`~/.claude/skills/update-deps` → `<repo>/adapters/claude-code`). Resolve this
file's real path first, then walk two directories up to find the repo root;
`PLAYBOOK.md`, `references/`, and `projects.json` all live there.

## How to run on Claude Code

1. Read `PLAYBOOK.md` from the repo root (two directories up, per above) and
   follow it exactly.
2. Resolve target projects per the playbook (ad-hoc paths override
   `projects.json`).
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
