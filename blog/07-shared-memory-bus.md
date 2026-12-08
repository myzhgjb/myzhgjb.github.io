---
title: 多 Agent 协作，记忆往哪放？我写了个带版本锁和检索的共享记忆总线
date: 2026-12-08
tags: [AI Agent, 多智能体, 共享记忆, Python, 开源]
summary: 从 Hacker News 上 ClickHouse 开源的 loom 得到启发，独立重写了一个零依赖的共享记忆总线：命名空间隔离、乐观锁、TTL 过期、BM25 检索全都有。
cover: https://raw.githubusercontent.com/myzhgjb/shared-memory-bus/master/screenshots/02-demo.png
---

在 Hacker News 上刷到 ClickHouse 开源的 **loom**——给 AI Agent 提供共享内存、文档搜索和代码索引。这个定位一下子戳中了我：多 Agent 系统里，状态共享一直是最烦的那块。

## 多 Agent 共享记忆的三个坑

我梳理了一下，至少要解决三个问题：

1. **隔离**：A Agent 的记忆不能串到 B Agent 那里。
2. **并发**：两个 Agent 同时改一条记录，后写的不能悄悄覆盖先写的。
3. **检索**：存进去容易，找回来难——尤其中文没有空格，关键词匹配经常失效。

loom 的解法是套 ClickHouse 存储引擎。我想做个轻量的：**纯内存、纯标准库、可单测**。

## 设计：四个模块搞定

- **命名空间**：每个 Agent 一个 namespace，`create_namespace()` 时登记 owner。
- **乐观锁**：`write()` 可传 `expected_version`，版本对不上直接抛 `ConflictError`。
- **TTL**：写记忆时带过期时间，读取时惰性判断是否过期，过期即删。
- **检索**：BM25 风格打分（词频 × 逆文档频率）+ 标签加成 + 热度加成。

这里踩了个有意思的坑：**中文分词**。CJK 连续串如果整段当一个词，查「向量检索」根本命中不了「向量检索在问答中效果好」。我把中文串拆成 bigram（相邻二字词组），问题就解决了。

还有个隐蔽 bug：最初 `write()` 返回的是内部记录的引用，结果调用方拿着 v1 的引用，记录被更新到 v2 后引用里的版本号也跟着变了，导致乐观锁测试全乱。改成返回 `copy(rec)` 快照才对。

## 实测输出

```
== 共享记忆总线 ==
命名空间: ['research', 'writing']
乐观锁: conclusion version conflict: expected 1, got 2
检索 '检索 rag'（TTL 已过期条目被排除）：
  findings     score=9.4735  matched=['rag', '检索']
统计: {'namespaces': 2, 'records': 5, 'audit_events': 9}
```

![demo 运行截图](https://raw.githubusercontent.com/myzhgjb/shared-memory-bus/master/screenshots/02-demo.png)

18 项单测全过，覆盖命名空间隔离、CAS 冲突、TTL 过期、中文检索、快照恢复等。

## 和 loom 的差距

loom 是基于 ClickHouse 的分布式方案，支持向量检索和代码符号索引；我这个是单机内存版，只有 BM25 关键词检索 + bigram 分词，持久化靠内存快照导出。定位不同：loom 是生产级基础设施，我这个是「共享记忆最小可用内核」，适合嵌入到轻量级 Agent 里。

## 链接

- 参考项目：https://github.com/ClickHouse/loom（HN 讨论：news.ycombinator.com/item?id=50591960）
- 我的重写：https://github.com/myzhgjb/shared-memory-bus
- 技术栈：纯 Python 标准库，零依赖，340+ 行，18 项单测
