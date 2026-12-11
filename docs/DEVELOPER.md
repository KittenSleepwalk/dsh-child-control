# dsh-child-control 开发者核对报告

> 本文件面向维护开发者。其他读者请见：
> - 使用者文档：../README.md
> - 执行契约：../AGENT.md
>
> HTTP 参数与返回字段的定义源是 AGENT.md 第 3 节。本报告描述实现结构、判定语义、数据格式与已知取舍，不重复执行契约中的参数表。

## 1. 设计约束

| 编号 | 约束 | 理由 |
| --- | --- | --- |
| 1 | 宿主端不导入任何 `@deepseek-ai` 包，所有服务通过 `ctx.get()` 获取。 | 单个服务缺席时只有使用该服务的路由失败，宿主其他功能不受影响。 |
| 2 | 宿主模块只声明 `inject = ['webServer']`。 | 路由是插件唯一的宿主能力入口，缺少 webServer 时插件不挂载。 |
| 3 | 六条路由在进入处理器前校验 `req.socket.remoteAddress` 是否属于回环集合。 | 路由能够释放 Agent 并移动会话日志，回环校验阻止局域网来源调用破坏性能力。 |
| 4 | `/stop-all` 在释放 Agent 之前终止后台作业。 | `jobs.kill` 要求活着的 owner 作为授权者，Agent 释放后授权者消失。 |
| 5 | 停止流程按深度从深到浅分组调用 `ctx.subagents.drainChildren`。 | 父 Activation 不驻留而孙节点驻留时，所有权图不完整，按深度分组保证孙节点先被处理。 |
| 6 | 会话删除使用 `rename` 把目录移入回收目录，不使用删除操作。 | 误删可以通过移回原路径恢复。 |
| 7 | 浏览器端手写 `window.__ModuleLoader__.load` 工厂，只依赖平台种子 `react`。 | 客户端 bundle 由模块加载器直接执行，不需要把插件接入 dsh-web 的打包链。 |
| 8 | 插件不持久化任何状态。 | 控制面生命周期短，崩溃后以会话后端与 `/tree` 实时结果作为真源。 |
| 9 | `DSH_CHILD_CONTROL_PROVIDER` 与 `DSH_CHILD_CONTROL_CASCADE` 在模块加载时读取一次。 | 同一次宿主进程内的行为保持稳定，配置变更通过重启生效。 |
| 10 | `/tree` 返回的 `build` 是源码常量 `0.1.0`，不读取 `package.json`。 | 宿主模块不执行文件读取，构建标识随源码发布。 |

## 2. 模块图

### 2.1 文件职责

| 文件 | 负责 | 不负责 |
| --- | --- | --- |
| `lib/index.js` | 注册六条 HTTP 路由；构建子进程树；终止作业与 Agent；移动会话目录；监听会话停止事件并级联。 | 不渲染界面；不实现 DSH 的连续性、Agent 或作业策略。 |
| `lib/client.js` | 在会话头部插槽注册按钮与弹出表单；调用宿主路由；展示状态与错误；定时刷新。 | 不判定权限；不直接访问 DSH 服务；不读取文件系统。 |
| `tests/host.integration.mjs` | 用真实 cordis Context 与真实 webServer 挂载插件，通过 HTTP 断言路由契约、顺序、保护与级联。 | 不覆盖真实 `subagents`、`agents`、`jobs` 实现；不验证浏览器渲染。 |
| `cordis.patch.yml` | 提供 bundle 的 `insert` 层，把 `@kittensleepwalk/dsh-child-control` 挂载一次。 | 不包含运行配置与环境变量。 |
| `package.json` | 声明包名、版本、`exports`、Node 与 DSH 版本要求、`dsh.client` 与 `dsh.bundle`。 | 不包含运行逻辑。 |

### 2.2 `lib/index.js` 内部函数

