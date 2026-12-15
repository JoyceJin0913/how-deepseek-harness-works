# 第 8 章：持久化：SessionPersistence 与 JSONL

> **本章导读**：第 5 章讲了「日志是唯一真源」，本章讲「日志怎么落盘、怎么从崩溃里恢复」。DSH 的持久化是一个**能力 seam**，抽象接口 `SessionPersistence`，发行版附 JSONL 后端。本章讲：8.1 持久化 seam，8.2 `SessionHandle`（唯一的门），8.3 flush 检查点，8.4 崩溃恢复（不截断不修复），8.5 `SessionHeader`，8.6 JSONL 后端，8.7 格式拒绝与迁移。

> 本章依据：`docs/subsystems/persistence.md`、`docs/architecture.md`（Session log）。

---

## 8.1 持久化 seam

`persistence.md` 开篇：

> The seam is a [capability seam](...): one abstract service ([dsh-session-persistence](...), `ctx.sessionPersistence`) exposing `create`/`open`/`stat`/`list` over the existing `SessionEvent` — **no parallel persisted event type** — where `create` and `open` return a per-session `SessionHandle` (`read`/`append`/`flush`/`close`) that carries all log access and single-writer ownership.

（这是一个能力 seam：一个抽象服务 `ctx.sessionPersistence`，对现有 `SessionEvent` 暴露 `create`/`open`/`stat`/`list`——**没有平行的持久化事件类型**——`create`/`open` 返回一个 per-session 的 `SessionHandle`（`read`/`append`/`flush`/`close`），承载所有日志访问和单写者所有权。）

关键设计：

- **持久化不引入新的「持久事件类型」**——它持久化的就是内存里那份 `SessionEvent` 日志，不是另一套数据。
- **单写者所有权**：同一时刻只有一个 `write` handle 拥有一个 session；第二个 `open(id, 'write')` 被 `SessionAlreadyOwnedError` 拒绝。
- 发行版提供 `dsh-session-persistence-jsonl` 作为 provider；树外 provider 可实现同一契约。

---

## 8.2 `SessionHandle`：唯一的门

`persistence.md`：

> Every log read and write flows through a handle, never through id-addressed service methods: the handle is the single door the cross-process write lease guards.

（所有日志读写都通过 handle，绝不通过按 id 寻址的服务方法：handle 是跨进程写租约守护的**唯一入口**。）

```ts
interface SessionHandle extends AsyncDisposable {
  readonly id: SessionId
  readonly header: SessionHeader
  readonly inheritedEventCount: SessionLogOffset
  readonly access: SessionAccess            // 'read' | 'write'

  read(offset?, length?, options?): Promise<SessionHandleReadResult>
  append(events, options?): Promise<void>   // 首事件 seq 必须等于存储的 next-seq
  flush(options?): Promise<void>            // 持久化屏障
  close(): Promise<void>
}
```

语义要点：

- `read` 返回**有效的连续逻辑前缀**——撕裂的物理尾部绝不返回；同一 handle 的重复读**不会观察到比之前更旧的状态**。
- `append` 追加连续批次，第一个事件的 `seq` 必须等于存储的 next-seq；已提交事件**永不重写**。
- `append` 是**尽力而为**的：resolve 只保证「被接受、有序、对本 backend 实例可见」，**只有 `flush` 才承诺「崩溃后仍存活」**。
- `close` 幂等、异步、不可取消；read handle 释放资源，write handle 完成待处理持久化并释放所有权。

`SessionHandleReadResult` 还带 `eventState`（`'detached' | 'shared-frozen'`），说明事件值是独占拥有还是深冻结后共享——切片时保留生产者的 aliasing 状态。

---

## 8.3 flush 检查点

`persistence.md`：

> `session/event` is a *synchronous* notification; the mounted backend routes it by session id into the active write handle's bounded write-behind window without blocking the producer.

（`session/event` 是同步通知；挂载的 backend 按 session id 把它路由进活跃 write handle 的**有界 write-behind 窗口**，不阻塞生产者。）

机制：

1. 第一条待处理事件启动一个固定的内部批处理窗口；后续事件加入但**不重置** deadline。
2. 到期触发一次持久 `append`；写入期间被接纳的事件拿自己的 deadline，形成后续批次。
3. `session/flush` 取消等待、排空至静止——所以 loop 在领取下一轮前仍用它作「排序与错误观察检查点」。
4. 被拒绝的后台写**按序保留**事件，暂停自动路径，经 logger 报告；下次显式 flush 重试并大声拒绝给调用方。
5. `session/disposed` 做同样的最终排空并关闭 handle。

一句话：**热路径从不阻塞在 I/O 上**——append 只是进缓冲，flush 才是持久化屏障。

---

## 8.4 崩溃恢复：不截断不修复

这是 DSH 持久化最「有态度」的一点。`persistence.md`：

> A log crashed mid-turn ends with an open `turn/start` and no `turn/end`. Persistence does **not** truncate or repair it — a single turn can be huge in a long-horizon task... and those events were durably appended before the crash. It returns the physically valid contiguous log; only the incomplete fragment of a torn physical tail, belonging to an append that never resolved, is discarded.

（崩溃在一轮中途的日志，以 `turn/start` 开头却没有 `turn/end` 结尾。持久化**不截断也不修复**它——长程任务里一轮可能巨大……而且那些事件在崩溃前已经持久追加了。它返回物理上有效的连续日志；只有「一个从未 resolve 的 append」留下的撕裂物理尾部的**不完整片段**被丢弃。）

