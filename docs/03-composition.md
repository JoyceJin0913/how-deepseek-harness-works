# 第 3 章：组合系统：profile / bundle / patch

> **本章导读**：DSH 不靠「写死一个 app」来定义自己，而是靠**组合**。本章讲清三个概念怎么协作：3.1 讲组合的整体图景，3.2 讲 profile（具名组装），3.3 讲 bundle（分发格式），3.4 讲 patch（覆盖指令）与 patch 方言，3.5 讲层的叠加顺序，3.6 讲 agent preset（bundle patch 的一种声明），3.7 讲 HMR 与 `--dump-config`。读完后你会明白：为什么「任何一行都能被你的 patch 替换」。

> 本章依据：`docs/architecture.md`（Profiles and bundles / Application launch）、`references/composition-reference.md`、`references/compositions.md`，以及几个真实 bundle 的 `package.json`。

---

## 3.1 组合是什么

官方架构文档一句话：

> A running `dsh` is a plugin tree composed at boot from ordered layers.

（运行中的 `dsh` 是一棵**插件树**，由启动时**按序叠加的层**组合而成。）

这句话是关键：DSH 没有「一个写死的程序」，它只有「一棵树 + 一组按顺序叠上去的层」。第 2 章的 Cordis 给了「插件怎么被加载」，本章回答「**哪些插件、按什么顺序、谁覆盖谁**」。

三个角色各司其职：

| 概念 | 一句话 | 类比 |
|---|---|---|
| **profile** | 具名组装，列出叠哪些 bundle | 一份「说明书」 |
| **bundle** | 分发一组 Cordis 配置行 + 代码 | 一盒「零件」 |
| **patch** | 按 id 覆盖某行、或插入新行 | 贴在说明书上的「便签」 |

---

## 3.2 Profile：具名组装

原文：

> A **profile** is a named composition stored in the Harness home. It lists the bundles it stacks, holds any out-of-tree plugins it installs, and keeps the user's own `cordis.patch.yml`.

（profile 是存放在 Harness home 中的**具名组装**。它列出自己叠放的 bundle，存放自己安装的树外插件，并保存用户自己的 `cordis.patch.yml`。）

一个 profile 记录三样东西：

1. **叠放哪些 bundle**（有序列表）；
2. **自己安装的树外插件**（不在任何 bundle 里的额外插件）；
3. **用户的 `cordis.patch.yml`**（对上面所有 bundle 的覆盖）。

随发行版附带五个模板：`web`、`headless`、`sdk`、`sdk-minimal`、`acp`，用 `dsh --profile <name>`（或 `dsh <name>`）选择。`plugin` 是保留给插件管理命令的名字，同名 profile 要用 `--profile plugin` 显式选择。

### 五个模板的分工

| profile | 组成 | 用途 |
|---|---|---|
| `web` | `dsh-base` + `dsh-web-app` | 浏览器应用 |
| `headless` | `dsh-base` + `dsh-headless` | 无服务器的一次性运行器 |
| `sdk` | `dsh-base` + `dsh-sdk-app` | SDK JSON-RPC 服务器 |
| `acp` | `dsh-base` + `dsh-acp-app` | 仅自动化的 ACP 服务器 |
| `sdk-minimal` | 单一 bundle（例外） | 自成一棵完整显式 SDK 树，**不套 `dsh-base`** |

`dsh-base` 是前四个 profile 的共享第一层（模型适配器、工具、持久化、沙箱/审批策略、设置、凭据、遥测）。`dsh-sdk-minimal` 是刻意保留的例外——一个 bundle 拥有完整的显式 SDK 树，不应用 `dsh-base`。

---

## 3.3 Bundle：分发格式

原文：

> A **bundle** is a distribution format for Cordis config rows and the code they mount, so whatever it inserts stays patchable by the layers above it.

（bundle 是 Cordis 配置行及其挂载代码的**分发格式**，因此它插入的内容始终可被其上各层 patch。）

