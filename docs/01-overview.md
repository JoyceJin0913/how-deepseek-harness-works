# 第 1 章：DeepSeek Harness 概述

> **本章导读**：本章介绍 DeepSeek Harness（DSH）的定位、技术栈与架构全貌。1.1 用 DSH 自己的话说它是什么，1.2 是技术选型，1.3 按官方架构文档 `architecture.md` 的章节顺序讲核心机制（每节附原文），其后是关键术语速查，1.4 是包目录结构，1.5 数据流全景、1.6 启动流程、1.7 架构总览收尾。只想快速了解全貌，可直接跳 1.5。

> 本文依据安装的 DSH `0.2.2-rc.5` 源码与文档整理。文中「原文」均引自官方文档 `docs/architecture.md`、`docs/subsystems/*`。

---

## 1.1 DSH 是什么：Everything is a Plugin

GitHub 仓库的简介只有一句话：

> **DeepSeek Harness: Everything is a Plugin.**

（**DeepSeek Harness：一切皆插件。**）

官方架构文档开篇（`architecture.md`）这样定义它的框架与主张：

> Cordis is the framework under dsh: plugins contribute services, typed events, and reversible effects to a shared context. **Every part of the product is a plugin, including the model adapter, the tool registry, the session log, and the agent loop itself, so each is replaceable from configuration.**

（Cordis 是 dsh 底层的框架：插件向共享上下文贡献服务、类型化事件和可逆的副作用。产品的每一部分都是插件——包括模型适配器、工具注册表、会话日志，以及 agent loop 本身——因此每一个都能从配置替换。）

紧接着是全文最关键的一句：

> **There is no privileged core to patch**: you extend dsh by mounting a plugin beside the others, and registrations are effects that unwind when their plugin unloads.

（**不存在需要打补丁的特权内核**：你扩展 dsh 的方式，是把插件挂载到其他插件旁边；各项注册都是副作用，会在其插件卸载时撤销。）

这两句是理解 DSH 的锚点。它不宣称自己是「更强的 Agent」，而宣称自己是「**没有特权内核、一切皆插件**」的框架。

### 一个 Agent 需要什么，DSH 就把什么做成可替换的

一个自主 Agent 需要四样东西，DSH 分别对应一种可替换的能力：

- **循环（Loop）**：`agent-loop` 是默认驱动器，实现 `Agent` 接口，本身可被替换。
- **工具（Tools）**：`ctx.tools` 是作用域化工具注册表 + 带把关的执行流水线，任意模型能力都注册在这里。
- **记忆/上下文（Context）**：不是「后台提炼」，而是事件溯源会话日志——append-only 的 `SessionEvent` 日志是唯一真源，模型历史由 `deriveMessages()` 实时投影。
- **安全（Safety）**：沙箱、审批、凭据、文件门，全是独立的 seam，不属于任何一处核心。

---

## 1.2 技术栈

| 层次 | 技术选型 | 说明 |
|------|---------|------|
| 运行时 | Node.js（`>=24.9.0`） | 桌面版跑在 Electron 的 Node 模式里 |
| 语言 | TypeScript | 全量 TS，编译到 `lib/*.js` |
| 插件框架 | Cordis（`@deepseek-ai/cordis ~4.1.0`） | 服务、类型化事件、可逆副作用 |
| Schema | Schemastery | 配置与工具参数的 schema |
| CLI | Commander.js | profile 启动、插件管理、配置导出 |
| 组合 | YAML（patch） | profile/bundle/patch 用 YAML 声明 |
| 持久化 | JSONL（Zstandard 帧，可选） | append-only 会话日志 |
| 桌面 | Electron | 打包进 `app.asar`，私有 Desktop Host |
| 包管理 | pnpm | monorepo workspace |

---

## 1.3 核心机制（按官方文档章节，附原文）

### 1. Cordis：一切皆插件

见 1.1 的两句原文。含义是：没有特权内核，扩展 = 挂插件，卸载插件自动撤销所有注册。

### 2. Profile 与 bundle：分层组合

> A running `dsh` is a plugin tree composed at boot from ordered layers.

（运行中的 `dsh` 是一棵插件树，由启动时按序叠加的各层组合而成。）

