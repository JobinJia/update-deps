# update-deps (Codex adapter)

Install: copy this file to `~/.codex/prompts/update-deps.md`, then invoke it as
`/update-deps` (optionally followed by project paths).

This is a thin entrypoint. All workflow logic lives in this repo's `PLAYBOOK.md`.

## How to run on Codex

1. Open and follow `PLAYBOOK.md` from the repo root.
2. Resolve target projects (paths after `/update-deps` override `projects.json`).
3. **Parallelism:** Codex has no sub-agent dispatch — process projects
   **sequentially**, one at a time, applying the playbook's per-project steps
   and structured-result contract to each.
4. After the last project, print the playbook's summary table and surface every
   `needs-you` project verbatim. Do not make rollback/pin/skip decisions for the
   user.

Policy params for every project: latest incl. major, auto test+build, adapt
breaking changes (bounded by `maxAdaptRounds`), commit independently + push only
when green. Commands per ecosystem come from `references/<eco>.md`.