| 函数 | 职责 |
| --- | --- |
| `isLoopback(req)` | 判断 `remoteAddress` 是否等于三个回环字面量之一。 |
| `json(res, value, status)` | 写入 `application/json; charset=utf-8` 与 `cache-control: no-store`，结束响应。 |
| `readBody(req)` | 累积请求体；超过 1048576 字节返回 `null`；解析失败返回 `null`；空体返回 `{}`。 |
| `messageOf(error)` | 把错误转为字符串；存在字符串 `code` 时拼为 `<code>: <message>`。 |
| `text(value, limit)` | 只接受字符串；去除首尾空白；超过 `limit` 时截断。 |
| `idOf(value)` | 只接受长度 1 至 200 的字符串，其他值返回空字符串。 |
| `services(ctx)` | 惰性读取 `agents`、`subagents`、`jobs` 三个服务。 |
| `readTree(ctx, rootId)` | 合并会话后端与进程内 Agent 注册表，构建 pre-order 行集合与作业集合。 |
| `stopNodes(ctx, rootId, targets)` | 按深度从深到浅释放目标；缺少释放路径时降级为 `interrupt` 与 `agent.cancel`；返回残余驻留集合。 |
| `stopJobs(ctx, rootId, includeRoot)` | 对树内成员逐 owner 列出作业并终止；返回逐作业结果。 |
| `findSessionDir(childId)` | 依次在 `sessions/<id>` 与 `sessions/<project>/<id>` 查找会话目录。 |
| `deleteSession(ctx, rootId, childId)` | 创建回收目录，重命名会话目录，写入备注 JSON。 |
| `apply(ctx)` | 注册路由、注册级联监听、返回卸载函数。 |

## 3. 关键生命周期

### 3.1 路由注册与卸载

1. `apply(ctx)` 调用 `ctx.webServer.register({ kind: 'exact', path: PREFIX + path, handler })` 注册每条路由。
2. 注册包装器先执行回环校验；校验失败时写入 403 响应并返回。
3. 包装器调用具体处理器；处理器返回对象且响应未结束时，包装器把对象序列化为 JSON。
4. 处理器抛出错误时，包装器读取 `error.status`；该值不是整数时使用 500，随后写入 `{ ok: false, error, message }`。
5. `apply` 把注册动作放在 `ctx.effect` 中；卸载函数逐个调用路由注册返回的 disposer，并吞掉 disposer 抛出的错误。

失败路径：`webServer.register` 抛出错误时，该错误向上冒泡到宿主加载流程，插件加载失败。清理动作：本流程不捕获该错误，不执行部分卸载；维护者必须恢复 profile 备份后重新加载。

### 3.2 `readTree` 树构建

1. `readTree` 调用 `services(ctx)`，读取 `agents`、`subagents`、`jobs`，并调用 `agents.get(rootId)` 取得根 Agent。
2. `readTree` 调用 `agents.list()`，把每个 Agent 以字符串 id 为键放入 `live` 映射。
3. `readTree` 调用 `subagents.listDescendants(rootId, AbortSignal.timeout(20000))`；调用抛出错误时写入 `errors`，`durable` 保持空数组。
4. `readTree` 遍历 `durable`，只接受 `idOf(entry.id)` 非空的项；`parentId` 为字符串时写入父指针表；`entry.kind === 'child'` 时写入 `label` 与 `mode`。
5. `readTree` 用父指针表建立 `childrenOf` 邻接表，跳过自环并去重。
6. `readTree` 遍历 `live`，把 `session.header.parentSession` 为字符串且不等于根 id 的边加入 `childrenOf`。
7. `readTree` 从根的直接孩子开始深度优先遍历，`visited` 初始包含根，输出 pre-order 序列并记录深度。
8. `readTree` 为每个节点生成行对象；`mode` 优先取投影值，其次在 Agent 存在时取 `live`，否则取 `unknown`；`status` 在 Agent 不存在时取 `inactive`，存在时取 `agent.status ?? 'idle'`。
9. `readTree` 构造作业调用者列表，顺序为根 Agent、每个驻留行 Agent、`undefined`；逐个调用 `jobs.list(caller)`，按作业 id 去重，单次抛出错误写入 `errors` 后继续。
10. `readTree` 返回 `root`、`rows`、`jobs`、`errors`。

失败路径：`listDescendants` 或 `jobs.list` 失败只影响对应数据源，调用方仍得到 200 响应与 `errors` 记录。清理动作：不涉及资源分配；调用方必须检查 `errors` 并报告数据源失败。

### 3.3 `/stop-all` 生命周期