两者都在各自的 `package.json` 里用 `dsh` 字段声明自己：

> `dsh.profile` lists a profile's bundles, and `dsh.bundle` points at a bundle's patch file.

（`dsh.profile` 列出一个 profile 的 bundle，`dsh.bundle` 指向一个 bundle 的 patch 文件。）

我在安装包里实际读到的几个真实 bundle 的声明：

```jsonc
// @deepseek-ai/dsh-base
{ "dsh": { "bundle": { "patch": "./cordis.patch.yml" } } }

// @deepseek-ai/dsh-web-app —— 一个 bundle 可以带多个 patch 文件
{ "dsh": { "bundle": { "patch": [
    "./cordis.patch.yml",
    "./presets/standard.patch.yml",
    "./presets/ptc.patch.yml",
    "./presets/minimal.patch.yml",
    "./presets/cordis.patch.yml"
] } } }
```

所以一个 bundle = 一个 npm 包 + 一个（或多个）patch 文件，patch 文件里就是它贡献的一堆「行」（row）。

---

## 3.4 Patch：覆盖指令，及 patch 方言

`composition-reference.md` 定义了 patch 方言（loader patch dialect）：

- **`insert: [rows]`**：追加行；若 `id` 指向一个已有的 `group: true` 行，则把行追加进那个 group 的 `config` 列表。
- **带 `id`、没有 `insert` 的 patch**：定位已有行，**提供的字段整体替换该行**；`config` 是**整体替换，从不深合并**——所以你必须把该行需要的所有字段重写一遍。truthy 的 `name` 是「断言原插件名」，而非改名。
- **无 `id` 的非 insert patch、或匹配不到行的目标**：警告并跳过。

一行（row）有哪些字段：

```ts
// 行结构
{ id, name, config?, disabled?, inject?, intercept?, isolate? }
```

- `id`：唯一标识，patch 按它定位。
- `name`：插件包名（插入的相对路径锚定在 patch 文件旁）。
- `config`：插件的配置。
- `disabled`：布尔、null、或 `!!js` 表达式（每次 mount 决策时对 Loader 上下文求值）。
- `isolate`：把服务名映射到 `true` 或 realm 标签，隔离服务实例。
- `group: true` + `name: cordis:group`：让 `config` 成为嵌套的条目列表，允许按 id 往里插入。
- `cordis:include`：从 `config.path` 加载字面 YAML/JSON 条目列表。
- `!!js` 标量：Loader 表达式（不是 `!js`）。在 `config` 里，它们在行声明的 injection 激活后、对该插件的 context（`ctx.<service>`）求值。

一个最小示例——**插入**一个新 preset 行（`compositions.md` 的真实例子）：

```yaml
- insert:
    - id: preset-review
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: review
        name: Review
        description: Reviews changes with the shell only.
        order: 10
        plugins:
          - id: persona
            name: '@deepseek-ai/dsh-persona'
            config:
              prefix: You review software changes.
          - id: tool-bash
            name: '@deepseek-ai/dsh-tool-bash'
```

**覆盖**一个已有行（注意 `config` 整体重写）：

```yaml
- id: preset-standard
  name: '@deepseek-ai/dsh-agent-preset'
  config:
    id: standard
    order: 1
    plugins:
      # 发货列表 + 你的改动，全部重写
```

---

## 3.5 层的叠加顺序

原文：

> Layers apply to an empty entry list: the profile's ordered bundles, its `cordis.patch.yml`, the home patch, then `--patch` overlays.

（各层依次应用在一个空条目列表之上：profile 的有序 bundles、其 `cordis.patch.yml`、home patch，最后是 `--patch` overlay。）

```
空条目列表
  → profile 的有序 bundles（每个 bundle 是一层行）
  → profile 的 cordis.patch.yml
  → home patch
  → --patch 命令行 overlay   ← 最高优先级，最后应用
```

