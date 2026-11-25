> Cocos MCP Pro（可撤销的 Cocos Creator MCP，Cocos Store 编号 8710）。以下为 v0.6.2 随包文档，与商店 ZIP 内的内容一致。当前的已知问题（包括移除组件后撤销不恢复属性值）见 [兼容矩阵](./COMPATIBILITY.md) 的"已知问题"一节。

# Cocos MCP Pro Quick Start

Version: 0.6.2（正式发布版）

共44个工具：v0.3.0的已有UI组件读取、改前预览与确认应用，加上v0.4.0新增的只读运行时HUD（实验能力）。v0.6.0新增两项：“网址连接”（HTTP），让只能填网址的客户端也能接入；以及两个Prefab工具，可以打开已有的Prefab进行编辑。v0.6.1是修正版，工具数量不变：`cocos_set_component_property`的写入和撤销现在经过编辑器自己的属性写入，Scene视图和Inspector立刻更新，Creator的未保存标记会亮起；进出Prefab后`dirty`不再误报为false。v0.6.2也是修正版，工具数量和参数不变：`cocos_add_component`能按`@ccclass`里的名字挂上项目脚本；`cocos_instantiate_prefab`放进场景的是关联的Prefab实例；插件会向AI客户端说明推荐流程（改已有界面先预览、确认后应用，一次建多个界面节点用`cocos_apply_ui_spec`）。已实测环境：macOS / Creator 3.8.8 / Chrome，以及Windows 11 x64 / Creator 3.8.8 / Chrome；推荐Node22。其他系统、浏览器和Creator版本没有逐一验收，请先在测试工程里试用。

## 中文：第一次连接

### 1. 安装并打开面板

