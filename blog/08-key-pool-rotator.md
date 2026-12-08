---
title: Agent 又双叒被 429 限流了？我写了个密钥池轮换器，自动换 key 还会算账
date: 2026-12-08
tags: [AI Agent, API限流, 工程实践, Python, 开源]
summary: 从 Reddit r/LocalLLaMA 上 blank 项目的多 key 池化得到启发，独立重写了一个确定性密钥状态机：429 退避、401 封禁、熔断、备用模型回退、成本记账。
cover: https://raw.githubusercontent.com/myzhgjb/key-pool-rotator/master/screenshots/02-demo.png
---

Reddit 上有个叫 **blank** 的开源 Agent harness，它的一个细节让我印象很深：**池化多个 API key，遇到 401/402/403/429 自动轮换，还能回退备用模型**。

这个需求太真实了。单 key 跑 Agent，撞上限流就全线停摆；手动换 key 又很蠢——明明是确定性的错误码处理，为什么要人盯？

## 状态机设计

我把它抽成一个三态状态机：

- **READY**：可用
- **COOLDOWN**：限流/服务端错误，指数退避（base × 2ⁿ，封顶 max_backoff）
- **BANNED**：401/403 认证失败、402 额度耗尽、或连续失败超阈值（熔断）

选取策略支持三种：round_robin / least_used / random。全部不可用时抛 `ExhaustedError`，或者 `wait=True` 等冷却结束。

几个刻意的设计：

1. **可注入时钟**：`clock` 参数让测试能推进时间，不用真 sleep。
2. **成本记账**：每次调用记 tokens 和 cost，能算总成本，还能设 spend limit 护栏。
3. **故障转移链**：多个 KeyPool 串起来，主池挂了自动切备用池。

## 实测输出

```
== API 密钥池轮换器 ==
首次获取: key-alpha (picked by round_robin)
上报 429: key-alpha 进入 cooldown
轮换获取: key-beta (picked by round_robin)
冷却后: key-gamma
上报 401: key-gamma 被封禁
备用模型回退: key-alpha
健康状态:
  key-alpha   ready     req=1 tok=1200 cost=0.0200
  key-beta    ready     req=1 tok=800  cost=0.0150
  key-gamma   banned    req=1 tok=0    cost=0.0000
总成本: 0.0350
```

![demo 运行截图](https://raw.githubusercontent.com/myzhgjb/key-pool-rotator/master/screenshots/02-demo.png)

14 项单测全过，包括退避到期恢复、熔断、成本护栏拦截等。

## 和 blank 的差距

blank 是完整的桌面 + TUI Agent harness，密钥轮换只是它内嵌的一个能力；我这个只做「密钥故障转移」这一件事，纯状态机、不接真实 HTTP、不持久化配置。好处是能单测、能嵌进任何 Python Agent 里。

## 链接

- 参考项目：blank（Reddit r/LocalLLaMA）— https://www.reddit.com/r/LocalLLaMA/comments/1xqv1d1/
- 我的重写：https://github.com/myzhgjb/key-pool-rotator
- 技术栈：纯 Python 标准库，零依赖，330 行，14 项单测
