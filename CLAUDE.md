# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`update-deps` is a **prose/prompt-engineering repo, not a software project** — there is no build, test,
or lint step. It defines a platform-neutral workflow that drives any coding agent to update a project's
dependencies to the latest versions (incl. majors), verify with that ecosystem's test+build, adapt code
to breaking changes, and commit+push only the projects that stay green.

The repo *describes* a dependency-update workflow; it does not *run* one on itself. Editing here means
editing Markdown.

## Architecture — three layers, strict DRY

The entire design exists to keep workflow logic in exactly one place. Respect these boundaries when editing:

1. **`PLAYBOOK.md` (repo root) — the single source of truth.** All workflow *logic* lives here: target
   resolution, ecosystem detection, the per-project step sequence, the adaptation loop, commit/push rules,
   the structured-result JSON contract, aggregation, dry-run, and hard boundaries. If behavior changes,
   it changes here.

2. **`references/<eco>.md` — per-ecosystem command manuals** (`node`, `rust`, `go`, `python`). These hold
   the *concrete shell commands* for detect/update/test/build in each ecosystem, and nothing about policy.

3. **`adapters/<platform>/… — thin entrypoints only** (`claude-code/SKILL.md`, `codex/update-deps.md`,
   `generic/PROMPT.md`). Each adapter does two things: tell the agent to read and follow `PLAYBOOK.md`,
   and specify that platform's **parallelism model**. They must NOT duplicate command lists or policy.

The one real difference between adapters is concurrency: **Claude Code** dispatches one `general-purpose`
Agent per project in parallel (one project = one work unit); **Codex** and the **generic** prompt run
projects sequentially. The per-project contract is identical across all of them.

### Distribution / packaging

`.claude-plugin/` makes the repo installable as a Claude Code plugin **and** its own single-plugin
marketplace (`/plugin marketplace add JobinJia/update-deps` → `/plugin install update-deps@jobinjia`).
`plugin.json` points `skills` at `./adapters/claude-code` (the doc-supported "skill dir with a SKILL.md
directly inside" form), so there is **no duplicate skill** — the same `adapters/claude-code/SKILL.md`
serves both the plugin and the symlink install. Keep it that way; do not copy SKILL.md into a top-level
`skills/` dir.

Two installs, two path-resolution modes — `adapters/claude-code/SKILL.md` handles both:
- **Plugin**: repo root is `${CLAUDE_PLUGIN_ROOT}` (Claude Code substitutes it inline in skill content);
  the user's `projects.json` lives in `${CLAUDE_PLUGIN_DATA}` (persists across updates — `*_ROOT` is wiped).
- **Symlink**: resolve SKILL.md's real path, walk two dirs up; `projects.json` sits at the repo root.

When changing where config or bundled files are read, edit `SKILL.md` (path resolution is an adapter
concern); `PLAYBOOK.md` only says "the configured location, default repo root".

### Editing rule that follows from the layering

When asked to change *what the workflow does*, edit `PLAYBOOK.md` (and `references/` if it's an
ecosystem command). Do **not** patch the same logic into the adapters — duplicating policy into an
adapter is the main mistake to avoid here. After a `PLAYBOOK.md` change, check whether the README's
summary and the adapter entrypoints still describe it accurately.

## Key invariants to preserve

These are load-bearing guarantees stated across `PLAYBOOK.md` and the README — keep edits consistent with them:

- **Only green projects are pushed.** A project failing test or build is never committed or pushed.
- **Dirty working tree → skip** the project, touch nothing (`status: "skipped"`).
- **Bottomed-out majors stop and ask.** When a major bump can't pass within `maxAdaptRounds` (default 3),
  set `status: "needs-you"`, keep the tree as-is, never roll back — report the blocker; the user decides.
- **Match the target repo's own commit style** (inspect its `git log`) when committing — do not impose this repo's style.
- The structured-result JSON shape and the four statuses (`pushed` / `needs-you` / `skipped` / `failed`) are a
  contract; changing them ripples through the adapters and the aggregation table.

## Config

`projects.json` is the user's real, **gitignored** project list; `projects.example.json` is the committed
template. Don't commit `projects.json`. Config fields: `maxAdaptRounds`, and per entry `path` (`~` expands),
`ecosystem` (`auto` or pinned), `skip`.

## Conventions

- The README is **bilingual (English then Simplified Chinese)** per section — preserve that structure when editing it.
- `docs/superpowers/` holds internal design specs/plans and is gitignored.
- License is MIT.
