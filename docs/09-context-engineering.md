# 第 9 章：上下文工程：压缩、计量与缓存

> **本章导读**：前面章节讲「上下文怎么生成」，本章讲「上下文怎么管理」——怎么**度量**它、**压缩**它、以及让它对 **KV Cache 友好**。9.1 总览三件事；9.2 重点讲 KV Cache 与提示词缓存（DSH 的对应机制）；9.3 计量（token-meter）；9.4 压缩（compaction）；9.5 溢出（spill）；9.6 投影（session-projection 简述）。

> 本章依据：`docs/subsystems/compaction.md`、`docs/subsystems/token-meter.md`、`docs/subsystems/spill.md`、`docs/subsystems/session-projection.md`。

---

## 9.1 上下文工程的三个问题

上下文太长、太大，DSH 用三个**能力 seam**（可选，都不在 agent-loop 主线上）回答：

| 问题 | 答案 | seam |
|---|---|---|
| 现在有多少 token、压力多大？ | **计量** | `ctx.tokenMeter` |
| 上下文太长了怎么办？ | **压缩** | `ctx.compaction` |
| 单个结果太大（如一次 web 抓取 100KB）？ | **落盘** | `ctx.spillStore` |

这三个都是「能力 seam」——Service Definition / Provider / Consumer 三角色，可以替换后端。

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
| 图片 offload | 第 9 章 | 开新请求序列 |

---

## 9.3 计量：token-meter

`ctx.tokenMeter` 提供「可重放的计量快照」，供请求压力判断和 surface 逐节点计价。核心类型 `TokenMeasurement`：

```ts
interface TokenMeasurement {
  logRevision: SessionLogOffset       // 已消费的持久事件数
  baseline: TokenMeasurementBaseline  // 'usage'（复用 provider 实测）或 'estimated'
  surfaceDeltaTokens: number          // 相对 baseline 的有符号重计价
  totalTokens: number                 // 当前请求+响应压力
  surfaceTokens: number               // 当前 surface 的 route 计价总和
  nodes: TokenSurfaceNode[]           // 每个 surface 节点的 token 价
}
```

要点：

- **`baseline.kind === 'usage'`**：最近一次成功 provider 调用有相同规范 envelope，且总量不低于该调用的 route 计价锚点 → 复用实测；否则 `estimated`（自己用 heuristic 计价）。
- 每个 surface 节点（`TokenSurfaceNode`）带 `tokens`（route 价，含图片视觉 token）和 `heuristicTokens`（固定 heuristic，供 shadow-price 协议用）。
- `ctx.tokenMeter.contextPressure(session)` 同步读最近的 `pressureTokens` + `contextWindow`；`measure()` 做完整计价。

第 4 章里"上下文压力时压缩"的触发，就靠 `token-meter` 给出的 `totalTokens`。

---

## 9.4 压缩：compaction

`compaction.md` 开篇：

> Compaction is **one optional capability**, not part of the agent-loop spine.

（压缩是**一项可选能力**，不在 agent-loop 主线上。）

它是能力 seam：Service Definition（`ctx.compaction`）+ Provider（`dsh-compaction-basic`）+ 人工 Consumer（`/compact` 命令）。

### 三个事件

`compaction/start`、`compaction/summary`、`compaction/end` 都是 **log-only**（不投影成消息）。summary 本身骑在一个 `user/message` 上，用 `surfaceOp: { op: 'replace', startSeq, endSeq }` 完成**唯一的 surface 变更**（第 5 章的"遮蔽"）。

### 触发

`CompactionTrigger = 'pressure' | 'context-overflow'`。压力压缩跑在 `agent/pre-step` 和 `agent/request`；`compactNow()` 是空闲期维护；`compactRegion()` 显式压一段。

### 关键：遮蔽，不删

压缩用 `replace` 把一段 surface 换成 summary 节点——**旧事件仍在日志里**（第 5 章）。`CompactionResult.shadowedRange` / `shadowedSeqs` 记录被遮蔽的节点。

### 工具结果裁剪

`ctx.toolResultPruner` 确定性裁剪超预算的工具结果中间段（head/middle/tail），保留 rich-block 顺序，按 Unicode code point 切（不劈开 surrogate pair）。

---

## 9.5 溢出：spill

`ctx.spillStore` 是「落盘存储」seam——把 caller 提供的文本**原样持久化**，返回一个模型可见的 locator + 检索提示：

```ts
interface SpillRef {
  locator: SpillLocator   // 不透明 handle（本地=路径，远端=URI/key）
  bytes: number
  retrievalHint: string   // 告诉模型用 read/grep 取回
}
```

`saveText` 是唯一操作；失败**拒绝**（权限/ENOSPC/后端不可用），调用方决定如何降级（spill-policy 把失败当 best-effort，保留内联结果）。本地后端用 `open(path, 'wx', 0o600)` 独占写，防 symlink 重定向。

---

## 9.6 投影：session-projection（简述）

`ctx.sessionProjections` 是「投影 seam」——把日志派生的 per-session 状态折叠成**完整的读模型**，供客户端载体读取。

核心是纯同步的 `ProjectionDefinition`（`init` + `apply`）——每个已提交事件都 fold 一遍；`apply` 不关心的事件返回同一 state 引用（`Object.is` 相等 = 零下游工作）。`snapshot(session)` 给出**一致读切**（`asOfSeq` 是共享水位线）。

一句话：**框架驱动（订阅一次 `session/event`）、领域计算（纯 fold）、客户端只读成品值**。这和第 5 章的 `deriveMessages()` 是同一哲学——从日志派生，不另行存储。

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

---

## 小结

DSH 的上下文工程 = **计量（token-meter）+ 压缩（compaction）+ 落盘（spill）+ 投影（session-projection）**，外加一层**缓存友好度**——通过 `request/header` 的 `series` 语义 + `systemPromptUpdate` 模式，精确知道"请求前缀何时会变"（缓存何时断裂），但把"怎么提高命中率"下放给 provider。

下一章：[跨会话上下文：session-reference](./10-cross-session.md)
