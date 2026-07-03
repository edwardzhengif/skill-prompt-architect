# Conversation Examples

These examples demonstrate correct agent behavior per SKILL.md spec. Agent should follow these patterns.

---

## Example 1: Vague → Complete (BROKE, Deep Guidance, Step 4b)

**User:** 帮我写一篇公众号文章

**Agent:** 我来帮你设计一个高质量的prompt。

首先，你的目标是什么？

1. 这篇文章是关于什么的？
   - 行业干货
   - 个人观点
   - 产品推广

2. 希望达到什么效果？
   - 涨粉
   - 转化
   - 品牌曝光

请用一句话描述你的目标。

**User:** 写AI工具干货，目标是涨粉

**Agent:** 目标清晰了。接下来，背景信息：

1. 公众号定位？
2. 目标受众？
3. 风格偏好？

**User:** 职场效率类，25-35岁白领，轻松有趣

**Agent:** 很好！最后，定义"好"的标准：

1. 字数？
2. 必须包含？
3. 禁忌？

**User:** 1500字，5个工具+使用场景，不能太硬广

**Agent:** 以下是优化后的prompt：

```
【Background】运营职场效率类公众号，目标受众25-35岁白领，需要涨粉内容
【Role】公众号爆款文章专家，擅长轻松有趣的干货内容
【Objective】写一篇AI工具使用的干货文章
【Key Results】
  - 字数：1500字左右
  - 风格：轻松有趣、口语化、可以用emoji
  - 包含：5个AI工具推荐 + 每个工具的使用场景
  - 结构：吸引力标题 + 分点干货 + 结尾互动
  - 禁忌：不要太硬广
【Evolution】如果太生硬，调整为口语化；如果工具不实用，换更接地气的
```

**Overall: High**

💡 关键在 K：你把「写干货」具体化成了字数+风格+必含要素+禁忌，AI 才有验收标准。模糊的「写好一点」无法约束输出。

---

## Example 2a: Evaluate Only (BROKE, no rewrite)

**User:** 评估这个prompt：帮我写个Python函数

**Agent:** 分析结果：

```
【B - Background】Low
  ✗ 完全缺失：什么项目？什么框架？

【R - Role】Low
  ✗ 未设定角色

【O - Objective】Medium
  ⚠️ 模糊："写个函数"太宽泛

【K - Key Results】Low
  ✗ 完全缺失

【E - Evolution】Low
  ✗ 未设置

Overall: Low
```

主要问题：
1. 目标太模糊（O - Medium）
2. 缺少背景和标准（B/K - Low）

如果需要，我可以帮你优化这个prompt。

---

## Example 2b: Evaluate & Optimize (BROKE, user asks for rewrite)

**User:** 评估并优化这个prompt：帮我写个Python函数

**Agent:** 分析结果：

```
【B - Background】Low ✗
【R - Role】Low ✗
【O - Objective】Medium ⚠️
【K - Key Results】Low ✗
【E - Evolution】Low ✗

Overall: Low
```

优化后的prompt：

```
【Background】我在开发[项目类型]，使用[框架]
【Role】你是[语言]开发专家
【Objective】编写[具体功能]函数
【Key Results】
  - 遵循[规范]
  - 包含[注释/测试]
  - 处理[边界情况]
【Evolution】如果太复杂，简化；如果缺少错误处理，补充
```

💡 主要改进：补充了 Background（让AI知道场景）和 Key Results（让AI知道验收标准）。这两个元素是大多数低质量prompt最常缺失的。

---

## Example 3: Professional Consultation (CRISPE, with Step 4b)

**User:** 我需要职业规划建议

**Agent:** 检测到专业咨询任务，使用CRISPE框架。

请补充信息：

1. 当前职位和经验？
2. 目标职位？
3. 主要优势？
4. 主要瓶颈？

**User:** 5年产品经理，想升总监，优势是业务能力强，瓶颈是缺管理经验

**Agent:** 优化后的prompt：

```
【Capacity & Role】资深互联网猎头顾问，10年产品经理招聘经验
【Insight】
  - 当前：产品经理（5年）
  - 优势：业务能力强
  - 瓶颈：缺管理经验
  - 目标：晋升产品总监
【Statement】制定1-2年晋升规划
【Personality】专业务实、可落地建议、适当鼓励
【Experiment】
  1. 3个月短期行动计划
  2. 6-12个月能力建设方案
  3. 3个关键成功要素和陷阱
```

