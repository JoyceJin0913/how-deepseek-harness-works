# 第 9 章：上下文工程：压缩、计量与缓存

> **本章导读**：前面章节讲「上下文怎么生成」，本章讲「上下文怎么管理」——怎么**度量**它、**压缩**它、以及让它对 **KV Cache 友好**。9.1 总览三件事；9.2 重点讲 KV Cache 与提示词缓存；9.3 计量（token-meter）；9.4 压缩（compaction）；9.5 溢出（spill）；9.6 投影（session-projection）。

> 本章依据：`docs/subsystems/compaction.md`、`docs/subsystems/token-meter.md`、`docs/subsystems/spill.md`、`docs/subsystems/session-projection.md`。

---

## 9.1 上下文工程的三个问题

上下文太长、太大，DSH 用四个**能力 seam**（可选，都不在 agent-loop 主线上）回答：

| 问题 | 答案 | seam |
|---|---|---|
| 现在有多少 token、压力多大？ | **计量** | `ctx.tokenMeter` |
| 上下文太长了怎么办？ | **压缩** | `ctx.compaction` |
| 单个结果太大（如一次 web 抓取 100KB）？ | **落盘** | `ctx.spillStore` |
| 客户端想看日志派生的状态？ | **投影** | `ctx.sessionProjections` |

四个都是「能力 seam」——Service Definition / Provider / Consumer 三角色，后端可替换。

---

## 9.2 KV Cache 与提示词缓存（重点）

### 先厘清：这里说的是哪一层

「KV Cache」在 agent 工程语境里，通常指**第二层：提示词缓存（prompt caching）**——云厂商缓存 prompt **前缀**的 KV，前缀不变则命中，**更快、且按打折价计费**（不是指 Transformer 推理内部的 K/V 缓存）。

### DSH 没有"缓存开关"，但有"请求序列（series）"机制

DSH 没有叫 `promptCaching` 的配置项。但它有一个**结构上等价**的机制——`request/header` 事件里的 **series（请求序列）** 概念。

`session.md` 对 `request/header` 的 `reason` 定义：

> A full `request/header` snapshot with reason `'initial'` or `'resume'` records each loop-instance boundary; a changed request appends a snapshot with reason `'change'`; and an unchanged envelope beginning an explicitly declared message series or following a surface replacement appends a snapshot with reason `'series'`.

（`'initial'`/`'resume'` 记录每个 loop 实例边界；请求变了记 `'change'`；envelope 不变、开始一个显式声明的消息序列、或跟随一次 surface 替换时，记 `'series'`。）

关键点：**一个 "series" 就是"请求 envelope 稳定不变"**——同样的模型、同样的系统提示词前缀、同样的工具 schema。而这正是 provider 能做前缀缓存的前提：

```
请求 envelope 稳定 → 前缀稳定 → 缓存命中（快、便宜）
请求 envelope 变了  → 前缀断裂 → 缓存失效（全价重算）
```

所以 DSH 的 `series` 语义，就是它的**"缓存断裂检测"**：它不直接管"命中率"，但它**精确知道什么时候请求前缀会变**。

### `startsRequestSeries`：主动开新序列

`agent/pre-step` 的 `enter` 决策还能显式声明 `startsRequestSeries: true`，主动开一个新序列（`architecture.md`）：

> Surface replacements and image-offload decisions after attachment start a new request series ... unchanged resume continues the series.

（surface 替换、图片 offload 决策会开新请求序列……未变化的 resume 延续序列。）

### `systemPromptUpdate`：系统提示词怎么保持稳定

第 6 章讲过系统提示词的两种更新模式，这里再点一次它和缓存的关系：

- `systemPromptUpdate: 'in-history'` → 系统提示词**追加**在缓存历史之后 → 前缀稳定 → 缓存友好。
- 否则 → 归并到首个 system 节点 → **动了前缀** → 缓存断裂。

所以 `systemPromptUpdate` 这个 route 能力，本质上是"这个 route 能不能让系统提示词保持前缀稳定"。

### 为什么 DSH 不显式管缓存命中

这是 DSH 和 Claude Code 的差异点：

- **Claude Code**：有"提示词缓存策略与缓存断裂检测"，主动优化前缀稳定性、检测断裂并归因。
- **DSH**：把"缓存命中优化"**下放给 provider/adapter 层**——adapter 声明自己的 pricing（比如图片 token 计价），`token-meter` 用 `baseline`（usage vs estimated）去计量；DSH 自己只负责"上下文有多少、该不该压缩"。