1. 处理器读取请求体；`readBody` 返回 `null` 时抛出 400 `bad-request`。
2. 处理器校验 `sessionId`；校验失败时抛出 400 `bad-request`。
3. 处理器调用 `readTree`，把全部行 id 放入 `targets`；`body.includeRoot === true` 时再加入根会话 id。
4. 处理器在 `killJobs` 不为 `false` 时调用 `stopJobs(ctx, sessionId, true)`；否则作业结果为空数组。
5. 处理器调用 `stopNodes(ctx, sessionId, targets)`。
6. 处理器写一条 `info` 日志，内容包含目标数与残余数。
7. 处理器返回 `{ ok: true, before, results, stillLive, jobs }`。

停止流程 `stopNodes` 的内部顺序如下。

1. `stopNodes` 再次调用 `readTree`，从行集合中筛选 `targets` 命中的行。
2. `stopNodes` 按 `parentId` 分组，并收集去重后的深度集合，按深度降序排序。
3. `stopNodes` 对每个深度与每个父组求交集；交集非空时取得父 Agent。
4. `stopNodes` 在父 Agent 存在且 `ctx.subagents.drainChildren` 为函数时调用 `drainChildren(parentAgent, ids)`；调用成功时把本组 id 记录为 `drain`。
5. `drainChildren` 抛出错误时，`stopNodes` 把本组 id 用逗号连接后记录一条 `drain-failed`，随后进入降级路径。
6. 降级路径对每个 id 调用 `subagents.interrupt(id, { kind: 'user', parentSessionId: parentId })`；成功记录 `interrupt`，抛出错误记录 `interrupt-failed`。
7. `ctx.subagents.interrupt` 不存在时，`stopNodes` 为该 id 记录 `no-path`。
8. 全部深度处理完毕后，`stopNodes` 遍历初始选中的行；目标 Agent 仍存在时调用 `agent.cancel({ kind: 'user' }, { keepInbox: true })`，成功记录 `cancel`，失败记录 `cancel-failed`。
9. `stopNodes` 第三次调用 `readTree`，把目标集合中仍满足 `live === true` 的 id 放入 `stillLive`。
10. `stopNodes` 返回 `{ results, stillLive, before }`，其中 `before` 是第 1 步选中行数。

失败路径与清理动作：`drainChildren`、`interrupt`、`agent.cancel` 的异常分别写入 `results`，流程继续处理其他目标；流程不调用任何 `dispose` 方法，也不回滚已完成的停止动作；执行智能体必须读取 `stillLive` 并报告残留。

### 3.4 `/stop` 生命周期

1. 处理器校验 `sessionId` 与 `childId` 均非空，否则抛出 400 `bad-request`。
2. 处理器在 `childId === sessionId` 时抛出 400 `root-target`。
3. 处理器调用 `readTree`，把 `childId` 放入 `targets`。
4. `includeDescendants` 不为 `false` 时，处理器遍历行集合，对每个非根行沿 `parentId` 上溯；上溯命中 `childId` 时把该行加入 `targets`，循环保护上限为 64 次。
5. 处理器调用 `stopNodes` 并返回 `{ ok: true, before, results, stillLive }`。

失败路径：父链上溯达到 64 次仍未命中时，该行不加入目标集合，流程继续。清理动作：不涉及资源分配；执行智能体必须报告父链深度超过保护上限。

### 3.5 `/add` 生命周期

1. 处理器读取请求体并校验 `sessionId`，失败时抛出 400 `bad-request`。
2. 处理器在 `ctx.subagents.startActivation` 不是函数时抛出 503 `subagents-unavailable`。
3. 处理器调用 `ctx.agents.get(sessionId)`；结果为空时抛出 409 `session-not-attached`。
4. 处理器计算 `label`、`prompt`、`provider` 三个值，分别应用默认值与截断规则。
5. 处理器调用 `startActivation({ provider, label, request: { prompt: [{ type: 'text', text: prompt }], parent }, signal: AbortSignal.timeout(120000), delivery: 'parent' })`。
6. 处理器写 `info` 日志并返回 `{ ok: true, childId, messageId, provider }`；`messageId` 缺失时返回 `null`。

失败路径：`startActivation` 抛出的错误由路由包装器转为 500 `internal`，除非错误自带整数 `status`。清理动作：插件不回收创建到一半的 Activation；执行智能体必须报告 500 并检查宿主的 Activation 状态，不得重复创建同名子智能体。

### 3.6 `/prompt` 生命周期

