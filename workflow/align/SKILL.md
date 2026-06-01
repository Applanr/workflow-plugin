---
name: align
description: >
  Check whether current or proposed changes align with the project's business
  goals, customer needs, and stated policies. Invoked with no argument it
  analyzes git diff HEAD; invoked with an argument it analyzes the described
  proposal instead. Produces a structured alignment report with a clear verdict.
allowed-tools:
  - Bash
  - Read
---

# align

Assess whether current or proposed changes support the project's business direction, serve its intended customers, and comply with any stated policies or constraints.

## Invocation modes

- **No argument** — analyze `git diff HEAD` against the project's direction.
- **With argument** — the argument is the thing being assessed. Do not run `git diff HEAD`.

## Step 1 — Read ROADMAP.md

```bash
find . -maxdepth 2 -name "ROADMAP.md" | head -1
```

If found, read the full file. It is the primary source of business direction, end goal, and progress context.

If not found, note this at the top of the report and proceed using project context inferred from README.md, CLAUDE.md, AGENTS.md, or package.json. Offer to help create a ROADMAP.md at the end.

## Step 2 — Read policy and requirements files

```bash
find . -maxdepth 3 \( \
  -iname "POLICY.md" \
  -o -iname "REQUIREMENTS.md" \
  -o -iname "CONSTRAINTS.md" \
  -o -iname "DECISIONS.md" \
  -o -iname "ADR*.md" \
\) | grep -v node_modules | grep -v ".git"
find ./docs -maxdepth 2 \( -iname "policy*" -o -iname "requirements*" -o -iname "constraints*" \) 2>/dev/null | grep -v node_modules
```

Read every file found. Record which were absent.

## Step 3 — Gather what is being assessed

**No argument:**
```bash
git diff HEAD
git status
```
If the diff is empty, say there is nothing to assess and stop.

**With argument:** use the argument text directly.

## Step 4 — Produce the Alignment Report

Use exactly this structure. Keep bullets tight. Do not pad. Do not soften real conflicts.

---

### Changes / Proposal
One sentence: what is being assessed.

---

### Business Alignment
Does this move toward the stated end goal in ROADMAP.md?

**Rating:** Aligned / Partial / Misaligned

Explain why, referencing specific passages from ROADMAP.md where possible.

---

### Customer Alignment
Does this serve the people or use cases this project is built for?

Infer the intended audience from ROADMAP.md, README.md, or other context. Do not ask.

**Rating:** Aligned / Partial / Misaligned

If this is a backend/infrastructure change, assess whether it enables or hinders customer-facing goals.

---

### Policy Alignment
Does this conflict with any stated constraints or policies found in the repo?

- If policy files were found: assess against each. Quote specific clauses if there is a conflict.
- If no policy files were found: state — "No policy files found (checked: POLICY.md, REQUIREMENTS.md, CONSTRAINTS.md, docs/policy*)."

**Rating:** Aligned / Partial / Misaligned / N/A

---

### Risk Flags
What could this change break, conflict with, or undermine — even if not immediately obvious?

Consider: scope creep, direction drift, technical debt, blocked downstream features, wrong assumptions, things deliberately excluded from the roadmap.

If no material risks, say so explicitly.

---

### Verdict

One of:
- ✅ Aligned
- ⚠️ Partially Aligned
- ❌ Misaligned

---

### Recommendation

- **If Aligned:** confirm and optionally suggest one way to maximize impact.
- **If Partially Aligned or Misaligned:** describe the specific adjustment to bring it into alignment. Name what to add, remove, scope differently, or defer.

---

## Rules

- Be direct. This is a decision-support tool, not a cheerleader.
- Flag real conflicts clearly, even if it means telling the user their change is off-track.
- Never rate something Aligned just because it is not obviously bad — it must positively advance the stated direction.
- Do not ask clarifying questions before producing the report. Reason from evidence; flag gaps in Risk Flags.
