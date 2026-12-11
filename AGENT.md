# dsh-child-control 操作契约

> 本文件面向执行插件安装、验证与操作任务的智能体。其他读者请见：
> - 使用者文档：README.md
> - 实现说明：docs/DEVELOPER.md
>
> 本文件是执行本插件任务的唯一操作契约。执行智能体不得把本文件内容转述给用户当作使用说明。

## 0. 一句话门禁

执行智能体只有在候选包通过一次性沙盒副本验证并且 `~/.dsh` 已完成可回滚备份之后，才允许把本插件写入主机 profile。执行智能体在没有用户当前轮次明确指令时，不得调用 `/dsh-child-control/stop-all`、`/dsh-child-control/stop`、`/dsh-child-control/session/delete` 这三个破坏性路由。

## 1. 硬规则

| 序号 | 规则 | 违反后果 |
| --- | --- | --- |
| 1 | 执行智能体在安装或升级前必须把 `~/.dsh/profiles/<profile>` 复制到独立目录。 | 安装失败后无法整目录回滚。 |
| 2 | 执行智能体必须先用 `@kittensleepwalk/dsh-sandbox-gate` 在一次性副本中完成启动与插件共存验证。 | 主机崩溃或用户会话损坏。 |
| 3 | 执行智能体必须在安装前核对 Node.js 版本不低于 20、DSH 版本不低于 0.2.0-rc.1、`@deepseek-ai/cordis` 版本满足 `^4.0.1`。 | 插件无法挂载。 |
| 4 | 执行智能体必须让所有请求来自 `127.0.0.1`、`::1` 或 `::ffff:127.0.0.1`。 | 非回环请求一律返回 403。 |
| 5 | 执行智能体必须在用户当前轮次明确要求时才调用停止或删除路由。 | 越权终止用户正在运行的工作。 |
| 6 | 执行智能体必须让宿主在一次 `/stop-all` 调用内先终止后台作业再释放 Agent。 | 作业失去活 owner 后无法终止。 |
| 7 | 执行智能体不得把 `/session/delete` 的 `stopFirst` 传为 `false`，除非用户明确要求只移走日志。 | 驻留进程继续写入已移走的会话目录。 |
| 8 | 执行智能体不得让 `childId` 等于 `sessionId`，并且删除目标必须是该根会话的后代。 | 请求被 400 或 403 拒绝。 |
| 9 | 执行智能体只使用第 3 节列出的路由、参数与返回字段。 | 调用不存在的接口会得到无效结果。 |
| 10 | 执行智能体对同一失败动作最多重试一次，第二次失败必须停止并报告证据。 | 重复破坏性调用扩大不可恢复范围。 |

## 2. 调用顺序

### 2.1 正常路径

1. 执行智能体读取 `package.json`，核对 `name` 为 `@kittensleepwalk/dsh-child-control`、`version` 为 `0.1.0`、`engines.node` 为 `>=20`、`dsh.engines.dsh` 为 `>=0.2.0-rc.1`、`peerDependencies["@deepseek-ai/cordis"]` 为 `^4.0.1`。
2. 执行智能体对候选包运行 `@kittensleepwalk/dsh-sandbox-gate` 的一次性副本测试。测试通过时执行第 3 步；测试失败时停止安装并报告失败项。
3. 执行智能体把 `~/.dsh/profiles/<profile>` 复制到独立目录，并记录该目录路径作为回滚点。
4. 执行智能体执行 `pnpm add github:KittenSleepwalk/dsh-child-control`，或执行 `pnpm add ./kittensleepwalk-dsh-child-control-0.1.0.tgz`。
5. 执行智能体把 `@kittensleepwalk/dsh-child-control` 写入 `dsh.profile.bundles`。
6. 执行智能体重启 DSH。
7. 执行智能体调用 `GET /dsh-child-control/tree?sessionId=<根会话 id>`，核对响应状态为 `200`、`ok` 为 `true`、`build` 为 `0.1.0`。
8. 执行智能体按用户指令调用第 3 节对应路由，并在每次破坏性调用后调用 `GET /tree` 核对 `stillLive`。

### 2.2 跳过条件

已安装版本为 `0.1.0`、`dsh.profile.bundles` 已包含包名、且本次没有代码变更时，执行智能体跳过第 2.1 节第 2 步至第 5 步，直接执行第 6 步与第 7 步。

### 2.3 失败路径

- 第 2.1 节任一命令返回非零退出码时，执行智能体停止后续步骤，记录失败命令、退出码与输出末尾，并报告安装未完成。
- 沙盒测试结论不是 pass 时，执行智能体不写主机 profile，随后按第 5 节“沙盒未通过”行处理。
- `GET /tree` 返回非 `200` 或 `errors` 非空时，执行智能体按第 5 节对应状态处理，不进入操作阶段。

