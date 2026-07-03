# Prompt Architect — Evolution & Maintenance

**Audience:** Maintainers only. Do **not** load this file during normal prompt-coaching sessions.

This document defines when and how this skill evolves outside `SKILL.md`.

---

## First Principles

### What a skill actually is

A skill is **static instructions + optional reference files** loaded into an agent's context. It has:

- No runtime state
- No memory across sessions (unless you build external logging)
- No ability to rewrite itself while executing

Therefore:

> **Iteration is a maintainer process, not a feature of the skill.**

Product-layer growth (new reference topics) and core changes (agent workflow) both require **human-reviewed file edits** or an **external eval loop with an approval gate**.

### The four essential layers

| Layer | Path | Changes when | Loaded during coaching? |
|-------|------|--------------|-------------------------|
| **Core spec** | `SKILL.md` | Workflow bugs, new intent types, safety rules | Always |
| **Reference** | `reference/*.md` | New scenes, templates, deeper dives | On demand |
| **Production** | `reference/production/*.md` | Production prompt patterns (system/user split, etc.) | On demand |
| **Meta** | `EVOLUTION.md`, `eval/`, `ROADMAP.md`, `CHANGELOG.md` | Process, tests, backlog, history | **Never** (maintainer only) |

**Rule:** If it doesn't change agent behavior during coaching, it does not belong in `SKILL.md`.

---

## 1. When Does Iteration Happen?

Iteration is **event-driven**, not continuous.

### Trigger matrix

| Trigger | Layer to update | Typical action | Priority |
|---------|-----------------|----------------|----------|
| Eval case fails (`eval/cases.yaml`) | Core or reference | Fix spec drift; sync `examples.md` | **P0** |
| User reports repeated misfire (same pattern ≥3×) | Core or reference | Add example or clarify Step | **P0** |
| New scene with no template | `reference/templates.md` | Add template block | P1 |
| Production need (API, system prompt, multi-turn) | `reference/production/` | New topic file + ROADMAP close | P1 |
| Model capability shift (Type 1 prompts obsolete) | `frameworks.md`, Step 4b | Trim Type 1 guidance | P2 |
| Quarterly review (calendar) | All | Run eval suite; prune stale content | P2 |
| ROADMAP item ready | Per item | Ship reference doc; update CHANGELOG | Planned |

### What does **not** trigger iteration

- Single successful session
- Usage count / "52 times used" (no telemetry by default)
- Agent hallucinating a "skill upgrade" mid-session
- Automatic self-rewrite without human approval

### Cadence (recommended)

```
On demand  → eval failure, user bug report, explicit feature request
Monthly    → skim ROADMAP, run eval suite if core changed
Quarterly  → Type 1/2 audit, token budget check, prune redundancy
```

---

## 2. Semi-Automated Evaluation & Upgrade

### Critical truth

**Fully automated self-upgrade is unsafe and incoherent.**

- The skill cannot evaluate itself while being the system under test (circularity).
- Auto-merging skill edits causes spec drift, regression, and prompt-injection into maintainer files.

**Viable model: Eval automation + Human approval gate**

```
eval/cases.yaml
       ↓
  Agent runs skill (fresh session, skill loaded)
       ↓
  Compare output vs expected behaviors (eval/spec.md rubric)
       ↓
  Report: PASS / FAIL / DRIFT (+ suggested diff)
       ↓
  Human approves → edit files → bump CHANGELOG → re-run eval
```

### Automation options (pick one)

| Method | Effort | Best for |
|--------|--------|----------|
| **Manual** | Low | Solo maintainer; run `eval/spec.md` checklist monthly |
| **Agent-assisted** | Medium | Paste eval prompt from `eval/run-prompt.md` into new Agent session |
| **Cursor Automation** | Medium | Scheduled agent run on git push to skill dir; output PR comment |
| **CI script** | High | Team with multiple skills; gate merges on eval pass |

See `eval/spec.md` for the eval rubric and `eval/run-prompt.md` for copy-paste agent instructions.