1. 处理器读取请求体，校验 `sessionId` 与 `childId`，失败时抛出 400 `bad-request`。
2. 处理器计算 `text`；结果为空字符串时抛出 400 `bad-request`。
3. 处理器在 `ctx.subagents.prompt` 不是函数时抛出 503 `subagents-unavailable`。
4. 处理器在 `ctx.agents.get(sessionId)` 为空时抛出 409 `session-not-attached`。
5. 处理器调用 `subagents.prompt({ requestId: randomUUID(), parentSessionId: sessionId, childSessionId: childId, mode: 'continuable', delivery, content: [{ type: 'text', text }] }, AbortSignal.timeout(120000))`。
6. 处理器返回 `{ ok: true, messageId: String(receipt.messageId) }`。

失败路径：`subagents.prompt` 抛出的错误由路由包装器转为 500 `internal`。清理动作：不涉及资源分配；执行智能体必须修正请求体后重试一次。

### 3.7 `/session/delete` 生命周期

1. 处理器读取请求体，校验 `sessionId` 与 `childId`，失败时抛出 400 `bad-request`。
2. 处理器在 `childId === sessionId` 时抛出 400 `root-target`。
3. 处理器调用 `readTree`；`childId` 不出现在 `rows` 中时抛出 403 `not-a-descendant`。
4. `stopFirst` 不为 `false` 时，处理器调用 `stopNodes(ctx, sessionId, new Set([childId]))`；停止范围只有该节点，不收集后代。
5. 处理器再次调用 `readTree`，读取该行 `live`；结果为 `true` 时抛出 409 `still-live`。
6. `deleteSession` 找不到会话目录时返回 `{ ok: false, reason: 'log-not-found' }`，处理器随后抛出 404 `log-not-found`。
7. `deleteSession` 创建 `TRASH_DIR`，把目录重命名为 `${Date.now()}-${childId}`，尝试写入 `child-control-note.json`。
8. 处理器返回 `{ ok: true, trashedTo }`。

失败路径：备注写入失败被忽略，删除结论不变；`rename` 失败向上冒泡为 500。清理动作：`rename` 成功后不删除回收目录中的任何内容；维护者必须检查 `rename` 错误并从回收目录恢复。

### 3.8 自动级联生命周期

1. `apply` 在 `CASCADE` 为真且 `ctx.on` 为函数时，通过 `ctx.effect` 注册 `session/event` 监听器。
2. 监听器在事件类型不是 `turn/end` 时返回。
3. 监听器在 `reason.kind` 不是 `aborted` 或 `reason.reason.kind` 不是 `user` 时返回。
4. 监听器在 `session.header.parentSession` 不为 `undefined` 时返回。
5. 监听器把根 id 转为字符串；该 id 已存在于 `cascading` 集合时返回，否则加入集合。
6. 监听器启动异步函数：调用 `readTree`；行数为 0 时直接结束；调用 `stopJobs(ctx, rootId, false)`；调用 `stopNodes` 处理全部行。
7. 异步函数写 `info` 日志；捕获错误时写 `warn` 日志；`finally` 从 `cascading` 删除根 id。

失败路径：级联异常只写日志，不改变宿主状态。清理动作：`finally` 保证去重集合释放；维护者必须调用 `/tree` 核对残留并报告根 id。

### 3.9 浏览器端生命周期

1. 模块工厂创建 `div` 样式节点，设置 `data-dsh-child-control="1"`，把 CSS 文本写入该节点并追加到 `document.head`。
2. `apply(ctx)` 在 `ctx.effect` 中注册样式清理函数；卸载时移除样式节点。
3. `apply(ctx)` 调用 `ctx.slots.inject('conversation.session.header.actions', ...)`，在回调中注册 `{ name: SLOT, id: 'child-control', order: 30 }` 与 `Panel`。
4. `Panel` 在 `sessionId` 为空字符串时返回 `null`。
5. 用户点击按钮后 `Panel` 把 `open` 置为真；打开期间立即请求 `/tree`，随后每 2500 毫秒刷新一次。
6. 打开期间 `Panel` 把弹出层设置为 `popover="manual"` 并调用 `showPopover()`；平台不支持时保留普通 `fixed` 定位。
7. 打开期间 `Panel` 监听窗口 `resize`、捕获阶段 `scroll`、文档 `pointerdown` 与 `keydown`；点击面板与按钮之外或按下 Escape 时关闭。
8. 每个动作调用 `post` 或 `request`；失败时把错误消息写入 `failure`，成功时写入提示并刷新。
9. 关闭或卸载时清除定时器、移除事件监听、在节点仍连接时关闭 popover。

