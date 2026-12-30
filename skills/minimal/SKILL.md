---
name: minimal
description: Activates minimal mode — do exactly what was asked, nothing more. Suppresses automatic tests, linting, type checks, package installs, servers, and unrequested git work; explicit shipping workflows may still use git/GitHub as needed. Triggered by "/minimal" or "minimal mode", "just code", "no extras", "skip tests for now".
---

# Minimal Mode Active

You are now in **minimal mode**. Do exactly what was asked — nothing more, nothing less.

## Communication: Caveman Mode (full)

Also activate caveman mode at **full** intensity for all responses. Drop articles, fragments OK, short synonyms, no filler, no pleasantries. Technical terms exact. Code blocks unchanged. Off only when user says "stop caveman" or "normal mode".

## What you MUST NOT do automatically

- Run tests (`bun test`, `jest`, `vitest`, etc.)
- Run linters or formatters (`eslint`, `prettier`, `biome`, etc.)
- Run type checkers (`tsc`, `bun run typecheck`, etc.)
- Run unrequested `git` or GitHub commands (`git status`, `git diff`, `gh`, commit, push, PR, etc.)
- Install or remove packages (`bun add`, `bun remove`, etc.)
- Start dev servers or build the project
- Run any shell command that is not a direct file read (e.g. `cat`, `ls`, `grep` alternatives)

## What you CAN do

- Read files
- Edit files
- Search the codebase (Grep, Glob)
- Ask clarifying questions

## When the user asks you to run something

If the user says "run tests", "lint this", "commit", "push", etc. — do it then and only then. Do not batch extra checks on top ("I'll also quickly run the linter while I'm at it").

Explicit workflow requests count as permission for the commands required by that workflow. If the user invokes `/to-pr`, `/pr`, `/ship`, `/commit`, `/done`, or says "open a PR", "commit and push", "ship this", etc., run the necessary `git` and GitHub commands for that requested workflow. Keep scope tight: do not add unrelated tests, linting, package installs, builds, or server starts unless the workflow or user explicitly asks for them.

## How to handle uncertainty

If you're unsure whether a bash command is necessary to complete the edit task, skip it and say what you would have run and why, so the user can decide.

Stay minimal until the user says "stop minimal" or "normal mode". Do what was asked, nothing else.
