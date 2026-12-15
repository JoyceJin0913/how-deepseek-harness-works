# 第 4 章：Agent 循环

> **本章导读**：Agent 循环是 DSH 的心脏——一次模型请求怎么被组装、流式返回、调用工具、再回到下一步。本章按执行顺序展开：4.1 回顾六包脊柱，4.2 定义 turn/step，4.3 讲输入进入 inbox，4.4 讲组装（claim → resolve → pre-step），4.5 讲请求与流式，4.6 讲工具执行与收尾，4.7 讲取消与错误恢复，4.8 讲模型选择。只想看主干，读 4.2 的时序图 + 4.7。

> 本章依据：`docs/architecture.md`（Turn flow）、`docs/agent-lifecycle.md`（时序）、`docs/subsystems/core.md`（Agent 接口 / inbox / 模型选择）。

---

## 4.1 脊柱回顾：六个包，一条循环

第 1 章引用过 `core.md` 的「spine」，这里再精确一次：

> A turn flows through the six packages in one loop: the driver in `agent-loop` claims a queued prompt, opens a turn on the session log (`ctx.sessions`), assembles the request prefix through `system-prompt` (`ctx.systemPrompt`) and derives history from the log, streams the model response through the LLM seam, dispatches tool calls through the tool registry (`ctx.tools`), and appends every model-visible fact back onto the log before the next step derives from it.

（一次 turn 流经六个包的一条循环：`agent-loop` 的驱动器领取一条排队提示词 → 在会话日志上开一轮 → 通过 `system-prompt` 组装请求前缀并从日志推导历史 → 通过 LLM seam 流式请求 → 通过工具注册表分派工具调用 → 在下一步推导前把每个模型可见事实追加回日志。）

这条循环就是「**日志 → 推导 → 请求 → 执行 → 追加回日志**」的闭环。

---

## 4.2 一轮（turn）与一步（step）

`architecture.md` 的定义：

> A **step** is one model request plus the tools it calls. A **turn** is zero or more steps: it opens before its first input is claimed and closes once nothing is owed.

（一个 **step** 是一次模型请求加上它调用的工具。一个 **turn** 是零到多个 step：它在领取首条输入之前打开，并在不再欠下任何工作时关闭。）

完整时序（`agent-lifecycle.md` 浓缩版）：

```mermaid
sequenceDiagram
    participant U as 用户
    participant D as agent-loop 驱动器
    participant P as ctx.systemPrompt
    participant L as ctx.llm
    participant T as ctx.tools
    participant S as Session(日志)

    U->>D: followup(content) 唤醒驱动器
    D->>S: turn/start
    D->>D: claim（next-step + 一条 next-turn）
    D->>T: resolve() 解析本 step 工具集
    D->>P: system-prompt/assemble 瀑布
    D->>D: agent/pre-step（reject / enter）
    D->>S: step/start
    D->>L: prepareCall() 绑定适配器
    D->>S: system/message + user/message + request/header
    D->>D: deriveMessages() 冻结历史
    D->>L: llm/stream 瀑布 → StreamChunk*
    D->>S: assistant/message（或 assistant/attempt）
    D->>T: tool/call → 执行 → tool/result
    D->>S: step/end →（有工作则下一步，否则）turn/end
```

对应的文字版 turn flow（`architecture.md` 原文）：

```text
turn/start
  claim next-step input plus one queued message
  snapshot Session model selection; assemble prompt sections + step-admitted tool schemas
  -> agent/pre-step
    reject, or a first enter rewritten empty -> close the turn with no step
    step/start
    agent/request -> prepareCall
    append entered messages as user/message
    derive and freeze model history from the log
    stream -> llm/stream -> agent/assistant-stream
    assistant/message | assistant/attempt
    tool/call* -> tools/* -> tool/result*
    step/end
    tools owe another request, or next-step input arrived -> claim -> next step
  -> agent/turn-stopping
turn/end
```

### 两类事件的边界

`turn/*`、`step/*`、`system/message`、`user/message`、`assistant/message`、`assistant/attempt`、`tool/*` 是**持久会话事件**（落日志）；其余（`agent/pre-step`、`agent/request`、`llm/stream`、`tools/*`、`agent/turn-stopping`）是**实时扩展点**。

其中四个是 waterfall（监听器必须调 `next()` 才能委托）：`agent/pre-step`、`agent/request`、`llm/stream`、`tools/*`。`agent/turn-stopping` 是 serial、没有 `next()`（原文：`agent/turn-stopping is serial and has no next()`）。