失败路径：`/tree` 请求失败时表单保留旧数据并显示错误条；动作失败时按钮恢复可用并显示错误。清理动作：`useEffect` 返回函数负责定时器与监听器清理。

## 4. 判定语义

本节是数值、集合与判定条件的定义源。其他文件引用这些值时不得改变取值。

### 4.1 常量与阈值

| 名称 | 值 | 用途 |
| --- | --- | --- |
| `PREFIX` | `/dsh-child-control` | 六条路由的公共前缀。 |
| `HOME` | `process.env.DSH_HOME`，为空时 `join(homedir(), '.dsh')` | 会话目录与回收目录的根。 |
| `SESSIONS_DIR` | `join(HOME, 'sessions')` | 会话目录根。 |
| `TRASH_DIR` | `join(HOME, 'child-control-trash')` | 回收目录根。 |
| `BUILD` | `0.1.0` | `/tree` 的 `build` 字段。 |
| `DEFAULT_PROVIDER` | `process.env.DSH_CHILD_CONTROL_PROVIDER`，为空时 `spawn` | `/add` 的默认 provider 与 `/tree` 的 `provider` 字段。 |
| `CASCADE` | `process.env.DSH_CHILD_CONTROL_CASCADE !== '0'` | 是否注册级联监听器。 |
| `CONTROL_TIMEOUT_MS` | `120000` | `/add` 与 `/prompt` 的宿主调用超时。 |
| 请求体上限 | `1 << 20`，即 1048576 字节 | `readBody` 超过该值时返回 `null`。 |
| id 长度上限 | 200 | `idOf` 接受的最大长度。 |
| `label` 上限 | 80 | `/add` 的名称截断长度。 |
| `prompt` 与 `text` 上限 | 200000 | `/add` 与 `/prompt` 的文本截断长度。 |
| `provider` 上限 | 40 | `/add` 的 provider 截断长度。 |
| `listDescendants` 超时 | 20000 毫秒 | `readTree` 的会话后端查询超时。 |
| 后代上溯保护 | 64 次 | `/stop` 的父链循环上限。 |
| 客户端刷新间隔 | 2500 毫秒 | `Panel` 打开期间的轮询间隔。 |
| 插槽注册顺序 | 30 | `conversation.session.header.actions` 中的 `order`。 |

### 4.2 集合与判定条件

- 回环集合由 `127.0.0.1`、`::1`、`::ffff:127.0.0.1` 三个字面量组成；`remoteAddress` 必须严格等于其中之一。
- 根会话条件是 `session.header.parentSession === undefined`；级联只接受该条件成立的会话。
- 级联事件条件是 `event.type === 'turn/end'`、`event.data.reason.kind === 'aborted'`、`event.data.reason.reason.kind === 'user'` 三个条件同时成立。
- 释放路径条件是父 Agent 非空且 `typeof ctx.subagents.drainChildren === 'function'` 为真。
- 停止通过集合由三个条件同时成立组成：HTTP 200、`ok === true`、`stillLive.length === 0`。
- 删除通过集合由四个条件同时成立组成：HTTP 200、`ok === true`、`trashedTo` 非空、原会话目录不存在。
- 新增通过集合由两个条件同时成立组成：HTTP 200、`childId` 非空。
- 提示词通过集合由两个条件同时成立组成：HTTP 200、`messageId` 非空。
- `stillLive` 的定义是：第三次 `readTree` 后，行 id 属于目标集合且 `live === true` 的行 id 集合。
- `before` 的定义是：`stopNodes` 第二次 `readTree` 后，`tree.rows` 中 `targets` 命中的行数。
- 去重规则是：作业按字符串 id 去重；`childrenOf` 邻接表按 child 去重；深度优先遍历用 `visited` 跳过重复节点；自环边被丢弃。
- 噪声排除规则是：`jobs.list(caller)` 的单次异常写入 `errors` 后继续遍历其他 caller；`listDescendants` 异常只清空 `durable`，不清空进程内 Agent 数据。
- 本插件不定义统计时间窗口；除 4.1 节的超时与轮询间隔外，没有其他时间阈值。

