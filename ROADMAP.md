# Prompt Architect — Roadmap

Product-layer and reference extensions. Core workflow changes go through eval + CHANGELOG.

**Status key:** `[ ]` planned · `[~]` in progress · `[x]` done

---

## Production Layer (`reference/production/`)

| Status | Topic | File | Notes |
|--------|-------|------|-------|
| [x] | System vs user prompt split | `system-user-split.md` | API / agent deployment |
| [ ] | Few-shot design patterns | `few-shot-patterns.md` | When to use examples vs criteria |
| [ ] | Multi-turn conversation prompts | `multi-turn-design.md` | Stateful chat, memory boundaries |
| [ ] | Tool-use / function-calling prompts | `tool-use-prompts.md` | Structured outputs, JSON mode |
| [ ] | Evaluation prompts (LLM-as-judge) | `eval-prompts.md` | Rubric design for automated QA |

## Reference Layer (`reference/`)

| Status | Topic | Target | Notes |
|--------|-------|--------|-------|
| [ ] | Chinese platform templates | `templates.md` | 小红书 / 公众号 / 抖音 variants |
| [ ] | Code review prompt templates | `templates.md` | Align with dev workflow |
| [ ] | Tier → guidance mode mapping examples | `scoring.md` | Edge cases at Medium/High boundary |

## Core Layer (`SKILL.md`) — high bar for changes

| Status | Topic | Trigger to implement |
|--------|-------|----------------------|
| [ ] | Explicit "optimize existing prompt" diff output | Eval case demand |
| [ ] | Image / multimodal prompt section | User requests ≥5 |

## Meta / Tooling

| Status | Topic | File |
|--------|-------|------|
| [x] | Eval spec + golden cases | `eval/spec.md`, `eval/cases.yaml` |
| [x] | Evolution policy | `EVOLUTION.md` |
| [ ] | Cursor Automation for scheduled eval | External automation repo |

---

## How to add an item

1. Add row here with `[ ]`
2. Implement in correct layer (production > reference > core)
3. Add eval case if behavior is testable
4. Mark `[x]`, update CHANGELOG