### What automation can do

- Detect spec drift (examples vs SKILL.md)
- Verify tier scoring, Evaluate-only boundary, Step 4b, safety constraints
- Propose diffs for failed cases

### What automation must not do (without human gate)

- Auto-edit `SKILL.md`
- Auto-add templates from single anecdotal sessions
- Auto-delete content based on one pass/fail

---

## 3. Directory Layout for Product-Layer Iteration

One MD file alone is **not sufficient**. Use role-separated files:

```
prompt-architect/
├── SKILL.md                      # Core agent workflow (stable)
├── EVOLUTION.md                  # ← This file: policy + triggers + loop
├── ROADMAP.md                    # Backlog of product-layer topics
├── CHANGELOG.md                  # Version history
├── eval/
│   ├── spec.md                   # How to score eval runs
│   ├── cases.yaml                # Golden behavioral test cases
│   └── run-prompt.md             # Copy-paste prompt for eval agent
└── reference/
    ├── templates.md              # Scene templates
    ├── frameworks.md
    ├── scoring.md
    ├── examples.md               # Must stay synced with eval cases
    └── production/               # Product-layer deep dives
        └── system-user-split.md  # Example: production prompt architecture
```

### Is this reasonable?

**Yes.** Separates:

- **Policy** (`EVOLUTION.md`) — when/why to change
- **Verification** (`eval/`) — how to know it still works
- **Backlog** (`ROADMAP.md`) — what's next
- **History** (`CHANGELOG.md`) — what changed
- **Product knowledge** (`reference/production/`) — optional deep dives without bloating SKILL.md

### Is one file enough?

**No**, if you want automated or repeatable iteration:

| Single file problem | Split fix |
|---------------------|-----------|
| Policy mixed with test cases | `EVOLUTION.md` + `eval/cases.yaml` |
| Roadmap stale inside policy doc | `ROADMAP.md` |
| No version audit trail | `CHANGELOG.md` |
| Production topics bloat core | `reference/production/` |

**Minimum viable:** `EVOLUTION.md` + `eval/cases.yaml`. Add ROADMAP/CHANGELOG when skill stabilizes (now).

---

## 4. How to Extend (Playbook)

### Add a production topic (e.g. system/user split)

1. Create `reference/production/<topic>.md`
2. Add one line to `SKILL.md` Optional Enhancements **only if** it becomes a default behavior trigger
3. Add eval case if behavior must be verifiable
4. Close ROADMAP item; note in CHANGELOG

### Change core workflow

1. Edit `SKILL.md`
2. Update matching `reference/examples.md` case(s)
3. Update `eval/cases.yaml`
4. Run eval suite
5. CHANGELOG entry with semver bump

### Promote reference → core

Only when **≥3 eval-relevant sessions** show agents miss the pattern without it in SKILL.md.

---

## 5. Conclusions (Critical Review Summary)

| Question | Answer |
|----------|--------|
| **When does iteration happen?** | On eval failure, repeated user misfires, planned ROADMAP items, or scheduled review — **not** automatically per use. |
| **Can it self-upgrade automatically?** | **No** safely. Semi-auto eval + human-approved edits is the correct architecture. |
| **One MD enough?** | **No.** Need EVOLUTION (policy) + eval (verification) + ROADMAP (backlog) + CHANGELOG (history) + production/ (product layer). |
| **Should SKILL.md grow with product topics?** | **No.** Keep production patterns in `reference/production/`; SKILL.md only points when needed. |

---

## Quick Links

- Backlog → [ROADMAP.md](ROADMAP.md)
- History → [CHANGELOG.md](CHANGELOG.md)
- Eval rubric → [eval/spec.md](eval/spec.md)
- Test cases → [eval/cases.yaml](eval/cases.yaml)
- Eval runner prompt → [eval/run-prompt.md](eval/run-prompt.md)
- Production: system/user split → [reference/production/system-user-split.md](reference/production/system-user-split.md)
