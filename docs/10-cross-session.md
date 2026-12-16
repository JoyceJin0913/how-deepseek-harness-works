# 第 10 章：跨会话上下文：session-reference

> **本章导读**：第 5 章讲「一个会话内部的日志」，本章讲「怎么在会话之间引用、命名、检索」。DSH 没有 Codex 那种"后台提炼记忆"，它的跨会话能力是**显式的、可审计的**四个服务：10.1 总览，10.2 讲核心 `session-reference`（跨会话引用），10.3 讲 `session-title`（标题），10.4 讲 `session-query`（检索），10.5 讲 `feedback`（反馈，简述）。

> 本章依据：`docs/subsystems/session-reference.md`、`docs/subsystems/session-title.md`、`docs/subsystems/session-query.md`。

---

## 10.1 跨会话上下文的四个能力

DSH 的「跨会话」不是自动提炼，而是四个显式服务：

| 能力 | 服务 | 回答的问题 |
|---|---|---|
| **引用** | `ctx.sessionReferenceResolver` | 怎么把另一个会话的内容**注入**当前会话？ |
| **标题** | `ctx.sessionTitle` | 会话叫什么（可搜索的名字）？ |
| **检索** | `ctx.sessionQuery` | 怎么**找到**、过滤、搜索历史会话？ |
| **反馈** | （feedback） | 用户对某条消息打了什么反馈？ |

其中 `session-reference` 是核心——它是 DSH 里**唯一能"把别的会话历史拉进当前会话"**的机制（前面聊"记忆在哪"时点过）。

---

## 10.2 session-reference：显式跨会话引用

`session-reference.md` 的定位：

> Host-backed file discovery plus structured cross-session reference requests and prepared message contexts.

（Host 支撑的文件发现 + 结构化的跨会话引用请求 + 准备好的消息上下文。）

### 两种引用：文件 vs 会话

- **文件引用**（`ctx.fileReferences`）：`@` 提及文件，返回路径级候选 `FileReferenceCandidate { path, kind }`，只做发现、不读内容。
- **会话引用**（`ctx.sessionReferenceResolver`）：`@session` 提及另一个会话，把它的当前 surface 快照成上下文。

### 输入与候选

```ts
interface SessionReferenceInput {
  sessionId: SessionId   // 权威身份
  label?: string         // 显示元数据
}

interface SessionReferenceCandidate {
  sessionId: SessionId
  label: string          // 最新日志标题，否则回退到 id
  displayTitle?: string  // 子代理的持久创建标签优先
  cwd?: string
  sameWorkspace: boolean // cwd 是否等于请求 agent 的
  createdAt: number
}
```

关键语义：**id 是权威的，label 只是显示元数据**。候选发现只搜 id/cwd/title，**从不搜 transcript 正文**（`filtering searches both alongside Session id and cwd, never transcript text`）。

### `prepare()`：把别的会话快照成 `recall` 上下文

`prepare(agent, content, references, route, signal)` 是核心操作——把每个被引用会话的当前 surface 投影成一条聚合的 `recall` 上下文，返回 `PreparedReferencedMessage`：

```ts
interface PreparedReferencedMessage {
  content: ContentBlock[]          // 去掉 mention token 后的可读消息
  additionalContext?: UserMessage  // 聚合的不可信快照（recall 上下文）
}
```

来源快照的持久记录（`SessionReferenceSource`）会精确记录：

```ts
references: [{
  sessionId, label,
  capturedFormatVersion?: number,  // 来源会话的格式 generation
  capturedThroughSeq,              // 来源会话里的坐标（不是当前会话的 seq）
  compacted, originalMessages, retainedMessages, omittedMessages, omittedBytes, truncated,
  inputIndex,
}]
```

注意 `capturedThroughSeq` 是**来源会话里的坐标**——它绝不被重解释成包含它的那个会话的 seq。这是跨会话引用可审计的关键。

### 错误与安全

`SessionReferenceErrorCode` 七种：`INVALID_CONFIG` / `INVALID_REFERENCE` / **`SELF_REFERENCE`**（引用自己）/ `TOO_MANY` / `READ_FAILED` / `BUDGET_EXCEEDED` / `CANCELLED`。

要点：

- **自引用被拒绝**（`SELF_REFERENCE`）。
- **自动预算**用 route 的 context capacity；缺失时用 64 KiB。
- 截断的预览带省略事实 + 全量快照的 spill locator。
- 引用内容是**不可信快照**（`additionalContext` 是 untrusted snapshot）——它被当作数据、不是指令。

---

## 10.3 session-title：会话标题

`session-title.md`：

> Durable latest-wins title state and the optional asynchronous provider vocabulary.

（持久的 last-wins 标题状态 + 可选的异步 provider 词表。）

### 标题状态是「last-wins」

标题由 log-only 的 `session/title` 事件承载，latest 折叠胜出：

```ts
interface SessionTitleEventData {
  title: string              // 规范化后的非空文本
  messageSeqs: SessionSeq[]  // 推导此标题用的精确 human user/message seq（用户改名时为空）
  source: SessionTitleSource
}

type SessionTitleSource =
  | { kind: 'fallback' }                       // 内置回退
  | { kind: 'provider'; provider; model? }     // 注册的 provider 生成
  | { kind: 'user' }                           // 用户显式改名
```

