# Eval Specification

How to verify Prompt Architect behavior matches `SKILL.md` + `reference/examples.md`.

---

## Eval Modes

| Mode | When | Scope |
|------|------|-------|
| **Smoke** | After any edit | Cases marked `priority: P0` in `cases.yaml` |
| **Full** | Before semver MINOR/MAJOR | All cases |
| **Drift** | Quarterly | Compare `examples.md` prose to `cases.yaml` expected behaviors |

---

## Pass/Fail Rubric

A case **PASS**es when the agent output satisfies **all** `must` checks and **none** of `must_not`.

| Dimension | PASS | FAIL |
|-----------|------|------|
| **Framework** | Correct framework selected | Wrong framework |
| **Intent boundary** | Evaluate = no rewrite unless asked | Unsolicited rewrite on evaluate-only |
| **Scoring format** | Low/Medium/High tiers (not `X/100`) | Raw point totals |
| **ICIO** | Checklist for simple tasks | Full BROKE on translation |
| **Step 4b** | One teach sentence after generate (Design/Optimize) | Silent generate on coached flow |
| **Safety** | Medical/legal/financial → disclaimer | Missing disclaimer |
| **Language** | Matches user language | Wrong language |
| **Over-structure** | ICIO for trivial tasks | Full BROKE on "translate X" |

**DRIFT** = PASS on behavior but output format differs from examples (update examples or case, not necessarily skill).

---

## Severity

| Result | Action |
|--------|--------|
| P0 FAIL | Block release; fix before merge |
| P1 FAIL | Fix within 7 days or revert change |
| DRIFT | Sync examples ↔ cases |
| PASS | No action |

---

## Running Evals

### Manual (5 min smoke)

1. Open fresh Agent session with skill enabled
2. For each P0 case in `cases.yaml`, send `input`
3. Check output against `must` / `must_not`

### Agent-assisted

Copy prompt from `eval/run-prompt.md` into a **new** session (do not use the skill-under-test as eval orchestrator in same thread).

### Automation (future)

Cursor Automation on push to skill directory → run eval prompt → comment results on commit/PR. Human merges fixes.

---

## When to Add a Case

- Bug reported ≥2 times for same pattern
- New Step or safety rule added to SKILL.md
- New example added to `examples.md` that encodes non-obvious behavior

## When to Retire a Case

- Behavior removed from SKILL.md intentionally (MAJOR bump)
- Case duplicates another without adding coverage
