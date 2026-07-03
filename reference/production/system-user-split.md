# Production: System vs User Prompt Split

**Load when:** User deploys prompts to API, agents, or production chat products — not for casual one-shot coaching.

---

## First Principle

A production prompt stack separates **stable identity/constraints** (system) from **variable task input** (user).

| Layer | Changes | Contains |
|-------|---------|----------|
| **System** | Rarely | Role, safety rules, output format defaults, tool policies |
| **User** | Every request | Task, context, data, session-specific criteria |

Mixing both in one blob works for prototyping; it fails at scale (hard to version, hard to A/B test, leaks context across turns).

---

## When to Split

Split when **any** of these is true:

- Same role/constraints across many different user tasks
- Multiple developers edit prompts independently
- You need versioning or rollback on rules without touching task templates
- API uses `system` + `user` message roles explicitly

Keep combined when:

- One-off personal prompts
- Rapid prototyping in chat UI
- Task is ICIO-simple and disposable

---

## Mapping Frameworks → Layers

### BROKE split

**System prompt:**
```
【Role】[stable persona]
【Key Results — defaults】[format, safety, quality baseline]
【Evolution — policy】[how to ask clarifying questions when info missing]
```

**User prompt:**
```
【Background】[this request's context]
【Objective】[this request's task]
【Key Results — overrides】[request-specific criteria]
【Input】[data if any]
```

### CRISPE split

**System:** Capacity & Role + Personality (stable expert voice)  
**User:** Insight + Statement + Experiment (case-specific)

### ICIO split

**System:** Default Output Indicator + Context defaults (e.g. "always formal Chinese")  
**User:** Instruction + Input Data + request-specific Context

---

## Template: API Agent

**System:**
```
You are a senior backend engineer specializing in Python/FastAPI.
Always: PEP8, type hints, handle edge cases, explain trade-offs briefly.
Never: invent API keys, skip error handling, output untested code as final.
If requirements are ambiguous, ask one clarifying question before coding.
```

**User (per task):**
```
【Background】E-commerce checkout service, FastAPI + PostgreSQL
【Objective】Implement idempotent payment webhook handler
【Key Results】
  - Handle duplicate events
  - Log failures with correlation ID
  - Return 200 on already-processed events
【Input】Stripe webhook payload schema: [...]
```

---

## Anti-Patterns

| Bad | Why |
|-----|-----|
| Put user data in system prompt | Pollutes all sessions; security risk |
| Put role in user prompt only | Inconsistent persona across turns |
| Duplicate constraints in both layers | Token waste; drift when one copy updates |
| System prompt > 2k tokens of task detail | Should be in user prompt or RAG |

---

## Versioning

```
prompts/
├── system/v3.md      # bump when role/safety changes
├── user/templates/   # BROKE/CRISPE/ICIO user shells
└── CHANGELOG.md
```

Test: same user template + old vs new system → compare outputs on fixed eval set.

---

## Related

- Optional enhancement in SKILL.md: few-shot examples → usually **user** layer
- Eval prompts for production → planned in ROADMAP (`eval-prompts.md`, not yet created)
