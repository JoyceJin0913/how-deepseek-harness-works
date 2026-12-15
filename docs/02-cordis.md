# 第 2 章：Cordis 插件框架

> **本章导读**：Cordis 是 DSH 底层的插件框架。理解它，是理解「无特权内核、一切皆插件」的前提。本章按官方 primer 的「五个想法」展开：2.1 讲 Cordis 是什么，2.2 讲插件的三种形态，2.3 讲上下文（服务的仓库），2.4 讲服务与 `ctx.<key>`，2.5 讲依赖注入 `inject`，2.6 讲五种事件 dispatch 模式（重点 waterfall），2.7 讲可逆副作用与 fiber 生命周期，2.8 给实践规则。只想快速建立直觉，读 2.1 + 2.6 即可。

> 本章依据：`docs/cordis-primer.md`、`docs/cordis-api/*`（service / events / context / fiber / registry / inherited）。

---

## 2.1 Cordis 是什么

官方 primer 第一句：

> Cordis is the vendored plugin framework underneath DeepSeek Harness.

（Cordis 是 DSH 底层**内置（vendored）**的插件框架。）

它把整个架构抽象成**五个想法**（原文 "Cordis In Five Ideas"）：

1. **插件是实现了 Service 的对象**——可以是一个带 `inject` / `apply(ctx)` 字段的函数，也可以是一个 `Service` 子类。
2. **上下文是服务的仓库**——一个服务在 context 上认领一个稳定的 `ctx.<key>`（如 `ctx.tools`、`ctx.llm`、`ctx.sessions`），其他插件**按 key 查找**服务，而不是 import 某个具体实现。
3. **用 `inject` 声明服务依赖**——一个声明了所需服务的插件，会等到那些服务就绪才加载；于是**加载顺序由服务需求表达，而非手动排序**。
4. **类型化事件用于通信**——服务通过 TypeScript declaration merging 声明事件名，再用 `emit` / `waterfall` / `parallel` / `serial` / `bail` 分发。
5. **注册是可逆副作用**——prompt sections、工具 schema、adapter、provider、listener 都通过 `ctx.effect()` 或 `ctx.on()` 安装，重载与卸载时可预测地撤销。

这五条就是 DSH 前面那句「没有特权内核」的技术底座。

---

## 2.2 插件（Plugin）：三种形态

一个插件可以是三种形态之一（`registry.md` 的 `Plugin` 类型）：

| 形态 | 写法 | 说明 |
|---|---|---|
| **函数** | `function(ctx, config) {}` | 最常用；可挂 `inject` / `apply` 字段 |
| **类** | `class Foo extends Service` | 构造时 `super(ctx, name)` 注册为服务 |
| **对象** | `{ apply(ctx, config) {} }` | 用 `apply` 方法作入口 |

所有形态共享一份元数据（`Plugin.Base`）：

```ts
interface Plugin.Base<T = any> {
  name?: string                 // 显示名（诊断 / logger）
  Config?: StandardSchemaV1     // config 的标准 schema 校验器
  inject?: Inject               // 所需服务；全部就绪才加载
  provide?: string | string[]   // 本插件提供的服务名
  intercept?: Dict<boolean>     // 声明消费哪些服务的 intercept 配置
}
```

一个最小的函数插件长这样：

```ts
export const name = 'my-tool'
export const inject = ['tools']
export function apply(ctx: Context, config: MyConfig) {
  // 在这里做注册：ctx.tools.define(...)、ctx.on(...)、ctx.effect(...)
}
```

注意：DSH 里的插件包通常同时导出 `name`、`inject`、`apply`（或 `Config`），由 loader 挂载。

---

## 2.3 上下文（Context）：服务的仓库

`context.md` 的定位：

> The context is the core Cordis object: every service, event, and lifecycle API is reached through `ctx`.

（context 是 Cordis 的核心对象：所有服务、事件、生命周期 API 都通过 `ctx` 触达。）

关键性质（原文）：

> A context is a proxy: normal property reads go through the service resolver, while `extend()`, `isolate()`, and `intercept()` create scoped child contexts without mutating their parent.

（context 是一个代理：普通属性读取走服务解析器；`extend()` / `isolate()` / `intercept()` 创建**作用域化的子上下文**而不改动父上下文。）

- **`ctx.extend(meta?)`**：建一个继承当前作用域的子上下文，`meta` 的自身属性可遮蔽继承属性，父上下文不变。
- **`ctx.isolate(name, label?)`**：为某个服务名建**独立作用域**——在返回的上下文之下，对服务 `name` 的读写解析到新的 label，从而能提供不同实现而不影响父作用域。相同 `label` 的两个 `isolate()` 会**合并作用域**。
- **`ctx.intercept(name, config)`**：为下面的插件追加某服务的 intercept 配置，父上下文不受影响。

