# Tool Catalog

Cocos MCP Pro（可撤销的 Cocos Creator MCP，Cocos Store 编号 8710）v0.6.2 共 **44 个工具**。准确的参数以已安装版本向 MCP 客户端暴露的 schema 为准；以客户端实际的 `tools/list` 为准，不要凭这份目录或 `cocos_get_capabilities` 的自述判断工具是否已安装。

各版本工具数：v0.3.0 为 41，v0.4.0 为 42（加 `cocos_preview_inspect_hud`），v0.6.0 为 44（加两个 Prefab 工具），v0.6.2 仍为 44（工具名和参数不变，改的是行为和说明文字）。

v0.6.2 起，桥接在 MCP 的 `initialize` 结果里带上服务器说明，告诉客户端推荐流程：改已有界面先预览、确认后应用；一次建多个界面节点用一次 `cocos_apply_ui_spec`；一段操作里只用一种撤销；哪些工具默认保存。客户端是否照做由客户端决定。

推荐顺序始终是：读取层级 → 检视目标 → 小步写入 → 读取验证 → 必要时撤销。NID 只在当前会话、当前场景（或当前 Prefab）内有效，切换后要重新读取层级。

## 读取与定位（11）

- `cocos_ping`：连通性检查。
- `cocos_get_capabilities`：服务自述。**不能**证明新功能已安装。
- `cocos_get_project_info`：当前工程信息，接入后第一个业务调用，核对 `projectPath`。
- `cocos_get_current_scene_meta`：场景名、资源路径；v0.6.0 起带 `editMode`（`general` 或 `prefab`）和 `dirty`。
- `cocos_get_hierarchy`：读场景（或打开的 Prefab）层级。
- `cocos_search_nodes`：按条件搜节点。
- `cocos_inspect_node`：检视节点，含组件顺序、父节点、世界坐标等。
- `cocos_list_assets`：列资源。
- `cocos_get_prefab_info`：只读的 Prefab 元数据。
- `cocos_get_log_tail`：Creator 日志尾部。
- `cocos_diagnose`：连接、日志、审计摘要和建议动作。

## 已有 UI 的只读核对、预览与确认应用（5，v0.3.0 起）

- `cocos_get_component_schema`：某个组件类型支持的字段与读写类型（UITransform、Sprite、Label、Button、Layout、Widget）。
- `cocos_inspect_component`：按 `nid`、`componentIndex`、必填的 `expectedComponentType` 读取组件属性。
- `cocos_plan_ui_patch`：只生成计划，列出每个属性的 `before` / `after`，不写入；符合条件时返回 5 分钟有效的 `planId`。
- `cocos_apply_ui_patch`：需要 `planId` 和 `confirm:true`；写入后读回核对，返回 `transactionId`。
- `cocos_undo_ui_patch`：需要 `transactionId` 和 `confirm:true`；整批恢复。只接受最新的对应事务；这是插件专用撤销，不是原生 Ctrl/Cmd+Z。

首批字段：Label 的 `fontSize` / `lineHeight`（仅 CLAMP），UITransform 的 `width` / `height`（仅手动尺寸）。每批最多 16 个组件、32 个字段。选定根内有 Layout、Widget、Canvas 或自定义控制器时拒绝应用。

## 任务级 UI（5）

- `cocos_create_ui_shape`、`cocos_create_ui_label`、`cocos_create_ui_sprite`、`cocos_create_ui_button`
- `cocos_apply_ui_spec`：容器、形状、文本、图片、按钮，横向/纵向/网格布局、Widget、九宫格、间距和边距。单次最多 64 个节点、12 层；成功后可用 `cocos_mcp_undo_last` 整体撤销一次，失败时回滚本次任务。

这 5 个工具默认在创建成功后保存场景，不想保存传 `save: false`；默认保存之后再撤销，要再 `cocos_save_scene` 一次磁盘上的文件才一致。一次要建多个界面节点时用一次 `cocos_apply_ui_spec`，`cocos_create_ui_*` 每次只建一个节点、要逐个撤销。撤销后插件生成的形状素材（`assets/cocos-mcp-generated/`）留在工程里。

