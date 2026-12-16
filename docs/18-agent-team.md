# 第 18 章：多 Agent 协作

> **本章导读**：一个 agent 好办，多个 agent 怎么协作、怎么隔离、怎么分配任务？本章讲 DSH 的三层机制：18.1 总览，18.2 讲 scope（作用域注册，控制"谁看得见谁"），18.3 讲 isolate（服务实例隔离，控制"谁用哪个实例"），18.4 讲子代理树里的协作（命名、发消息、中断、枚举），18.5 讲 Agent Teams（共享任务板，文档缺失，简述）。

> 本章依据：`docs/subsystems/scope.md`、`docs/subsystems/subagent.md`、`docs/architecture.md`（capability seams / where new behavior goes）。

---

## 18.1 三种协作机制

DSH 的「多 Agent」不是"一个协调器管一群 worker"的单点模型，而是三套正交机制：

| 机制 | 回答 | 关键区别 |
|---|---|---|
| **scope（作用域）** | 谁的注册/事件对谁可见？ | 控制**贡献与事件可见性** |
| **isolate（隔离）** | 谁用哪个服务实例？ | 控制**服务实例** |
| **Agent Teams** | 怎么共享任务板、分配任务？ | 共享**任务 DAG + 所有权** |

`compositions.md` 把前两者的区别一句话说清：

> Scope controls contributions and event visibility; `isolate` controls service instances.

（scope 控制贡献与事件可见性；`isolate` 控制服务实例。）

---

## 18.2 scope：作用域注册

`scope.md` 的定位：

> The scope package supplies the identity, carrier, and scoped-layer vocabulary that makes one registration context mean both per-agent visibility and shared lifetime ownership.

（scope 包提供身份、载体、作用域层的词表，让"一个注册上下文"同时表达**按 agent 的可见性**和**共享的生命周期所有权**。）

### 身份与载体

```ts
type ScopeKey = object   // 不透明、按身份比较的作用域键

type Scoped<T extends object> = object & { readonly [ScopedBrand]: T }
```

- `ScopeKey` 是不透明的对象身份。**发行的 loop 用 live `Agent` 对象作为自己的 key**，但原语从不检查对象内容。
- `Scoped<T>` 是 `scopeTarget(base, key)` 返回的**路由接收器**上的编译期 brand——作用域过滤的事件声明要求这个 carrier 作为 `this` 类型，真实事件主体仍是显式参数。

这就是第 2 章说的「作用域过滤事件」的落地：`agent/assistant-stream`、`tools/*`、`subagent/start` 等事件都用 `this: Scoped<...>`，让 agent-scoped 监听器只收到自己 scope 的事件。

### 作用域层：全局层 + 精确 scope 层 + 遮蔽

```ts
interface ScopeLayer {
  isEmpty(): boolean   // 该层所有表是否都为空
}
```

`ScopedLayers<L>` 拥有**急切的全局层**和**懒创建的精确 scope 层**：

- 读不创建层：`peek(undefined)` 表示没有 overlay。
- `merge()` 物化出**按插入序的全局命名条目，随后是 scope 遮蔽**。
- 注册用**同一个 context** 表达可见性和 Cordis effect 所有权；一个 scope 层只有在它的整个 `ScopeLayer` 都空了才被回收。

一句话：**注册一个工具/事件监听到某个 agent 的 scope，就是"只有那个 agent 看得见、且随那个 agent 一起卸载"**——这正是第 3 章「preset 给单个会话不同能力集合」的机制。

---

## 18.3 isolate：服务实例隔离

`ctx.isolate(name, label?)`（`context.md`）：

> Create a child context with an independent service scope for `name`. Below the returned context, reads and writes of the service `name` resolve against the new label instead of the parent's, so a different implementation can be provided without affecting the parent scope.

（为服务 `name` 建一个独立作用域的子上下文。在返回的上下文之下，服务 `name` 的读写解析到新 label 而非父级，从而能提供不同实现而不影响父作用域。）

关键语义：

- **`scope` 控制"贡献和事件对谁可见"；`isolate` 控制"谁拿到哪个服务实例"**。
- 相同 `label` 的两个 `isolate()` 调用会**合并作用域**（同一个 realm）。
- `compositions.md` 的规则：一个 preset 插件若**提供某服务**，必须把 provider 和所有 consumer **isolate 在同一个 realm**——否则它提供的服务会漏到全局、影响其它会话。

所以：**scope 让某个 agent 有自己的工具/事件；isolate 让某个 agent（preset）有自己的服务实例**。前者是"加东西"，后者是"隔离实例"。

---

## 18.4 子代理树里的协作