服务仓库的读写原语（`reflect`）：

- `ctx.get(name, strict?)`：读服务，不需 `inject` 要求。
- `ctx.provide(name, value)`：注册一个服务实现，返回 disposer；fiber 卸载时自动反注册。
- `ctx.set(name, value)`：只有提供该服务的 fiber 才能覆盖它。
- `ctx.accessor(name, { get, set })`：定义带 get/set 钩子的计算属性。
- `ctx.mixin(name, keys)`：把服务的某些成员直接暴露到 `ctx`（例如 `ctx.on` 转发到 `ctx.events.on`）。

`ctx.root`、`ctx.fiber`、`ctx.registry`、`ctx.reflect`、`ctx.events`、`ctx.logger` 是挂在 context 上的环境句柄（见 `inherited.md`）。

---

## 2.4 服务（Service）：`ctx.<key>`

`service.md`：

> The base class for context services. A subclass loaded as a plugin registers itself as `ctx.<name>`.

（context 服务的基类。作为插件加载的子类会把自身注册为 `ctx.<name>`。）

```ts
class MyService extends Service {
  constructor(ctx: Context) {
    super(ctx, 'myService')  // 立即注册为 ctx.myService，随 owning fiber 移除
  }
  // 业务方法…
}
```

服务用**稳定的 key** 暴露，其他插件 `ctx.myService` 直接取用——而不是 `import` 一个具体实现。这正是「替换一个 provider 就改变整个产品」能成立的原因：consumer 只依赖 key，不依赖具体类。

`Service` 上还有一批 symbol 静态成员表达高级能力：`Service.init`（构造后运行的实例方法）、`Service.check`（可用性谓词）、`Service.config`（phantom 配置类型）、`Service.invoke`（让服务可调用，如 `ctx.logger()`）、`Service.extend`（派生扩展实例）、`Service.tracker`、`Service.resolveConfig`。DSH 插件作者通常不直接碰这些，loader 和 registry 会用。

---

## 2.5 依赖注入：`inject`

`registry.md`：

> `ctx.inject(deps, callback)` — Run a callback once the requested services are available. Shorthand for `ctx.plugin({ inject, apply: callback })`.

（`ctx.inject(deps, callback)`：当所请求的服务可用时运行回调，等价于 `ctx.plugin({ inject, apply: callback })`。）

依赖声明有两种形式（`Inject` 类型）：

```ts
type Inject<M = Dict> = (keyof M)[] | { [K in keyof M]?: M[K] }
```

- **数组形式**：`inject: ['tools', 'llm']`——只请求服务，不带 intercept 配置。
- **对象形式**：`inject: { tools: {}, llm: {} }`——为每个服务附带 intercept 配置。

核心语义：**加载顺序不是手动排的，而是由服务依赖决定的**。一个 `inject: ['tools']` 的插件，会等 `tools` 服务被 provide 后才加载；依赖的服务一旦变化（如重载），插件会被卸载并重新运行。这比「按顺序 boot」稳健得多。

---

## 2.6 事件（Events）：五种 dispatch 模式

这是 Cordis 最关键、也最容易被忽略的一部分。`events.md` 的 `DispatchMode`：

| 模式 | 是否 await | 分发顺序 | 有返回值？ |
|---|---|---|---|
| `emit` | 否 | 按注册顺序观察 | 无 |
| `waterfall` | 否 | 按注册顺序观察 | **有**（around-middleware） |
| `parallel` | 是 | 所有监听器并行 | 无 |
| `serial` | 是 | 按注册顺序，直到 bail | **有**（首个 bail 值） |
| `bail` | 否 | 按注册顺序，直到 bail | **有**（首个 bail 值） |

**dispatch 模式是事件公开契约的一部分**。DSH 里新事件用 `@mode` 标签声明，生成目录会校验声明与分发点一致。

### waterfall：around-middleware

`ctx.waterfall` 是 DSH 里用得最多的模式（`agent/pre-step`、`llm/stream`、`tools/*` 都是它）。原文：

> `ctx.waterfall` is around-middleware. A listener receives `(...args, next)`. Call `next()` to delegate the possibly wrapped result to the next service; return without `next()` to short-circuit.

（`ctx.waterfall` 是「环绕式中间件」。监听器收到 `(...args, next)`。调用 `next()` 把（可能被包装的）结果委托给下一个服务；不调用 `next()` 就短路。）

```ts
ctx.on('agent/pre-step', (payload, next) => {
  // 观察 + 放行：改一下 payload，再委托
  return next()
})
ctx.on('agent/pre-step', (payload, next) => {
  // 拥有决策：短路，不再往下
  return { kind: 'reject' }
})
```