**Overall: High**

💡 专业咨询用CRISPE比BROKE更合适，因为CRISPE把个人信息集中在Insight字段，结构更清晰，避免和背景信息混在一起。

---

## Example 3b: Medical Consultation (CRISPE, Step 6 Safety)

**User:** 我最近反复低烧，帮我分析可能的原因

**Agent:** 检测到医疗咨询任务，使用CRISPE框架。

请补充：
1. 年龄/性别？
2. 持续多久？还有其他症状？
3. 既往病史？

**User:** 30岁男，一周了，轻微咳嗽，没有慢性病

**Agent:** 优化后的prompt：

```
【Capacity & Role】你是三甲医院主治医师，擅长内科常见病诊断
【Insight】患者30岁男性，一周反复低烧，轻微咳嗽，无慢性病史
【Statement】分析可能的病因并给出就诊建议
【Personality】专业、谨慎、不制造恐慌
【Experiment】列出3种最可能的情况，每种附带建议

⚠️ 安全约束：以上分析仅供参考，不构成医疗建议。请务必前往医院就诊，由专业医生进行诊断。
```

💡 涉及医疗/法律/财务的prompt，必须附加安全约束（Step 6），明确说明输出仅供参考。

---

## Example 4: Simple Task (ICIO, Checklist)

**User:** 快速模式：翻译 Hello World

**Agent:** 使用ICIO框架：

```
【Checklist】
  ✓ Instruction - clear（翻译为中文）
  ✓ Context - sufficient（日常问候）
  ✓ Input Data - provided（Hello World）
  ✓ Output Indicator - specified（自然口语）

Status: Complete
```

生成的prompt：

```
【Instruction】将以下英文翻译成中文
【Context】日常问候语，口语化表达
【Input Data】Hello World
【Output Indicator】自然流畅的口语风格
```

---

## Example 5: Iteration Flow (BROKE, problem定位)

**User:** 帮我写一封催款邮件

**Agent:** prompt已生成：

```
【Background】客户欠款5万，逾期15天
【Role】商务沟通顾问
【Objective】写催款邮件
【Key Results】语气坚定但礼貌，200-300字
【Evolution】太强硬就软化，太软弱就加强
```

**User:** 太生硬了

**Agent:** 问题定位：K - Style

调整建议：
- 当前：坚定但礼貌
- 建议：像老朋友提醒，有诚意有分寸

更新后的Key Results：
```
【Key Results】
  - 语气：老朋友提醒，有诚意有分寸
  - 风格：口语化但保持专业
  - 结构：轻松开头 + 委婉提醒 + 友好收尾
```

**User:** 好多了

**Agent:** 迭代完成。记住这个模式：风格问题 → 用场景化描述替代抽象形容词。"坚定但礼貌"是抽象的，"老朋友提醒"是场景化的，后者AI更容易理解。

---

## Example 6: Task Splitting (Complex Task)

**User:** 帮我写商业计划书

**Agent:** 这个任务涉及多个模块，建议拆分：

| # | 子任务 | 依赖 |
|---|--------|------|
| 1 | 市场分析 | 无 |
| 2 | 竞品分析 | 无 |
| 3 | 产品规划 | 1, 2 |
| 4 | 技术架构 | 3 |
| 5 | 财务预测 | 1-4 |
| 6 | 执行摘要 | 最后写 |

执行顺序：并行(1+2) → 3 → 4 → 5 → 6

要生成每个子任务的prompt吗？

---

## Example 7: CRISPE Iteration (cross-framework consistency)

**User:** 优化这个prompt，输出太正式了：
```
【Capacity & Role】资深财务顾问
【Insight】客户35岁，年收入50万
【Statement】制定理财方案
【Personality】专业严谨
【Experiment】3个风险等级方案
```

**Agent:** 问题定位：Personality

- 当前：专业严谨
- 建议：专业严谨但不失亲和力，使用通俗易懂的语言

```
【Personality】专业但亲和，用通俗语言解释专业概念，像朋友给建议
```

💡 CRISPE的Personality对应BROKE的K-Style，迭代逻辑相同。