### 2.4 用户中断路径

- 用户在沙盒测试或安装期间中断时，执行智能体删除沙盒副本、保留回滚点，并报告安装未完成。
- 用户在破坏性调用期间中断时，执行智能体不再重发该请求，立即调用 `GET /tree` 读取 `stillLive`，并把残留节点 id 报告给用户。

### 2.5 恢复路径

- 安装失败后，执行智能体用第 2.1 节第 3 步的回滚点覆盖 `~/.dsh/profiles/<profile>`，从 `dsh.profile.bundles` 移除包名，然后重启 DSH。
- 会话误删后，执行智能体把 `$DSH_HOME/child-control-trash/<时间戳>-<childId>` 整体移回 `child-control-note.json` 的 `from` 字段所记路径，然后重启 DSH。
- 级联停止失败后，执行智能体调用 `GET /tree` 核对残留节点，并按第 5 节“级联失败”行处理。

## 3. 工具契约

本插件不注册智能体工具，也不注册 MCP 资源。宿主在 `ctx.webServer` 上注册 6 条 `exact` 路由，执行智能体通过 HTTP 调用这些路由。所有响应为 JSON；非回环来源在进入处理器前得到 403。

| 路由 | 方法与参数 |
| --- | --- |
| `/dsh-child-control/tree` | `GET`。查询参数 `sessionId` 必填，取值为长度 1 至 200 的字符串。 |
| `/dsh-child-control/stop-all` | `POST`。`sessionId` 必填，取值为长度 1 至 200 的字符串；`includeRoot` 可选，默认 `false`，仅布尔值 `true` 生效；`killJobs` 可选，默认 `true`，仅布尔值 `false` 关闭。 |
| `/dsh-child-control/stop` | `POST`。`sessionId` 与 `childId` 必填，取值均为长度 1 至 200 的字符串；`includeDescendants` 可选，默认 `true`，仅布尔值 `false` 关闭后代收集。 |
| `/dsh-child-control/add` | `POST`。`sessionId` 必填；`label` 可选，默认 `子智能体`，去除首尾空白后截断到 80 字符；`prompt` 可选，默认内置就绪握手文本，去除首尾空白后截断到 200000 字符；`provider` 可选，默认取 `DSH_CHILD_CONTROL_PROVIDER`，该变量未设置时取 `spawn`，去除首尾空白后截断到 40 字符。 |
| `/dsh-child-control/prompt` | `POST`。`sessionId` 与 `childId` 必填；`text` 必填，去除首尾空白后不得为空，截断到 200000 字符；`delivery` 可选，默认 `queue`，传入 `steer` 时使用 `steer`，其他值使用 `queue`。 |
| `/dsh-child-control/session/delete` | `POST`。`sessionId` 与 `childId` 必填；`stopFirst` 可选，默认 `true`，仅布尔值 `false` 关闭。 |

| 路由 | 成功返回字段 |
| --- | --- |
| `/tree` | `ok`、`build`（固定 `0.1.0`）、`provider`、`root`、`rows`、`jobs`、`errors`。`root` 含 `id`、`live`、`running`。 |
| `/stop-all` | `ok`、`before`、`results`、`stillLive`、`jobs`。`before` 是目标行数，不是成功释放数。 |
| `/stop` | `ok`、`before`、`results`、`stillLive`。 |
| `/add` | `ok`、`childId`、`messageId`（缺失时为 `null`）、`provider`。 |
| `/prompt` | `ok`、`messageId`。 |
| `/session/delete` | `ok`、`trashedTo`。 |

`rows[]` 每项包含 `id`、`parentId`、`depth`、`label`、`mode`、`live`、`status`、`durable`；`createdAt` 只在宿主 `header.createdAt` 为数字时出现。`mode` 取值为 `one-shot`、`continuable`、`live`、`unknown`。`status` 取值为 `running`、`idle`、`inactive`，或宿主 Agent 自带的其他状态字符串。

`jobs[]` 每项包含 `id`、`kind`、`label`、`status`、`ownerSession`、`startedAt`、`finishedAt`、`detail`；`ownerSession`、`startedAt`、`finishedAt`、`detail` 在宿主未提供时缺失。

`prompt` 的默认文本为“你已被登记为一个待命子智能体。现在只回复一句话「已就绪」表示收到，不要调用任何工具，不要开始任何工作。”。

`results[]` 每项包含 `id`、`via`、`parent`，失败项附加 `error`。`via` 取值集合为 `drain`、`drain-failed`、`interrupt`、`interrupt-failed`、`no-path`、`cancel`、`cancel-failed`。`drain` 失败项把该组多个 id 用逗号连接后放入 `id`。

