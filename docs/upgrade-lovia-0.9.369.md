# 升级到 lovia 0.9.369

本项目的依赖从 lovia 0.9.352 升到了 0.9.369：`pyproject.toml` 写 `lovia[web]>=0.9.369`，`uv.lock` 锁在 0.9.369。
这段区间里影响本项目的破坏性改动只有一处：工作区变成了插件，`Agent(workspace=)` 被移除。另外 lovia 新增了一个
存用户数据的浏览器存储 key，退出登录时要一并清掉。

如果你基于本项目做过修改，按本文逐条检查；没改过的话，拉取更新后执行：

```bash
uv lock --upgrade-package lovia
uv sync --extra dev
```

## 必须改的

### 工作区放进 `plugins`，排第一个（lovia 0.9.369）

`Agent(workspace=...)` 没有了，传了会在构建 agent 时报 `TypeError`。工作区现在是插件：

```python
# 之前
Agent(
    ...,
    workspace=Workspace.local(str(home / "files"), mode="readonly"),
    plugins=[Memory(home / "memory")],
)

# 现在
Agent(
    ...,
    plugins=[
        Workspace.local(str(home / "files"), mode="readonly"),
        Memory(home / "memory"),
    ],
)
```

插件按列表顺序初始化，工作区在自己的 `setup` 里设置 `ctx.workspace`，所以**放第一个**：排在它前面、又在
`setup` 里读 `ctx.workspace` 的插件会读到 `None`。一个 agent 只能有一个工作区，第二个会报 `UserError`。要在代码里
取 agent 的工作区，用 `lovia.workspace.workspace_of(agent)`。

`examples/serve.py`、README 和[使用指南](guide.md)里的 `agent_factory` 都已改成这种写法。自己写的
`agent_factory` 也要改。

### 退出登录时清掉附件托盘（lovia 0.9.362）

输入框里还没发出去的附件现在存在 `localStorage` 的 `lovia-tray:<对话 id>` 里，刷新页面后还在。和草稿一样，这是
上一个用户的数据，所以 `templates/login.html` 在退出登录时按前缀 `lovia-tray:` 一并清掉。改过 `login.html` 的话，
把这个前缀加到自己的清理列表里。

### 依赖下限

```toml
"lovia[web]>=0.9.369",
```

## 自定义时要注意

- **每个用户的 `chat.db` 只能往前升。** 和之前几次一样，按“新版打开过之后旧版打不开”来对待；可能回退的话，
  先备份 `data_dir` 下各用户的 `chat.db`。
- **子代理会带上工作区（0.9.369）。** 不带目录的 `Subagents()` 克隆出的子代理，以前丢掉所有插件，现在保留父 agent
  的插件（`Subagents` 自己除外；在 lovia 的 Web 服务里 `Memory` 和 `Scheduling` 也会去掉），所以也拿到同一个
  `readonly` 工作区。工作区仍只能用 `readonly` 或不用，这一点不变。
- **直接调 HTTP API 的代码要改参数名（0.9.363，lovia #748）。** 工作区相关路由、`/api/memory`、`/api/skills`
  的查询参数 `?session=` 改成 `?session_id=`；新建对话时的目录 `workspace` 改成 `workspace_root`；
  `/api/info` 的 `features` 去掉了恒为真的 `scheduling` 和 `events`；运行错误统一成 `{message, code}` 或 `null`
  （对话的 `last_error`、运行记录的 `error`，原来的 `error_code` 并进去了）。聊天页自己的地址
  `/u/<id>/?session=<id>` 不变，管理后台的链接不用改。
- **页面扩展 API 改名（lovia #749）。** `ChatUI(empty_*)` 改成 `welcome_*`（本项目已在上一次提交里改过），
  `lovia.openSession` 改成 `lovia.openChat`，`lovia.on('session')` 改成 `lovia.on('chat')`，
  `lovia.registerToolView` 改成 `lovia.registerToolCard`，`lovia.d.ts` 里的类型都加了 `Lovia` 前缀。在 `body_end`
  里写过脚本的话按这些改。
- **`lovia.web` 不再导出自建路由用的 API（lovia #743）。** `RouterDeps`、`build_api_router`、`wire_subagents`、
  `subagent_deliver`、`QuestionRegistry`、`token_dependency` 都从 `lovia.web` 移走了。本项目没用到。
- **`lovia.eval` 移除了（0.9.367）**，`Compaction(stages=)` 只用来配置内置的几个阶段。
- **MCP 的 `auto_reconnect` 移除了（0.9.363）**：服务中途断开会作为工具错误报告，不再自动重连。`MCP` 现在可以直接
  `from lovia import MCP`。`SkillsError` 是 `LoviaError` 的子类了（0.9.364）。
- **子代理任务的身份放在工具结果的 raw 里（0.9.366）。** 升级前的对话里，早先的子代理任务不能再追问，卡片上也没有
  “查看任务”按钮。
- **官方 Anthropic 接口默认开启 prompt caching（0.9.368）。** 经网关访问时不变。
- **`Tenants` 改用 lovia 文档里的写法进入每个用户应用的 lifespan**：`app.router.lifespan_context(app)`，不再读
  `app.state.deps`（lovia 的内部对象）。行为不变：停用用户的应用仍然不进入 lifespan。自己挂载 `create_app()`
  应用的地方也这样写。
- **每个用户的 `ChatStore` 由本项目自己建**：`build` 用 `ChatStore.sqlite(home / "chat.db")` 建好后以
  `create_app(store=)` 传入，并把它留在 `Tenants` 里给管理后台用，不再从 `app.state.deps.store` 读回。这正是
  `create_app(db_path=)` 原来在内部做的事，`chat.db` 和旁边的 `attachments/` 位置都不变。换掉了 `build` 的话，
  它现在要返回 `(app, store)`。
- **`app_options` 里不适合放的参数**和之前一样：`workspaces`、`config_runtime`、`question_channel`、`run_deps`，
  理由见[升级到 0.9.352](upgrade-lovia-0.9.352.md)。

## 无需改动，但值得知道

- **模板 block 没有变化。** `head`、`sidebar_nav`、`sidebar_footer`、`body_end`，用到的 `--lv-*` 变量和
  `[data-part="composer"]` 都还在。
- **聊天页调用的接口里，新增的只有 `/api/originals*`**（文件的历史版本），它只在 `lovia web` 命令行的应用里挂载
  （`features.originals`），每个用户的 `create_app()` 没有，审计过滤 `UI_REFRESH` 不用改。
- **新增的另一个浏览器存储 key `lovia-files-tab`** 在 `sessionStorage` 里，退出登录时已经按 `lovia-` 前缀清掉。
- **`max_turns` 的默认值仍是 200。** lovia 0.9.353 把 500 只给了 `lovia web` 命令行。
- **附件不在工作区里。** 对话里上传的文件存在 `data/users/<id>/attachments/` 下，每个对话一个文件夹（README 里
  “数据目录结构”原来写的 `files/uploads/` 已过时，已更正）。

## 验证

- `uv run --extra dev pytest`：42 个测试全部通过（退出登录的测试新增检查 `lovia-tray:`）；`ruff check .` 没有问题。
- 用一个脚本把 `readonly` 工作区和 `Memory` 按新写法放进 `plugins`，经 `/u/alice/` 跑一轮 `ScriptedProvider`：
  `read_file` 读到了 `files/` 里的文件，`/api/info` 报告 0.9.369、`desktop` 为 `null`，上传的附件落在
  `users/alice/attachments/<对话>/` 下。
- 没有在浏览器里重新检查页面。
