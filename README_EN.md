# Prompt Architect

> AI agent skill that coaches prompt design using **BROKE**, **CRISPE**, and **ICIO** frameworks.

[中文](README.md)

A structured skill for AI coding agents (Antigravity / Cursor / similar) that helps users design, optimize, and evaluate high-quality prompts through guided frameworks — not by generating prompts blindly, but by **teaching users to express intent clearly**.

## Core Philosophy

**Focus on Type 2 prompts** — prompts that help AI understand human intent. These have lasting value regardless of model improvements. Type 1 prompts (compensating for AI weakness) become obsolete as models evolve.

## Features

- 🎯 **Intent Detection** — Automatically recognizes Design / Optimize / Evaluate / Quick modes
- 🔀 **Smart Framework Selection** — Routes to the right framework based on task complexity
- 📊 **Completeness Scoring** — 3-tier assessment (Low → Deep guidance, Medium → Supplement, High → Fine-tune)
- 📝 **Structured Output** — Clean, labeled prompt generation using framework templates
- 🎓 **Teach After Generate** — Every prompt comes with a key insight explaining what mattered most
- 🔁 **Feedback-Driven Iteration** — Maps user complaints to specific framework elements for targeted fixes
- 🛡️ **Safety Rules** — Auto-appends disclaimers for medical/legal/financial prompts

## Frameworks

| Framework | Best For | Elements |
|-----------|----------|----------|
| **BROKE** | Most tasks (recommended) | **B**ackground · **R**ole · **O**bjective · **K**ey Results · **E**volution |
| **CRISPE** | Professional consultations | **C**apacity & Role · **I**nsight · **S**tatement · **P**ersonality · **E**xperiment |
| **ICIO** | Simple/direct tasks | **I**nstruction · **C**ontext · **I**nput Data · **O**utput Indicator |

## Installation

### Antigravity / Gemini

Place the entire directory under your skills path:

```
~/.gemini/config/skills/prompt-architect/
```

Or in your project's `.agents/skills/` directory for project-scoped usage.

### Claude Code

Place the entire directory under your skills path:

```
~/.claude/skills/prompt-architect/
```

Or in your project's `.claude/skills/prompt-architect/` directory for project-scoped usage.

### Codex CLI

Place the entire directory under your skills path:

```
~/.codex/skills/prompt-architect/
```

Or in your project's `.codex/skills/prompt-architect/` directory for project-scoped usage.

### Cursor

Place in `.cursor/skills/prompt-architect/` in your project root, or configure in your global skills path.

## Usage

Once installed, the skill activates automatically when you:

- Ask to **design** a prompt: `"帮我写一个prompt"` / `"design a prompt for..."`
- Ask to **optimize** a prompt: `"优化这个prompt"` / `"improve this prompt"`
- Ask to **evaluate** a prompt: `"评估这个prompt"` / `"score this prompt"`
- Request **quick mode**: `"快速模式"` for simple tasks

## Project Structure

```
prompt-architect/
├── SKILL.md                          # Core agent workflow (always loaded)
├── EVOLUTION.md                      # Maintenance policy & evolution strategy
├── ROADMAP.md                        # Feature backlog
├── CHANGELOG.md                      # Version history
├── eval/                             # Evaluation suite
│   ├── spec.md                       # Eval rubric
│   ├── cases.yaml                    # Golden behavioral test cases
│   └── run-prompt.md                 # Copy-paste eval runner prompt
└── reference/                        # On-demand reference materials
    ├── frameworks.md                 # Framework deep-dive
    ├── templates.md                  # Scene-specific prompt templates
    ├── scoring.md                    # Completeness scoring guide
    ├── examples.md                   # End-to-end examples
    └── production/                   # Production deployment patterns
        └── system-user-split.md      # System vs user prompt architecture
```

### Architecture: Four-Layer Separation

| Layer | Loaded During Coaching? | Purpose |
|-------|------------------------|---------|
| **Core** (`SKILL.md`) | ✅ Always | Agent workflow, intent detection, output generation |
| **Reference** (`reference/`) | 📎 On demand | Deep-dive materials, templates, examples |
| **Eval** (`eval/`) | ❌ Never | Behavioral testing & verification |
| **Meta** (`EVOLUTION.md`, etc.) | ❌ Never | Maintenance docs for skill maintainers |

## Evaluation

Run the eval suite to verify skill behavior:

1. Open a fresh agent session with the skill loaded
2. Copy the prompt from [`eval/run-prompt.md`](eval/run-prompt.md)
3. Compare outputs against [`eval/cases.yaml`](eval/cases.yaml) using the rubric in [`eval/spec.md`](eval/spec.md)

See [EVOLUTION.md](EVOLUTION.md) for the full semi-automated eval loop design.

## Contributing

1. Check the [ROADMAP.md](ROADMAP.md) for planned items
2. Follow the layer hierarchy: prefer `reference/production/` > `reference/` > `SKILL.md`
3. Add eval cases for any testable behavior changes
4. Update [CHANGELOG.md](CHANGELOG.md) with semver

### Extension Playbook

- **Add a production topic**: Create file in `reference/production/`, optionally reference from `SKILL.md`
- **Change core workflow**: Edit `SKILL.md` → update `reference/examples.md` → update `eval/cases.yaml` → run eval → CHANGELOG
- **Promote reference → core**: Only when ≥3 eval-relevant sessions show agents miss the pattern

## Version

Current: **v1.1.0** — See [CHANGELOG.md](CHANGELOG.md) for full history.