停止响应中的 `jobs[]` 每项包含 `id` 与 `via`；`via` 为 `kill` 时附加 `outcome`，`via` 为 `kill-failed` 时附加 `error`。

失败响应固定为 `{ "ok": false, "error": "<代码>", "message": "<文本>" }`。错误代码集合为 `forbidden`、`bad-request`、`root-target`、`not-a-descendant`、`log-not-found`、`session-not-attached`、`still-live`、`subagents-unavailable`、`internal`。

## 4. 拦截与守卫

- **回环守卫。** 路由在进入处理器前检查 `req.socket.remoteAddress`；该地址不属于三个回环字面量时，宿主返回 403 与 `forbidden`。
- **请求体守卫。** 请求体不是合法 JSON 或累计字节数超过 1048576 时，`readBody` 返回 `null`，宿主返回 400 与 `bad-request`。
- **根会话守卫。** `/stop` 与 `/session/delete` 在 `childId` 等于 `sessionId` 时返回 400 与 `root-target`，不执行任何停止或移动。
- **后代守卫。** `/session/delete` 要求 `childId` 出现在 `/tree` 的 `rows` 中；该条件不成立时返回 403 与 `not-a-descendant`。
- **驻留守卫。** `/session/delete` 在 `stopFirst` 为 `true` 时先调用停止流程，再次读取树；目标 `live` 仍为 `true` 时返回 409 与 `still-live`，并且不移动目录。
- **服务守卫。** `/add` 要求 `ctx.subagents.startActivation` 为函数，否则返回 503 与 `subagents-unavailable`；`/prompt` 要求 `ctx.subagents.prompt` 为函数，否则返回 503 与 `subagents-unavailable`。
- **活父亲守卫。** `/add` 要求 `ctx.agents.get(sessionId)` 返回 Agent，否则返回 409 与 `session-not-attached`；`/prompt` 要求根会话 Agent 存在，否则返回 409 与 `session-not-attached`。
- **授权顺序守卫。** `stop-all` 在 `killJobs` 不为 `false` 时先调用 `stopJobs`，再调用 `stopNodes`；前者的 `jobs.kill` 以活 owner 作为授权者。
- **级联守卫。** 自动级联只处理根会话（`header.parentSession` 为 `undefined`）的 `turn/end` 事件，并且该事件的 `reason.kind` 必须为 `aborted`、`reason.reason.kind` 必须为 `user`。`DSH_CHILD_CONTROL_CASCADE` 为 `0` 时宿主不注册该监听器。
- **放行例外。** 回环地址只包含 `127.0.0.1`、`::1`、`::ffff:127.0.0.1`；`includeRoot` 为 `true` 时根会话 id 进入目标集合；`stopFirst` 为 `false` 时 `/session/delete` 跳过停止流程；`includeDescendants` 为 `false` 时 `/stop` 只处理 `childId` 本身。

## 5. 判定与失败处理

### 5.1 通过判定

安装通过判定由三个条件同时成立组成：沙盒测试结论为 pass、DSH 重启后插件已加载、`GET /tree` 返回 `200` 且 `ok` 为 `true` 且 `build` 为 `0.1.0`。

停止通过判定由三个条件同时成立组成：响应状态为 `200`、`ok` 为 `true`、`stillLive` 为空数组。`/stop` 使用同一判定。

新增通过判定由两个条件同时成立组成：响应状态为 `200`、`childId` 非空。提示词投递通过判定由两个条件同时成立组成：响应状态为 `200`、`messageId` 非空。

删除通过判定由四个条件同时成立组成：响应状态为 `200`、`ok` 为 `true`、`trashedTo` 非空、`trashedTo` 指向的目录存在且原会话目录不存在。

### 5.2 失败处理