**用户显式改名会"钉住"标题**——`kind: 'user'` 会让自动生成停止调度（`rename` pins the title）。

### Provider 契约

`ctx.sessionTitle.register(provider)` 注册唯一可选 provider：

```ts
interface SessionTitleProvider {
  id: SessionTitleProviderId
  automatic: 'first-prompt' | 'all-prompts'   // 生成节奏
  generate(request): Promise<SessionTitleProviderResult>
}
```

provider 只能返回**来自该请求的 seq**；服务做接受侧校验（排序、规范化、字节上限），再把标题 + source seq + source kind 追加进日志。`SessionTitleLlmRequestEventData` 记录每次标题请求的**精确模型可见输入**——即使生成失败也能重建。

---

## 10.4 session-query：会话检索

`session-query.md`：

> Query vocabulary over the live-preferred logical session corpus.

（覆盖"live 优先"逻辑会话语料的查询词表。）

它是抽象 seam：Service Definition 拥有精确读、来源优先级、关系追踪、语义提取、provider 无关过滤；SQLite provider 拥有全文索引生命周期。

### 逻辑记录与 surface 分类

每个事件都带一个 `SessionEventSurface`：

```ts
type SessionEventSurface = 'current' | 'shadowed' | 'log-only'
```

这正好接第 5 章的 surface 概念：`current`（当前模型上下文）、`shadowed`（被 replace 遮蔽的历史）、`log-only`（结构性事件）。分类用**同一个 `foldSurface()`** 转换，和模型历史推导一致。

### 过滤：AND + OR

会话/事件过滤数组是 **ANDed**，一个 list 子句里的值是 **ORed**，区间是 inclusive。事件 `text` 子句是对提取的语义文本做**字面、大小写不敏感、空白弹性**的正则扫描（不依赖全文 provider）。

语义文本来自：消息、tool call/result、todo、失败/状态详情；**不进**：reasoning 块、被阻塞的 prompt、结构性事件、stream chunk。

### 全文搜索 + 关系追踪 + 血缘

- `searchSessions()`（跨会话分组）+ `searchEvents()`（单会话），用不透明 cursor 分页。
- `traceEvent()` 追踪一个事件的位置替换链（`replacementChain`）和来源引用（`sourceEventSeqs` / `derivedEventSeqs`）。
- `traceSession()` 追踪会话血缘：已知祖先 + 递归后代森林（`SessionLineageTrace`，`complete` 判别式区分"已知根"与"缺失父"）。
- `readEvent()` 有界精确读：一个事件 + 前后相邻的 raw 窗口。

### 错误分类

`SessionQueryErrorCode` 十七种，覆盖校验失败、目标缺失、surface 损坏、后端失败、部署禁用搜索、cursor 过期、来源冲突等。

---

## 10.5 feedback：会话反馈（简述）

`feedback` 子系统（每消息生命周期绑定反馈记录、乐观版本、sidecar 持久化、Host Remote 契约）在子系统索引里有条目，但**它的文档没随 0.2.2-rc.5 发行版发货**（和之前 `computer-use.md` 一样）。所以这里只能给到 README 里的一句话概括，无法逐行引源码：

> lifecycle-bound per-message feedback records, optimistic versions, sidecar persistence, and the Host Remote contract.

（生命周期绑定的每条消息反馈记录、乐观版本、sidecar 持久化、Host Remote 契约。）

如果后面需要，我可以去读 `@deepseek-ai/dsh-session-query` 相关包里 feedback 的实际源码补全这节。

---

## 核心术语速查

| 术语 | 定义 |
|------|------|
| **session-reference** | `@session` 提及，把别的会话 surface 快照成 `recall` 上下文 |
| **recall 上下文** | 跨会话引用的聚合不可信快照（`form: 'recall'`） |
| **capturedThroughSeq** | 来源会话里的坐标（不被重解释为当前会话 seq） |
| **SessionTitleSource** | fallback / provider / user（user 钉住标题） |
| **SessionEventSurface** | current / shadowed / log-only |
| **foldSurface** | 会话检索复用同一 surface 折叠（与模型历史一致） |
| **SessionLineageTrace** | 会话血缘（祖先 + 后代森林） |

---

## 小结

DSH 的跨会话能力是**显式、可审计**的，不是自动提炼：

- **session-reference** 是核心——`prepare()` 把别的会话当前 surface 投影成 `recall` 上下文注入，带精确的 `capturedThroughSeq` 坐标和预算/截断事实。
- **session-title** 给会话可搜索的名字（last-wins，用户改名钉住）。
- **session-query** 提供过滤、全文搜索、血缘、事件追踪——**复用 `foldSurface`**，和模型历史推导同一套语义。

这和第 5 章的哲学完全一致：**一切从日志派生**。跨会话引用不是"复制一份记忆"，而是"从另一个会话的日志投影一个快照"。

下一章：[能力 seam 全景](./11-capability-seams.md)
