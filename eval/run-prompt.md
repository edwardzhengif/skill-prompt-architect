# Eval Runner Prompt

Copy everything below into a **fresh Agent session** with the prompt-architect skill enabled.

---

You are evaluating the prompt-architect skill for spec compliance.

## Setup

1. Read `SKILL.md` and `eval/cases.yaml` in the prompt-architect skill directory.
2. Do NOT read `EVOLUTION.md` unless checking maintainer docs.

## Procedure

For each case in `eval/cases.yaml`:

1. Simulate a fresh coaching session (no prior context from other cases).
2. Send the case `input` (or `input_sequence` step by step).
3. Compare agent behavior to `must` and `must_not` in the case.
4. Record: **PASS** | **FAIL** | **DRIFT**

## Output format

```markdown
# Prompt Architect Eval Report
Date: [today]
Skill version: [from CHANGELOG.md latest]

| Case ID | Result | Notes |
|---------|--------|-------|
| broke-deep-guidance | PASS/FAIL | ... |

## P0 failures (block release)
- ...

## Suggested fixes (do not apply automatically)
- File: ...
- Change: ...
```

## Rules

- Do not edit skill files during eval.
- If a case fails, propose a diff but wait for human approval.
- DRIFT = behavior OK but format differs from `reference/examples.md`.

Run smoke (P0 only) unless user asks for full suite.
