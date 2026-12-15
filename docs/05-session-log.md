# 第 5 章：会话日志：事件溯源与 deriveMessages

> **本章导读**：会话日志是 DSH 的「记忆」，也是它区别于 Codex 的核心。DSH 不存「当前消息列表」，而是存一条 append-only 的事件日志，模型历史每次实时投影出来。本章讲：5.1 事件溯源（唯一真源），5.2 事件词表，5.3 事件信封，5.4 surface（派生历史的来源），5.5 `deriveMessages()` 投影规则，5.6 「改写 = 遮蔽」而非删除，5.7 fork/resume，5.8 为什么一轮结束。

> 本章依据：`docs/subsystems/session.md`、`docs/architecture.md`（Session log）、`docs/subsystems/core.md`。

---

## 5.1 事件溯源：唯一真源

`session.md` 的第一句话，也是整个 DSH 上下文模型的根基：

> A `Session` is an **append-only log** of typed `SessionEvent`s — the single source of truth for an agent's whole interaction history. The LLM message history is *derived* from the log, never stored separately; replay is re-derivation from the same events.

（`Session` 是类型化 `SessionEvent` 的**只追加日志**——agent 整个交互历史的**唯一真源**。LLM 消息历史是从日志**派生**的，从不单独存储；重放就是对同一批事件的重新派生。）

对应的铁律（`architecture.md`）：

> **Model-visible means logged.** Every model request must be reconstructable from the log.

（**模型可见即已记录。** 每个模型请求都必须能从日志重建。）

这意味着：模型看到的上下文**不是存储的**，而是**计算的**。你删不了历史（append-only），只能「遮蔽」它（见 5.6）。fork、resume、transcript、遥测、持久化全都从同一份日志派生。

---

## 5.2 事件词表：`SessionEventMap`

`SessionEventMap` 是核心事件词表，**merge-extensible**——插件可通过 declaration merging 加新事件类型（例如 compaction seam 加了 `compaction/*`，hook bridge 加了 `hook/*`）。核心事件如下：

| 事件 | 类别 | 作用 |
|---|---|---|
| `turn/start` / `turn/end` | 边界 | 一轮的开/关（`turn/end` 带 `TurnEndReason`） |
| `step/start` / `step/end` | 边界 | 一步的开/关 |
| `user/message` | **surface** | 用户消息（直接 prompt / 注入上下文 / 目标续跑） |
| `developer/message` | **surface** | 增量式 agent 会话变更 |
| `system/message` | **surface** | 渲染后的系统提示词（surface 节点 0） |
| `assistant/message` | **surface** | 组装好的 assistant 消息（**嵌入精确紧凑流**） |
| `assistant/attempt` | log-only | 无 surface 的失败/重试/取消/流错误尝试 |
| `tool/call` | log-only | 模型请求一次工具调用（原始 `arguments` 字符串） |
| `tool/result` | **surface** | 工具调用的模型可见结果 |
| `request/header` | log-only | 下一次请求的完整头（`EpochHeader`） |
| `request/context` | log-only | 路由元数据（容量、system prompt 更新模式） |
| `session/end-seed` | log-only | fork 继承前缀的标记 |

其中只有 5 个是 **surface 事件**（会投影成 LLM 消息）：`system/message`、`developer/message`、`user/message`、`assistant/message`、`tool/result`。其余是**结构性/log-only** 事件，不进入派生历史。

`assistant/message` 特别值得注意：它嵌入产生该内容的**精确紧凑带时间流**（`stream: AssistantStreamRecord[]`），所以持久化存储的是「一次尝试 → 一份持久 settlement」，usage 也随消息一起走（没有单独的 usage 记录）。

---

## 5.3 事件信封：`SessionEvent<T>`

每一条日志条目：

```ts
type SessionEvent<T> = {
  type: T            // 判别标签（switch 可窄化 data）
  seq: SessionSeq    // 单调序号，seq = log.length
  time: number       // epoch 毫秒
  data: SessionEventMap[T]
  ignorable?: true   // 读者可不识别也可安全跳过的标记
} & (T extends SurfaceEventType ? SurfaceIntent<T> : { /* 无 surface 字段 */ })
```

关键约束：

- `seq` 连续（`seq = log.length` 的连续性契约）。
- `data` 必须是 **lossless JSON**（BigInt/function/undefined/circular/negative zero 等在 `append()` 处被拒绝）。
- 只有 surface 事件才带 `surfaceOp` / `sourceEventSeqs`；log-only 事件禁止这两个字段。
- `ignorable: true` 只标在「丢失不影响重建」的纯信息性事件上；未识别的**必选**事件必须让读者**拒绝重建**，而不是静默丢弃。

这是「日志即真相」的工程保障：坏事件在 append 处失败，而不是事后在 backend flush 时才发现。

---

## 5.4 Surface：派生历史的唯一来源

`session.md`：

> Every message-producing event must declare how it joins the surface, the sole source of derived model history.

（每个产生消息的事件都必须声明它如何进入 surface——派生模型历史的**唯一来源**。）

### `SurfaceOp`：怎么进入 surface

```ts
type SurfaceOp =
  | 'append'                                        // 追加到尾部（常规路径）
  | { op: 'replace'; startSeq: SessionSeq; endSeq: SessionSeq }  // 遮蔽一段
```

- `append`：普通路径（user/assistant/tool 消息）。
- `replace`：用本节点**遮蔽** `[startSeq, endSeq]` 的 inclusive span，把新事件插到它们的位置。`startSeq === endSeq` 替换单个节点。端点必须先于替换事件。

### surface 节点 0