换句话说：DSH 用 `request/header` 的 `series` 语义**记录**"前缀何时会变"，但**不主动去优化**命中率——那是 provider 的活。

### 一张表：DSH 里影响前缀稳定性的机制

| 机制 | 章节 | 对缓存前缀的影响 |
|---|---|---|
| `request/header` + `series` | 第 4/5 章 | envelope 稳定 → 前缀稳定 |
| `systemPromptUpdate: 'in-history'` | 第 6 章 | 追加更新 → 前缀稳定 |
| surface `replace`（compaction） | 9.4 | 遮蔽历史 → 前缀变 → 断裂 |
| 换模型（`model/selection`） | 第 4 章 | 换 route → 新 series |
| 图片 offload | 9.4 | 开新请求序列 |

---

## 9.3 计量：token-meter

`ctx.tokenMeter` 是「重放计量」owner——提供**可分离、不可变**的请求压力与 surface 逐节点计价快照，`logRevision` 表示测量覆盖了多少条持久事件。

### `TokenMeasurement`

```ts
interface TokenMeasurement {
  logRevision: SessionLogOffset       // 已消费的持久事件数（= 下一个未读事件 seq）
  baseline: TokenMeasurementBaseline  // 'usage'（复用 provider 实测）或 'estimated'
  surfaceDeltaTokens: number          // 相对 baseline 的有符号重计价
  totalTokens: number                 // 当前请求+响应压力
  surfaceTokens: number               // 当前 surface 的 route 计价总和
  nodes: TokenSurfaceNode[]           // 每个 surface 节点的 token 价
}
```

`baseline` 的判定规则：

- **`usage`**：最近一次成功 provider 调用有相同规范 request envelope，且其总量不低于该调用的 route 计价锚点 → 复用实测。
- **`estimated`**：没有可复用的保守实测锚点 → 自己用 heuristic 把整个 envelope + surface 计价一遍。

### `TokenSurfaceNode`：逐节点价

```ts
interface TokenSurfaceNode {
  seq: SessionSeq               // surface 事件的持久序号
  tokens: number                // route 计价（图片带视觉 token，若 adapter 声明）
  heuristicTokens: number       // 固定 heuristic（shadow-price 协议用，保证 O(1) fold 一致）
}
```

两个价目的一目了然：`tokens` 供触发/保留/选段决策，`heuristicTokens` 供替换时的 shadow-price 协议（让投影 fold 和它自己的 append 保持同口径）。

### `ContextPressureProjection`：展示用压力

```ts
interface ContextPressureProjection {
  pressureTokens?: number   // 最近一次请求的 provider 报告 prompt 大小（不含响应输出）
  projectedTokens?: number  // 下一个请求的预计：pressureTokens + surface 增减的 heuristic 重计价
  contextWindow?: number    // 最新记录的 route 容量
}
```

`projectedTokens` 的意义：compaction 本身**不报告 usage**，所以光靠 `pressureTokens` 无法反映"压缩后省了多少"——`projectedTokens` 用 delta 估计补上这个缺口，让压缩的收益立刻可见。

### API

- `ctx.tokenMeter.contextPressure(session)`：同步读最近记录的 `pressureTokens` + `contextWindow`。
- `ctx.tokenMeter.measure(session, requestHeader?)`：走持久尾部做完整计价。
- `ctx.tokenMeter.estimateMessage(message)`：固定 heuristic 给单条消息计价。

第 4 章里"上下文压力时压缩"的触发，就靠 `measure()` 的 `totalTokens`。

---

## 9.4 压缩：compaction

`compaction.md` 开篇：

> Compaction is **one optional capability**, not part of the agent-loop spine.

（压缩是**一项可选能力**，不在 agent-loop 主线上。）

它是能力 seam：Service Definition（`ctx.compaction`）+ Provider（`dsh-compaction-basic`）+ 人工 Consumer（`/compact` 命令）。一个 tokenizer/模板后端是同级实现同一接口的兄弟包。

### 三个事件 + 锁语义

`compaction/start`、`compaction/summary`、`compaction/end` 都是 **log-only**（不投影成消息）。summary 本身骑在一个 `user/message` 上，用 `surfaceOp: { op: 'replace', startSeq, endSeq }` 完成**唯一的 surface 变更**（第 5 章的"遮蔽"）。

锁覆盖**整个操作**（`compaction.md`）：

> The lock brackets the whole operation: `compaction/start` is appended first, then summarization, the `compaction/summary` record, and the `user/message` replacement all land, and only then `compaction/end`.

