# 第 7 章：工具系统与执行流水线

> **本章导读**：工具是模型「手」的接口。DSH 里所有模型能力都注册到 `ctx.tools`，并走同一条带把关的执行流水线。本章讲：7.1 `ToolDefinition` 是什么，7.2 `defineTool` 与 schema DSL，7.3 注册/作用域/限制，7.4 带把关的执行流水线（重点），7.5 决策类型，7.6 结果与错误，7.7 并发与调度，7.8 UI 呈现。

> 本章依据：`docs/subsystems/tools.md`、`docs/tool-execution-pipeline.md`。

---

## 7.1 `ToolDefinition`：一个注册的工具

一个工具 = 模型可见的 `ToolSchema` + 执行函数 + 输出契约 + 可选回调：

```ts
interface ToolDefinition extends ToolSchema {
  output: ToolOutputDefinition        // 必填的规范输出契约
  execute(args, exec): Promise<unknown>  // 执行，返回规范 lossless-JSON 值
  projectContent?(exec, result)       // 在 post-execute 前安装执行期准备的内容
  finalizeContent?(exec, result)      // 最后一公里的模型可见内容变换
  timeoutMs?: number                  // 协作式超时预算（绝不发给模型）
  isConcurrencySafe?(args): boolean   // 能否与兄弟调用并行
  presentCall?(args)                  // UI 呈现 pending 态
  presentResult?(args, result)        // UI 呈现完成态
}
```

关键约束（`tools.md` 原文）：

> The registry's `schemas()` builds the model-facing `ToolSchema[]` by an explicit allowlist — `output`/`execute`/`projectContent`/`finalizeContent`/`timeoutMs`/`isConcurrencySafe`/`presentCall`/`presentResult` must never leak into a model request.

（注册表的 `schemas()` 通过**显式白名单**构建模型可见的 `ToolSchema[]`——`output`/`execute`/`projectContent`/`finalizeContent`/`timeoutMs`/`isConcurrencySafe`/`presentCall`/`presentResult` 绝不泄露进模型请求。）

也就是说：模型只看到 `name`/`description`/`parameters`，执行与呈现回调全在 Host 侧。

`ToolOutputDefinition` 是工具输出的契约：

```ts
interface ToolOutputDefinition {
  schema: JsonSchemaNode                     // 对每个成功规范值强制校验
  render(args, value): ContentBlock[]        // 从参数+值投影到模型内容
  presentationMeta?(args, value): JsonValue  // 可重放的呈现投影
}
```

---

## 7.2 `defineTool` 与 schema DSL

工具作者几乎不手写 `ToolDefinition`，而是用 `defineTool({ name, description, parameters, output, execute, … })`。它把参数推断绑定到 schema 编译与校验，把 `execute`/`render` 绑定到 `InferValue<OutputSchema>`。

参数与输出共用一套 JSON 值 schema 词表（`ValueSchemaSpec`）：

```ts
type ValueSchemaSpec =
  | string | number | integer | boolean | null
  | array | object | json | oneOf   // 精确匹配其一
```

要点：

- `{ type: 'json' }` → `JsonValue`，编译成「仅注解、无约束」的原始 schema。
- object 节点显式声明 `additionalProperties: true | false`；参数定义是「隐式 open object」，每属性用 `required: true` 标注。
- `InferValue<S>` / `InferArgs<S>` 从声明推断 TS 类型，精确到 16 层容器，之后回退到 `JsonValue`。
- 参数不匹配抛 `ToolArgsError`（`INVALID_ARGS`）；body/后策略值无效抛 `ToolOutputError`（`INVALID_TOOL_OUTPUT`）。

---

## 7.3 注册、作用域与限制

`ctx.tools` 的注册 API：

- **`register(definition, options?)`**：全局注册，或在调用 agent 的 scope 注册。scoped 工具遮蔽 global；同层重复名、保留名 `run_code` 失败。
- **`restrict(filter)`**：为当前 scope 过滤全局工具——`allow`（只留）和/或 `deny`（移除）。多个 restriction **取交集**，且不影响 scope 自己的注册。
- **`resolve(context)`**：每 step 解析一次准入的工具集（`ResolvedToolSet`），含条件激活。
- **`schemas(scope, toolSet)`**：投影成模型可见的 `ToolSchema[]`。

