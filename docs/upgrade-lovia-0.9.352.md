# 升级到 lovia 0.9.352

本项目的依赖从 lovia 0.9.235 升到了 0.9.352：`pyproject.toml` 写 `lovia[web]>=0.9.352`，`uv.lock` 锁在 0.9.352。
这段区间里没有破坏性改动影响本项目的代码和测试。需要跟着改的有一处：lovia 给“没有鉴权的应用”加了在服务器
桌面上打开文件的操作，而每个用户的应用在 lovia 看来正是没有鉴权的。

如果你基于本项目做过修改，按本文逐条检查；没改过的话，拉取更新后执行：

```bash
uv lock --upgrade-package lovia
uv sync --extra dev
```

## 必须改的

### 每个用户的应用都传 `auth=`（lovia 0.9.248）

lovia 把既没有 `token` 也没有 `auth` 的应用当作本机自用：`/api/info` 里报告 `desktop`，并提供
`POST /api/workspace/reveal` 和 `/edit`，在**服务器**的文件管理器里选中文件、用服务器上的编辑器打开文件。
这两个路由只应答 `Host` 和 `Origin` 都是本机的请求，所以经真实域名访问的用户会得到 403；但放在会把 `Host`
改写成回环地址的反向代理后面（nginx 的 `proxy_pass` 默认如此）时，不带 `Origin` 的请求能通过这层检查。

本项目的鉴权在外层的 dispatcher 里，每个用户的 `create_app()` 原来不带守卫。现在 `app.py` 给它传
`auth=_dispatched`，一个什么都不做的依赖：请求到这里时 dispatcher 已经放行，这个参数只是告诉 lovia
“这不是本机自用的应用”。`desktop` 变回 `null`，两个路由不再挂载，`tests/test_isolation.py` 里有对应的检查。

自己调用 `create_app()` 的地方（换掉了 `build`，或另外挂了 lovia 应用）也要这样传。

### 依赖下限

```toml
"lovia[web]>=0.9.352",
```

## 自定义时要注意

- **每个用户的 `chat.db` 只能往前升。** 和之前几次一样，按“新版打开过之后旧版打不开”来对待；可能回退的话，
  先备份 `data_dir` 下各用户的 `chat.db`。
- **`max_turns` 的默认值从 50 变成 200（0.9.289）。** 想保持原来的上限，传 `app_options={"max_turns": 50}`。
- **`Memory` 不再自动整理（0.9.311）。** `Memory(auto_curate=, curate_in_background=, dream_every_days=)` 和
  `Memory.drain()` 都移除了，还带着这些参数的 `agent_factory` 会在构建应用时报 `TypeError`。现在笔记只在模型
  调用 `remember` 时写入。本项目的示例用的是 `Memory(home / "memory")`，不受影响。
- **handoff 移除了（0.9.348）。** `Agent.handoffs`、`Handoff`、`RunResult.final_agent` 都没有了，`lovia.handoff`
  改名 `lovia.agent_tool`。要让另一个 agent 接手对话，在自己的代码里选 agent，或用 `as_tool` / `Subagents`。
- **`Subagents(fork=)` 改名 `allow_fork=`（0.9.345）。**
- **`Introspection` 插件读的是应用自己的 store**（列出对话、读对话内容）。每个用户一个 store，所以加在
  `agent_factory` 里也只看得到这个用户自己的对话。
- **对外请求默认走系统代理。** 影响模型连接和联网工具；不想走代理时，在环境里设 `LOVIA_HTTP_TRUST_ENV=0`。
- **`app_options` 里不适合放的参数**和上次一样：`workspaces`、`config_runtime`、`question_channel`，理由见
  [升级到 0.9.235](upgrade-lovia-0.9.235.md)。`run_deps` 也不适合：定时任务和子任务的运行没有请求，分不出是谁的。

## 无需改动，但值得知道

- **模板 block 没有变化。** `head`、`sidebar_nav`、`sidebar_footer`、`body_end`，用到的 `--lv-*` 变量和
  `[data-part="composer"]` 都还在。
- **聊天页加载时的后台请求没有新增。** 仍是 `UI_REFRESH` 里的那几个，审计过滤不用改。
- **浏览器存储没有新增存用户数据的 key。** 新增的 `lovia-appearance`、`lovia-files-list`、`lovia-files-open`、
  `lovia-files-wrap` 都是界面偏好，退出登录时照旧保留。
- **子代理可以 fork、可以按任务选模型**（0.9.342–0.9.349），都要在 `agent_factory` 里自己打开
  （`Subagents(allow_fork=True, models=[...])`），默认不变。

## 验证

- `uv run --extra dev pytest`：42 个测试全部通过（新增一个检查 `desktop` 为空、桌面路由不存在）；
  `ruff check .` 没有问题。
- 在浏览器里用 `examples/demo.py` 检查：
  - 管理员自己的空间里，“定时任务”“管理后台”“退出登录”都在，输入框可用，控制台没有报错，
    `/api/info` 报告 lovia 0.9.352、`desktop` 为 `null`；
  - 只读查看 alice 时输入框隐藏，提示条正常；
  - 看一次 alice 的页面，审计只记一条 `GET /`。
- 退出登录后的浏览器存储没有在浏览器里重新检查：依据是对照 lovia 页面脚本里的全部存储 key，新增的都是界面偏好。