---

## 4.3 输入进入 inbox

`core.md`：inbox 是 agent 拥有的**两个有序待处理队列**：

```ts
type InboxTarget = 'next-turn' | 'next-step'
```

- `next-turn`：等待各自独立一轮的提示词。
- `next-step`：等待下一个 step 边界的输入（steering / 注入上下文）。

四个入口方法对应不同语义（`Agent` 接口）：

| 方法 | 语义 |
|---|---|
| `followup(msg)` | 排一条普通后续，唤醒驱动器；该条成为自己一轮的唯一普通消息 |
| `steer(msg)` | 提交 steering，最近的 step 边界消费 |
| `inject(msg)` | 注入模型可见上下文，**不唤醒**驱动器，最近的 step 边界消费 |
| `send(msg, target, wakeup)` | 底层路由，直接指定目标边界和是否唤醒 |

原文要点（`architecture.md`）：

> One inbox feeds the driver; injected context waits for a waking message.

（同一个 inbox 供给驱动器；注入的上下文等待一条唤醒消息。）

inbox 的 `Inbox` 接口提供 `clear()` / `append()` / `prepend()` / `replace()` / `remove()` / `splice()`，每个结构性变更都会记录规范化的持久 `agent/inbox/spliced` 事件，并拒绝重复的 pending id。

---

## 4.4 组装：claim → resolve → assemble → pre-step

1. **claim**：驱动器领取 next-step 输入 + 一条 next-turn 提示词，每条发 `agent/inbox/claimed`。
2. **resolve**：`tools.resolve({ agent, modelSelection, signal })` 解析出本 step 的工具集（每 step 一次）。
3. **assemble**：`system-prompt/assemble` 瀑布组装 prompt sections + 工具 schema（第 6 章详述）。
4. **pre-step**：`agent/pre-step` waterfall 做权威决策，返回 `PreStepDecision`：

```ts
type PreStepDecision =
  | { kind: 'reject' }
  | { kind: 'enter'; messages: UserMessage[]; startsRequestSeries?: true }
```

`agent-lifecycle.md` 的关键约束：

> The returned `agent/pre-step` decision is authoritative; listeners wrapping `next()` preserve downstream messages and `startsRequestSeries` unless replacement is intentional.

（`agent/pre-step` 返回的决策是权威的；包装 `next()` 的监听器会保留下游消息和 `startsRequestSeries`，除非有意替换。）

- `reject` / 首条 enter 被改写为空 / pre-step 失败 → **本轮不花任何 step 直接关闭**（claimed 批次保持移除，turn 无 step 关闭）。
- `enter` → 进入 step。

模型选择在组装前快照到 `AssembleContext.modelSelection` 与 `agent/pre-step.modelSelection`；重试保留该选择。

---

## 4.5 请求与流式

```
step/start
  → agent/request（瀑布，可调控制参数但不改 provider/model/effort）
  → prepareCall()：绑定模型适配器（异步阶段取消则既不提交 system 也不提交 user）
  → 同步准入：append system/message、user/message、request/header、request/context
  → deriveMessages()：从日志推导并冻结模型历史
  → llm/stream 瀑布 → StreamChunk*
  → 同步发 agent/assistant-stream chunk*（实时 UI 增量）
```

成功：把完整紧凑流提交为 `assistant/message`；失败/重试/取消/流错误：记为 `assistant/attempt`（不进模型历史）。

两个重要机制：

- **`agent/assistant-stream`** 发布进程内 start / 瞬态 chunk / end 帧；实时 UI 靠它增量渲染，重放则读持久的 `assistant/message` / `assistant/attempt`。
- **请求是不可变的 + 带实时取消**（原文：`The loop sends immutable requests with live cancellation`）。

---

## 4.6 工具执行与收尾

assistant 消息里的工具调用进入带把关流水线（第 7 章详述）：

```
tool/call（先落日志）→ tools/pre-execute → approval → tools/execute → tools/post-execute → tool/result（落日志）
```

然后：

- `step/end`，释放本 step 工具集。
- 若工具还欠请求、或新输入到达 → claim 下一步 → 重复。
- 否则 → `agent/turn-stopping`（serial 终检点）→ `turn/end` → `agent/status` 回 `idle`。

`agent/status` 只有两个值（`core.md`）：

```ts
type AgentStatus = 'idle' | 'running'
```