**后应用的同 id 行覆盖先应用的行**。所以越靠右越「赢」。要看你机器最终 boot 出的树：

```sh
dsh --profile web --dump-config
```

它打印出的任何一行，都能被你的 patch 替换掉。

---

## 3.6 Agent preset：一种特殊的声明

`preset` 不是独立机制，而是 `@deepseek-ai/dsh-agent-preset` 的一种**声明**，由 bundle patch 携带。`compositions.md`：

> Agent presets are ordinary `@deepseek-ai/dsh-agent-preset` declarations carried by bundle patches. Nothing edits a declaration in place: a preset is created or changed by installing a bundle whose patch declares or overrides it.

（agent preset 就是 bundle patch 携带的普通 `@deepseek-ai/dsh-agent-preset` 声明。没有任何东西会原地改声明：创建或修改 preset，就是安装一个「patch 声明或覆盖了它」的 bundle。）

一个声明行的 `config` 字段：`id`（必填，小写字母/数字/连字符）、`plugins`（必填的 Cordis 条目列表）、可选的 `name`、`description`、`order`。Loader 行的 `id` 惯例是 `preset-<id>`。

**Host vs preset 的放置规则**（`compositions.md`）：

- **Host 插件**提供共享服务：工具与 prompt 注册表、Agent loop、会话、持久化、设置、沙箱策略、模型路由、子代理后端。
- **Preset 插件**向那些注册表贡献作用域化的工具、persona、prompt sections、策略。
- 一个 preset 插件若**提供某服务**，必须把 provider 和所有 consumer **isolate 在同一个 realm**；被 Host 插件消费的服务属于 Host 配置。
- `scope` 控制贡献与事件可见性；`isolate` 控制服务实例。

一句话：**想让所有会话都有的能力 → 放 Host；想让某个 preset 独有的能力 → 放 preset，且服务要 isolate。**

---

## 3.7 HMR 与启动

YAML 控制 HMR：`base` 启用仅监视配置的 `dsh-hmr`；headless、SDK、ACP 禁用它；`sdk-minimal` 不含它。profile patch 可覆盖这些默认值。HMR 协调监听与重载；启动器提供 profile 数据和就绪信号。

`base` 还提供用于 Web 和 Agent 的 Plugin Manager。

应用启动也统一走具名 profile：Node 应用通过 `dsh --profile <name>` 启动；TypeScript SDK 解析同版本 `dsh` 依赖并选 `sdk`；Python SDK 把 CLI 打包进 wheel，同样启动 `dsh --profile sdk`。自定义插件组合始终是「profile + 有序 patch 文件」，而不是另一个可执行文件。

---

## 核心术语速查

| 术语 | 定义 |
|------|------|
| **plugin tree** | 由启动时按序叠加的层组合出的插件树 |
| **profile** | 具名组装：bundle 列表 + 树外插件 + 用户 patch |
| **bundle** | Cordis 配置行 + 代码的分发格式（`dsh.bundle`） |
| **patch** | 按 id 整体替换 config，或 `insert` 新行 |
| **row** | 一行：`id` / `name` / `config` / `disabled` / `isolate`… |
| **preset** | `@deepseek-ai/dsh-agent-preset` 的声明，由 bundle patch 携带 |
| **isolate** | 隔离服务实例到独立 realm |
| **`--dump-config`** | 打印最终插件树 |

---

## 小结

DSH 的组合系统可以压缩成一条链：

```
空条目列表 → bundles（零件）→ cordis.patch.yml → home patch → --patch overlay（便签）
     ↓
一棵插件树（任何一行可被替换）
```

profile 决定「装什么」，bundle 提供「零件和代码」，patch 提供「覆盖」。因为 patch 只按 `id` 定位、整体替换 `config`，所以**任何一层都能改任何一行**——这正是「无特权内核」在组合层面的体现。

下一章：[Agent 循环](./04-agent-loop.md)
