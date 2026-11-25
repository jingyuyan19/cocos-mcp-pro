# Changelog

Cocos MCP Pro（可撤销的 Cocos Creator MCP，Cocos Store 编号 8710）的公开更新记录。每个版本只写买家能看到的变化；验收细节见 [docs/ACCEPTANCE.md](./docs/ACCEPTANCE.md)。

## v0.6.2 - 2026-11-13 提交审核，2026-11-25 确认商品页已显示 v0.6.2

修正版。工具仍是 44 个，工具的名字、声明（只读、可撤销写入、删除保存）和参数结构都不变。v0.6.1 曾提交审核，上架前撤回，它的修复全部并入本版；对买家来说，下面的修复都是在 v0.6.2 拿到的。

### 修复

- **普通属性写入后编辑器不刷新**（v0.6.0 已知问题）：`cocos_set_component_property` 的写入和它的撤销现在经过编辑器自己的属性写入，Scene 视图和 Inspector 立刻更新，Creator 的"未保存"标记会亮起，不用重新选中节点。
- **两种撤销混用留下坏节点**（v0.6.0 已知问题）：任务级界面用 `cocos_mcp_undo_last` 撤销（或创建中途失败自动回滚）后再按 Creator 的撤销，不再留下已销毁的节点，保存后的场景文件里也不再出现 `null` 子节点。撤销和回滚现在通过编辑器移除节点。
- 用普通写入改 Label 字号再撤销或改回，保存出来的场景文件里不再留下与实际字号不一致的 `_actualFontSize`；写入后立刻保存时偶发留下旧值的情况也已修正（每次保存前先算好还在等重绘的 Label）。
- 节点已经被 Creator 的撤销拿掉时，`cocos_mcp_undo_last` 不再报成功，而是返回明确的错误并丢弃这条记录。
- 带着未保存的场景修改进出一次 Prefab 后，`cocos_get_current_scene_meta` 的 `dirty` 不再误报为 false。
- `cocos_add_component` 挂不上项目脚本：现在按 `@ccclass('...')` 里的名字挂（例如 `EnemySpawner`，不要写成 `cc.EnemySpawner`）；`Label`、`cc.Label` 照旧是内置组件。找不到的名字返回 `component_type_not_found`，不是组件的类返回 `not_a_component`，节点上都不会多出东西。移除项目脚本后用插件撤销也能把它加回来。
- `cocos_instantiate_prefab` 放进场景的是关联的 Prefab 实例（层级里显示为实例，改 Prefab 资源后跟着变）；此前放进去的是一份不关联的拷贝。

### 变更

- 桥接在 MCP 的 `initialize` 结果里带上服务器说明，写明推荐流程：改已有界面先 `cocos_plan_ui_patch` 预览、确认后 `cocos_apply_ui_patch`、撤回用 `cocos_undo_ui_patch`；一次建多个界面节点用一次 `cocos_apply_ui_spec`；一段操作里只用一种撤销；哪些工具默认保存。客户端是否照做由客户端决定。
- 几个工具的说明文字随之调整；`cocos_editor_undo` 的说明如实写明它在 Creator 3.8.8 上不可用（工具保留）。还有 4 个工具（改名、新建节点、移动父节点、实例化 Prefab）的说明保留了"可用 Cmd/Ctrl+Z"的旧措辞，以服务器说明"一段操作里只用一种撤销"为准。
- `cocos_add_component` 的回执里，项目脚本的 `componentType` 是它的注册名，内置组件仍是 `cc.` 全名。
- 普通写入成功回执的 `effectivePath` 从 `[runtime-direct-value]` 变为实际的属性路径；写入的值与当前值相同时不产生撤销步骤。
- 随包文档补充：两种撤销是两套记录；进入 Prefab 会清空撤销记录；任务级界面工具默认保存；撤销后形状素材留在工程里；挂项目脚本的写法；关联实例。

### 已知问题

- 移除组件后用插件撤销，组件会回来，但它的属性值回到默认值（例如 Label 的文字和字号、脚本的属性），工具仍报告撤销成功。不损坏场景文件。计划后续版本修复。
- 任务级界面工具（`cocos_apply_ui_spec`、`cocos_create_ui_*`）默认在创建成功后保存场景。之后撤销，编辑器里的节点没了，磁盘上的文件还是保存时的样子，要再调用一次 `cocos_save_scene` 才一致；不想自动保存就传 `save: false`。计划后续版本修复。
- 进入 Prefab 会清空插件的撤销记录：回到场景后，`cocos_mcp_undo_last` 撤销不了进入之前的修改。需要撤销请在进入 Prefab 之前做。
- 撤销后，插件为内置形状生成的素材（`assets/cocos-mcp-generated/` 下的图片和 `.meta`）留在工程里，它们被各个界面共用，不随撤销删除。
- 节点改名、移动、显示隐藏，以及图片和字体引用的写入，不一定让 Creator 自己的"未保存"标记亮起，这时直接关闭 Creator 可能不提示保存。`cocos_get_current_scene_meta` 的 `dirty` 会如实反映插件做过但未保存的写入；改完请显式调用 `cocos_save_scene`。

### 验证范围

Windows 11 x64 / Creator 3.8.8 / 经网址连接，用提交商店的同一个包实测，见 [验收记录](./docs/ACCEPTANCE.md)。没有覆盖：macOS、带点的项目类名（如 `game.Enemy`）、在 Prefab 编辑状态里挂项目脚本、嵌套 Prefab、保存后重启 Creator 再打开。限制：脚本组件的属性（`@property`）仍不能通过插件写。

