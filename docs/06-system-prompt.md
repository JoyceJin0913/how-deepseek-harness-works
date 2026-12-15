# 第 6 章：系统提示词组装

> **本章导读**：系统提示词不是「一段写死的文本」，而是每次模型 step 之前，由多个 contributor 协作组装出来的。本章讲：6.1 组装是什么，6.2 组装上下文，6.3 四种输入（section / context / tools / variable），6.4 排序与作用域，6.5 组装与 `system-prompt/assemble` 瀑布，6.6 渲染与提交（系统提示词是 surface 节点 0），6.7 动态上下文。

> 本章依据：`docs/subsystems/system-prompt.md`。

---

## 6.1 组装是什么

`ctx.systemPrompt` 是「每次模型 step 之前组装提示词输入」的注册表服务。核心包表里它对应 `core/system-prompt`，职责是「提示词片段与工具 schema 的组装」。

一句话：**多个插件各自贡献片段，每次组装把它们按顺序拼成一个系统提示词，并附上工具 schema。**

---

## 6.2 组装上下文：`AssembleContext`

一次组装在哪个作用域解析、带什么控制信号，由 `AssembleContext` 表达。它是 merge-extensible 的：

```ts
interface AssembleContext {
  scope?: ScopeKey      // 作用域：缺席时只有 global provider 参与
  signal?: AbortSignal  // 该轮请求的控制信号
}
```

`dsh-agent` 会往里加 `agent` 和 `modelSelection` 字段。`assembleContextFor(agent, signal)` 设置 agent、scope、signal；loop 提供该 step 捕获的模型选择，重试时保留。

---

## 6.3 四种输入

组装消费四种注册输入，都由 `ctx.systemPrompt` 的注册方法提供：

### ① PromptSection —— 提示词正文片段

```ts
interface PromptSection {
  name: string                                  // 唯一名，重复注册 throw
  order: number                                 // 升序拼接；同 order 用 code-unit name 排序
  text: string | ((context) => string)          // 静态文本，或每次组装求值的 provider
  interpolate?: boolean                         // 是否插值 {{var}}，默认 true
  complete?: boolean                            // 作为「完整系统提示词」，其余片段被替换掉
}
```

`complete: true` 的片段会在协作组装后**恢复为该 scope 唯一的 prompt section**；多于一个 effective complete 会让组装失败。

### ② PromptContext —— 动态上下文

`PromptSection` 的「cache-safe」对应物——作为**持久的 user-role 快照**记录在保留的模型历史之后，仅在变化或 compaction 移除时才记录：

```ts
interface PromptContext {
  name: string
  order: number
  text: string | ((context) => string)
  interpolate?: boolean
  required?: boolean   // 可选运行时上下文被禁用时仍保留
}
```

`required: true` 保住「操作性」贡献；`interpolate: false` 保留字面文本（含形如变量的目录名）。

### ③ ToolProviderResult —— 工具 schema

```ts
interface ToolProviderResult {
  schemas: readonly ToolSchema[]      // 本次组装可见的工具 schema
  knownNames?: readonly string[]      // 预限制的名字全集（区分「配置拼错」和「故意隐藏」）
}
```

### ④ Prompt variable —— 变量

`ctx.systemPrompt.variable(name, provider)` 注册 `{{var}}` 变量，每次组装求值。scoped 值遮蔽 global；provider 可返回 `undefined`，但渲染引用了该值的片段就会失败。

---

## 6.4 排序与作用域

- **排序**：sections/contexts 按 `order` 升序拼接；同 order 按 code-unit name 排序。
- **命名分配**：仓库内贡献者通过 `getSectionOrder(name)` / `getContextOrder(name)` 拿中心化分配的排序值；运行时上下文贡献者通过 `getContextOrder()` 拿独立分配。
- **作用域遮蔽**：scoped section 遮蔽同名的 global section；同一层内重复名 throw。

`system-prompt.md` 提到一个具体顺序锚点：`TOOL_APPLY_PATCH` 取 order 1350，位于 `TOOL_EDIT`（1300）和 `TOOL_GLOB`（1400）之间——说明工具 schema 也是按统一排序体系编排的。

---

## 6.5 组装与瀑布

`ctx.systemPrompt.assemble(context)` 的流程（`system-prompt.md` 原话归纳）：