- **profile**：存放在 Harness home 中的具名组装，列出自己叠加的 bundle、安装的树外插件、用户的 `cordis.patch.yml`。随发行版附 `web` / `headless` / `sdk` / `sdk-minimal` / `acp` 五种模板。
- **bundle**：Cordis 配置项及其代码的分发格式，插入的内容始终可被上层 patch。
- **patch**：按 id 定位条目、整体替换 config，或 `insert` 新行；后应用者覆盖先应用者。

```
profile 的有序 bundles → cordis.patch.yml → home patch → --patch overlay
```

### 3. 核心包：六包脊柱

`core.md` 把一次 turn 流经的包串成一句话（「The spine, package by package」）：

> A turn flows through the six packages in one loop: the driver in `agent-loop` claims a queued prompt, opens a turn on the session log (`ctx.sessions`), assembles the request prefix through `system-prompt` (`ctx.systemPrompt`) and derives history from the log, streams the model response through the LLM seam, dispatches tool calls through the tool registry (`ctx.tools`), and appends every model-visible fact back onto the log before the next step derives from it.

（一次 turn 流经六个包的一条循环：`agent-loop` 的驱动器领取一条排队提示词 → 在会话日志上开一轮 → 通过 `system-prompt` 组装请求前缀并从日志推导历史 → 通过 LLM seam 流式请求 → 通过工具注册表分派工具调用 → 在下一步推导前把每个模型可见事实追加回日志。）

核心包表（`architecture.md`）：

| 包 | 职责 | `ctx` 键 |
|---|---|---|
| `core/session` | append-only 的 `SessionEvent` 日志 + 内存存储 | `ctx.sessions` |
| `core/system-prompt` | 提示词片段与工具 schema 组装 | `ctx.systemPrompt` |
| `core/tools` | 作用域化工具注册表 + 带把关的执行流水线 | `ctx.tools` |
| `core/agent` | `Agent` 接口、活跃注册表、`agent/*` 事件 | `ctx.agents` |
| `core/agent-loop` | 实现 `Agent` 接口的默认驱动器 | `ctx.agentLoop` |
| `core/scope` | 按 agent 作用域的注册原语 | 库，无 ctx 键 |
| `llm/llm` | 消息/流词汇表 + 适配器 seam | `ctx.llm` |

`core.md` 还点出一个结构性约束：**扩展插件依赖 `agent`（接口），从不依赖 `agent-loop`（具体实现），所以循环保持可替换**：

> `agent-loop` is the one concrete implementation of the public `Agent` contract ... Extension plugins depend on `agent` — including when they need the initiating Agent — and never on `agent-loop` directly, so the loop stays swappable.

（`agent-loop` 是公开 `Agent` 契约的唯一具体实现……扩展插件依赖 `agent`——包括在需要发起 Agent 时——而从不直接依赖 `agent-loop`，所以循环保持可替换。）

### 4. 事件：三个域

`architecture.md` 把事件分三个域：

- **会话事件（session events）**：追加到日志、经 `session/event` 广播的持久事实；用于「重载后仍须存在」的事实。
- **Agent 事件（`agent/*`）**：携带活跃 `Agent`（inbox / step / status / request / validation / continuation）；用于观察或拦截进行中的工作。
- **能力事件（capability events）**：给 seam（`fs/*`、`tools/*`、`telemetry/*`）附加策略与适配器，无需 import 循环。

### 5. 会话日志：事件溯源

`session.md` 的第一句话：

> A `Session` is an **append-only log** of typed `SessionEvent`s — the single source of truth for an agent's whole interaction history. The LLM message history is *derived* from the log, never stored separately; replay is re-derivation from the same events.

（`Session` 是类型化 `SessionEvent` 的只追加日志——agent 整个交互历史的唯一真源。LLM 消息历史是从日志**派生**的，从不单独存储；重放就是对同一批事件的重新派生。）

铁律（`architecture.md`）：

> **Model-visible means logged.** Every model request must be reconstructable from the log.

（**模型可见即已记录。** 每个模型请求都必须能从日志重建。）

### 6. 能力 seam：三角色

> A **seam** is a swappable capability with three roles: a **Service Definition** declaring the interface, a **Service Provider** implementing it, and a **Consumer** using it, commonly a model-facing tool. ... **Seams are why one provider swap changes the whole product.**

（seam 是可替换能力，含三种角色：声明接口的 Service Definition、实现它的 Service Provider、使用它的 Consumer——通常是面向模型的工具。……seam 正是换一个 provider 就能改变整个产品的原因。）

