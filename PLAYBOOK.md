# update-deps — PLAYBOOK

Update one or more projects' dependencies to latest, verify, adapt to breaking changes where feasible, and commit+push only the green ones.

This document is the single source of truth for the workflow. All logic lives here. Ecosystem-specific commands live in the `references/<eco>.md` files referenced below.

## Execution model

Each project is an independent work unit. If your runtime supports sub-agents (e.g. Claude Code's Agent tool), dispatch one per project and run them in parallel. Otherwise process projects sequentially. The per-project steps and contract are identical either way.

## Resolve targets

Determine the set of projects to process, in this order:

1. **Explicit path list (override).** If the invocation passes a list of paths, use exactly those paths and ignore the config file for target selection.
2. **Config file.** Otherwise read `projects.json` from its configured location (the adapter resolves where; default is the repo root). Update every entry whose `skip` is not `true`. Expand a leading `~` in each path to the user's home directory.
3. **Missing config.** If `projects.json` does not exist, tell the user to create it from `projects.example.json` (and fill it in), then stop. Do not guess targets.

Read these top-level settings from `projects.json`:

- `maxAdaptRounds` (default `3`) — caps the adaptation loop in section 6.
- `branchStrategy` (default `auto`) — controls branching before commit (section 7): `auto` branches only when the project sits on its default branch, `always` always makes a dedicated branch, `current` commits on the current branch as-is.

## Detect ecosystem

Resolve the ecosystem per project by looking for marker files at the project root:

| Marker file | Ecosystem |
| --- | --- |
| `package.json` | node |
| `Cargo.toml` | rust |
| `go.mod` | go |
| `pyproject.toml` or `requirements.txt` | python |

Rules:

- If the project's config entry pins `ecosystem` to a concrete value (anything other than `"auto"`), use that value and skip detection.
- If **multiple** markers are present, or **none** are detected, mark the project `needs-you` and do not guess. Record why in `notes`.

## Per-project work unit — standard steps

Run these steps for each resolved project:

1. **Snapshot.** Confirm the working tree is clean. If it is dirty, return `status: "skipped"` with the reason `uncommitted changes` and touch nothing.
2. **Read the ecosystem reference.** Read the matching file: `references/node.md`, `references/rust.md`, `references/go.md`, or `references/python.md`. It defines the concrete update / test / build commands for that ecosystem.
3. **Update.** Update all direct dependencies to their latest versions, including major bumps, and refresh the lockfile.
4. **Verify.** Run the ecosystem's test + build. **Verification floor:** at least one real check must actually run. If the project has neither a test nor a build — so nothing was executed — the update is unverified: set `status: "needs-you"` with the note `no test/build to verify update`, and do not commit or push. A passing smoke check (importing the package, `tsc --noEmit`, `go build`, etc.) counts as a real check.
5. **Branch on result.** Green → go to commit + push (section 7). Red → enter the adaptation loop (section 6).
6. **Return.** Emit the structured result (section 8).

## Adaptation loop

When verification is red, loop for up to `maxAdaptRounds` rounds. In each round R:

1. **Read the failure.** Read the test/build error output and locate the failure.
2. **Classify.**
   - **Breaking change** in an updated dependency → consult that dependency's migration guide / changelog (online lookup is allowed), edit the project's code to adapt, and record each edit in `adapted`.
   - **Flaky / env / network** failure → retry once. A single such retry does **not** count as an adaptation failure.
3. **Re-verify.** Re-run test + build.
   - Green → exit the loop and proceed to commit + push (section 7).
   - Red → increment R and continue.

If the project is still red after `maxAdaptRounds` rounds, **bottom out**:

- Set `status: "needs-you"`.
- Keep the working tree exactly as-is. **Never** roll back, commit, or push.
- Fill `blocker` with: which dependency's major bump is stuck, a summary of the last error output, what was already tried, and a suggested next step (e.g. "rewrite the plugin config" or "pin back to the previous major").

## Commit + push rules

Only commit + push when test + build are green.

1. **Branch first per `branchStrategy`.** Pushing dependency bumps straight onto a default branch (`main`/`master`) is risky, so guard it:
   - Detect the default branch, e.g. `git symbolic-ref --short refs/remotes/origin/HEAD` (strip the `origin/`), falling back to `main` then `master`. Compare it to the current branch (`git rev-parse --abbrev-ref HEAD`).
   - `auto` (default): if the current branch **is** the default branch, create and switch to a dedicated branch `chore/update-deps` before committing; otherwise commit on the current branch.
   - `always`: always create and switch to `chore/update-deps`.
   - `current`: commit on the current branch as-is.
2. **Stage only update-related files.** Stage the manifest + lockfile and any source files you edited while adapting — never `git add -A`. Delete any snapshot artifacts a reference created (`package.json.bak`, `requirements.txt.bak`, …) before staging so they are never committed.
3. **Match the repo's own commit style.** Inspect `git log -20 --pretty=format:"%s"` in the target project first, then generate a commit message that matches that repo's existing convention (prefix, language, casing, etc.).
4. **Push.** Push the branch to its configured upstream. If it has no upstream, run `git push -u origin <branch>`.
5. **Never force-push.**

## Structured result contract

Each work unit returns exactly this JSON shape:

```json
{
  "project": "/abs/path",
  "ecosystem": "node",
  "status": "pushed | needs-you | skipped | failed",
  "updated":  [{ "name": "vite", "from": "5.4.0", "to": "6.1.0", "major": true }],
  "adapted":  ["changed N sites to adapt to the vite 6 API change"],
  "committed": true,
  "pushed": true,
  "branch": "chore/update-deps",
  "commitSha": "abc1234",
  "blocker": null,
  "notes": "..."
}
```

Status legend:

- `pushed` — updated, green, committed, pushed.
- `needs-you` — adaptation bottomed out past `maxAdaptRounds`; working tree kept as-is for the user to decide.
- `skipped` — not processed (dirty working tree, `skip: true`, or undetectable ecosystem).
- `failed` — an unexpected error prevented the run (e.g. install could not run at all); working tree kept as-is.

## Aggregation / report

After all units finish, print one summary table with these columns:

| project | ecosystem | status | #updated | #majors | pushed? |
| --- | --- | --- | --- | --- | --- |

Then, for every `needs-you` project, highlight it with its `blocker` and suggested next step **verbatim**.

The orchestrator must **not** make rollback / pin / skip decisions on the user's behalf. It reports; the user decides.

## Dry run

When invoked with `--dry-run`:

- Report what is updatable per project and how many majors would be bumped.
- Change nothing, commit nothing, push nothing.

## Hard boundaries

- Push only when test + build are green.
- A dirty working tree → skip the project; never touch the user's uncommitted changes.