### 条件激活：`when`

注册可带 `when(context)` 条件，在每 step 由 `ctx.tools.resolve()` 求值，决定该 step 是否可见/可调用该工具：

```ts
interface ToolRegistrationOptions {
  when?: (context: ToolActivationContext) => boolean | Promise<boolean>
}
```

`ToolActivationContext` 带 `agent`、`modelSelection`（该 step 捕获的 provider/model/effort）、`signal`。

### `ToolRestriction`：deny 优先

```ts
interface ToolRestriction {
  allow?: readonly string[]  // 只保留这些
  deny?: readonly string[]   // 移除这些
}
```

deny-only 过滤**放行**后来未列出的继承工具；allow-list 则**排除**它们。scope 自己的注册豁免。

---

## 7.4 带把关的执行流水线（核心）

`tool-execution-pipeline.md` 的流程（原文归纳）：

> The `tools/pre-execute` waterfall runs first, monotonic guards run next, and the `tools/execute` and `tools/post-execute` waterfalls follow; the three waterfalls may transform a call.

（`tools/pre-execute` 瀑布先跑，单调 guard 其次，然后是 `tools/execute` 和 `tools/post-execute` 瀑布；三个瀑布都可能改写这次调用。）

```mermaid
flowchart TD
  M["assistant 消息含 tool-call block"] --> TC["Session 事件 tool/call（先落日志）"]
  TC --> PRE["tools/pre-execute 瀑布<br/>allow / deny / cancel / ask"]
  PRE -->|allow| G["单调 guard<br/>（只能 deny，不能 allow）"]
  PRE -->|ask| AP["ctx.approval 一次性审批<br/>allowed-once 才继续"]
  G --> EX["tools/execute 瀑布<br/>（timeout/retry/metrics 环绕分派）"]
  EX --> BODY["工具 execute() 函数体"]
  BODY --> POST["tools/post-execute 瀑布<br/>accept / replace / block / 加上下文"]
  POST --> FIN["finalizeContent → tools/result"]
  FIN --> TR["Session 事件 tool/result"]
```

逐步说明：

1. **`tool/call` 先落日志**，UI 显示 pending 卡片。
2. **`tools/pre-execute`**（waterfall）：`allow`（放行）、`deny`（拒绝）、`cancel`（规范取消结果）、`ask`（走审批，只有 `allowed-once` 才继续）。
3. **单调 guard**：`ToolGuard` 只有 deny 结果——`undefined` 保留瀑布决策，返回 reason/denial 只能**减少**权限，后续监听器无法撤销。这是「身份受保护」的最终预分派策略。
4. **`tools/execute`**（waterfall）：timeout、retry、metrics 等**环绕分派**的包装。只能改 `exec.signal`，call 身份不可变。
5. **工具体执行**：`execute()` 返回规范值；文件变更走 `fs/write-intent`/`fs/edit-intent` 门。
6. **`tools/post-execute`**（waterfall）：`accept`（原样/替换 content 或 value）、`block`（把纠正性反馈变成 error 结果）、attach context。
7. **`finalizeContent` → `tools/result`**：最后一公里内容不变式 + 同步通知（冻结的权威结果）。

一句话：**模型只是「提出」工具调用，harness 负责「把关、执行、改写、记录」**——这正是第 1 章「模型 vs harness 分工」的落地。

---

## 7.5 决策类型

三个瀑布返回类型化的 **Decision**（与 `agent/*` 瀑布共享的惯例）：

```ts
type PreToolDecision =
  | { kind: 'allow' }
  | { kind: 'deny'; reason: string; info?: ToolErrorInfo }
  | { kind: 'cancel' }
  | { kind: 'ask'; reason?: string; displayReason?: … }

type PostToolDecision =
  | { kind: 'accept'; content?: ContentBlock[]; additionalContexts?: UserMessage[] }
  | { kind: 'accept'; value: JsonValue; … }
  | { kind: 'block'; feedback: ContentBlock[]; info?: ToolErrorInfo; … }
```

关键规则（`tools.md`）：

> Arguments cannot be rewritten because history, audit, UI, and execution must agree.

（参数不能被改写，因为历史、审计、UI、执行必须一致。）

post-policy 里 content 替换与 value 替换**只能二选一**：替换 content 保留规范值（呈现策略），替换 value 则重新校验并重算 content/metadata（这才是保密策略——要隐藏程序值就 block 或替换 value）。