> Assemble global and scoped providers, detach tool parameters, apply canonical ordering, then run the presentation waterfall.

（收集 global 与 scoped provider → 拆出工具参数 → 应用规范排序 → 跑 presentation 瀑布。）

关键事件是 `system-prompt/assemble`（**waterfall**）：

> The returned text is authoritative; tool declarations remain provider-owned. A registered complete section is restored after this waterfall, so listeners cannot add to or replace that scope's system prompt.

（返回的文本是**权威**的；工具声明仍归 provider 所有。注册的 complete section 在瀑布之后恢复，所以监听器无法给那个 scope 添加或替换系统提示词。）

`system-prompt/change`（**emit**）在任一 prompt provider 变化时发出——它是**不过滤**的，因为全局变化影响每个 scope。

### persona 的占位

`PERSONA_PREFIX_SECTION`（`deployment:persona-prefix`）和 `PERSONA_SUFFIX_SECTION`（`deployment:persona-suffix`）是全局配置与 scoped 贡献共享的两个 slot。agent 级 `deployment:persona-prefix` 可遮蔽全局默认 persona。

---

## 6.6 渲染与提交：系统提示词是 surface 节点

这是本章最关键的一点。`system-prompt.md`：

> agent-loop renders the assembled sections with `renderPrompt` and commits the text as a `system/message` surface node — appended as surface node 0 on the first step, then replaced in place when the rendered text changes or, when the prepared call declares `systemPromptUpdate: 'in-history'`, appended after the cached history for non-empty updates in a continuing series — so the prompt reaches the model as a message of derived history rather than as a request field.

（agent-loop 用 `renderPrompt` 渲染组装好的 sections，并把文本提交为一个 `system/message` surface 节点——首个 step 追加为 surface 节点 0，渲染文本变化时**原地替换**；当 prepared call 声明 `systemPromptUpdate: 'in-history'` 时，则在缓存历史之后追加非空更新……所以提示词是以**派生历史的消息**、而非请求字段的形式到达模型的。）

含义：

1. **系统提示词不是 `request/header` 的一部分**——它是 `system/message` 这个 surface 事件，属于派生历史（第 5 章的 surface 节点 0）。
2. 提示词变化 = **替换/追加一个 system 节点**，`request/header` 不变。
3. 两种更新模式由 route 的 `systemPromptUpdate` 决定：`in-history`（读取最新 system 消息）或普通（归并到首个 system 节点）。

`{{variable}}` 插值由 `renderPrompt` 在最后执行；`interpolate: false` 保留字面文本。

---

## 6.7 动态上下文与 `refreshContext`

- **`ctx.systemPrompt.context(context)`** 注册动态上下文；每次组装求值。
- **`ctx.systemPrompt.suppressRuntimeContext()`** 在当前 scope 抑制可选动态运行时上下文（不改动拥有这些事实的服务）。
- **`ctx.systemPrompt.refreshContext(assembly, context)`**：请求准入时刷新已接受的运行时事实——contexts 的 provider 重新求值，sections/tools/变量保留已接受的组装，不重跑。

这条链路对应第 4 章里「每次尝试刷新已注册运行时事实」：动态上下文（如时间、环境、cwd）在请求前刷新，而结构性的 sections/tools 不变。

---

## 核心术语速查

| 术语 | 定义 |
|------|------|
| **PromptSection** | 提示词正文片段（name/order/text/complete） |
| **PromptContext** | 动态上下文（user-role 快照，`required` 保住操作性贡献） |
| **ToolProviderResult** | 本次组装的工具 schema + knownNames |
| **variable** | `{{var}}` 插值变量，scoped 遮蔽 global |
| **complete section** | 作为唯一系统提示词的片段，瀑布后恢复 |
| **`system-prompt/assemble`** | presentation waterfall，返回文本权威 |
| **surface 节点 0** | 系统提示词提交为 `system/message` |
| **`systemPromptUpdate`** | `in-history` 或归并到首节点 |

---

## 小结

系统提示词的组装 = 「多 provider 贡献 → 规范排序 → 协作瀑布 → 渲染 → 提交为 surface 节点 0」。它把「提示词」做成一个**可插拔、可作用域、可插值**的组装产物，而不是一段写死的字符串——这又是「一切皆插件」在提示词层的体现。

下一章：[工具系统与执行流水线](./07-tool-system.md)