（锁包围整个操作：先追加 `compaction/start`，再总结、`compaction/summary` 记录、`user/message` 替换，最后才 `compaction/end`。）

**最后释放锁**让"崩溃发生在压缩中途"变成一个可检测的孤儿锁（有 `compaction/start` 无 `compaction/end`），而不是一个谎称压缩完成的 `compaction/end`。

### `CompactionResult`

```ts
interface CompactionResult {
  compactionId: CompactionId
  sourceCommandId?: CommandId
  startSeq / summarySeq / endSeq: SessionSeq
  summary: ContentBlock[]
  shadowedRange: { start: SessionSeq; end: SessionSeq }  // surface 位置 span，非数值区间
  shadowedSeqs: SessionSeq[]                              // 被遮蔽节点（权威，surface 顺序）
  shadowedTokenCount: number
}
```

注意 `shadowedRange` 是**位置 span** 而非数值 seq 区间——前一次 replace 落下一个高 seq 的 summary 节点后，`start` 可以大于 `end`；`shadowedSeqs` 才是被遮蔽节点的权威集合。

### 触发与三个入口

`CompactionTrigger = 'pressure' | 'context-overflow'`。`CompactionEngine` 三个方法：

- `compactIfNeeded(agent, trigger, signal)`：自动策略（压力跑在 `agent/pre-step` 和 `agent/request`）。
- `compactNow(agent, signal, sourceCommandId?)`：空闲期维护，阈值下也压。
- `compactRegion(start, end, agent, signal?)`：显式压一段（边界必须 tool-call/result 配对平衡）。

`ManualCompactionErrorCode`：`busy` / `cancelled` / `changed` / `summary` / `commit` / `persistence`。

### 图片 offload

`compaction-image-offload` 拥有 `image/offload` 事件 + 纯 message projection——把输入图片从消息里卸载出去，保留节点与消息身份，开新请求序列（对应 9.2 的缓存断裂）。

### 工具结果裁剪：`ctx.toolResultPruner`

确定性 head/middle/tail 裁剪：

- `measureContent(blocks)`：按 Unicode code point 算文本长度。
- `pruneContent(blocks)`：超预算时裁中间段，保留 rich-block 顺序。
- `pruneSession(session)`：对当前 surface 快照里每个超预算工具结果做替换，返回 `PruneResult { pruned, charsRemoved }`。

每个 `PrunedEntry` 记录 `originalSeq` / `replacementSeq` / `callId` / `charsBefore` / `charsAfter`，并在替换前落一条 `compaction/prune` shadow-price 事件。

### 失败恢复：`compaction/summary-error`

summary 请求失败时，`compaction/summary-error` 瀑布给监听器机会**同步记录一个持久变更**再重试；返回 `true` 表示"已推进"，provider 重新推导并重新计价。

---

## 9.5 溢出：spill

`ctx.spillStore` 是「落盘存储」seam——把 caller 提供的文本**原样持久化**，返回模型可见的 locator + 检索提示。consumer 拥有预览与溢出决策，storage 只存原文。

### `SaveTextSpill`

```ts
interface SaveTextSpill {
  owner: SpillOwner          // 保存时的存储命名空间（sessionId）
  source: SpillSource        // 描述性生产者信息（不是访问控制）
  suggestedName: string      // 命名提示（backend 消毒成单一路径段，非路径）
  content: string            // 完整 UTF-8 文本
}
```

`SpillSource` 有两种：`{ kind: 'tool', toolName, callId, label }`（工具结果）或 `{ kind: 'session-reference', sessionId, label }`（跨会话引用，见第 10 章）。

### `SpillRef` / `SpillLocator`

```ts
interface SpillRef {
  locator: SpillLocator   // 不透明 handle（本地=路径，远端=URI/key）
  bytes: number
  retrievalHint: string   // 告诉模型用 read/grep 取回
}
type SpillLocator = Branded<'SpillLocator'>
```

`saveText` 是唯一操作；失败**拒绝**（权限/ENOSPC/后端不可用），调用方决定如何降级——`spill-policy` 把失败当 best-effort，保留内联结果而非把成功调用变成 `isError`。

### 本地后端的安全

`dsh-spill-local` 写 `<root>/session-<hash>/<random>-<safeName>`：

- 私有根（`0700`，配置或懒创建）；
- `sha256(sessionId)` 会话子目录；
- `open(path, 'wx', 0o600)` **独占 owner-only 写**——种植的 symlink 无法重定向。