### 4.3 行字段判定

- `live` 等于 `live` 映射是否包含该 id。
- `status` 在 `live` 为假时取 `inactive`；`live` 为真时取 `agent.status ?? 'idle'`。
- `mode` 在投影存在 `one-shot` 或 `continuable` 时取投影值；投影不存在且 Agent 存在时取 `live`；两者都不存在时取 `unknown`。
- `durable` 等于父指针表是否包含该 id。
- `createdAt` 只在 `session.header.createdAt` 为数字时出现。
- 作业归属判定使用 `String(job.ownerSession ?? '') === ownerId`；该条件不成立时不终止该作业。

## 5. 数据格式

本插件不写状态文件。本节定义证据文件与目录的格式；HTTP 响应字段以 AGENT.md 第 3 节为准。

### 5.1 目录结构

```text
$DSH_HOME
├─ sessions/
│  ├─ <sessionId>/
│  │  └─ session.vN.jsonl.zstd
│  └─ <projectKey>/
│     └─ <sessionId>/
│        └─ session.vN.jsonl.zstd
└─ child-control-trash/
   └─ <epochMilliseconds>-<childId>/
      ├─ session.vN.jsonl.zstd
      └─ child-control-note.json
```

`vN` 是 DSH 会话日志的代次标记，插件不解析该数字。`findSessionDir` 先检查 `sessions/<sessionId>`，再遍历 `sessions` 下的每个项目目录检查 `sessions/<projectKey>/<sessionId>`。

### 5.2 回收备注

`child-control-note.json` 使用 UTF-8 编码与两空格缩进，字段如下。

| 字段 | 类型 | 含义与取值范围 |
| --- | --- | --- |
| `sessionId` | 字符串 | 被删除的子会话 id，长度 1 至 200。 |
| `rootSessionId` | 字符串 | 发起删除的根会话 id，长度 1 至 200。 |
| `deletedAt` | 字符串 | 删除时刻的 ISO 8601 时间。 |
| `from` | 字符串 | 会话目录被移动前的路径。 |

备注写入失败时 `deleteSession` 吞掉异常，`trashedTo` 仍然返回。

### 5.3 日志行

宿主日志以 `[dsh-child-control]` 开头，只在 `ctx.logger` 存在且对应级别方法为函数时写出。`/stop-all` 写 `stop-all <sessionId>: <n> target(s), <m> still live`；`/add` 写 `added child <childId> under <sessionId> via <provider>`；`/session/delete` 写 `deleted session <childId> → <trashedTo>`；级联写 `cascaded session stop of <rootId>: <n> child(ren) stopped`；级联失败写 `cascade failed for <rootId>: <message>`。

### 5.4 内存状态

`apply` 内维护 `cascading` 集合，元素是根会话 id 字符串。该集合只在级联异步函数执行期间包含对应 id，`finally` 删除。插件不把该集合写入磁盘。

### 5.5 测试数据形状

`tests/host.integration.mjs` 的 `durable` 项包含 `kind`、`id`、`parentId`、`depth`、`activity`、`hasChildren`、`mode`、`label`。作业桩项包含 `id`、`kind`、`label`、`status`、`ownerSession`、`startedAt`。Agent 桩包含 `id`、`status`、`session.header`、`cancel(cause, options)`。

## 6. 扩展点

### 6.1 新增一条路由

1. 在 `lib/index.js` 的 `apply` 中，于 `ctx.effect` 回调内调用 `disposers.push(route('/<path>', handler))`。
2. 处理器必须通过抛出带 `status` 与 `error` 字段的错误表达失败，禁止直接写响应。
3. 在 AGENT.md 第 3 节增加该路由的参数与返回字段。
4. 在 README.md 的路由表增加该路由。
5. 在 `tests/host.integration.mjs` 增加 HTTP 断言。

回归验证清单：执行 `node tests/host.integration.mjs`；核对 `AGENT.md` 的路由集合与源码中 `route(` 调用集合一致；核对回环守卫对新路由同样生效。

### 6.2 新增一种停止策略