值通过 `next()` 的返回值向上传播。想**替换整个结果**也可以——下游只会看到替换后的结果。`prepend: true` 只在必须跑到普通注册之前时才用。

**实践判断**（primer）：单一决策类事件用短路设计（拥有决策的监听器不调 `next()`）；只做注解/观察的监听器必须委托。

### 何时用哪种

`cordis-primer.md` 的实践规则：

> Prefer events for interception and policy; prefer service methods for direct capability calls.

（**拦截和策略用事件；直接能力调用用服务方法。**）

事件方法都混在 `ctx` 上：`ctx.emit / parallel / serial / bail / waterfall` 分发，`ctx.on / ctx.once` 注册（返回 disposer，`once` 首次触发后自删）。`EventOptions` 支持 `prepend`（插到前面）和 `global`（无视 context 过滤）。

---

## 2.7 可逆副作用：Effect 与 Fiber

### `ctx.effect()`

`fiber.md`：

> Register a cleanup-aware effect on this fiber. `execute` runs immediately; the disposers it produces are collected and run (in reverse order) either when the returned disposer is called or when the fiber unloads.

（注册一个感知清理的副作用。`execute` 立即执行；它产生的 disposer 被收集起来，**逆序**执行——要么在返回的 disposer 被调用时，要么在 fiber 卸载时。）

```ts
ctx.effect(() => {
  const timer = setInterval(doSomething, 1000)
  return () => clearInterval(timer)  // 卸载时自动清理
})
```

`Effect` 可以返回：单个 disposer、一个 promise、或一个（可异步的）iterable 逐个 yield 多个 disposer。**disposer 按注册的逆序执行**——所以「拆解顺序」天然正确：后注册的先拆。

### Fiber：一个已加载的插件实例

`fiber.md`：

> A fiber is one loaded plugin instance: its lifecycle state, validated config, and registered effects.

（fiber 是一个已加载的插件实例：它的生命周期状态、校验过的配置、已注册的副作用。）

- `ctx.fiber` 是当前 fiber；`ctx.effect()` 委托给它。
- `fiber.uid`（唯一 id）、`fiber.ctx`、`fiber.config`、`fiber.state`（生命周期状态）。
- `fiber.dispose()`：卸载插件，等清理完成。
- `fiber.restart()`：用当前配置卸载并立即重载。
- `fiber.update(config)`：解析候选、保留 raw config、走 update waterfall。
- `fiber.getEffects()`：返回当前已注册副作用的诊断树（`EffectMeta`）。

这就是「注册是可逆副作用」的落地：插件所有动作都挂在 fiber 上，fiber 卸载时**自动、逆序、可 await** 地撤销。

---

## 2.8 实践规则

primer 的 "Practical Rules" 归纳成三条：

1. **行为封装进插件，命名归位**：工具流水线事件属于 `ctx.tools`，模型流式属于 `ctx.llm`，实时 agent 协调属于 `ctx.agents`。
2. **拦截/策略用事件，直接调用用服务方法**。
3. **每个注册都要有 disposer**：要么从 `ctx.effect()` 返回，要么用自带 disposer 的 Cordis 助手。若拆解顺序重要，就把相关工作放进同一个 effect，让逆序撤销按预期进行。

---

## 核心术语速查

| 术语 | 定义 |
|------|------|
| **Plugin** | 实现了 Service 的对象：函数 / 类 / `{ apply }` 三种形态 |
| **Context（ctx）** | 服务的仓库 + 事件总线；所有 API 经它触达 |
| **Service** | 认领 `ctx.<key>` 的服务，子类 `super(ctx, name)` 注册 |
| **inject** | 声明服务依赖，服务就绪才加载，决定加载顺序 |
| **Event** | 类型化事件，五种 dispatch 模式之一 |
| **waterfall** | around-middleware：`next()` 委托、不调 `next()` 短路 |
| **Effect** | 可逆副作用：disposer 逆序执行 |
| **Fiber** | 一个已加载插件实例，拥有生命周期/配置/副作用 |
| **extend / isolate / intercept** | 派生作用域化子上下文的三种方式 |

---

## 小结

Cordis 用五个想法撑起整个 DSH：**插件（Service 实现）→ 上下文（服务仓库）→ 注入（声明依赖）→ 事件（五种分发）→ 可逆副作用（fiber 卸载自动撤销）**。

理解了这五个，就能看懂后面每一章：`ctx.tools` 是服务、`agent/pre-step` 是 waterfall 事件、profile/bundle 是插件行的组合、插件卸载为什么能干净撤销。

下一章：[组合系统：profile / bundle / patch](./03-composition.md)
