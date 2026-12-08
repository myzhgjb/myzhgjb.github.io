---
title: 长任务 Agent 的上下文窗口不够用？我写了个预算规划器，给每条消息算「保留价值」
date: 2026-12-08
tags: [AI Agent, 上下文工程, Python, 开源, LLM]
summary: 从 GitHub Trending 上的 FreeHand 得到启发，我独立重写了一个零依赖的上下文预算规划器：给每条消息打分，在 token 预算内决定保留、压缩、摘要还是丢弃。
cover: https://raw.githubusercontent.com/myzhgjb/context-budget-planner/master/screenshots/02-demo.png
---

最近刷 GitHub Trending，看到微软的 **FreeHand** 很火——它的核心主张挺反直觉：不靠堆更多 token，而是让模型自己管理上下文。一句话概括：用约 200 词的运行时描述和一个 bash 工具，让前沿模型自主决定记什么、忘什么。

我盯着这个思路想了半天：**「自主管理上下文」这件事，一定要靠大模型吗？**

## 为什么需要预算规划

跑长任务 Agent 的人都遇到过这个场景：聊到 30 轮，前面塞进去的工具输出、文档片段、历史对话把窗口撑得满满当当。结果就是两种翻车——要么直接超窗口报错，要么关键信息被淹没在一堆噪声里，模型开始胡说。

FreeHand 的解法是让 LLM 自己判断。但这条路有个问题：**不可控、不可测、依赖模型状态**。我想做一个确定性的版本——把「上下文管理」当成一个资源分配问题，用规则算清楚每条消息值不值得留下。

## 做法：给每条消息打「保留价值分」

我把上下文里的每条消息抽象成五元组：`role / content / tokens / ts / priority`。然后设计一个评分函数：

```
score = 角色权重 × 优先级 × 时间衰减 × 位置微增益
```

- **角色权重**：system 消息给 1000（必留），user 12，assistant 8，tool 只有 4（工具输出最容易被牺牲）。
- **时间衰减**：半衰期可调，越老的消息分越低。
- **位置微增益**：同分时，新的略微优先。

有了分数，规划器在预算内依次决策：预算够就 KEEP；工具输出太长就 COMPRESS（抽错误行 + 首尾行，中间省略）；低价值旧消息做 SUMMARIZE 或干脆 DROP。

还有一个坑必须处理：**如果 system + 最近 N 轮本身就超预算怎么办？** 我加了一个迭代裁剪循环，从最旧的非系统消息开始砍，直到总量回到预算内。这个逻辑写了三遍才写对——第一版按比例裁，结果 token 估算非线性，裁完还是超。

## 实测输出

跑 demo 的效果（真实输出，不是我编的）：

```
== 上下文预算规划器 ==
budget=480 used=461 ratio=96% | keep=8

逐条决策：
  m0001 system   keep        15 tok | 保护消息（系统/最近轮次）
  m0005 user     keep         6 tok | 价值分 74.7，预算充足
  m0003 tool     keep       247 tok | 价值分 16.1，预算充足
  m0006 tool     compress    24 tok | 工具结果超长，压缩后保留
```

每条决策都带理由，方便审计——这是我用规则方案而非 LLM 方案的核心原因。

![demo 运行截图](https://raw.githubusercontent.com/myzhgjb/context-budget-planner/master/screenshots/02-demo.png)

14 项单元测试全过，包括「预算充足时不压缩」「保护消息裁剪后不越界」「低优先级消息被丢弃」等边界。

## 和 FreeHand 的差距

说清楚边界：这个项目**不是** FreeHand 的替代品。它不接 LLM、不做语义级摘要（只做结构化抽取）、不管工具执行。它解决的只有一个子问题——**在固定预算下如何分配上下文**。

FreeHand 让模型自己判断，灵活但不可控；我做的是规则兜底，可控但不智能。真实系统里两者可以配合：规则先圈定候选集，再让模型在候选集里做语义摘要。

## 链接

- 参考项目：https://github.com/microsoft/FreeHand
- 我的重写：https://github.com/myzhgjb/context-budget-planner
- 技术栈：纯 Python 标准库，零依赖，300+ 行，14 项单测

仓库里有两种截图：单测真实输出 + demo 真实输出，都是用微软雅黑渲染的中文，不会出现方块乱码。