`subagent.md` 开篇：

> The unified activation API manages local conversations and external executions. Creation ancestry, runtime ownership, and communication belong to the subagent tree.

（统一的激活 API 管理本地会话和外部执行。创建血缘、运行时所有权、通信都属于**子代理树**。）

（子代理的启动/结果机制本身是第 17 章「子代理与 fork」的内容，这里只讲**协作**维度。）

### 树与命名

```ts
// SubagentMemberNames
interface SubagentMemberNames {
  self: string    // 根是 'lead'，命名后代是斜杠路径，否则 Session id
  parent?: string // 直接创建者的名字
}
```

- **Session id 是唯一执行身份**（路由/授权/持久化/任务所有权）；**名字只是模型可见引用**。
- 根固定叫 `lead`；命名后代是「从根开始的斜杠路径」（如 `lead/worker-a`）。
- `resolveName(caller, name)` 把 `lead` 或斜杠路径解析成 Session id；**解析不授权**——消息/中断/分配时才做授权检查。

### 通信与中断

`ctx.subagents.sendMessage(sender, targetId, content, options)`：

- 要求**精确的 live 发送者** + 同一根树里的目标 Session id。
- 运行中的目标在下一步收到 Steer；idle 目标开一轮；冷目标在根下恢复。
- 根和可续跑成员可以**跨分支**互发消息。

`ctx.subagents.interrupt(targetSessionId, authority)`：

- 权限是 `user`（受信 Host 操作）或 `ancestor`（目标的创建血缘里的精确 live Agent）。
- fire-and-return：取消信号先发出，目标观察到才停。

### 枚举：`listDescendants` 与 catalog

父拥有的 `subagentCatalog` 投影列出所有本地子代理。`listDescendants(rootSessionId)` 递归读每个父的 catalog，返回稳定先序的后代，每行带 `parentId`、`depth`、`path`（当从根开始每段都有名字时）。

`list_agents`（模型可见工具）暴露根 + 可到达的可续跑后代，标记 `running` / `inactive`——注意这**不描述任务完成度**，也不保证 `send_message` 会成功。

---

## 18.5 Agent Teams：共享任务 DAG（简述）

`agent-team.md` 在子系统索引里有条目，但**文档没随 0.2.2-rc.5 发货**（和 `feedback.md`、`computer-use.md` 一样）。`architecture.md` 里的唯一概括：

> [Agent Teams](subsystems/agent-team.md) adds task policy and a shared task board when enabled for a root Session. Ordinary subagent controls own identity, messaging, discovery, interruption, and inbox waiting.

（Agent Teams 在根 Session 启用后提供**任务策略 + 共享任务板**。普通子代理控制工具负责身份、消息、发现、中断、收件箱等待。）

README 索引里补充一句定位："shared task DAG and task ownership for a subagent tree"（子代理树的共享任务 DAG + 任务所有权）。

也就是说：**普通子代理是"点对点"的（谁创建谁、谁给谁发消息），Agent Teams 在此基础上加了一层"共享任务板"**——把一棵子代理树的任务组织成 DAG，并追踪任务所有权。具体实现细节需要去读 `@deepseek-ai/dsh-agent-team` 包源码才能补全。

---

## 核心术语速查

| 术语 | 定义 |
|------|------|
| **ScopeKey / Scoped** | 作用域身份 / 路由载体（`scopeTarget`） |
| **ScopedLayers** | 全局层 + 懒创建的精确 scope 层 + 遮蔽 |
| **isolate** | `ctx.isolate`：服务实例隔离到独立 realm |
| **scope vs isolate** | scope 管贡献/事件可见性，isolate 管服务实例 |
| **subagent tree** | 创建血缘 + 运行时所有权 + 通信的树 |
| **lead / 斜杠路径** | 根名 / 命名后代的全名 |
| **subagentCatalog** | 父拥有的子代理目录投影 |
| **Agent Teams** | 共享任务 DAG + 任务所有权（文档缺失） |

---

## 小结

DSH 的多 Agent 协作靠三套正交机制：

- **scope** 让注册/事件**按 agent 可见**（且随 agent 一起卸载）；
- **isolate** 让服务**实例按 realm 隔离**（preset 提供服务的正确姿势）；
- **子代理树 + Agent Teams** 提供**通信、命名、枚举、共享任务板**。

三者的共同地基是第 2 章的 Cordis「作用域化 context」和第 5 章的「日志派生」——**身份是 Session id、名字是引用、一切从日志和注册表派生**，没有"协调器中心化状态"这回事。

下一章：[目标·计划·调度](./19-goal-plan-schedule.md)