## v0.6.0 - 2026-11-12 提交，2026-11-13 上架

商店上架的第一个 v0.4.0 之后的版本。v0.5.0 曾提交审核，上架前撤回，它的全部内容（网址连接、文档修正）并入本版。

### 新增

- **网址连接（HTTP）**：只能填网址的 MCP 客户端也能接入。面板新增"网址连接"一栏，启动后显示网址、令牌和带令牌的网址，可一键复制；启动过一次后，下次打开工程自动启动。使用 MCP Streamable HTTP，只监听 `127.0.0.1`，校验 Host 头，每个请求必须带令牌（`Authorization: Bearer` 或网址里的 `token` 参数）。默认端口 3847，被占用时依次尝试后面 9 个端口。
- **Prefab 编辑**：`cocos_open_prefab`、`cocos_close_prefab`（工具总数 42 → 44）。打开已有 Prefab 后，现有的读层级、写节点和组件、属性预览与应用、撤销工具都作用于该 Prefab；`cocos_save_scene` 保存到 Prefab 资源；退出后回到原场景。有未保存修改时拒绝退出（`prefab_dirty`），不丢修改。
- `cocos_get_current_scene_meta` 增加 `editMode`（`general` 或 `prefab`）和 `dirty`。
- **工具声明**：除预览调试的 4 个工具外，每个工具都声明了 MCP 标注（只读、可撤销的编辑器写入、删除与保存三类）。此前未标注的工具会被客户端按 MCP 默认值当作"破坏性"处理；实测 Codex CLI 0.163 因此对包括 `cocos_ping` 在内的每次调用都要求审批。标注后，同一模式下读取和可撤销写入可以直接调用，删除节点、移除组件、保存、任务级 UI 创建仍需审批。

### 变更

- 面板不再显示"面板 URL"一行。那一行把内部端口拼成了 `http://127.0.0.1:端口/mcp` 的样子，看起来像 MCP 网址但实际不能用。
- `cocos_save_scene` 在 Prefab 编辑状态下保存 Prefab 资源。
- 随包文档改为正式版说明，写明已实测环境，补充 Windows 上 ZIP 路径含中文时的处理，以及购买、付款与下载问题的联系入口。

### 验证范围

Windows 11 x64 / Creator 3.8.8 / 经网址连接：Prefab 编辑 15 步检查，结束后 Prefab 文件逐字节还原；Claude Code 2.1.311 和 Codex CLI 0.163.0 经网址连接实测。没有覆盖：macOS 上的 Prefab 编辑和网址连接、嵌套 Prefab、带自定义脚本组件的 Prefab、在 Prefab 内增删节点和组件。不支持：从节点新建 Prefab、把实例改动应用回资源、还原实例。

### 已知问题（已在 v0.6.2 修复）

- 通过普通属性写入修改场景后，Creator 的画面或 Inspector 可能不会立即刷新，Creator 自己的"未保存"标记也可能不亮。v0.6.2 修复了普通属性写入这部分；节点改名、移动等节点级写入的"未保存"标记见 v0.6.2 的已知问题。
- 插件撤销和 Creator 自己的撤销混用时，可能在场景里留下无效的子节点，保存后场景文件里会出现 `null` 子节点。v0.6.2 修复。v0.6.0 时已经存进场景文件的 `null` 子节点，Creator 3.8.8 重新导入这个文件时会给出一条警告并自动去掉，不需要手工修。

## v0.4.0 - 2026-10

- 新增只读运行时 HUD 工具 `cocos_preview_inspect_hud`（41 → 42 个工具）：读取本插件托管的本地预览中的动态 HUD 节点、激活态、Label 文字、Button 标志和 CSS 像素矩形。不点击、不改游戏。
- 修复 Windows 上的浏览器发现。
- 实验能力，实测覆盖 macOS 与 Windows 11 x64 上的 Creator 3.8.8 / Chrome Web 单 Canvas。

## v0.3.0 - 2026-09

- 新增已有 UI 的属性预览、确认应用和专用撤销（`cocos_plan_ui_patch`、`cocos_apply_ui_patch`、`cocos_undo_ui_patch`），以及组件 schema 与独立组件读取（`cocos_get_component_schema`、`cocos_inspect_component`）。工具数 36 → 41。
- 支持同根的 CLAMP Label 字号/行高和手动 UITransform 宽高混合批次；展示名称、NID 和 before/after，以及不可应用的具体原因。

## v0.2.0 - 2026-08

- 客户端直接执行 Node 绝对路径加 `bridge-cli.js --project <工程目录>`，不再依赖临时 `.cmd` / `.sh` 启动器。
- 一键配置覆盖 Cursor、Windsurf、Trae CN、Trae 国际版、Zoo Code、Cline、Roo Code、Codex，写配置前备份、校验、原子替换，并迁移旧启动器配置。
- 面板一键检测；任务级 UI 工具（创建图形、文本、图片、按钮，`cocos_apply_ui_spec` 整体一次撤销、失败回滚）；托管 Chrome/Edge 预览诊断和 Creator 构建日志诊断。

## v0.1.1 - 2026-07-11

- 面板增加"首次使用"三步状态和 Quick Start 入口；商店 ZIP 随包加入中英双语快速开始与故障排查。
- 商店包内置运行依赖，不要求购买者执行 `npm install`。

## v0.1.0 - 2026-07

首个版本：场景读取、搜索、检视、日志、写 active / transform / 白名单组件属性、MCP 本地撤销栈。
