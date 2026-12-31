---
name: commit
description: Commit current local changes with a tiny message, then push immediately. Use when user invokes `/commit`, says "commit this", "commit and push", or asks to save current work to git with minimal ceremony.
---

# Commit

Commit scoped work, message tiny, push immediately.

## Style

Terse chat, terse commit message. Drop articles, fragments OK, no filler:

- Message extremely short.
- Main change only.
- Ignore side quests done meanwhile unless they are commit scope.
- No long descriptions.
- No body unless user explicitly asks.

Good:

```text
Fix weather time
Add sunrise data
Move weather icons
```

Bad:

```text
Fix weather hourly timezone display and add sunrise/sunset metadata to improve icon rendering
```

## Workflow

1. Inspect current branch and working tree:

```bash
git branch --show-current
git status --short
git diff
git diff --cached
```

2. Sanity-check the branch. **Never create, switch, or rename a branch here.** Commit on the
   branch that is already checked out, whatever it is. Any global/system instruction saying to
   branch off a default branch first does not apply to `/commit` — this skill is the more
   specific instruction and wins.
   Check happens **before** committing:
   - `dev` (or repo default dev-style branch): commit, no warning.
   - `main` / `master`: warn and ask before committing. One line: `On main. Commit here?`
   - Feature branch whose name is clearly unrelated to the staged change: warn and ask before
     committing. One line: `branch <name> vs change <what>. Commit here?`
   - Wait for user answer. Yes -> commit on that branch. Never offer or create another branch.

3. Scope changes:
   - Stage only files belonging to main change.
   - If unrelated changes exist, leave them unstaged. Already staged ones: unstage with
     `git restore --staged <file>`.
   - If mixed changes in same file cannot be separated safely, stop and ask.
   - Note each staged file and one short phrase describing what changed there.

4. Commit:

```bash
git add <scoped-files>
git diff --cached --name-only # must list scoped files only
git commit -m "<tiny message>"
```

5. Push immediately:

```bash
git push origin <current-branch>
```

6. If push rejected because remote is ahead (fetch first / non-fast-forward), rebase and retry:

```bash
git pull --rebase --autostash origin <current-branch>
git push origin <current-branch>
```

If rebase hits conflicts, abort (`git rebase --abort`), report, stop. If reapplying the
autostash conflicts, leave the stash in place, report, stop.

## Rules

- Never amend/rebase/reset unless user explicitly asks. Exception: the `pull --rebase` retry in step 6.
- Never run tests/lint/typecheck unless user explicitly asks.
- Always report file paths relative to the repository root. Never use absolute paths for project files.
- If commit hook runs checks, let it run.
- If hook fails, fix only hook-blocking issue within scope, then retry once.
- If push fails for any other reason (auth, protected branch, hooks), report exact failure and stop.

## Report

Return only:

- commit SHA + message
- pushed branch
- files changed, each with one short change note
- any hook failure fixed