`ctx.llm`、`ctx.fs`、`ctx.shell`、`ctx.sandbox`、`ctx.approval`、`ctx.compaction`、`ctx.sessionPersistence` 等都是 seam。

### 核心术语速查

| 术语 | 定义 | 对应 |
|------|------|------|
| **Session** | append-only 的 `SessionEvent` 日志，唯一真源 | `core/session` |
| **SessionEvent** | 日志里一条事件，带 `seq`/`time`/`data` | `SessionEventMap` |
| **Surface** | 消息类事件的有序投影，派生历史的唯一来源 | `session.surface` |
| **deriveMessages()** | 把 surface 投影成模型看到的 `Message[]` | `Session.deriveMessages` |
| **seam** | 可替换能力（Definition / Provider / Consumer） | `ctx.llm`/`ctx.fs`/… |
| **profile / bundle / patch** | 具名组装 / 分发格式 / 覆盖指令 | 组合层 |
| **turn / step** | 一轮（零到多步）/ 一步（一次模型请求 + 它调用的工具） | agent-loop |
| **inbox** | 两个有序待处理队列（`next-turn` / `next-step`） | `agent.inbox` |

---

## 1.4 包目录结构

DSH 是 pnpm monorepo，约上百个 `@deepseek-ai/*` 包：

```
packages/
├── core/                    # 每次启动都会 boot 的核心脊柱
│   ├── session/             #   append-only SessionEvent 日志（唯一真源）
│   ├── system-prompt/       #   提示词片段与工具 schema 组装
│   ├── tools/               #   作用域化工具注册表 + 带把关执行流水线
│   ├── agent/               #   Agent 接口、活跃注册表、agent/* 事件
│   ├── agent-loop/          #   默认驱动器（实现 Agent 接口，可替换）
│   └── scope/               #   按 agent 作用域的注册原语（库）
│
├── llm/llm/                 # 消息/流词汇表 + 适配器 seam（ctx.llm）
│
├── bundle/                  # 组合包（分发格式）
│   ├── base/                #   web/headless/sdk/acp 的共享第一层
│   ├── web-app/             #   + 浏览器应用
│   ├── headless/            #   + 无服务器一次性运行器
│   ├── sdk-app/             #   + SDK JSON-RPC 服务器
│   ├── sdk-minimal/         #   例外：自成一棵完整显式 SDK 树
│   └── acp-app/             #   + 仅自动化的 ACP 服务器
│
├── boot/                    # 启动与协调
│   ├── app-boot/            #   profile 组装机制
│   └── plugin-manager/      #   插件管理（Web 与 Agent 用）
│
├── session/                 # 会话的持久化与投影
│   ├── session-persistence/ #   SessionPersistence 抽象 seam
│   ├── session-persistence-jsonl/  # JSONL 后端（Zstandard 帧）
│   └── session-projection/  #   ctx.sessionProjections 投影 seam
│
├── compaction/              # 压缩（可选能力，不在主线上）
├── tool-*/                  # 工具实现（bash、fs、web、subagent、…）
├── context/                 # file-reference / session-reference 等上下文
└── experimental/            # 实验性包
```

核心脊柱只有 6 个包，其余都是可插拔能力。

---

## 1.5 数据流全景

一次完整交互的数据流（对应 `agent-lifecycle.md` 时序）：

```mermaid
sequenceDiagram
    participant User as 用户
    participant Agent as Agent(inbox)
    participant Driver as agent-loop 驱动器
    participant Prompt as ctx.systemPrompt
    participant LLM as ctx.llm
    participant Tools as ctx.tools
    participant Session as Session(日志)

    User->>Agent: followup(content)
    Agent->>Driver: 排队输入唤醒驱动器
    Driver->>Session: turn/start
    Driver->>Driver: claim 输入（next-step + 一条 next-turn）
    Driver->>Tools: resolve() 解析本 step 工具集
    Driver->>Prompt: system-prompt/assemble 瀑布
    Driver->>Driver: agent/pre-step 瀑布（reject / enter）
    Driver->>Session: step/start
    Driver->>LLM: prepareCall() 绑定适配器
    Driver->>Session: system/message + user/message
    Driver->>Driver: deriveMessages() 从日志冻结历史
    Driver->>LLM: llm/stream 瀑布 → StreamChunk*
    Driver->>Session: assistant/message（或 assistant/attempt）
    Driver->>Tools: tool/call → 执行 → tool/result
    Driver->>Session: step/end →（有工作则下一步，否则）turn/end
```