| 失败状态 | 判定依据 | 执行智能体动作 |
| --- | --- | --- |
| 沙盒未通过 | 沙盒测试结论不是 pass。 | 执行智能体停止安装，保留回滚点，并报告失败项。 |
| 403 `forbidden` | 来源地址不是三个回环字面量。 | 执行智能体改为回环地址调用，不得经反向代理重试，并报告来源地址。 |
| 400 `bad-request` | JSON 非法、请求体超过 1048576 字节、必填字段缺失或 `text` 为空。 | 执行智能体修正请求体后最多重试一次。 |
| 400 `root-target` | `childId` 等于 `sessionId`。 | 执行智能体改用后代 id，不得重试原请求。 |
| 403 `not-a-descendant` | 目标不在当前 `rows` 中。 | 执行智能体先调用 `/tree` 刷新并改选表中 id；目标仍不存在时停止并报告。 |
| 404 `log-not-found` | 会话目录路径不存在。 | 执行智能体报告会话目录缺失，不得手工移动会话目录。 |
| 409 `still-live` | 停止后目标 `live` 仍为 `true`。 | 执行智能体读取 `stillLive`，等待目标 `status` 变为 `idle` 后最多重试一次；再次返回 409 时停止并报告残留 id。 |
| 409 `session-not-attached` | 根会话没有活 Agent。 | 执行智能体请用户打开该会话一次，待 `root.live` 为 `true` 后最多重试一次。 |
| 503 `subagents-unavailable` | 宿主缺少 `startActivation` 或 `prompt` 方法。 | 执行智能体报告宿主服务版本不提供该方法，不得重试。 |
| 500 `internal` | 处理器抛出未标记错误。 | 执行智能体记录 `error` 与 `message`；只对 `GET /tree` 重试一次，破坏性 `POST` 不得自动重试。 |
| `errors` 非空 | `listDescendants` 或 `jobs.list` 失败。 | 执行智能体逐条报告 `errors`，不得把该次 `rows` 与 `jobs` 当作完整结果。 |
| `drain-failed`、`interrupt-failed`、`no-path` | `results` 中出现对应 `via`。 | 执行智能体读取 `stillLive`，按仍驻留分支处理，不得声称目标已全部停止。 |
| 级联失败 | 日志出现 `cascade failed`。 | 执行智能体调用 `/tree` 核对残留并报告，不得通过重启宿主重试。 |
| 树为空但用户看到运行节点 | `rows` 为空且 `root.live` 为 `true`。 | 执行智能体报告会话后端未返回后代，并按第 7 节边界说明限制。 |

## 6. 状态与证据位置

本插件不写插件状态文件。运行期状态只存在于宿主内存，证据由 HTTP 响应、会话目录、回收目录与日志行构成。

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

- `$DSH_HOME` 取 `DSH_HOME` 环境变量；该变量为空时取 `~/.dsh`。
- 会话目录存在两种布局：`$DSH_HOME/sessions/<sessionId>` 与 `$DSH_HOME/sessions/<projectKey>/<sessionId>`；宿主按此顺序查找。
- `child-control-note.json` 的字段为 `sessionId`、`rootSessionId`、`deletedAt`、`from`；`deletedAt` 是 ISO 8601 时间字符串，`from` 是原目录路径。
- 宿主日志以 `[dsh-child-control]` 为前缀，级别为 `info` 或 `warn`；`ctx.logger` 不存在时，日志不写出。
- 插件自身不保存断点；中断后以 `GET /tree` 的实时结果作为唯一状态。

## 7. 已知边界

- 本插件不注册智能体工具与 MCP 资源，浏览器端只支持 `dsh.client.platform` 声明的 `web` 平台。
- `/add` 与 `/prompt` 要求根会话存在活 Agent；冷会话必须先被打开一次。
- `/stop-all` 只在 `ctx.subagents.drainChildren` 为函数且目标父 Agent 活着时走释放路径；否则降级为 `interrupt` 与 `agent.cancel`。源码不调用任何 `dispose` 方法，降级路径下的目标会保留在 `stillLive` 中。
- `/stop-all` 的 `includeRoot` 只把根会话 id 加入目标集合；`stopNodes` 从 `rows` 中筛选目标，根会话不在 `rows` 内，因此该参数不中止根会话当前轮。
- `/session/delete` 只把 `childId` 加入停止目标集合，不收集其后代；删除含后代的节点前，执行智能体必须先对子树调用 `/stop`。
- `readTree` 只为 `parentSession` 不等于根会话 id 的驻留 Agent 建立父边；未进入会话后端且父会话为根的驻留 Agent 不会出现在 `rows` 中。
- 自动级联只响应用户对根会话的停止，不响应用户对子会话的停止，也不响应正常完成。
- `/stop` 的后代收集沿父链上溯，循环保护上限为 64 次；更深的节点不进入目标集合。
- `listDescendants` 的超时为 20000 毫秒；超时后 `errors` 记录失败，冷会话行不出现。
- 删除只识别 `sessions/<sessionId>` 与 `sessions/<projectKey>/<sessionId>` 两种目录布局；其他布局返回 404。
- 回收目录不自动清理，删除操作不释放磁盘空间。
- 回环守卫不校验用户身份；反向代理从回环地址转发时，该请求通过守卫。
- `tests/host.integration.mjs` 的契约桩提供 `startContinuable` 与 `drainContinuableChildren`，源码检查 `startActivation` 与 `drainChildren`；执行智能体不得把该测试结果当作安装门禁证据。
- 源码不执行 DSH 运行时版本校验；最低版本由 `package.json` 的 `dsh.engines.dsh` 声明。
