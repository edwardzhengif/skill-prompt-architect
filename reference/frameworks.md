# Frameworks Deep Dive

**Important:** BROKE, CRISPE, and ICIO are organizational lenses for the same four essential elements (task, context, criteria, constraints), not fundamentally different structures. Choose based on output format preference, not theoretical differences.

## BROKE Framework

### Elements

| Element | Maps To | Purpose |
|---------|---------|---------|
| **B**ackground | Context | Tell AI what it doesn't know |
| **R**ole | (Enhancement) | Set professional persona (optional) |
| **O**bjective | Task | Define what to do |
| **K**ey Results | Criteria | Define "good" |
| **E**volution | Iteration | Plan for adjustment |

### Why It Works
AI is a "competent but clueless employee":
- No Background → AI doesn't know your situation
- No Role → AI uses default generic mode
- No Objective → AI doesn't know what you want
- No Key Results → AI uses its own default standards
- No Evolution → You're stuck if first attempt fails

### When to Use
- General-purpose tasks
- Tasks that benefit from iteration
- When you need structured output

---

## CRISPE Framework

### Elements

| Element | Purpose | Example |
|---------|---------|---------|
| **C**apacity & Role | Define expertise and boundaries | "You are a CFA-certified financial advisor" |
| **I**nsight | Provide context | "Client is 35, earns 500k, has mortgage" |
| **S**tatement | State the goal | "Create a 5-year financial plan" |
| **P**ersonality | Set tone and style | "Professional but approachable" |
| **E**xperiment | Define output format | "Provide 3 risk-level options" |

### When to Use
- Professional consultations (medical, legal, financial)
- Tasks requiring deep domain expertise
- When role definition is critical

### Example
```
【Capacity & Role】You are a senior product manager with 10 years experience in SaaS
【Insight】Our product has 50k MAU but declining retention
【Statement】Analyze churn and propose retention strategies
【Personality】Data-driven, actionable, no fluff
【Experiment】Provide 3 quick wins and 3 long-term initiatives
```

---

## ICIO Framework

### Elements

| Element | Purpose | Example |
|---------|---------|---------|
| **I**nstruction | What to do | "Translate to Chinese" |
| **C**ontext | Background | "Business email, formal tone" |
| **I**nput Data | The content | "Dear Mr. Smith..." |
| **O**utput Indicator | Format spec | "Keep original formatting" |

### When to Use
- Simple, direct tasks
- Translation, summarization, format conversion
- When context is minimal

### Example
```
【Instruction】Extract key points and create a summary
【Context】This is a technical blog post for developers
【Input Data】[paste article]
【Output Indicator】Bullet points, max 5 items, include code snippets if relevant
```

---

## Framework Selection Guide

```
1. Is it simple/direct? (translation, format, quick answer)
   → YES: Use ICIO
   → NO: Continue

2. Does it span multiple deliverables or domains? (business plan, full marketing strategy)
   → YES: Suggest splitting into subtasks (see templates.md §Complex Task Splitting)
   → NO: Continue

3. Does it need professional role-playing?
   (medical advice, legal counsel, financial planning)
   → YES: Use CRISPE
   → NO: Use BROKE
```

### Edge Cases
- **Uncertain?** Default to BROKE
- **Multiple roles needed?** Use CRISPE with combined roles
- **Simple but needs context?** Use ICIO with expanded Context field

---

## Key Insight: Two Types of Prompts

### Type 1: Compensating for AI Weakness
- **Purpose:** Remind AI to do what it should already do well
- **Examples:** "Make the chart look good", "Use clean formatting", "Ask me for missing info"
- **Trend:** Will disappear as AI improves
- **Don't over-invest** in these prompts

### Type 2: Helping AI Understand Human Intent
- **Purpose:** Convey business context, goals, and constraints that AI cannot infer
- **Examples:** "I'm a PM at an AI startup", "My relationship with the recipient is...", "This is for investors, not technical audience"
- **Trend:** Will persist and become more important
- **Focus your effort** here — this is where prompt engineering has lasting value

**This skill focuses on Type 2 prompts** — helping users express what they truly need.
