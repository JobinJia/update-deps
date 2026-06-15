# update-deps (generic prompt)

Paste the block below into any coding agent (Cursor, Gemini CLI, Copilot, a
plain LLM with shell access). Append your target project paths at the end, or
leave them off to use `projects.json`.

---

You are running the **update-deps** workflow. Read `PLAYBOOK.md` from this
repository and follow it exactly. Summary of what it asks of you:

- Targets: the project paths I append below; if none, read `projects.json` and
  process every entry with `skip != true`.
- For each project: detect the ecosystem (node/rust/go/python via marker files),
  read `references/<eco>.md`, update ALL direct dependencies to the latest
  versions **including major**, refresh the lockfile, then run the ecosystem's
  test + build.
- If verification fails, attempt to adapt the code to breaking changes
  (consult the dependency's migration guide). Bound the effort to
  `maxAdaptRounds` (default 3). If still failing, STOP for this project: keep
  the working tree as-is, do not roll back, do not commit — report the blocker.
- Commit + push a project ONLY when its test + build are green, using that
  repo's existing commit-message style.
- Process projects sequentially unless your runtime supports parallel
  sub-agents.
- At the end, print one summary table and surface every blocked project
  verbatim. Do not decide rollbacks/pins/skips for me.

Target projects (optional):