`nineSlice` 只用于带 `assetPath` 的 `kind: "sprite"`，内置图形和按钮请省略。

## 节点与层级写入（9）

- `cocos_set_node_active`、`cocos_set_node_name`、`cocos_set_node_transform`
- `cocos_create_node`、`cocos_duplicate_node`、`cocos_reparent_node`、`cocos_set_node_sibling_index`
- `cocos_instantiate_prefab`：实例化 `assets/...prefab`。v0.6.2 起放进场景的是关联的 Prefab 实例（改 Prefab 资源后跟着变）；此前是一份不关联的拷贝。
- `cocos_delete_node`：需要 `confirm:true`；可用 `cocos_mcp_undo_last` 恢复。

## 组件与属性（3）

- `cocos_add_component`：内置组件写 `Label` 或 `cc.Label`；项目脚本写 `@ccclass('...')` 里的名字（v0.6.2 起，不要加 `cc.` 前缀），名字相同时内置组件优先。找不到返回 `component_type_not_found`，不是组件返回 `not_a_component`，节点上都不会多出东西。
- `cocos_remove_component`：可传 `expectedComponentType` 做类型前置校验（项目脚本按短名或完整类名比较）。用 `cocos_mcp_undo_last` 撤销移除时，组件会回来但属性值回到默认值（已知问题，见 [兼容矩阵](./COMPATIBILITY.md)）。
- `cocos_set_component_property`：受属性白名单约束；资源属性接受 UUID 或 `assets/...` 路径，写入前校验类型。v0.6.2 起写入和撤销经过编辑器，Scene 视图和 Inspector 立即更新。脚本组件的属性（`@property`）不在白名单内，不能写。

## Prefab 编辑（2，v0.6.0 新增）

- `cocos_open_prefab`：传工程相对路径 `assets/...prefab`，切入 Prefab 编辑模式。此后读层级、写节点和组件、属性预览与应用、撤销都作用于该 Prefab。原场景 NID 失效，要重新读层级。
- `cocos_close_prefab`：回到场景。有未保存修改时拒绝并返回 `prefab_dirty`，不丢修改。

保存用 `cocos_save_scene`（见下）。一次只能打开一个 Prefab（否则 `editing_other_prefab`）；只能编辑已有 Prefab，不能从节点新建，不能把实例改动应用回资源。

## 保存与恢复（3）

- `cocos_save_scene`：显式保存；在 Prefab 编辑状态下保存的是 Prefab 资源。除任务级界面工具默认保存外，插件不会自动保存。
- `cocos_mcp_undo_last`：撤销最近一次 MCP 写入（含任务级 UI 的整体撤销）。
- `cocos_editor_undo`：调用扩展主进程里的 `Editor.Undo.undo()`（若存在）。Creator 3.8.8 上没有 `Editor.Undo`，调用只会返回不可用，不改变场景；撤销插件写入用 `cocos_mcp_undo_last`。

## 预览、运行时读取与构建诊断（6）

- `cocos_preview_debug_start` / `_read` / `_capture` / `_stop`：插件托管的 Chrome 或 Edge 会话，读 JavaScript 异常、未处理 Promise、控制台和失败网络请求，并截图。不是任意外部浏览器的远程控制。
- `cocos_preview_inspect_hud`（实验，只读，v0.4.0 起）：读运行时节点名称/路径、激活态、Label 文字、Button 标志和 CSS 像素矩形。不点击、不改游戏；几何结果不证明可见或可点击。
- `cocos_get_build_diagnostics`：整理 Creator 已有的构建日志，不替代 Android/iOS 的实际构建和真机测试。

## 工具声明

v0.6.0 起，除预览调试的 4 个工具外，每个工具都声明了 MCP 标注，分为只读、可撤销的编辑器写入、删除与保存三类，让客户端只在值得问的地方弹审批。实测 Codex CLI 0.163 在只读沙箱、不弹审批的模式下，读取和可撤销写入可以直接调用，`cocos_delete_node` 仍要求审批。是否弹审批最终由客户端决定。

合计：11 + 5 + 5 + 9 + 3 + 2 + 3 + 6 = 44。