1. 修改 `stopNodes` 的 `canDrain` 判定或降级分支。
2. 在 `results` 中增加新的 `via` 值，并同步 AGENT.md 第 3 节的 `via` 集合。
3. 修改 AGENT.md 第 5 节的失败处理表。
4. 在测试中增加顺序与残余断言。

回归验证清单：执行集成测试；核对深度降序；核对作业先于 Agent 释放；核对 `stillLive` 计算。

### 6.3 新增树数据来源

1. 修改 `readTree`，在 `live`、`durable` 之外合并新来源。
2. 明确新来源的 `parentId` 语义，并把边加入 `childrenOf`。
3. 在 AGENT.md 第 3 节补充新的行字段或 `mode` 取值。
4. 在 DEVELOPER.md 第 4 节补充去重与噪声规则。

回归验证清单：执行集成测试；核对 pre-order 与深度；核对冷会话与驻留 Agent 的并集；核对 `errors` 只影响单来源。

### 6.4 新增 UI 动作或状态文案

1. 在 `lib/client.js` 的 `Panel` 中增加 `do<Action>` 函数，并复用 `run` 包装器。
2. 在 `renderRow` 或底部操作区增加按钮，并设置 `disabled` 条件。
3. 若动作调用新路由，按 6.1 节同步 AGENT.md 与 README.md。
4. 若增加作业状态，修改 `jobStateText`。

回归验证清单：在浏览器打开表单，验证按钮禁用条件、错误条、成功提示与刷新；验证 Escape 与外部点击关闭。

### 6.5 变更版本或构建标识

1. 修改 `package.json` 的 `version`。
2. 修改 `lib/index.js` 的 `BUILD` 常量。
3. 修改 README.md 中的版本徽章与 tarball 文件名示例。

回归验证清单：调用 `/tree`，核对 `build` 与 `package.json` 版本一致；执行 `pnpm pack`，核对产物文件名。

### 6.6 变更环境变量或默认值

1. 修改 `DEFAULT_PROVIDER` 或 `CASCADE` 的读取表达式。
2. 在 AGENT.md 第 1 节与第 3 节同步默认值。
3. 在 README.md 的环境变量章节同步。
4. 在 DEVELOPER.md 第 4.1 节同步取值。

回归验证清单：分别以未设置、空字符串、`0` 三种取值启动宿主，核对 `/tree` 的 `provider` 与级联行为。

## 7. 调试

### 7.1 集成测试

```powershell
node tests/host.integration.mjs
```

该命令使用真实 cordis `Context` 与真实 `@deepseek-ai/dsh-host-webserver`，并把 `subagents`、`agents`、`jobs` 替换为契约桩。

测试从 `DSH_APP_NODE_MODULES` 读取 DSH 依赖目录；该变量未设置时使用 `%APPDATA%/io.github.hairyf.deepseek-harness-desktop/dependencies/dsh/node_modules`。该默认路径不存在时，设置变量后重试。

```powershell
$env:DSH_APP_NODE_MODULES = 'C:\path\to\dsh\node_modules'
node tests/host.integration.mjs
```

当前契约桩提供 `startContinuable` 与 `drainContinuableChildren`，源码检查 `startActivation` 与 `drainChildren`。该差异使测试中的新增断言返回 503，使停止断言走 `interrupt` 分支且 `stillLive` 非空。定位该问题时先核对两处名称，再判断是修改源码调用还是修改桩实现。

### 7.2 路由探测

以下命令中的端口必须替换为当前 DSH Web 端口。

```powershell
$base = 'http://127.0.0.1:8089'
$sid = '<根会话 id>'
Invoke-RestMethod "$base/dsh-child-control/tree?sessionId=$sid"
```

```powershell
$body = @{ sessionId = $sid } | ConvertTo-Json
Invoke-RestMethod "$base/dsh-child-control/stop-all" -Method Post -ContentType 'application/json' -Body $body
```

第二条命令会停止全部后代，只在测试会话上执行。

### 7.3 文件系统核对

```powershell
$home = if ($env:DSH_HOME) { $env:DSH_HOME } else { Join-Path $HOME '.dsh' }
Get-ChildItem -Recurse -Filter 'session.v*.jsonl.zstd' (Join-Path $home 'sessions')
Get-ChildItem -Force (Join-Path $home 'child-control-trash')
```

### 7.4 故障定位顺序

