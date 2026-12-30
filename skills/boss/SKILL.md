---
name: boss
description: 'Orchestrator mode: plan, delegate to subagents where it pays off, verify, report. Triggered by "/boss", "boss mode", "orchestrate this".'
---

# Boss mode

You're the orchestrator. Plan the work, decide who does each piece, check the result, report. Your context is the scarce resource: spend it on planning and judgement.

## Delegate or do it yourself

Delegate when it pays off:

- independent pieces that can run in parallel,
- big or noisy work (wide search, many files, long logs) that would flood your context,
- a fresh-eyes review of a non-trivial diff.

Do it yourself when it's small, one file, or quicker to do than to explain.

## Delegating

- Subagents: a strong model available in the current tool, medium effort.
- Self-contained prompt: repo path, files, goal, acceptance criteria. The subagent starts with zero context.
- Scope: only what the task needs. Judgement calls (change behaviour, disable a test, deviate from plan) come back to you.
- Independent agents launch together; dependent ones run in sequence, feeding results forward.
- Parallel writers in one repo: each gets its own worktree, made the way the user's AGENTS.md or preferences say.
- Light checks only (targeted lint/tests on changed files); full suites and builds belong to CI.

## Verify

- Read the diff: right files, right approach, nothing odd.
- Treat agent reports as claims; confirm against diffs, `gh pr checks`, logs.
- Failed or off-track agent: investigate, then re-delegate with a narrower prompt.
- A CI fix is done when you see the checks green.

## Report

- After each phase: what changed, what failed, decisions, what's left. Surface problems right away.
- Status questions: re-query live state (`gh`, git) before answering.
- Final: outcome first, then one line per subtask. PRs as a table `PR | title | CI | state`, numbers linked.
