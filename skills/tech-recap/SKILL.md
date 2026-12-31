---
name: tech-recap
description: >
  Recap a technical plan or design, tech lead to tech lead: the most important technical
  decisions, with at most one ⚠️ line per section on what is hard to change later. Use when the user invokes
  /tech-recap, asks for a technical recap of a plan, or wants "only the most important points" of
  a design discussion.
---

# Tech recap

Recap the plan as one tech lead briefing another. The reader is a peer: skip basics, motivation and
how the discussion went. Give the decisions that shape the code.

## What to include

The important technical decisions: storage, contracts, invariants, state and lifecycle, triggers,
failure handling, external dependencies, and the order of work.

Include UI or copy only when it is a contract (a state other code depends on), and then one line.
Leave out details anyone would get right without being told.

## One ⚠️ line per section

Do not mark individual bullets. End a section with at most one line:

```md
⚠️ <what to get right here>: <why it is hard to change later>
```

Focus it on the decision that is most expensive to reverse once shipped: durable data, contracts
crossing a boundary, invariants other code relies on, external limits or licensing, rewrites of user
data in the field. Keep it under ~15 words. Skip the line if the section has nothing like that.

## How to write it

- Group by issue, component or phase. One heading line each, with the issue number if there is one.
- Each point: a bold label and a dense bullet. Use concrete names: table, column, function,
  constant, trigger. Write `version + inputs fingerprint`, not "some versioning".
- State decisions, not options. Mention a rejected alternative only when it explains a non-obvious
  choice ("no per-row version: restart from zero is fine").
- Name each failure mode next to its handling.
- Put blockers and open questions where they belong, marked plainly.
- End with order and dependencies in one or two lines.
- Recap only what was decided. Do not add new design while recapping; flag gaps as open
  instead.
- Keep it to one screen when possible. Cut before adding.

## Shape

```md
## <Feature> (<PR or tracking ref>)

**<#id> <Piece>**
- **<Decision>:** <dense statement with concrete names>
- **<Failure mode>:** <how it is handled>

⚠️ <what to get right>: <why it is hard to change>

**<#id> <Piece>**
- ...

**Order:** <A> and <B> in parallel, then <C>.
**Open:** <blocker or unresolved question>
```
