---
name: notes
description: Personal cross-project notes in ~/Workspace/Notes/<project>/<topic>.md. Dual-use — recall notes relevant to current task, or save findings (writes directly, no confirmation). Triggered by "/notes" anywhere in a prompt.
---

Notes live in `~/Workspace/Notes/<project>/<topic>.md`.

- `<project>` = main repo dir name (e.g. `frontend`), also inside a linked worktree: take the first path from `git worktree list`. Outside git: current dir name. Create dir if missing. For knowledge NOT tied to one repo (tooling, CLIs, workflows), use a tool/domain dir instead (e.g. `git`, `node`, `slack`) — repo dirs are for repo-specific facts only.
- `<topic>` = specific kebab-case subject. Filename alone must say what's inside — it is the index.
  Good: `ios-background-lifetime`, `ci-cache-busting`, `mapbox-camera`, `release-signing`.
  Never generic buckets: no `debug`, `notes`, `misc`, `gotchas`, `todo`, `ideas`, `general`.
  Name the thing, not the activity — `ble-reconnect`, not `debugging-ble`.
- Reuse before creating: `ls ~/Workspace/Notes/<project>/` first, append to the file already covering
  the subject. New file only when nothing fits. Split a file once it spans unrelated subjects.

## Dispatch — how the mention appeared

1. **Mid-task mention** (`test CI cache /notes`) → RECALL. Extract topic from surrounding prompt, grep `~/Workspace/Notes/<project>/*.md` plus tool/domain dirs matching the topic (and skim filenames) for relevant notes. Found → state briefly what you found, use it in the task. Nothing → say "no notes on X", continue task.
2. **`/notes remember <x>`** or **`/notes it`** or bare `/notes` after findings → SAVE. Resolve what to save from args/conversation.
3. **Bare `/notes` cold** (no task, no findings) → list note files for project + one-line gist each.

When ambiguous (task + fresh findings both present): recall first (cheap), then save the findings too.

## Saving — write directly, never bloat

Do NOT ask for confirmation. Write immediately, then report in one line: target file (`<project>/<topic>.md`), append or new, and what was added. User reviews after the fact and asks for edits if needed.

Note style — match depth to note kind:

**Facts** (gotcha, flag, command, link) — extremely concise, sacrifice grammar:

- 1-3 lines per note, bullet or fragment, no prose
- facts only. No context-narration ("while working on X we discovered...")

**Working documents** (migration plans, audits, chunk/PR breakdowns, decision records) — completeness beats brevity. These are picked up weeks later by a fresh session; missing detail = redoing the analysis:

- full tables, numbers, file paths, ordering/dependencies, caveats — keep them
- still no filler prose, but don't compress away data (counts, names, sequencing) that a future session would have to re-derive
- record rejected approaches with one-line reason ("no `import type` whitelist — types don't belong in scenes") so they don't get re-proposed
- when a plan supersedes an earlier version, mark old one superseded or replace it — don't leave two live plans

Both kinds:

- no secrets (tokens, passwords, private keys): record where the secret lives, e.g. the env var name
- prefix with date `## 2026-08-07` heading only if temporal context matters; otherwise append bullet to existing section
- dedupe: read target file first, update existing bullet if it covers same fact instead of appending

Example fact note:

```
- `NX_PARALLEL=8` kills CI runner, max 4
- cache key ignores lockfile — bump `CACHE_V` env to bust
```

## Recall style

Quote matching bullets verbatim, name source file. Don't dump whole files.
