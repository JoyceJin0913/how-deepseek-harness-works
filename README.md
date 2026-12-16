<div align="center">

# How DeepSeek Harness Works

**DeepSeek Harness 架构学习笔记 — 深度拆解「Everything is a Plugin」**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)
[![Source: TypeScript](https://img.shields.io/badge/Source-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
[![Docs](https://img.shields.io/badge/Docs-1_chapter-orange?style=flat-square)](#专题深入)

</div>

> ⚖️ **声明 / Disclaimer**：本项目是基于 **DeepSeek Harness 开源源码（MIT 协议）与官方文档**的教育性架构分析。DSH 是开源项目，因此本文所有结论都直接引用真实源码与官方文档（`docs/architecture.md`、`docs/subsystems/*`），**不涉及逆向、不依赖泄露快照、不保证与未来版本完全一致**。文中「原文」均指官方文档原句。

DeepSeek Harness（DSH）是 DeepSeek 官方的 **Agent 框架（Harness）**，而不是一个写死的 Agent CLI。它的核心主张就是仓库简介那句话：**Everything is a Plugin**（一切皆插件）。

与 Claude Code、Codex 这类「单体 Agent」最大的不同是：DSH **没有特权内核**——模型适配器、工具注册表、会话日志、甚至 agent loop 本身都是插件，都能从配置里替换。理解它，等于理解「一个可组合、可扩展的 Agent 运行时」该怎么设计。

## 🏗️ 系统架构

```mermaid
graph TB
    Entry[profile / bundle / patch 组合] --> Tree[Cordis 插件树]
    Tree --> Session[core/session 事件日志]
    Tree --> Agent[core/agent + agent-loop]
    Tree --> Tools[core/tools 工具注册表]
    Tree --> LLM[llm/llm 适配器 seam]
    Tree --> Seams[能力 seam：fs/sandbox/approval/shell/…]

    Agent --> Session
    Agent --> Tools
    Agent --> LLM

    Tools --> Pipeline[带把关执行流水线]
    Pipeline --> Approve[ctx.approval]
    Pipeline --> Sandbox[ctx.sandbox]

    Session --> Derive[deriveMessages 投影]
    Derive --> LLM
    Session --> Persist[SessionPersistence seam / JSONL]
```

## 🤔 这份源码为什么值得研究？

大多数 AI Agent 项目要么是「学术 demo」，要么是「闭源黑盒」。DSH 是第三种：**开源、可逐行读源码、且架构主张极端清晰**（无特权内核、一切皆插件）。它回答的问题比「怎么调一个 LLM」更深一层：

- 一个 Agent 框架怎么让「循环、工具、记忆、安全」全部可替换？
- 上下文怎么管理？—— DSH 的答案是**事件溯源**：会话日志是唯一真源，模型历史实时投影（`deriveMessages`），不搞后台提炼。
- 怎么让用户安全地放行真实操作？—— 沙箱、审批、凭据、文件门，全是独立 seam。
- 怎么组织一个上百包的 monorepo，还保持核心只有 6 个包？

## 🔍 从源码中发现的关键设计

> 以下内容均来自对开源源码与官方文档的直接阅读，每条结论有出处。

### 为什么说「没有特权内核」？

官方架构文档原话：

> **There is no privileged core to patch**: you extend dsh by mounting a plugin beside the others, and registrations are effects that unwind when their plugin unloads.

（**不存在需要打补丁的特权内核**：你扩展 dsh 的方式，是把插件挂载到其他插件旁边；各项注册都是副作用，会在其插件卸载时撤销。）

连 agent loop 都是插件——`agent-loop` 只是 `Agent` 接口的一个实现，扩展插件只依赖 `agent` 接口、从不依赖 `agent-loop` 实现，所以循环保持可替换。

### 上下文怎么处理？—— 事件溯源，而非提炼

> A `Session` is an append-only log of typed `SessionEvent`s — the single source of truth... The LLM message history is *derived* from the log, never stored separately.

（`Session` 是类型化 `SessionEvent` 的**只追加日志**——唯一真源……LLM 消息历史是从日志**派生**的，从不单独存储。）

铁律是「**模型可见即已记录**」（Model-visible means logged）：每个模型请求都能从日志重建。没有 Codex 那样的「后台提炼记忆文件」，模型历史就是 `deriveMessages()` 实时投影，太长了靠可选的 compaction 把一段 surface 换成摘要节点。

### 怎么保证安全？—— 全链路 seam，而非单一防线

DSH 的安全不是一条「确认框」，而是贯穿执行链路的独立能力：沙箱（进程约束）、审批（一次性用户批准）、凭据（配置里只存引用不存值）、文件门（`fs/*` 事件 + 写前读校验）、作用域隔离（`agent.ctx` / `isolate`）。每个都是可替换 provider。

### 怎么组织扩展？—— profile / bundle / patch

一个运行中的 `dsh` 是一棵插件树，由启动时按序叠加的层组合而成：

```
profile 的有序 bundles → cordis.patch.yml → home patch → --patch overlay
```

任何一行都能被你的 patch 替换。`dsh --profile web --dump-config` 打印最终树。

## 📚 专题深入

> 组织逻辑：**地基 → 核心脊柱 → 持久化与上下文 → 能力与安全 → 扩展 → 多 Agent 与编排 → 运行载体 → 可观测性与实践**。DSH 是「无特权内核、一切皆插件」，所以从「怎么把它搭起来」开始，再进核心循环，最后落到「怎么写插件」。

| # | 部分 | 章节 | 你会了解到 |
|---|------|------|-----------|
| 01 | Part 0 · 地基 | [概述](./docs/01-overview.md) ✅ | 定位、技术栈、6 条核心机制、数据流全景 |
| 02 | Part 0 · 地基 | [Cordis：插件框架](./docs/02-cordis.md) ✅ | 服务 / 类型化事件 / 可逆副作用 / context |
| 03 | Part 0 · 地基 | [组合系统](./docs/03-composition.md) ✅ | profile / bundle / patch 怎么拼出一棵插件树 |
| 04 | Part 1 · 核心脊柱 | [Agent 循环](./docs/04-agent-loop.md) ✅ | turn / step 生命周期、inbox、取消与错误恢复 |
| 05 | Part 1 · 核心脊柱 | [会话日志](./docs/05-session-log.md) ✅ | 事件溯源、SessionEventMap、surface、deriveMessages、fork/resume |
| 06 | Part 1 · 核心脊柱 | [系统提示词组装](./docs/06-system-prompt.md) ✅ | prompt sections、工具 schema 组装 |
| 07 | Part 1 · 核心脊柱 | [工具系统](./docs/07-tool-system.md) ✅ | ToolDefinition、defineTool DSL、带把关执行流水线 |
| 08 | Part 2 · 持久化与上下文 | [持久化](./docs/08-persistence.md) ✅ | SessionPersistence seam、JSONL、崩溃恢复、格式迁移 |
| 09 | Part 2 · 持久化与上下文 | [上下文工程](./docs/09-context-engineering.md) ✅ | compaction、token-meter、spill、**KV Cache/提示词缓存** |
| 10 | Part 2 · 持久化与上下文 | [跨会话上下文](./docs/10-cross-session.md) ✅ | session-reference、session-title、session-query、feedback |
| 11 | Part 3 · 能力与安全 | 能力 seam 全景 | fs / shell / subprocess / terminal / lsp / ptc-runtime |
| 12 | Part 3 · 能力与安全 | 安全 | sandbox、approval、credentials、文件门 |
| 13 | Part 3 · 能力与安全 | 配置与凭据 | settings、credentials（引用不存值）、configuration |
| 14 | Part 4 · 扩展 | 技能系统 | skill 发现优先级、加载、模型侧调用 |
| 15 | Part 4 · 扩展 | MCP 与外部集成 | mcp-client、web、webhook |
| 16 | Part 4 · 扩展 | 命令与动态扩展 | commands、extensions |
| 17 | Part 5 · 多 Agent 与编排 | 子代理与 fork | subagent seam、fork 边界、scope 隔离 |
| 18 | Part 5 · 多 Agent 与编排 | [多 Agent 协作](./docs/18-agent-team.md) ✅ | scope、isolate、子代理树、agent-team |
| 19 | Part 5 · 多 Agent 与编排 | 目标·计划·调度 | goal、plan、schedule、todo |
| 20 | Part 6 · 运行载体 | 工作流与后台任务 | workflow、jobs |
| 21 | Part 6 · 运行载体 | Web 客户端与桌面 | web-client、slots、Electron Host |
| 22 | Part 7 · 可观测性与实践 | 可观测性 | otel、session-telemetry、product-telemetry |
| 23 | Part 7 · 可观测性与实践 | 动手：写一个 DSH 插件 | 工具定义、skill、bundle、配置 |

> 已完成：第 1、2、3、4、5、6、7、8、9、10、18 章。其余逐章推进中。

## 📊 关键数据

| 指标 | 数值 |
|------|------|
| 版本 | 0.2.2-rc.5（分析基准） |
| 许可证 | MIT（开源） |
| 运行环境 | Node.js `>=24.9.0` |
| 语言 | TypeScript |
| 内置 profile | 5 种（web / headless / sdk / sdk-minimal / acp） |
| 核心包 | 6 个（session / system-prompt / tools / agent / agent-loop / scope） |
| 能力 seam | llm / fs / shell / terminals / sandbox / approval / credentials / compaction / sessionPersistence / subagent / jobs / workflow … |

## 🎯 谁应该读这个？

| 你是 | 你能获得 |
|------|---------|
| 想做 AI Agent 框架的开发者 | 一个「无特权内核、一切皆插件」的架构参考 |
| DSH 用户 / 插件作者 | 理解它为什么这样工作，学会写插件、组合 profile |
| 对 Agent 架构感兴趣的人 | 事件溯源会话日志、能力 seam 等生产级设计 |

## 📄 License

MIT
