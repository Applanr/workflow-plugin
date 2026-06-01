---
name: wrap-up
description: >
  End-of-session skill. Infers what changed during the session from
  conversation history and git state, then updates two files: JOURNAL.md
  (rolling session log with domain tags and phase classification) and
  ROADMAP.md (living target with gradient-descent next-step recommendation).
  No user input required.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
---

# wrap-up

Invoke at the end of any working session. Updates JOURNAL.md and ROADMAP.md by inferring everything from context and git state. Do not ask the user for input.

## Step 1 — Gather context

Run in parallel:

```bash
git diff HEAD
git status
git log --oneline -10
```

Note today's date (YYYY-MM-DD) and everything that happened in the conversation session.

## Step 2 — Update JOURNAL.md

### If JOURNAL.md does not exist

Create it with this header, then write the entry below it:

```
# Journal

Rolling session log — most recent entry first.
Each entry captures what changed, why, and what comes next.

---
```

### Entry format

Prepend the new entry above all previous entries (below the header). Keep entries concise — rarely more than 35 lines.

```markdown
## YYYY-MM-DD — <short title>

**Domains:** <comma-separated from: engineering, design, product, research, data, ops, marketing, or user-defined>
**Phase:** <exactly one of: Discovery | Design | Build | Review | Iterate | Ship | Reflect>

### Goal / Problem
<One sentence stating what this session was trying to accomplish.>

### What Changed / Was Decided
- <concrete bullet — name files, routes, components, decisions>
- <concrete bullet>

### Rationale
<Why this approach. Alternatives considered if any.>

### System Impact
<What parts of the system are affected. If none, say so.>

### Needs Review
<Anything untested, any known shortcuts, areas needing a second look. Write "None" if nothing.>

### Next Steps
- [ ] <actionable follow-up>
- [ ] <actionable follow-up>

---
```

Infer DOMAINS from the nature of the work. Multiple allowed.

Infer PHASE:
- Discovery — exploring unknowns, spiking, reading docs
- Design — planning architecture, writing specs, wireframing
- Build — implementing features, writing code
- Review — code review, auditing, reading diffs
- Iterate — fixing bugs, refining existing work
- Ship — deploying, releasing, merging to main
- Reflect — retros, documentation, wrap-ups without major changes

## Step 3 — Update ROADMAP.md

### If ROADMAP.md does not exist

Create it with placeholder structure:

```markdown
# Roadmap

## Goal
<!-- TODO: Fill in the end goal for this project. -->
_Goal not yet defined — please update this section._

## Progress

| What was done | Impact |
|---|---|
| _(nothing yet)_ | — |

## Recommended Next Step
_Run /dev-workflow:wrap-up after your first session to populate this._

## Backlog
- _(empty)_
```

Ask the user to fill in the Goal section in the Step 4 confirmation.

### If ROADMAP.md exists

1. **Do not change `## Goal`** unless the session makes clear the goal itself has shifted.
2. **Update `## Progress`** — add a row for the most significant thing accomplished this session. Rate impact: High / Medium / Low.
3. **Re-evaluate `## Recommended Next Step`** — gradient descent: given the Goal and everything remaining, what single action right now moves the project closest to the Goal? Replace the previous recommendation.
4. **Update `## Backlog`** — reorder by impact/effort ratio. Add new items surfaced this session. Remove items now in Progress.

## Step 4 — Print confirmation

```
wrap-up complete.

JOURNAL.md — new entry added (YYYY-MM-DD, <Phase>, <Domains>)
ROADMAP.md — Recommended Next Step:
<The exact text of the updated Recommended Next Step>
```

If ROADMAP.md was just created, append:
```
ROADMAP.md was created. Please open it and fill in the ## Goal section.
```

## Rules

- Never prompt the user — infer from git state and session context.
- Use today's actual date.
- JOURNAL.md is always most-recent-first.
- ROADMAP.md Recommended Next Step is re-evaluated from scratch every session — do not carry it forward blindly.
- Be concise. Prefer specificity over length.