修复是**读者**的责任：

> Repair is the reader's job: resume (agent-loop) reads the stored log through its write handle, computes `interruptedTurnClosers` — missing tool errors, any open `step/end`, and a synthetic `turn/end { reason: { kind: 'interrupted' } }` — and appends them through the same handle.

（修复是读者的活：resume（agent-loop）通过 write handle 读存储日志，算出 `interruptedTurnClosers`——缺失的工具错误、未闭合的 `step/end`、以及合成的 `turn/end { reason: { kind: 'interrupted' } }`——再通过同一 handle 追加。）

只读观察者（session-query）则在**内存里**平衡一条中断的冷日志，不回写任何东西。

关键约束：**修复只在写所有权下写入**。一个 live session 的 write handle 被它的生命周期 owner 持有，所以并发 `open(id, 'write')` 会被 `SessionAlreadyOwnedError` 拒绝，而不是让修复和活 turn 竞态。

---

## 8.5 `SessionHeader`：日志旁的元数据

每个 session 的元数据**和事件日志分开**存放，不进 `SessionEventMap`，也不进 `deriveMessages()`：

```ts
interface SessionHeader {
  version: typeof SESSION_FORMAT_VERSION
  id: SessionId
  createdAt: number
  cwd?: string                      // 创建时的工作目录
  parentSession?: SessionId         // 子代理的直接创建者
  isSeeded: boolean                 // 是否含 fork 继承前缀
  origin?: 'subagent'               // 粗粒度产品分类（演示元数据，非可续跑证明）
  delegationDepth?: number          // 委派深度（递归预算跨重启存活）
  agentPreset?: string              // 该会话的 agent preset（决定工具与提示词）
}
```

`delegationDepth` 和 `agentPreset` 为什么要持久化？因为它们是「决定会话能做什么」的事实——resume 时若恢复出不同的 composition，会重放出模型已无法再执行的历史。

---

## 8.6 JSONL 后端

发行版后端 `dsh-session-persistence-jsonl`（`persistence.md`）：

> an append-only logical JSONL log per session, stored as checksummed concatenated Zstandard frames by default or raw lines by configuration, with crash-safe atomic materialization, per-batch `fsync` appends, and torn-tail truncation before the first new append.

（每个会话一条 append-only 的逻辑 JSONL 日志，默认存为**带校验和的 Zstandard 拼接帧**（或按配置存原始行），带崩溃安全的原子物化、每批次 `fsync` 追加、首次新追加前对撕裂尾部的截断。）

格式命名（`architecture.md`）：

> JSONL v0 uses `session.jsonl[.zstd]`, v1 and later use lowercase `session.vN.jsonl[.zstd]`, and committed generation paths are never renamed, replaced, or deleted.

（JSONL v0 用 `session.jsonl[.zstd]`，v1 及以后用 `session.vN.jsonl[.zstd]`；已提交的 generation 路径**绝不重命名、替换或删除**。）

Zstandard 帧的撕裂尾部能被部分解码——写路径在首次新 append 前会把完整记录耐久地重写，然后把撕裂片段丢弃。

---

## 8.7 格式拒绝与迁移

一个 build 读不了的日志，用 `SessionFormatUnsupportedError` 拒绝——它与 `SessionPersistenceCorruptionError` 的区别是「什么都没损坏」。

迁移规则（`architecture.md`）：

> The JSONL provider owns physical framing, compression, generation selection, and exclusive publication, while each adjacent migration package owns exactly one `vN -> vN+1` step.

（JSONL provider 负责物理 framing、压缩、generation 选择与排他发布；每个相邻迁移包只负责一个 `vN -> vN+1` 步骤。）

- `stat`/`list` 只读 header，选择数值最高的规范 generation，翻译受支持的历史 header，**不加载事件**。
- 历史 `open` 共享一次 per-session 迁移准备，返回当前逻辑值，源路径/字节/inode 不变。
- 只读 open 直接复用内存结果；写 open 先编码、校验、**排他发布**最终版本命名的新文件（在未改动的源旁边）。

---

## 核心术语速查

| 术语 | 定义 |
|------|------|
| **SessionPersistence** | 持久化抽象 seam（create/open/stat/list） |
| **SessionHandle** | 每会话唯一读写门（read/append/flush/close） |
| **单写者所有权** | 同一时刻一个 write handle |
| **flush** | 持久化屏障（append 只是尽力而为） |
| **write-behind 窗口** | 不阻塞生产者的有界批缓冲 |
| **interruptedTurnClosers** | 崩溃恢复补的缺失闭合 |
| **SessionHeader** | 日志旁的元数据（不进 deriveMessages） |
| **JSONL** | 校验和 Zstandard 帧的 append-only 日志 |
| **格式迁移** | 相邻包各管 vN → vN+1，源不变 |

---

## 小结

持久化 = `SessionPersistence` seam + `SessionHandle` 单写者门 + JSONL 后端。三个核心态度：**append 尽力而为、flush 才是屏障；崩溃不截断不修复、由读者补闭合；已提交的 generation 路径永不改动**。这保证了「日志是唯一真源」在物理层也成立——可重建、可重放、可迁移。

下一章：[上下文工程：压缩与投影](./09-context-engineering.md)