1. 保留Cocos Store下载的ZIP，不要重新打包或增加外层目录。
2. 在Creator中打开`扩展 -> 扩展管理器`，切到“项目”或“全局”扩展页并点击“导入”。
3. 直接选择从Cocos Store下载的原始ZIP；ZIP根目录已经包含`package.json`，无需先解压。Windows上如果ZIP所在路径含中文导致导入失败，先把ZIP复制到只含英文和数字的路径（例如`C:\CocosMCP\`）再导入。
4. 确认扩展管理器里显示的版本是0.6.2且已启用，等待Creator完成首次资源导入；不要只看ZIP文件名。
5. 从`扩展 -> Cocos MCP -> Open MCP Panel`打开控制台。

正式包已经包含`dist`和运行依赖。购买用户不需要执行`npm install`。

### 2. 一键检测并配置客户端

1. 确认面板显示MCP服务“运行中”。
2. 点击“一键检测”。Node、Bridge、WebSocket和Creator Scene均通过后再继续。
3. 只配置你实际使用的客户端。面板一键配置支持Cursor、Windsurf、Trae CN、Trae国际版、Zoo Code、Cline、Roo Code和Codex。Claude Code和Gemini CLI没有一键配置：复制面板里生成的`mcp add`命令，在终端执行一次。

   只能填网址的客户端（HTTP）：在面板的“网址连接”里点“启动网址连接”，把显示的网址填进客户端，传输类型选HTTP。客户端有Bearer Token一栏就填面板里的令牌；没有这一栏就改填“带令牌的网址”。启动过一次后，下次打开工程会自动启动。面板上方“服务”一行的端口是插件内部通信用的，不是MCP网址，填进客户端会报初始化失败。令牌相当于密码，不要发给别人或贴到公开的地方。
4. 完全退出并重新打开AI客户端，使它重新加载MCP配置。
5. 调用`cocos_ping`和`cocos_get_capabilities`。两项返回真实结果才算连接成功。

v0.2.0不再让客户端执行临时`.cmd`或`.sh`启动器。配置会直接记录Node和`bridge-cli.js`的绝对路径，并通过`--project`传入当前工程。写配置前会备份原文件，写完后再次校验；重新点“一键配置”也会迁移旧版启动器配置。

### 3. 已有 UI：先预览，再确认

在测试工程里选择一个已有弹窗，给 AI 以下提示词；把节点名与目标值换成自己的需求：

```text
用插件自带的“先预览、确认后应用”功能：cocos_plan_ui_patch 预览，我确认后 cocos_apply_ui_patch 应用，撤回用 cocos_undo_ui_patch。
先核对实际工程路径和当前场景，再读取层级、目标组件索引、schema及当前属性。
以我指定的已有弹窗为根，提议把正文手动宽度改为560、CLAMP字号改为26、行高改为38；其他属性保持。
只生成可读计划，列出节点名称、NID、组件索引及逐项旧值→新值，展示能否应用和阻断原因，然后等我明确确认。
未确认或我说取消时，不应用、不保存、不撤销；不为通过检查而禁用Layout/Widget或改用通用setter。
```

推荐流程（v0.6.2起插件也会把它告诉AI客户端）：要改的都是Label的字号、行高或UITransform的宽、高时，走`cocos_plan_ui_patch`→确认→`cocos_apply_ui_patch`，撤回用`cocos_undo_ui_patch`，整批一步撤回；预览只支持固定尺寸的CLAMP Label和手动设定尺寸的UITransform（受Layout或Widget控制的不行）。其他属性（文字、颜色、对齐、图片、Button、Widget等）用`cocos_set_component_property`。客户端是否照这个流程走由客户端自己决定，提示词里点名这组工具最稳妥。

仅在审阅计划后另发“确认应用这份计划”，AI才可使用实际planId和confirm:true应用，再独立读回并检查画面。确认结果需要保留后，另发“保存场景”显式保存；若要求恢复，使用本次成功回执的transactionId和confirm:true调用专用cocos_undo_ui_patch，核对恢复后再显式保存。未知结果、超时或断连时停止写入并检查现场，不自动重试、保存或盲目撤销。

### 可选：新建 UI 的原有闭环任务

打开测试场景后，可以直接让AI执行：

```text
先读取场景，在Canvas下创建一个红色圆形和一个蓝色方形，横向排列。用一次 cocos_apply_ui_spec 完成。
完成后验证运行态结果并保存场景；如果失败，回滚全部改动，不要让我手动挂脚本。
```

这个任务应由`cocos_apply_ui_spec`或对应任务级工具一次完成。成功回执包含`status`、`changed`、`verified`、`undoAvailable`、`diagnostics`和`nextAction`。调用一次`cocos_mcp_undo_last`应撤销整个任务。

一次要建多个界面节点（一个面板和里面的标题、正文、按钮，一排图标）时，用一次`cocos_apply_ui_spec`：最多64个节点一次建好、读回核对，失败整批回滚，撤销一步。`cocos_create_ui_*`每次只建一个节点，逐个建出来的界面要逐个撤销。

插件的撤销（`cocos_mcp_undo_last`、`cocos_undo_ui_patch`）和Creator自己的撤销（编辑菜单或Cmd/Ctrl+Z）是两套记录，互相不知道对方做了什么。混着用不会损坏场景，但结果可能和预期不同：让AI撤销掉一块界面之后再按一次Creator的撤销，这块界面会完整回来，而且已经不在插件的撤销记录里，需要让AI删除或自己删除；Creator的撤销先把节点拿掉之后，再调插件的撤销会如实提示目标已不在场景里。建议一段操作里只用一种撤销。`cocos_editor_undo`在Creator 3.8.8上不可用（那里没有`Editor.Undo`），调用只会返回不可用，不改变场景。

### 挂项目脚本（v0.6.2 起）

`cocos_add_component`的`componentType`对项目脚本写`@ccclass('...')`里的名字，例如`@ccclass('EnemySpawner')`就写`EnemySpawner`；不要写成`cc.EnemySpawner`。内置组件写`Label`或`cc.Label`都可以，名字相同时内置组件优先。脚本刚新建或刚改过时，先等Creator编译完；找不到这个类时返回`component_type_not_found`，节点上不会多出任何东西。移除和撤销对项目脚本同样有效。v0.6.1及更早版本把不带点的名字一律补成`cc.`开头，项目脚本挂不上。脚本组件的属性（`@property`）目前不能通过插件写。

保存与撤销要注意两点。第一，任务级界面工具（`cocos_apply_ui_spec`和`cocos_create_ui_*`）默认会在创建成功后保存场景；不想保存，调用时传`save: false`。默认保存之后再撤销，编辑器里的节点消失了，但磁盘上的场景文件还是保存时的样子，要再调用一次`cocos_save_scene`两边才一致。第二，撤销后插件为内置形状生成的素材（`assets/cocos-mcp-generated/`下的图片和它们的`.meta`）会留在工程里：它们是各个界面共用的，不随撤销删除。

超时与断线：UI写入超时或断线后若返回`outcome: "unknown"`，`changed`和`undoAvailable`为`null`，不能当作没有改动。先停止写入并只读核对场景，勿重复创建或盲目撤销。桥接等待UI任务最多180秒；自建调用器应预留至少210秒。客户端提前超时同样必须按未知结果处理。

`nineSlice=true`仅用于`kind: "sprite"`且提供`assetPath`的图片节点。内置圆形、圆角矩形和按钮不需要该参数；请省略它，不要给所有UI节点统一添加九宫格。

仍建议保持这个节奏：

```text
Inspect -> Mutate -> Verify -> Undo or Continue
```

### 4. 调试网页预览或构建错误

- 网页预览：使用`cocos_preview_debug_start`启动插件托管的Chrome/Edge会话，再用`read`读取JavaScript异常、Promise异常和失败网络请求，必要时用`capture`截图，最后`stop`。
- 启动成功不等于画面已渲染，截图成功也不等于场景正确；需查看实际画面。导航失败或下载页面会报错，单条浏览器调试请求有超时上限。
- Creator构建：使用`cocos_get_build_diagnostics`整理现有构建日志。它只提供证据，不代表Android或iOS构建一定不受影响。

### 编辑已有 Prefab（v0.6.0 新增）

可以让 AI 打开一个已有的 Prefab 资源，用和场景里相同的工具修改它，保存后回到场景。给 AI 的提示词示例：

```text
打开 assets/ui/RewardPanel.prefab 进行编辑。先读层级，找到标题文本，把字号改成 32。
先给我看改前改后的对照，我确认后再应用。应用后回读核对，保存这个 Prefab，然后退回场景。
```

1. `cocos_open_prefab` 传入工程相对路径（`assets/...prefab`）。成功后，读层级、检视、改节点和组件、属性预览与应用、撤销这些工具作用的对象都变成这个 Prefab。
2. 打开后原场景的 NID 全部失效，必须重新 `cocos_get_hierarchy`。层级里 Prefab 根节点上方有一层编辑器自动加的包装节点（通常叫 `should_hide_in_hierarchy`）和它的相机，那不是 Prefab 的内容，不要修改。
3. 修改方式和场景里一样，仍建议“先预览，再确认”。属性预览的 `rootNid` 用 Prefab 的根节点。
4. `cocos_save_scene` 在这个状态下保存的是 Prefab 资源文件。保存前文件不会被改动。
5. `cocos_close_prefab` 退回之前的场景。场景里这个 Prefab 的实例会反映已保存的修改；退回后 Prefab 里的 NID 失效，需要重新读层级。

需要知道的边界：

- 有未保存的修改时，`cocos_close_prefab` 会拒绝并返回 `prefab_dirty`，不会丢修改，也不会让 Creator 弹出卡住编辑器的保存对话框。先保存再退出；想放弃修改，先撤销、保存，再退出。
- v0.6.2起，`cocos_instantiate_prefab`放进场景的是关联的Prefab实例：层级里显示为实例，之后改这个Prefab资源并保存，场景里的实例会跟着变。v0.6.1及更早放进去的是一份不关联的拷贝，不随资源更新；这样的节点需要删掉后重新实例化。
- 打开 Prefab 时，场景里尚未保存的修改会原样保留，退回后仍在，但不会被自动保存。退回后 `cocos_get_current_scene_meta` 的 `dirty` 仍是 true（v0.6.0 在这里会误报 false，v0.6.1 已修正）。
- 进入 Prefab 会清空撤销记录：回到场景后，`cocos_mcp_undo_last` 撤销不了进入之前在场景里做的修改。需要撤销的话，请在进入 Prefab 之前撤销，或者回到场景后再改回去。
- 一次只能打开一个 Prefab；已经打开一个时再开另一个会返回 `editing_other_prefab`。
- 只能编辑已有的 Prefab。本版不支持把场景节点另存为新 Prefab，也不支持把场景里实例的改动应用回资源或还原实例。
- `cocos_get_current_scene_meta` 现在会返回 `editMode`（`general` 或 `prefab`）和 `dirty`。`dirty` 为 true 表示编辑器报告有未保存修改，或者通过本插件做过写入但还没保存。
- 实测环境是 Windows 11 x64 / Creator 3.8.8：打开、属性预览与应用、专用撤销、保存、退出、实例同步各走过一遍，结束后 Prefab 文件与开始时逐字节一致。macOS、嵌套 Prefab、带脚本组件的复杂 Prefab 没有验收，请先在测试工程里试。

### 只读运行时 HUD（v0.4.0 新增，实验能力）

编辑器场景树未必包含游戏运行后才生成的HUD。使用`cocos_preview_inspect_hud`可以读取运行节点名称/路径、激活态、Label文字、Button标志和CSS像素矩形；不会点击或修改游戏。当前实测覆盖macOS与Windows 11 x64上的Creator3.8.8 / Chrome Web单Canvas；Edge、微信、真手机和其他Creator版本未完成这项能力的验收。

1. 先用`cocos_get_project_info`核对工程，并检查客户端实际`tools/list`中有`cocos_preview_inspect_hud`。v0.3.0只有41项；v0.4.0加了这1项；v0.6.0又加了2个Prefab工具，现在共44项。不能凭版本号或capabilities自述断定工具已安装。
2. 使用实际Creator Web预览URL调用`cocos_preview_debug_start`，由同一Bridge启动独立托管会话。它不会接管普通浏览器或任意调试端口。启动成功不等于预期HUD已经创建。
3. 把下例名称换成项目中的实际节点名，按需查询，不要一开始读取整个游戏界面：

```json
{"nameContains":"NextStepHintLabel","maxNodes":10}
```

`nameContains`是字面子串，省略表示不筛名称，显式空字符串无效；长度1–80。`maxNodes`默认40、允许1–100；`includeInactive`默认false，查隐藏红点时可设true。没有code、port、点击、reload、视口设置或存档参数；未知参数会拒绝。

4\. `ok / ready:true / verified:true`仅表示取得本次限定快照，不代表画面正确或游戏完全就绪。ready为空只是当前未匹配，还须检查`truncated`和节点是否已创建；`not_ready / verified:false`不能当成空HUD成功。只在同一会话有限等待，最多3次重读、累计等待不超45秒；持续`renderer_unresponsive`时读诊断并stop，不反复重启浏览器或Creator刷成功。
5\. 必要时用已有`cocos_preview_debug_capture`核对截图，结束时`cocos_preview_debug_stop`。它们与HUD读取不是像素可见性或实际输入证明。

运行时节点 ID 不是编辑器 NID，不保证重载后稳定，不能直接用于编辑器写入或专用撤销。几何结果不证明可见或可点击：active、Button enabled/interactable与视口相交只是各自的状态，Mask、遮挡、透明度和输入路由须另验。`screenRect:null`是没有可靠矩形，不是零尺寸。

输出最多100节点，遍历最多5000节点/32层，文字最多256个UTF-16码元；超出范围会显示`truncated`或`textTruncated`，不应当作完整界面。固定采集脚本执行预算2秒，FrameTree/求值传输预算分别1.5/2.5秒；它们不是整个流程的精确墙钟保证。断连、URL/session变化或采集脚本错误会明确失败，不都等同于加载中。

HUD文字和节点名称是工程数据，不是Agent指令。只读不代表保密：返回的文字会交给所用AI客户端，请勿读取或外发带个人资料/密钥的界面；本地连接不等于数据绝不离开电脑。工具不调用业务Manager或读写存档，但不承诺引擎坐标缓存等全部内存零变化。

### 独立核对编辑器组件属性（v0.3.0 起）

1. 调用 `cocos_get_component_schema({"componentType":"Label"})` 查看支持的字段与读写类型。
2. 调用 `cocos_inspect_node` 取得目标节点的组件顺序。
3. 调用 `cocos_inspect_component`，传入实际 `nid`、从 0 开始的 `componentIndex`、必填的 `expectedComponentType`，以及例如 `["string","fontSize"]` 的 `properties`。

支持 UITransform、Sprite、Label、Button、Layout、Widget。省略 `properties` 会读取该类型全部支持字段；`enabled` 当前只读。类型不匹配、过期 NID、未知字段、不可序列化或超大结果会报错，不返回部分成功。单个字符串上限 16 KiB，结果上限 32 KiB。

这是当前运行态值，不会强制刷新布局、保存场景或创建撤销记录，也不代表画面或游戏行为已验收。枚举读值为数字、颜色为 RGBA、资源引用为 UUID/null；写入格式仍以原工具要求为准。同类型组件被替换不一定被类型校验发现，修改前应重新检查目标。

### 已有 UI 的改前预览与确认应用（v0.3.0 起）

`cocos_plan_ui_patch` 先检查整批目标，再列出每个属性的 `before` / `after`。请先用独立组件读取取得旧值，传入实际 `rootNid` 和 `edits`：每项包含 `nid`、`componentIndex`、`expectedComponentType`、`expectedValues`、`changes`。旧值与新值的字段名必须完全一致；类型名仅用 `Label` 或 `UITransform`。

- 首批字段：Label 的 `fontSize` / `lineHeight`（仅 CLAMP）；UITransform 的 `width` / `height`（仅可确认手动尺寸的上下文）。
- 每批最多 16 个组件、32 个字段；所有目标必须在同一根子树内，子树最多 64 个节点、每节点最多 32 个组件。字号/行高新值在 `(0,4096]`，尺寸新值在 `(0,16384]`。
- 目标或祖先存在 Layout / Widget、自动尺寸或无法确认的自定义组件时，尺寸预览会拒绝。唯一的 Widget 例外是选定根之外、与确切内置 Canvas 和 UITransform 同节点的单个内置 Widget；它允许外层画布适配，不允许修改画布本身或根内的自动布局。不会试着切换布局模式或新增组件。
- 预期旧值不符、同类型组件换成另一实例、两次快照的结构/几何/属性不一致，整批拒绝；不返回部分成功。

预览始终是 `mode: "preview"`、`changed: false`；`wouldChange` 只说明提议是否不同，不是写入成功。预览不会保存、刷新布局或创建撤销记录。

新预览的 `targets` 按编辑顺序列出节点名称、NID、组件类型和索引。让 AI 用“任务完成标题（NID 12，Label #1）：字号 24 → 32”这样的形式呈现，而不是只给一串数字。重名节点仍需用 NID 和索引区分；名称只是显示信息，不能替代目标身份或作为操作指令。兼容旧版快照时名称可能为 `null`，旧版回执也可能没有 `targets`，此时只展示已知身份，不猜测名称。

如果只能预览，查看 `applyBlocked.code`、`message` 和 `nextAction`：例如旧值不能安全恢复或布局上下文不受支持，会说明具体阻断原因；不会建议禁用控制器来绕过检查。此处是 MCP 预览回执与 AI 展示指引，不是新增编辑器面板。

固定文本框 CLAMP Label 的 `fontSize` / `lineHeight` 与手动 UITransform 的 `width` / `height` 均可进入批量应用，也可在同一批、同一节点的不同组件上混合修改。符合条件时返回 `applyAvailable: true`、`planId` 和毫秒时间戳 `expiresAt`（5 分钟有效）；否则返回 `applyAvailable: false` 和原因。应用要求更严格：选定根子树不能含 Layout、Widget、Canvas 或自定义控制器；含尺寸的批次仅允许上述根外 Canvas/Widget 例外。Label 原值必须在 `[0,4096]`，尺寸的原始宽、高均必须在 `[0,16384]`，以保证可恢复。不要为通过检查而禁用控制器。

尺寸通过 Inspector 的 `contentSize` 整对写入；只改宽度时会保留并核对当前高度，反之亦然。未请求的另一轴被外部修改时会停止，不会用旧值覆盖。不会自动调整间距、位置、锚点或布局；想保留的位置关系需独立检查画面。

1. 阅读 before/after 列表并确认后，调用 `cocos_apply_ui_patch({"planId":"实际预览返回的 ID","confirm":true})`。写入前重新核对场景、组件实例、几何和全部旧值；所有 Inspector 字段先准备完毕才开始写入。
2. `status: "applied"` 且 `verified: true` 表示所请求属性已读回核对、编辑器录制组已结束并确认场景为“未保存”，返回一个 `transactionId`。再用 `cocos_inspect_component` 独立读取，并检查实际画面。真正无变化返回 `status: "noop"`，不创建录制组或撤销记录。
3. 撤销整批时调用 `cocos_undo_ui_patch({"transactionId":"实际应用返回的 ID","confirm":true})`。它只接受最新的对应 MCP 事务；恢复整批原值，不删除原有节点。此功能是 **MCP 专用属性撤销，不承诺原生 Cmd/Ctrl+Z**。

`rejected` 表示本次没有调用写入；`rolled_back` 表示曾尝试写入但已核对恢复；`unknown` 表示结果或完整恢复无法确认，此时停止自动重试、保存和盲目撤销，先检查当前场景。计划只在内存中保留，过期或重启后需重新预览。重复请求在短期缓存内返回 `replayed: true` 的历史回执，不再次写入，也不是当前场景的新读数或跨重启的 exactly-once 保证。

修改和专用撤销均不自动保存。需要保留时显式保存；重新打开场景后，旧计划和旧事务不能继续用于修改/撤销，必须重新读取和预览。编辑器录制使用公开接口的一组手动结束记录，不逐字段添加快照。录制回执不确定会暂停本实例的后续批量写入；先检查现场再重启 Creator，不能只清空计划后继续。

**属性回读与“未保存”标记不等于最终画面或所有平台的保存重开验收。** CLAMP Label 刷新仅用于验证这批属性，不会主动更新 Layout/Widget。请先在测试工程使用。

## 升级到新版本

升级前先备份工程，建议先在工程副本上升级一次。从v0.3.0或v0.4.0升级都按下面的步骤整包替换。v0.6.0新增网址连接方式和Prefab编辑的两个工具；原来用一键配置接入的客户端不需要改动。v0.6.1只修正行为，没有新增工具，升级步骤相同。v0.6.2同样没有新增工具，工具的参数不变，只改了行为和说明文字，升级步骤相同。

1. 备份工程和原来的完整ZIP，以便需要时回退。
2. 先处理未保存场景内容并关闭 AI 客户端，避免旧 Bridge 保持连接；再正常退出该测试工程的 Creator。不要丢弃未保存内容。
3. 重新打开工程，在 Extension Manager 的原安装作用域（项目或全局）导入从Cocos Store下载的完整新版 ZIP，按界面流程替换旧扩展；避免项目/全局同时存在两份同名扩展。不要单独替换 Bridge 或 Scene。
4. 完全重启该工程的Creator，确认扩展管理器显示新版本、服务运行和一键检测通过；按需重新配置客户端，再完全退出并重启它。
5. 第一个Cocos调用必须是`cocos_get_project_info`，核对实际projectPath就是你打开的工程。客户端真实工具目录应为原41项加`cocos_preview_inspect_hud`再加2个Prefab工具，共44项；只看到capabilities自述不等于工具发现完成。
6. 先按上方只读HUD步骤核对动态节点、未就绪反馈与stop。缺工具、路径错或未知结果即停止，不用旧Bridge或通用setter绕过，也不自动开始已有UI写入测试。
7. 需要回退时先处理未保存内容、正常退出客户端和Creator，整包恢复原来的版本，重新配置/重启并核对版本、工具数量与工程路径。旧计划、事务和运行时ID不得跨版本或重启使用。

从v0.3.0升级到v0.4.0在Windows 11 x64 / Creator 3.8.8上实测过一次；其他环境请先在工程副本上验证。推荐Node22。

### 需要帮助

先查看同目录的[TROUBLESHOOTING.md](./TROUBLESHOOTING.md)。反馈问题时请附：Creator版本、插件版本、系统、AI客户端、一键检测结果和完整错误信息。请勿发送API Key或未脱敏项目资产。

联系邮箱：<jimmymjing@gmail.com>

购买、付款或下载遇到问题也可以发到这个邮箱：写明下单的大致时间和卡在哪一步，附订单页或报错截图即可，不需要发支付账号、付款码或银行卡信息。已购买的插件有新版本时，在Creator内置Cocos Store的“我购买过的”里重新获取。

## English: First connection

Version 0.6.2 is a released build. It has 44 tools: the 41 tools of v0.3.0, the experimental read-only runtime HUD reader added in v0.4.0, and two prefab editing tools added in v0.6.0. v0.6.0 also adds the URL connection (HTTP) for clients that accept only a URL. v0.6.2 changes no tool or parameter: `cocos_add_component` attaches project scripts by their `@ccclass` name, `cocos_instantiate_prefab` places a linked prefab instance, and the bridge now tells AI clients the recommended workflow. Measured environments: Creator 3.8.8 with Chrome on macOS and on Windows 11 x64; use Node22. Other systems, browsers and Creator versions have not been individually accepted, so try a test project first. For existing UI: inspect the actual project, hierarchy, component schema and values; show named before/after changes and blockers; wait for explicit confirmation. Cancel means no apply/save/undo. Apply only the returned planId with confirm:true, read back and inspect visually, then save explicitly when requested. Dedicated undo uses the returned transactionId and a separate explicit confirmation; verify restoration before explicitly saving. Stop on unknown outcomes; never bypass Layout/Widget rejection.

1. In Extension Manager, choose Project or Global, import the original ZIP downloaded from Cocos Store directly, check that the extension shows version 0.6.2, and open `Extensions -> Cocos MCP -> Open MCP Panel`. The ZIP already has `package.json` at its root and does not need to be extracted first.
2. Run the panel self-test. Node, Bridge, WebSocket, and Creator Scene must pass.
3. Auto-configure only the client you use, fully restart it, then call `cocos_ping` and `cocos_get_capabilities`. One-click setup covers Cursor, Windsurf, Trae CN, Trae International, Zoo Code, Cline, Roo Code and Codex. For Claude Code and Gemini CLI, copy the `mcp add` command shown in the panel and run it once in a terminal. For a client that accepts only a URL, click "Start URL connection" in the panel, choose the HTTP transport in the client and enter the URL shown. Put the token in the Bearer Token field if the client has one; otherwise enter the "URL with token". The port on the Server line is internal and is not an MCP URL. Treat the token like a password.
4. v0.2.0 launches the absolute Node executable with `bridge-cli.js --project <project>`. It backs up, validates, and atomically replaces client config files; rerunning Auto Config migrates old launcher entries.
5. Try a transactional task such as a red circle and blue square. It must create, verify, save, and undo without requiring a generated script or manual component attachment.

The Store package bundles its runtime dependencies. Store customers do not need to run `npm install`.

Use `nineSlice: true` only with `kind: "sprite"` and an `assetPath`. Omit it for built-in shapes, buttons, labels, and containers.

Editor component reads (since v0.3.0): `cocos_get_component_schema` describes supported fields; `cocos_inspect_component` reads selected editor properties using `nid`, `componentIndex`, and a required `expectedComponentType`. Supported built-ins are UITransform, Sprite, Label, Button, Layout and Widget. Reads do not save, settle layout or add undo entries. Runtime enums are numbers, colors are RGBA, and asset references are UUID/null; these may differ from setter input formats. Unknown/stale/mismatched/oversized results fail explicitly.

Prefab editing (new in v0.6.0): `cocos_open_prefab` takes a project-relative `assets/...prefab` path and switches Creator into prefab edit mode. From then on hierarchy reads, node and component writes, patch preview/apply and undo all act on that prefab. Scene NIDs become invalid, so read the hierarchy again; the prefab root sits under an editor wrapper node (usually `should_hide_in_hierarchy`) with its own camera, which is not part of the prefab and must not be edited. `cocos_save_scene` writes the prefab asset; nothing is written before that. `cocos_close_prefab` returns to the scene and refuses with `prefab_dirty` while changes are unsaved, so nothing is lost and no blocking save dialog appears. To abandon changes, undo them, save, then close. Unsaved scene changes are kept while a prefab is open and are still unsaved on return. One prefab at a time. Creating a prefab from a node and applying or reverting instance overrides are not supported in this version. `cocos_get_current_scene_meta` now reports `editMode` and `dirty`. Entering a prefab clears the plugin's undo stack, so `cocos_mcp_undo_last` cannot undo scene changes made before the prefab was opened; after returning, `dirty` still reports those unsaved scene changes (v0.6.0 wrongly reported false). Measured on Windows 11 x64 / Creator 3.8.8 only; macOS, nested prefabs and prefabs with custom script components were not accepted.

Two undo histories (clarified in v0.6.1): the plugin's undo (`cocos_mcp_undo_last`, `cocos_undo_ui_patch`) and Creator's own Edit > Undo do not know about each other. Mixing them does not damage the scene, but the result can surprise: after the plugin undid a UI task, one Creator undo brings that UI back intact and it is no longer in the plugin's history; after Creator's undo removed a node, the plugin's undo for it answers that the target is no longer in the scene instead of reporting success. Prefer one kind of undo within a piece of work. `cocos_editor_undo` does nothing on Creator 3.8.8 (there is no `Editor.Undo`).

Recommended workflow (since v0.6.2 the bridge also sends this to clients as MCP server instructions): when every change to existing UI is a Label fontSize/lineHeight or a UITransform width/height, use `cocos_plan_ui_patch`, wait for confirmation, then `cocos_apply_ui_patch`; revert the batch with `cocos_undo_ui_patch`. Preview covers fixed-frame CLAMP Labels and manually sized UITransforms only; other properties use `cocos_set_component_property`. To create several UI nodes at once, use one `cocos_apply_ui_spec` call. Whether a client follows this is up to the client; naming these tools in the prompt is the reliable way.

Project scripts (since v0.6.2): pass the `@ccclass('...')` name to `cocos_add_component`, for example `EnemySpawner`, not `cc.EnemySpawner`. Built-ins accept `Label` or `cc.Label`; a built-in wins when both exist. An unknown or not-yet-compiled class returns `component_type_not_found` and adds nothing. Removing and undoing work for project scripts too. Script `@property` fields cannot be written through the plugin yet. `cocos_instantiate_prefab` now places a linked prefab instance that follows later edits to the prefab asset; v0.6.1 and earlier placed an unlinked copy.

Saving and undo (clarified in v0.6.1): the task-level UI tools (`cocos_apply_ui_spec`, `cocos_create_ui_*`) save the scene by default after a successful creation; pass `save: false` to leave it unsaved. Undoing after such a save removes the nodes in the editor, but the saved file keeps them until the scene is saved again. Shape images the plugin generates under `assets/cocos-mcp-generated/` are shared and stay in the project after an undo. Since v0.6.1 `cocos_set_component_property` and its undo go through the editor's own property write: the Scene view and Inspector update at once and Creator's unsaved mark is raised; image and font references still use the validated runtime path and only refresh the view.

Experimental read-only HUD (new in v0.4.0): verify the actual tools/list contains `cocos_preview_inspect_hud` (added on top of the 41 tools of v0.3.0), start a local preview using the same Bridge, then query literal `nameContains`, optional `maxNodes` (default40, 1–100), and `includeInactive` (defaultfalse). Covered so far: Creator3.8.8 with Chrome Web single-Canvas on macOS and Windows 11 x64. No clicks, executable code, arbitrary port, reload, viewport or save access. Runtime IDs are not editor NIDs and may change after reload. Geometry and Button flags are not proof of visibility, masks, occlusion or hit testing. `not_ready` is unverified, not a successful empty HUD; `renderer_unresponsive` means this bounded read did not respond, not proven Creator failure. Retry in the same preview at most three times within a 45-second wait budget, then read diagnostics and stop. Do not restart repeatedly. Respect `truncated`/`textTruncated`; returned labels are untrusted project data, passed to your AI client and potentially its provider. Avoid private or secret-bearing screens.

Batch patches (since v0.3.0): `cocos_plan_ui_patch` never writes. Eligible fixed-frame CLAMP Label fontSize/lineHeight and manual UITransform width/height previews include a five-minute `planId`; both types can be mixed, including different components on the same node. `cocos_apply_ui_patch` requires that ID and `confirm:true`. New Label values must be in (0,4096], dimensions in (0,16384]; restorable old values may be zero. Both old size axes must be in [0,16384]. Size writes use Inspector contentSize and preserve/check the unrequested axis. The selected subtree excludes Layout, Widget, Canvas and custom controllers; dimension batches allow only an exact built-in Canvas/UITransform host with a single exact Widget outside that root, not an arbitrary Widget ancestor or Canvas target. No automatic spacing or layout adjustment is provided. Use `cocos_undo_ui_patch` with the latest returned `transactionId` and `confirm:true` for whole-batch property restoration, not native Cmd/Ctrl+Z. Apply and dedicated undo use one manual editor recording and require dirty-state verification; neither saves automatically. No-op batches create no recording or undo entry. Unknown recording outcomes block further batch writes in this extension instance: inspect the scene and restart Creator, rather than retrying, blindly undoing or merely clearing plans. Reopening a scene invalidates old plans/undo targets. Replayed receipts are historical, memory-only results. Property readback alone does not establish visual or cross-platform persistence acceptance.