---

## 9.6 投影：session-projection

`ctx.sessionProjections` 是「投影 seam」——把日志派生的 per-session 状态折叠成**完整的读模型**，供客户端载体读取。`session-projection.md` 的开篇定位：

> The framework drives, the domain computes: the registry subscribes to `session/event` once and folds every committed event through every unit; domains hold no subscriptions and clients never fold domain events — they receive finished values.

（**框架驱动、领域计算**：注册表订阅一次 `session/event`，把每个已提交事件 fold 过每个 unit；领域不持有订阅，客户端从不 fold 领域事件——它们只拿到成品值。）

### `ProjectionDefinition`：纯 fold 单元

```ts
interface ProjectionDefinition<K, S> {
  key: K                              // 本 unit 拥有的投影 key
  stateSchema: ZodType<S>             // 校验持久状态
  init(header, inheritedEventCount): S  // 空日志的初始状态
  apply(state, event): S              // 纯转移：不关心的事件必须返回同一引用
  wire?: { viewSchema, view, summary? }  // 客户端视图（可选）
  stateVersion: number                // 缓存失效版本号
}
```

关键约束：所有函数必须**同步**（异步 unit 会撕裂 carrier 的一致性读切），`state` 必须是**纯 JSON**（持久缓存的前提）。`apply` 不关心的事件**返回同一 state 引用**（`Object.is` 相等 → 零下游工作）。

### 快照与变更流

```ts
interface ProjectionSnapshot {
  asOfSeq: SessionSeqCursor   // 共享水位线：最后一个事件被每个值反映（空日志 -1）
  values: Partial<SessionProjectionMap>  // 每个注册 key 的完整客户端值
}
```

- `snapshot(session)` **完全同步**：carrier 在同一 tick 读页面切片和快照，`asOfSeq` 用一个序号覆盖两者——**一致读切**。
- 变更流两档：`onChanged`（每 unit 原始 view 变了才发）和 `onEventChanged`（每事件级，一个事件改变至少一个客户端可见 unit 的 view 才发）。

### 注册与缓存

- `ctx.sessionProjections.register(definition)`：注册一个 unit，返回 `ProjectionHandle`（`stateOf`/`readerFor`/`dispose`）；同 key 同版本共享一个 unit，版本不符拒绝注册。
- `ctx.sessionProjectionCache`：持久投影缓存——在 session 创建、`turn/end`、session disposal 三个强制点 + 节流 write-behind 落盘，提供 `cachedSnapshot`（零 I/O 列表读）、`coldSnapshot`（冷读）、`hydratePrepared`（不重读持久层的水合）。

### 为什么这也算"上下文工程"

投影和第 5 章的 `deriveMessages()` 是同一哲学——**从日志派生，不另行存储**。区别在于：`deriveMessages()` 派生的是"模型看到的消息"，session-projection 派生的是"领域想读的状态"（标题、usage、inbox、turn 边界……）。二者都靠「纯 fold + 缓存 + 一致读切」保证：同一份日志，永远得到同一个读模型。

---

## 核心术语速查

| 术语 | 定义 |
|------|------|
| **prompt caching** | provider 缓存 prompt 前缀的 KV，前缀不变则命中 |
| **series（请求序列）** | `request/header` 里 envelope 稳定的段 |
| **`startsRequestSeries`** | `agent/pre-step` 主动开新序列 |
| **token-meter** | 计量 seam：surface 逐节点计价 + 压力 |
| **compaction** | 压缩 seam：用 `replace` 遮蔽一段 surface |
| **spill** | 落盘 seam：大结果存文件、模型拿 locator |
| **session-projection** | 投影 seam：日志 → 一致读模型 |
| **一致读切** | `asOfSeq` 用一个序号覆盖所有投影值 |

---

## 小结

DSH 的上下文工程 = **计量（token-meter）+ 压缩（compaction）+ 落盘（spill）+ 投影（session-projection）**，外加一层**缓存友好度**——通过 `request/header` 的 `series` 语义 + `systemPromptUpdate` 模式，精确知道"请求前缀何时会变"（缓存何时断裂），但把"怎么提高命中率"下放给 provider。

共同的主线是**「从日志派生、不另行存储」**：token-meter 从持久尾部重放计价、compaction 用 replace 遮蔽而非删、spill 把原文落盘给 locator、projection 纯 fold 出读模型——全都锚定在 append-only 日志这个唯一真源上。

下一章：[跨会话上下文：session-reference](./10-cross-session.md)