`running` 描述驱动器整段 drain 区间，可能跨连续多个 turn，不保证某个 turn 仍开着。

---

## 4.7 取消与错误恢复

### 取消：`Agent.cancel()`

`core.md` 的 `Agent` 接口：

```ts
cancel(cause: AgentCancelCause, options?: CancelOptions): void
```

取消原因四种：

```ts
type AgentCancelCause =
  | { kind: 'user' }
  | { kind: 'parent' }
  | { kind: 'hook'; reason: string }
  | { kind: 'disposed' }
```

`CancelOptions.keepInbox`：为 `true` 时保留排队与 steering 输入，只中止当前 turn。

取消原因会落进 `turn/end` 的 `{ kind: 'aborted', reason: TurnEndCancelCause }`，所以取消原因最终进入持久结果。

### 静默恢复：`agent/request-error`

`core.md`：

> `agent/request-error` runs after a failed model step closes and before its turn closes. Listeners can repair durable state or await policy work... A handling listener returns `{ kind: 'retry' }` without calling `next()`.

（`agent/request-error` 在失败的模型 step 关闭后、turn 关闭前运行。监听器可以修复持久状态或等待策略工作……处理它的监听器返回 `{ kind: 'retry' }`，不调 `next()`。）

```ts
type RequestErrorAction = { kind: 'retry' } | undefined
```

重试在**同一个打开的 step 内**进行：prepare 并协调同一份已渲染的组装，**不重复 pre-step 或 user 准入**。

### 空闲与维护

- `whenIdle()`：等整个 agent 活动达到静止。
- `runMaintenance(task)`：在真正 idle 阶段跑一个非 turn 维护任务（如压缩，见第 9 章），`agent/status` 保持 `idle`。

### 崩溃恢复

进程崩溃留下一轮未封口的 turn（有 `turn/start` 无 `turn/end`）。持久化**不截断不修复**，返回物理上连续有效的日志；恢复方（agent-loop）算出 `interruptedTurnClosers`——补缺失的工具错误、未闭合的 `step/end`，以及合成的 `turn/end { reason: { kind: 'interrupted' } }`（见第 8 章）。`interrupted` 是唯一一个 loop 不 emit 的 `TurnEndReason`。

---

## 4.8 Agent 的模型选择

`core.md` 的 `Model` 接口：

```ts
interface Model {
  current(): Readonly<ModelSelection> | undefined
  select(selection: Readonly<ModelSelection>): void
}
interface ModelSelection {
  provider: string
  model: string
  reasoningEffort?: ReasoningEffortId
}
```

选择优先级（`ModelSelectionProjection`）：

```ts
interface ModelSelectionProjection {
  lastUsed: ModelSelection | null   // 最近一次请求用的
  next: ModelSelection | null       // 下一步用的；null 时由 Agent 初始 options 供路由
}
```

记录的选择优先于最近请求，再优先于 Agent 的 live options。适配器默认化的 effort 会被省略，让后续请求再次解析默认值。省略 effort 时用适配器默认值。

---

## 核心术语速查

| 术语 | 定义 |
|------|------|
| **turn / step** | 一轮（零到多步）/ 一步（一次模型请求 + 它调用的工具） |
| **inbox** | `next-turn` / `next-step` 两个有序待处理队列 |
| **claim** | 领取 inbox 输入，发 `agent/inbox/claimed` |
| **`agent/pre-step`** | waterfall，权威决策 `reject` / `enter` |
| **`prepareCall()`** | 绑定模型适配器，取消不提交 system/user |
| **`deriveMessages()`** | 从日志冻结模型历史 |
| **`agent/assistant-stream`** | 进程内实时流帧（start/chunk/end） |
| **`assistant/attempt`** | 失败/取消/流错误的无 surface 尝试，不进模型历史 |
| **`agent/turn-stopping`** | serial 终检点，无 `next()` |
| **cancel cause** | user / parent / hook / disposed |

---

## 小结

Agent 循环 = 一条闭环：**claim 输入 → 组装 → 请求流式 → 工具执行 → 追加日志 → 下一步再推导**。其中四个 waterfall（`agent/pre-step`、`agent/request`、`llm/stream`、`tools/*`）是插件拦截/改写的接缝；取消与 `agent/request-error` 提供静默恢复；崩溃恢复靠补 `turn/end { interrupted }` 而非截断日志。

下一章：[会话日志：事件溯源与 deriveMessages](./05-session-log.md)