`ToolGuard`（单调 deny）：

```ts
type ToolGuard = (execution) => string | ToolGuardDenial | undefined
```

guard 在 pre-execute 之后、工具体之前求值，只能减少权限。

---

## 7.6 结果与错误

```ts
type ToolExecutionResult = ToolExecutionSuccess | ToolExecutionFailure

interface ToolExecutionSuccess {
  isError: false
  value: JsonValue           // 执行局部规范值（不落持久事件）
  content: ContentBlock[]    // 模型可见内容
  additionalContexts?: UserMessage[]
  concludesTurn?: true       // 标记本轮在此成功后结束
}

interface ToolExecutionFailure {
  isError: true
  error: ToolFailure         // message + 可选 info
  content: ContentBlock[]
}
```

`ToolErrorInfo`（结构化错误身份）：`{ name, code, reason? }`——`reason` 保留原始用户可见细节，但**不进模型可见内容**。

注册表会从多种来源填充 `info`：

| 来源 | code |
|---|---|
| 抛出的 `HarnessError` | 其 `name`/`code` |
| 取消 | `ABORTED` / `ABORTED_BEFORE_DISPATCH` |
| 超时策略 | `TOOL_TIMEOUT` |
| 审批未通过 | `APPROVAL_REJECTED` / `APPROVAL_CANCELLED` / `APPROVAL_UNAVAILABLE` |
| 未知工具 | `UNKNOWN_TOOL` |
| 缺 Agent/服务/开放 turn | `TOOL_CONTEXT_UNAVAILABLE` |

失败**不会结束 turn**——`UNKNOWN_TOOL` 等结构化错误让模型看到错误并自行决定下一步。

---

## 7.7 并发与调度

- **`isConcurrencySafe(args)`**：纯同步分类器，只有 `true` 才允许并行；省略/异常/非 true 都是排他。
- **`ToolExecutionMode`**：`parallel`（可与兄弟重叠）或 `exclusive`（单独跑，形成顺序屏障）。
- 调度用「**排他屏障 + 滚动并行池**」，开始前重新分类。
- `ToolBatchInput.maxParallelToolCalls`：覆盖本次 batch 的并发上限（只作用于并发安全 root 调用）。

---

## 7.8 UI 呈现：`presentCall` / `presentResult`

工具通过**呈现意图（render intent）**描述自己在 UI 里怎么显示，**provider 中立**（不依赖任何客户端协议）：

- `presentCall(args)` → `ToolCallView`：pending 态（`generic` / `terminal` / `diff` 卡片）。
- `presentResult(args, result)` → `ToolResultView`：完成态（`generic` / `terminal` / `diff` / `search` / `read` / `web` 卡片）。

关键约束：**纯函数、无副作用**——因为 UI 可能在实时流式**和**日志重放时都调用它，只能依赖 `args`。这让工具卡片「可重放」：同一份日志能重建同样的卡片。

---

## 核心术语速查

| 术语 | 定义 |
|------|------|
| **ToolDefinition** | schema + execute + output + 可选回调 |
| **defineTool** | 参数/输出类型化 DSL |
| **ToolOutputDefinition** | 输出契约：schema + render + presentationMeta |
| **ToolRestriction** | per-scope 的 allow/deny 过滤 |
| **when** | 条件激活，每 step 解析 |
| **pre/execute/post 瀑布** | 三个可改写调用的 waterfall |
| **ToolGuard** | 单调 deny（只能减少权限） |
| **PreToolDecision** | allow / deny / cancel / ask |
| **PostToolDecision** | accept / block |
| **ToolExecutionResult** | Success / Failure（value 执行局部、content 模型可见） |

---

## 小结

工具系统 = `ToolDefinition`（定义）+ `defineTool`（DSL）+ `ctx.tools`（注册/作用域/限制）+ 一条带把关的执行流水线（pre-execute → guard → execute → post-execute → finalize → result）。

核心思想：**模型只提调用，harness 把关并记录**。三个瀑布是可插拔策略的接缝，guard 是单调的最后防线，参数不可改写保证「历史、审计、UI、执行」四者一致。

下一章：[持久化：SessionPersistence 与 JSONL](./08-persistence.md)