逐步展开：

**Step 1：输入进入 inbox**。`followup()` / `steer()` / `inject()` 把消息放进 `next-turn` / `next-step` 两个队列，唤醒驱动器，`agent/status` 从 `idle` → `running`。

**Step 2：开轮与领取**。`turn/start`，领取 next-step 输入 + 一条 next-turn 提示词。

**Step 3：组装**。`tools.resolve()` 解析工具集，`system-prompt/assemble` 组装提示词，`agent/pre-step` 瀑布做权威决策（拒绝则本轮不花 step 直接关闭）。

**Step 4：请求与流式**。`prepareCall()` 绑定适配器（异步阶段取消不提交 system/user），`deriveMessages()` 从日志冻结模型历史，`llm/stream` 瀑布流式返回，`agent/assistant-stream` 把 chunk 实时推给 UI。

**Step 5：工具执行**。assistant 消息里的工具调用进入带把关流水线（`tool-execution-pipeline.md`）：

```
tool/call → tools/pre-execute → 单调 guard → ctx.approval
  → tools/execute → 工具体 → tools/post-execute
  → finalizeContent → tools/result → tool/result 会话事件
```

**Step 6：循环继续**。工具还欠请求或新输入到达 → claim 下一步；否则 `agent/turn-stopping` → `turn/end` → `idle`。

### 关于持久化

每个模型可见事实都 append 成 `SessionEvent`。`append` 是尽力而为，`flush` 才是持久化屏障。崩溃恢复只闭合未封口的 turn（合成 `turn/end { interrupted }`），不删已落盘事件。

### 关于「记忆」

DSH 没有后台提炼流水线。模型历史 = `deriveMessages()` 从日志实时投影；太长了靠可选 compaction 把一段 surface 换成 summary 节点（`replace` 遮蔽，不删日志）。

---

## 1.6 启动流程

```mermaid
flowchart TD
    A[profile 选择] --> B[bundles 逐层应用]
    B --> C[cordis.patch.yml]
    C --> D[home patch]
    D --> E[--patch overlay]
    E --> F[插件树就绪，各 ctx 服务注册]
    F --> G[create / resume 建 Agent]
    G --> H[session/created → setup → agent/created]
    H --> I[驱动器循环，等待 inbox 输入]
```

- **组合层**：各层按序应用到一个空条目列表，后应用者覆盖先应用者。
- **会话层**：`ctx.agents.create()` / `resume()` 建 Agent；setup 在 `agent.ctx` 上做作用域注册，`agent/created` 串行跑完所有监听器才算创建完成。
- **桌面版**：Electron 启动私有 Desktop Host → Host 调共享 CLI profile runner + Web 应用 → 窗口加载打包资源，等启动注入后激活客户端插件。

---

## 1.7 架构总览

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

各层要点：

- **组合层**：从空条目列表开始逐层叠加，最终树里任何一行都可被 patch 替换。
- **核心脊柱**：只有 6 个包；`agent-loop` 只是 `Agent` 接口的一个实现，扩展插件只依赖 `agent` 而非 `agent-loop`，循环保持可替换。
- **事件层**：会话事件（持久事实）、`agent/*`（观察/拦截进行中）、能力事件（给 seam 附加策略）。
- **seam 层**：文件系统、子进程、沙箱、审批、凭据、压缩、持久化都是可替换 provider。
- **持久化层**：日志是唯一真源，`deriveMessages()` 派生模型历史。

---

## 1.8 规模参考

| 指标 | 数值 |
|------|------|
| 版本 | 0.2.2-rc.5（MIT，开源） |
| 运行环境 | Node.js `>=24.9.0` |
| 语言 | TypeScript |
| 内置 profile | 5 种（web / headless / sdk / sdk-minimal / acp） |
| 核心包 | 6 个（session / system-prompt / tools / agent / agent-loop / scope） |
| 核心会话事件 | 13+ 种（`turn/*`、`step/*`、`user/system/developer/assistant/tool`、`request/header`、`request/context`、`session/end-seed`，可声明合并扩展） |
| 能力 seam | llm / fs / shell / terminals / sandbox / approval / credentials / compaction / sessionPersistence / sessionProjections / subagent / jobs / schedule / workflow … |
| `@deepseek-ai/*` 包 | 上百个（monorepo） |

---

下一章：[会话日志与 deriveMessages](./02-session-log.md)
