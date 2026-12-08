---
title: 别让 LLM 决定每一步——我写了个纯 Python 的 A* 目标规划器
date: 2026-12-08
tags: [AI Agent, GOAP, 规划算法, Python, 开源]
summary: 从 Embabel 的 GOAP 设计得到启发，独立重写了一个确定性目标规划器：代码定义动作和成本，A* 搜索最短路径，还能回放校验和动作门禁。
cover: https://raw.githubusercontent.com/myzhgjb/goal-planner/master/screenshots/02-demo.png
---

稀土掘金上有篇盘点 Java Agent 生态的文章，里面提到 Embabel——Spring 之父 Rod Johnson 的作品。它的核心主张很硬核：**「不能凭 vibe-code 编写严肃软件」**，规划应该由代码兜底，而不是让 LLM 决定每一步。

这就是 GOAP（Goal-Oriented Action Planning）。我决定用纯 Python 重写一个最小内核。

## 核心：状态是 frozenset，规划是 A*

一个动作定义为：

```
Action(name, requires, adds, removes, cost)
```

满足 `requires` 就能执行，执行后把 `adds` 加进状态、删掉 `removes`。状态用 `frozenset` 表示——不可变、可哈希，避免共享可变状态导致的诡异 bug。

规划用 A* 搜索：

```
f = g（累计成本）+ h（缺失事实数 × 最小动作成本）
```

启发式 h 是**可采纳的**（不高估），所以 A* 保证找到最优解。另外加了循环剪枝（状态无变化就跳过）、深度上限、扩展节点上限，防止搜索爆炸。

## 最有用的是「回放校验」

`validate()` 会逐步重放规划：检查每步前置条件是否满足、动作是否存在、终态是否覆盖目标。还能注入 `check(name)` 门禁函数——比如「禁止加急采购」，验证是否存在替代方案。

这个功能在实际 Agent 里特别重要：**规划出来了，执行前再校验一遍**，防止动作库中途变更导致规划失效。

## 实测输出

```
== 确定性目标规划器 ==
规划成本 5.0，扩展节点 8，步数 3
路径：
  1. 加急采购 (+库存充足)  [cost=3.0]
  2. 生产 (+成品完成)  [cost=1.0]
  3. 发货 (+已发货)  [cost=1.0]
回放校验通过: True

加急采购被门禁拒绝时，替代方案校验: True
不可达目标: 无法从 ['需求确认'] 规划到 ['老板签字']
```

![demo 运行截图](https://raw.githubusercontent.com/myzhgjb/goal-planner/master/screenshots/02-demo.png)

14 项单测全过，包括「最便宜路径优先」「循环动作跳过」「门禁校验」等。

## 和 Embabel 的差距

Embabel 是完整 Java 框架，动作是类型化领域对象，还接 LLM 和 MCP；我用字符串事实代替领域对象，不接任何外部服务。定位是「确定性规划最小内核」——可以嵌进任何需要规划能力的 Python Agent，但不提供框架级能力。

## 链接

- 参考项目：https://github.com/embabel/embabel-agent
- 出处：稀土掘金《2026 年 Java AI Agent 生态全景盘点》https://juejin.cn/post/7709344829042163747
- 我的重写：https://github.com/myzhgjb/goal-planner
- 技术栈：纯 Python 标准库，零依赖，300 行，14 项单测