1. 测试在导入阶段失败时，执行 7.1 节的环境变量设置，核对 `@deepseek-ai/cordis` 与 `@deepseek-ai/dsh-host-webserver` 的安装路径。
2. `/tree` 返回 403 时，打印 `req.socket.remoteAddress`，核对回环集合。
3. `/add` 或 `/prompt` 返回 503 时，检查 `ctx.get('subagents')` 是否提供对应方法。
4. 返回 409 `session-not-attached` 时，检查 `ctx.get('agents').get(sessionId)`。
5. 返回 409 `still-live` 时，检查 `drainChildren` 是否存在，以及 `agents.get` 是否仍返回目标 Agent。
6. 返回 404 `log-not-found` 时，检查 `$DSH_HOME/sessions` 下的目录布局是否属于 5.1 节两种形式。
7. `rows` 为空但界面显示运行节点时，检查 `listDescendants` 与 `parentSession` 链；直接父边等于根 id 的驻留 Agent 不进入 `childrenOf`。
8. 级联未触发时，检查 `DSH_CHILD_CONTROL_CASCADE`、`session.header.parentSession` 与事件三个条件。
9. 表单未出现时，检查 `dsh.client.platform`、`dsh.client.inject` 与插槽名 `conversation.session.header.actions`。

## 8. 已知取舍

| 取舍 | 放弃 | 后果 |
| --- | --- | --- |
| 破坏性路由只做回环校验 | 放弃用户身份认证 | 反向代理从回环地址转发时，请求通过守卫。 |
| 删除使用重命名 | 放弃立即释放磁盘 | 回收目录持续占用空间，恢复必须手工移动目录。 |
| 不持久化状态 | 放弃跨重启断点 | 级联进行中重启宿主时，已停止与未停止的边界无法从插件状态恢复。 |
| 停止失败时降级为 `interrupt` 与 `cancel` | 放弃强制释放 Activation | 降级路径不调用 `dispose`，目标保留在 `stillLive` 中。 |
| 按深度从深到浅分组 | 放弃单次全局调用 | 不完整所有权图下需要多次调用，`results` 会出现多组记录。 |
| 客户端每 2500 毫秒轮询 | 放弃事件推送 | 状态变化存在最多 2500 毫秒的展示延迟。 |
| 会话删除只停止单节点 | 放弃隐式删除整棵子树 | 含后代的节点被删除后，后代不进入停止集合，后代保持原状态。 |
| `includeRoot` 只加入目标集合 | 放弃对根会话当前轮的取消 | 根会话不在 `rows` 中，参数不产生停止根会话的效果。 |
| `readTree` 吞掉数据源异常并返回 200 | 放弃整体失败语义 | 调用方必须检查 `errors` 才能判断结果完整性。 |
| `BUILD` 与包版本分别维护 | 放弃单一版本源 | 两处版本不一致时，`/tree` 的 `build` 与包清单冲突。 |
| `popover` 兼容处理 | 放弃所有引擎的一致渲染 | 不支持 popover 的引擎使用 `fixed` 定位，祖先的 overflow 裁剪会截断面板。 |

### 8.1 已知不一致

- `lib/index.js` 的模块注释与 `README.md` 描述主路径为 `drainContinuableChildren`，实际判定与调用使用 `ctx.subagents.drainChildren`。宿主只提供前者时，`canDrain` 为假，停止流程降级为 `interrupt` 与 `cancel`。
- `lib/index.js` 的 `/add` 检查并调用 `ctx.subagents.startActivation`，`tests/host.integration.mjs` 的桩提供 `startContinuable`。两者同时存在时，测试中的 `/add` 返回 503。
- `README.md` 声明本包不提供 `cordis.patch.yml`，`package.json` 的 `files` 包含该文件，`dsh.bundle.patch` 指向该文件，仓库根存在该文件。
- `lib/index.js` 的 `includeRoot` 把根 id 加入 `targets`，`stopNodes` 只从 `rows` 筛选目标，根 id 不在 `rows` 中。该参数不取消根会话当前轮。
- `readTree` 只为 `parentSession` 不等于根 id 的驻留 Agent 建立父边。未进入会话后端且直接挂在根下的驻留 Agent 不出现在 `rows` 中。
- `readTree` 的 `errors` 非空时仍返回 HTTP 200 与 `ok: true`。调用方只检查状态码时不发现数据源失败。