`system/message` 是 surface 节点 0——渲染后的系统提示词。首次 append 为节点 0；后续系统提示词变化时，要么替换最新的 system 节点、要么在 capable 路由上 append 新节点。

### `SessionSurface`：实时投影视图

```ts
interface SessionSurface {
  nodes: readonly SessionSeq[]          // 当前 surface 事件序号（模型可见顺序）
  replaceGeneration: number             // 位置替换的单调计数
  contentGeneration: number             // 替换 + 插件消息变更的单调计数
}
```

---

## 5.5 `deriveMessages()`：投影规则

`Session.deriveMessages()` 把事件日志投影成模型看到的 `Message[]`。它是**纯函数 + 缓存 + 冻结**：

- 纯尾部增长成本 O(新节点)；surface 被 replace 或消息投影变更才重建。
- 每次调用返回新数组，但 `Message` 对象是**共享且 deep-frozen** 的——通过投影改写日志在类型上不可表示。

投影规则（`session.md` 原文归纳）：

| 事件 | 投影结果 |
|---|---|
| `user/message` | user 消息，携带精确 `content` |
| `assistant/message` | assistant 消息（带 provider/model）；**空内容被跳过** |
| `tool/result` | 一等 tool-role 消息（结果内容 + tool-call 身份） |
| `user/message`（注入上下文，非 user source） | user-role 消息，`content` 原样，typed source 标记生产者 |
| 其余（`turn/*`、`step/*`、`assistant/attempt`、`request/*`…） | 结构性，**不投影**成消息 |

两个值得记的细节：

- **空内容的 `assistant/message` 被跳过**：一个 max-tokens 被截断、没输出内容的 step，仍记录 `assistant/message` 以保留 stream/usage/provider/model，但不进入 provider transcript。
- **`assistant/attempt` 不进模型历史**：失败的尝试保留了 provider usage，但不伪造 assistant 消息。

`deriveEventMessage(event)` 是 fold 应用的**逐节点纯函数**，公开给外部重建器——这样外部重建器用完全相同的规则投影日志前缀，不可能和缓存不一致。

---

## 5.6 改写历史 = 遮蔽，不是删除

因为日志是 append-only，DSH 里「改写历史」的**唯一**途径是 surface 上的 `replace` 操作——它**遮蔽**旧节点，但旧事件**仍在日志里**：

- **compaction**：把一段 surface 换成 summary 节点（`surfaceOp: { op: 'replace', ... }`，见第 9 章）。
- **plugin-owned message projections**：改消息内容的插件用 `@messageProjection` 声明事件，注册纯定义到 `ctx.sessions.registerMessageProjection()`；Session 提交前校验整个决策，应用不可变消息更新，并推进 `contentGeneration`。

两个投影的区别：`surfaceOp: replace` 改的是**节点成员**（哪些事件在 surface 上），message projection 改的是**节点内容**（消息文本/块），且不改节点成员或消息身份。

---

## 5.7 fork / resume：继承与重放

跨会话「继承记忆」靠 fork / resume（第 17 章细讲子代理），这里先讲日志层面：

- **fork**：`ctx.sessions.create(id, { seed, inheritedEventCount, meta })` 把父会话到某边界为止的事件深拷贝成子会话种子，精确记录 `inheritedEventCount`。`session/end-seed { inherited: true }` 标记落在继承前缀的精确切点。
- **resume**：从持久化后端加载整条日志，重放成当前逻辑格式，再挂回 loop。

`session/end-seed` 之所以存在，是因为 seed 历史与 live 工作**字节完全相同**——没有这个边界，一个 owning 某 bracket 的插件无法区分「上一生命周期崩溃」与「现在正在运行」。

---

## 5.8 为什么一轮结束：`TurnEndReasonMap`

`turn/end` 携带原因（merge-extensible）：

| 原因 | 含义 |
|---|---|
| `completed` | 正常完成 |
| `aborted` | 被取消，带 `reason: TurnEndCancelCause` |
| `blocked` | 被阻塞 |
| `error` | 失败，带 `LlmFailure` |
| `max-tokens` | 至少一步触到输出 token 上限（压过后续 continuation） |
| `interrupted` | 崩溃孤儿 turn，恢复时合成（loop 从不 emit） |
| `forked` | fork-seed 在边界闭合了一个仍开着的 turn（loop 从不 emit） |

`max-tokens` 优先级最高：一轮里任何一步 max-tokens，整轮都记为 `max-tokens` 而非 `completed`——让消费方区分「干净停」与「被截断」。

---

## 核心术语速查

| 术语 | 定义 |
|------|------|
| **Session** | append-only 的 `SessionEvent` 日志，唯一真源 |
| **SessionEvent** | 一条日志（`type`/`seq`/`time`/`data`，可 `ignorable`） |
| **surface 事件** | 投影成 LLM 消息的 5 类事件 |
| **log-only 事件** | 边界/尝试/请求头等，不投影 |
| **SurfaceOp** | `append` 或 `replace`（遮蔽） |
| **deriveMessages()** | 把 surface 投影成 `Message[]`（缓存 + 冻结） |
| **message projection** | 改消息内容的纯定义，不改节点成员 |
| **fork / resume** | 继承前缀 / 重放日志 |
| **TurnEndReason** | `turn/end` 的结束原因 |

---

## 小结

DSH 的「记忆」= 一条 append-only 事件日志。模型历史是 `deriveMessages()` **实时投影**出来的，不是存储的。改写历史只能「遮蔽」（surface replace），不能删除。这就是「模型可见即已记录」和「无特权内核」在数据层的统一体现——日志是无损、可重建、单一真源的事实链。

下一章：[持久化：SessionPersistence 与 JSONL](./08-persistence.md)
