# 变更日志

本文件记录 **dsh-account-balance** 自身的改动。
上游 dsh-balance-widget 的历史见 [docs/upstream/README.md](docs/upstream/README.md) 的「版本历史」一节。

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [0.1.5] - 2026-12-21

### 兼容性

- **核对 DSH 0.3.0-rc.4：未发现新的破坏性变更，无需改代码。**
  - 兼容闸门：`engines.dsh` 仍为 `>=0.1.2-rc.1 <0.4.0`；DSH 以
    `semver.satisfies(..., { includePrerelease: true })` 匹配，`0.3.0-rc.4` 在范围内，
    不需要版本豁免。
  - 宿主接口：`webServer.register` 的 `WebRoute`（`kind` / `path` / `handler`）、
    `tools.register` 的 `ToolDefinition`（含 `output.schema` + `output.render`，
    `execute()` 返回 JSON 字符串）、`deepseekAccount.getBalance()` 的
    `AccountDetails["balance"]`（`status: "ready"` 时的 `value` / `bonusWallets`）、
    `credentials.resolve()` 与 `launchEnvironment.get()` 均与实现一致。
  - 客户端接口：`sidebar.footer.action` 仍向组件提供 `wide`、`t`（由注册项的
    `locale` 命名空间注入）与 `useSessions`；`SessionListState.byId[*]` 仍有
    `retainedBy.mainView`、`origin`、`parentId`；`@deepseek-ai/dsh-client-ui-primitives`
    仍导出所用的 `Tooltip` 与 `IconRefreshOutlineRegular`（另有本地 SVG 兜底）。
  - 会话日志：当前仍写 `session.v4.jsonl.zstd`；`session` 头的 `cwd`、
    `request/header.data.header.config.model`、`assistant/message.data.usage`
    （`inputTokens` / `outputTokens` / `cacheReadTokens`，其中 `inputTokens` 仍只计未缓存输入）
    以及 `web/deepseek-search-llm-request.data.body.model` 未变。
  - DSH 0.3.0-rc.3 / rc.4 的发布说明只涉及 CUA 与 Bash 工具参数兼容性，未涉及本插件
    使用的接口。
- `AccountClientMetadata.version` 同步为插件版本号 `0.1.5`。

## [0.1.4] - 2026-12-17

### 修复

- **DSH 崩溃 / 余额查询失败的根因：会话日志被重复解压**。DSH 自带的 Node 已升级到 24，
  `zlib.zstdDecompressSync()` 现在会一次解出所有拼接的 zstd 帧；而旧实现假设它只解第一帧，
  又按 magic 逐帧重复调用，实测一个 144 KB 的日志被解压成 27.7 MB（约 64.8 倍）。遇到
  1 MB 以上、解压后超过 Node 字符串上限的日志时，`toString()` 抛出
  `Cannot create a string longer than 0x1fffffe8 characters`，路由的 Promise 无人捕获，
  直接把 DSH 宿主进程带崩；卡片上的余额请求也因此失败。现改为按 Node 能力探测的流式/
  单次解压，并用增量 JSONL 解析器逐块消费，只解析成本相关的 6 类事件，不再把整份日志
  读成一个大字符串；同时改为串行解析今日日志，避免多个超大日志同时展开抬高内存峰值。
- **`account_balance` 工具不符合 DSH 0.3 的 `ToolDefinition` 契约**。当前契约要求每个工具
  声明 `output`（`schema` + `render`），且 `execute()` 只返回规范 JSON 值；旧实现没有
  `output` 且返回 `{ result: string }`，模型调用时会报错/崩溃。现补上字符串输出契约并
  返回纯字符串，同时对异常做兜底，不再向工具调用方抛出。
- **客户端读不到“当前会话”**。DSH 的 `SessionListState` 已没有全局 `current` 字段，旧代码
  `useSessions((s) => s.current)` 恒为 `undefined`，导致“最近提问 / 今日·本会话 / 本工作区”
  退回最近活跃会话。现按 DSH 自己的规则从 `retainedBy.mainView` 找到正在查看的会话，
  并把 subagent/side 会话归到其顶层祖先。
- **路由错误兜底**。所有 `/api/account-balance/*` 处理器外层增加 try/catch，意外异常返回
  JSON 500 并记日志，不再变成未处理的 Promise rejection；响应统一加
  `cache-control: no-store`，避免余额/费用被浏览器缓存成旧值。
- **客户端今日费用请求缺少网络错误处理**。`/today-cost` 的 `fetch` 一旦因宿主重启/
  网络失败而 reject，`refresh()` 的 `Promise.all` 会整体 reject，卡片只能一直转圈或
  抛出未处理异常。现与 `/balance`、`/active-cost` 一样捕获异常并在卡片内显示错误。
- **余额字符串解析漏掉官方合法格式**。账号服务返回的钱包余额是 Platform 的大数字符串，
  可能长这样：`0E-16`、`5.0000000000000000`、`.5`、`5.`。旧 `centsOf()` 只接受
  `\d+(\.\d+)?`，这些值会被当成无效钱包跳过；如果所有钱包都命中，插件就判定“无余额”
  并退回 API Key 路径，用户看到的就是查不到余额。现按可选符号/整数/小数/指数的十进制
  语法精确解析，仍按官方页面规则截断到分。

### 兼容性

- DSH 范围由 `<0.3.0` 放宽到 `<0.4.0`，并新增 `engines.dsh`，覆盖 0.2.x 与 0.3.x
  （含 0.3.0-rc.2）；否则 0.3.0 正式版发布时会被兼容闸门静默跳过。
