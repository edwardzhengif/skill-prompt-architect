# Scoring Rubric

## Purpose
This scoring system is a **reference guide**, not an absolute standard. Use it to:
- Identify potential improvement areas
- Learn the BROKE framework structure
- Guide users toward better prompts

Do NOT use it to:
- Determine if a prompt is "good" or "bad"
- Compare prompts across different contexts

**Key rule:** Use numeric tables below internally to judge tiers; always output Low/Medium/High, never raw point totals.

---

## BROKE Scoring (Total: 100 points)

### Background (B) - 20 points

| Score | Criteria |
|-------|----------|
| 20 | Complete context: scene, platform, audience, identity |
| 15 | Partial context (e.g., scene or audience) |
| 10 | Basic description but not specific |
| 5 | Vague "I'm doing..." statement |
| 0 | No background at all |

**Check for:**
- What situation/context?
- Who is the audience?
- What platform/channel?
- What's the user's role/identity?

---

### Role (R) - 10 points (Optional)

| Score | Criteria |
|-------|----------|
| 10 | Specific professional role matching the task |
| 7 | Role defined but not detailed |
| 5 | Generic "you are an expert" |
| 3 | Vague role hint |
| 0 | No role |

**Check for:**
- Is the role specific to the domain?
- Does it add value to the output?
- (Note: Role is optional for simple tasks)

---

### Objective (O) - 30 points

| Score | Criteria |
|-------|----------|
| 30 | Clear, specific, actionable goal |
| 25 | Clear but could be refined |
| 20 | Mostly clear with some ambiguity |
| 10 | Vague (e.g., "write something") |
| 5 | Intent present but unclear |
| 0 | No objective |

**Check for:**
- What exactly should the AI do?
- Is the scope defined?
- Is it actionable?

---

### Key Results (K) - 30 points

| Score | Criteria |
|-------|----------|
| 30 | 3+ measurable criteria (length, style, elements, exclusions) |
| 25 | 2 specific criteria |
| 20 | 1 specific criterion |
| 15 | Criteria described but not specific |
| 10 | Vague expectations (e.g., "make it good") |
| 5 | Quality hint but no specific criteria |
| 0 | No criteria |

**Check for:**
- Length/word count?
- Style/tone?
- Required elements?
- Exclusions/禁忌?
- Output format?

---

### Evolution (E) - 10 points (Recommended)

| Score | Criteria |
|-------|----------|
| 10 | Clear adjustment strategy |
| 7 | Willingness to adjust but not specified |
| 5 | Simple "adjust if needed" |
| 3 | Implied possibility of adjustment |
| 0 | No evolution planned |

**Check for:**
- What if output is too formal/casual?
- What if too long/short?
- What if missing key elements?

---

## CRISPE Scoring (Total: 100 points)

| Element | Points | Criteria |
|---------|--------|----------|
| Capacity & Role | 20 | Specific expertise matching task |
| Insight | 25 | Complete background and context |
| Statement | 25 | Clear, specific objective |
| Personality | 15 | Defined tone and style |
| Experiment | 15 | Output format and variants |

---

## ICIO Scoring (Total: 100 points)

| Element | Points | Criteria |
|---------|--------|----------|
| Instruction | 35 | Clear, specific action |
| Context | 20 | Relevant background |
| Input Data | 25 | Complete, well-formatted |
| Output Indicator | 20 | Specific format requirements |

---

## Completeness Levels

Use tiers, not exact numbers (scores are illustrative, not precise):

| Tier | Level | Guidance Mode |
|------|-------|---------------|
| **Low (Missing)** | Most elements absent | Deep guidance (ask questions round by round) |
| **Medium (Partial)** | Some elements present | Supplement (point out missing elements) |
| **High (Clear)** | Most elements defined | Fine-tune (optimize directly) |

For simple/ICIO tasks: use checklist, skip numerical scoring.
- ✓ Instruction clear?
- ✓ Context sufficient?
- ✓ Input data provided?
- ✓ Output format specified?

---

## Output Format

### BROKE Scoring Output

```
【B - Background】[Low/Medium/High]
  ✓ [what's present]
  ✗ [what's missing]

【R - Role】[Low/Medium/High/Optional]
  ✓ [what's present]
  ✗ [what's missing]

【O - Objective】[Low/Medium/High]
  ✓ [what's present]
  ✗ [what's missing]

【K - Key Results】[Low/Medium/High]
  ✓ [what's present]
  ✗ [what's missing]

【E - Evolution】[Low/Medium/High/Optional]
  ✓ [what's present]
  ✗ [what's missing]

Overall: [Low/Medium/High]

Main issues:
1. [biggest gap]
2. [second biggest]

Suggestions:
1. [specific improvement]
2. [specific improvement]
```

### CRISPE Scoring Output

```
【C - Capacity & Role】[Low/Medium/High]
  ✓ [what's present]
  ✗ [what's missing]

【I - Insight】[Low/Medium/High]
  ✓ [what's present]
  ✗ [what's missing]

【S - Statement】[Low/Medium/High]
  ✓ [what's present]
  ✗ [what's missing]

【P - Personality】[Low/Medium/High]
  ✓ [what's present]
  ✗ [what's missing]

【E - Experiment】[Low/Medium/High]
  ✓ [what's present]
  ✗ [what's missing]

Overall: [Low/Medium/High]

Main issues:
1. [biggest gap]
2. [second biggest]

Suggestions:
1. [specific improvement]
2. [specific improvement]
```

### ICIO Checklist Output

```
【Checklist】
  ✓/✗ Instruction - [clear/vague/missing]
  ✓/✗ Context - [sufficient/insufficient/missing]
  ✓/✗ Input Data - [provided/missing]
  ✓/✗ Output Indicator - [specified/vague/missing]

Status: [Complete/Needs work]

Suggestions:
1. [specific improvement]
```
