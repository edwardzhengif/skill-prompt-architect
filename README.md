# Prompt Architect

> AI 代理技能：基于 **BROKE**、**CRISPE**、**ICIO** 框架的提示词设计教练。

[English](README_EN.md)

---

一个面向 AI 编码代理（Antigravity / Cursor 等）的结构化技能，帮助用户设计、优化、评估高质量提示词。不是盲目生成提示词，而是**教会用户如何清晰地向 AI 表达意图**。

## 核心理念

聚焦 **Type 2 提示词** — 帮助 AI 理解人类意图的提示词，这类提示词有持久价值。Type 1 提示词（弥补 AI 能力不足）将随模型进化而过时。

## 功能特性

- 🎯 **意图检测** — 自动识别 设计 / 优化 / 评估 / 快速 四种模式
- 🔀 **智能框架选择** — 根据任务复杂度路由到合适的框架
- 📊 **完整性评分** — 三级评估（低 → 深度引导、中 → 补充、高 → 微调）
- 📝 **结构化输出** — 使用框架标签生成清晰、规范的提示词
- 🎓 **生成即教学** — 每次生成后附带一句关键洞察，说明核心改进点
- 🔁 **反馈驱动迭代** — 将用户反馈映射到具体框架元素，定向修复
- 🛡️ **安全规则** — 为医疗/法律/金融类提示词自动附加免责声明

## 框架一览

| 框架 | 适用场景 | 要素 |
|------|----------|------|
| **BROKE** | 大多数任务（推荐） | **B**ackground 背景 · **R**ole 角色 · **O**bjective 目标 · **K**ey Results 关键结果 · **E**volution 迭代 |
| **CRISPE** | 专业咨询（医疗、法律、财务） | **C**apacity & Role 身份 · **I**nsight 洞察 · **S**tatement 任务 · **P**ersonality 风格 · **E**xperiment 实验 |
| **ICIO** | 简单直接的任务 | **I**nstruction 指令 · **C**ontext 上下文 · **I**nput Data 输入 · **O**utput Indicator 输出 |

## 安装

### Antigravity / Gemini

将整个目录放到技能路径下：

```
~/.gemini/config/skills/prompt-architect/
```

或放到项目的 `.agents/skills/` 目录下（项目级作用域）。

### Claude Code

将整个目录放到技能路径下：

```
~/.claude/skills/prompt-architect/
```

或放到项目的 `.claude/skills/prompt-architect/` 目录下（项目级作用域）。

### Codex CLI

将整个目录放到技能路径下：

```
~/.codex/skills/prompt-architect/
```

或放到项目的 `.codex/skills/prompt-architect/` 目录下（项目级作用域）。

### Cursor

放到项目根目录的 `.cursor/skills/prompt-architect/`，或配置到全局技能路径中。

## 使用方式

安装后，技能在以下场景自动激活：

- **设计**提示词：`"帮我写一个prompt"` / `"设计一个提示词"`
- **优化**提示词：`"优化这个prompt"` / `"改进一下"`
- **评估**提示词：`"评估这个prompt"` / `"给这个打个分"`
- **快速模式**：`"快速模式"` 用于简单任务

## 项目结构

```
prompt-architect/
├── SKILL.md                          # 核心代理工作流（始终加载）
├── EVOLUTION.md                      # 维护策略与演进规则
├── ROADMAP.md                        # 功能路线图
├── CHANGELOG.md                      # 版本变更日志
├── eval/                             # 评估套件
│   ├── spec.md                       # 评估维度与判定标准
│   ├── cases.yaml                    # 黄金行为测试用例
│   └── run-prompt.md                 # 可复制粘贴的评估运行提示词
└── reference/                        # 按需加载的参考资料
    ├── frameworks.md                 # 框架深度解析
    ├── templates.md                  # 场景提示词模板
    ├── scoring.md                    # 完整性评分指南
    ├── examples.md                   # 端到端示例
    └── production/                   # 生产部署模式
        └── system-user-split.md      # 系统/用户提示词拆分架构
```

### 架构：四层分离

| 层级 | 教练时加载？ | 职责 |
|------|-------------|------|
| **核心层** (`SKILL.md`) | ✅ 始终 | 代理工作流、意图检测、输出生成 |
| **参考层** (`reference/`) | 📎 按需 | 深度资料、模板、示例 |
| **评估层** (`eval/`) | ❌ 不加载 | 行为测试与验证 |
| **元数据层** (`EVOLUTION.md` 等) | ❌ 不加载 | 仅供技能维护者使用 |

## 评估

运行评估套件验证技能行为：

1. 打开一个加载了此技能的全新代理会话
2. 复制 [`eval/run-prompt.md`](eval/run-prompt.md) 中的提示词
3. 将输出与 [`eval/cases.yaml`](eval/cases.yaml) 对照，使用 [`eval/spec.md`](eval/spec.md) 中的评分标准判定

完整的半自动化评估循环设计见 [EVOLUTION.md](EVOLUTION.md)。

## 贡献指南

1. 查看 [ROADMAP.md](ROADMAP.md) 了解计划中的功能
2. 遵循层级优先级：`reference/production/` > `reference/` > `SKILL.md`
3. 为可测试的行为变更添加评估用例
4. 更新 [CHANGELOG.md](CHANGELOG.md)，遵循语义化版本

### 扩展规则

- **新增生产主题**：在 `reference/production/` 创建文件，仅在成为默认行为触发时才在 `SKILL.md` 中引用
- **修改核心工作流**：编辑 `SKILL.md` → 更新 `reference/examples.md` → 更新 `eval/cases.yaml` → 运行评估 → CHANGELOG
- **参考层提升至核心层**：仅当 ≥3 次评估相关会话表明代理在没有该规则时出错

## 版本

当前版本：**v1.1.0** — 完整历史见 [CHANGELOG.md](CHANGELOG.md)。