- `react` peer 更新为 `^18.2.0 || ^19.3.1` 并补齐 `react-dom`，兼容 DSH 0.3 的 React 19。
- 传给账号服务的 `AccountClientMetadata.version` 改为插件版本号 `0.1.4`（原来是
  `"account-balance"`，不是合法版本号）。
- `usage` 为 `null`/非对象时不再生成样本，避免 `sampleTokens()` 抛错。

## [0.1.3] - 2026-10-09

### 修复

- **`account_balance` 工具从未注册成功（死代码）**。注册时按属性读 `ctx.tools`，而本插件的
  `inject` 只有 `webServer`，Cordis 对未声明服务抛
  `cannot get property "tools" without inject`；该错误又被同一处 try/catch 吞成一条 warn，
  所以工具长期静默缺失。现改为 `ctx.get("tools")`（与 `dsh-tool-ask-user`、
  `dsh-liaobots-balance` 一致），tools 服务不存在时照旧跳过。

## [0.1.2] - 2026-10-09

### 修复

- **与上游 `dsh-balance-widget` 同时启用时直接报错**。模型工具名沿用了上游的
  `deepseek_billing` 而没有改名，而 DSH 在组装工具声明时对重名是**硬报错**
  （`Duplicate tool declaration name: deepseek_billing`），所以 0.1.1 说的
  "两版可共存"并不成立。现改名为 **`account_balance`**，两版并存不再冲突
  （剩下的只是同一个槽位里两张外观相同的卡片）。
- **从 GitHub 安装后卡片不出现**。客户端模块 id 写的是 `account-balance`，而包名是
  `@lithane/dsh-account-balance`。DSH 的客户端模块表按**包名**索引——实测 harness 自带的
  68 个客户端模块、以及能正常工作的 `dsh-balance-widget`、`dsh-liaobots-balance`，
  其 `window.__ModuleLoader__.load({ id })` 全部等于各自包名。id 与包名不一致时
  bundle 能被加载，但槽位不会挂载，卡片**静默消失**（不报错、日志也看不到）。
  现把 id 对齐为包名。

## [0.1.1] - 2026-10-09

### 变更

- **与其它侧栏卡片协作换行**。`sidebar.footer.action` 是一个**不换行**的 flex 行，
  两张都想占满一行的卡片会被各自压成半行（表现为挤在一起而不是上下叠放）。
  现在本卡片自己保证该行可换行：

  - `flex` 由 `1 1 auto` 改为 `1 1 100%`，明确声明"占满一行"；收起态
    （`[data-compact="true"]` 的 `flex: 0 0 auto`）优先级更高，不受影响。
  - ⚠️ **换行必须写到真正的 flex 行上**。卡片与那一行之间还有一层 DSH 槽位出口容器，
    它是 `display: contents`——**不生成盒子**，却正是 `el.parentElement`，所以往它上面写
    `flex-wrap` 完全无效（本插件与 Liaobots 插件最初都踩了这个坑，表现为两张卡并排各占半行）。
    正确做法是从卡片向上爬到最近的 `getComputedStyle(x).display === "flex"` 祖先。
  - 换行在那一行元素上做**引用计数**（属性名 `__dshBalanceCardWrap`，是与 Liaobots 插件约定的
    跨插件契约）：首个声明者记录 `style.flexWrap` 原值并打开换行，最后一个离开的还原。
    这样任意数量的卡片共用一行都不抢，**任意卸载顺序**也不会压扁仍在挂载的邻居。
  - 中途走过的弯路（已修）：曾用"行内已无其它子元素"作为释放条件，但那一行只挂着一个
    `display: contents` 出口容器，`childElementCount` 恒为 1，导致**单独一张卡也永不还原**
    （Liaobots 插件的两项前端测试因此失败，改为引用计数后 18/18 通过）。

  这样无论两张卡片的挂载/卸载顺序如何，都不会互相破坏。

## [0.1.0] - 2026-10-05

首个版本：基于上游 `dsh-balance-widget@0.6.3` 的修改版，自此独立演进。

### 修复

- **Windows 上读不到会话文件**（上游 bug）。`lib/index.js` 的 `sessionsRoot()` 原为
  `${process.env.HOME ?? ""}/.dsh/sessions`：Windows 不设 `HOME`（值为**空字符串**而非 `undefined`），
  而 `??` 只对 `null`/`undefined` 生效，路径被拼成 `/.dsh/sessions`；读取失败又被 `catch {}` 静默吞掉。
  表现为**余额正常但用量/费用全空**，三个接口返回 `no session files found`。
  现改为 `DSH_HOME` → `USERPROFILE` → `HOME` 回退链，并把反斜杠归一为 `/`。

### 变更

- **金额排版分层**：金额原本拼成单一字符串整体渲染，整数位与两位小数同字号、不便速读。
  现拆成「货币符号 + 整数段（`1.3em`）+ 小数段（`0.8em`）」三段。用正则按第一个数字切分，
  兼容 `¥55.06`、`¥0.0133`、`¥1,234.5678`、`¥55`（无小数）、`USD 12.5` 等形态，
  `—`/`…` 原样透传；`line-height:1` 保证卡片高度不变。
- **卡片图标改为文字标签**：左侧原为钱包形状 SVG（`rect` + 一条横线，易被误认为日历图标，
  与其它插件难以区分）。现改为文字 **DS账户余额**；侧栏收起成 36px 图标时显示短标记 **DS**。

### 内部

- 全量改名以支持独立演进：包名 `@<user>/dsh-account-balance`；
  行 id、`export const name`、模块 id、i18n 命名空间 `NS`、CSS tagId、日志前缀统一为 `account-balance`。
- HTTP 路由前缀由 `/api/dsh-balance` 改为 `/api/account-balance`，因此可与上游版本共存。
- 文档重组：本项目的 README 独立编写，上游文档归入 `docs/upstream/`。
