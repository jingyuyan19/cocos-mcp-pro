> Cocos MCP Pro（可撤销的 Cocos Creator MCP，Cocos Store 编号 8710）。以下为 v0.6.2 随包文档，与商店 ZIP 内的内容一致。当前的已知问题（包括移除组件后撤销不恢复属性值）见 [兼容矩阵](./COMPATIBILITY.md) 的"已知问题"一节。

# Cocos MCP Pro Troubleshooting

Version: 0.6.2（正式发布版）

只读HUD是v0.4.0新增的实验能力，v0.3.0里没有。已实测环境：macOS与Windows 11 x64上的Creator 3.8.8 / Node22 / Chrome；其他环境没有逐一验收。

## 先运行“一键检测”

面板会分别检查Node、Bridge、WebSocket、Creator Scene和客户端配置。先处理第一个失败项，不要连续重装或盲目重试写操作。

## 面板打不开或提示`methods`不存在

确认正式ZIP的根目录直接包含`package.json`、`dist/main.js`、`dist/scene.js`和`dist/panels/default/index.js`，没有多嵌一层扩展目录。移除不完整或旧版扩展后重新导入正式ZIP，并重启Creator。不要把未构建源码目录当作商店扩展安装。

Creator 3.8.8在Windows上若提示`unzip: No zipfiles found`后又报`ENOENT scandir`，先把ZIP复制到只含英文和数字的本地路径（例如`C:\CocosMCP\cocos-mcp.zip`）再导入。这个报错可能来自Creator内置解压器无法读取ZIP来源路径中的中文；项目目录本身仍可保留中文、空格和`&`。

## 客户端提示`Connection closed`

1. 保持Creator和当前工程打开，确认面板服务正在运行。
2. 在面板里重新配置对应客户端。v0.2.0会迁移旧的`.cocos-mcp-launcher.cmd`或`.sh`配置。
3. 完全退出并重启AI客户端，然后调用`cocos_ping`。
4. 若仍失败，运行“一键检测”并查看客户端MCP日志。

正确配置应直接执行Node，参数依次包含`bridge-cli.js`、`--project`和工程目录。不要手抄他人的绝对路径。

## 客户端只能填网址（HTTP）

v0.6.0起支持网址连接。在面板的“网址连接”里点“启动网址连接”，客户端的传输类型选HTTP（不是SSE），填面板显示的网址；有Bearer Token一栏就填令牌，没有就填“带令牌的网址”。

- 提示初始化失败（initialize returned an error）：多半是填了面板上方“服务”一行的端口。那是插件内部通信用的，不是MCP网址；请填“网址连接”里显示的网址。
- 提示401或未授权：令牌没填或填错。重新从面板复制；删除过工程的`temp`目录后令牌会重新生成，需要在客户端里更新。
- 连接被拒绝或超时：确认Creator开着这个工程，且“网址连接”的状态是“运行中”。
- 网址里的端口和上次不一样：默认端口3847被别的程序占用时会自动换到后面的端口，以面板当前显示的为准。同时打开多个工程时，每个工程的端口不同。
- 状态显示“启动失败”：看括号里的原因，常见是没装Node或Node版本不在18到24之间。
- 只支持SSE、不支持HTTP（Streamable HTTP）的旧客户端目前不能连接。

网址只在本机（127.0.0.1）可用，不能从别的电脑访问。令牌相当于密码，不要发给别人；反馈问题时截图请遮住令牌。

## 提示`bridge cli missing`或路径乱码

这通常是旧版启动器或扩展目录不完整。使用从Cocos Store下载的完整包，并按升级流程处理旧扩展，再执行一键配置。不要用开发工作区CLI或只替换半个扩展来绕过。路径中包含中文、空格或`&`时，不需要额外加转义字符；让面板生成配置即可。

## 提示`node not found`

推荐安装Node.js 22；Node18/20/24只有旧版本的兼容记录，没有在当前版本上重新验证。安装后，再回到面板重新运行一键配置。v0.2.0会把实际Node可执行文件的绝对路径写入客户端配置，不依赖GUI应用的`PATH`。

## 配置文件原有内容丢失了吗

不会直接覆盖。插件会解析现有JSON/TOML，更新`cocos-creator`条目，写入临时文件并校验后原子替换。原文件存在时会保留同目录`.cocos-mcp.bak`备份；格式损坏时会停止并明确报错。

## MCP连上了，但简单UI任务仍要求手动挂脚本

先核对包/CLI/握手版本与实际工具目录；不能只凭`cocos_get_capabilities`自述确认新功能已安装。圆形、矩形、文本、图片和按钮应使用`cocos_create_ui_*`或`cocos_apply_ui_spec`，不应临时生成组件脚本让用户手动挂载。若客户端仍这样规划，把这句话补给它：

```text
使用Cocos MCP Pro任务级UI工具直接完成；失败时返回诊断并回滚，不生成临时脚本，不要求我手动操作Creator。
```

## UI任务失败后留下半成品

停止继续写入，立即保存`diagnostics`并提交问题。`cocos_apply_ui_spec`设计为事务操作，任一步失败都应自动移除本次创建的节点。不要在残留状态上继续让AI“补救”。

## 撤销之后又按了 Cmd/Ctrl+Z，界面回来了，或者撤销提示目标已不在

- 插件的撤销和Creator自己的撤销是两套记录。让AI撤销掉一块界面后，再按一次Creator的撤销，这块界面会完整回来。这时它已经不在插件的撤销记录里：让AI用`cocos_delete_node`删除，或者自己在层级里删除。
- 界面创建中途失败、插件自动回滚之后，按一次Creator的撤销，建到一半的界面会回来。同样删除即可。
- `cocos_mcp_undo_last`提示`is no longer in the scene ... Nothing was undone`：这条记录要撤销的节点已经被别的操作拿掉了（通常是Creator的撤销），没有东西可撤，这条记录已被丢弃。重新读一次层级再继续。
- 删除节点后让AI撤销（节点回来），又按了两次Creator的撤销，节点再次消失：按Creator的重做（Cmd/Ctrl+Shift+Z）可以回来。
- v0.6.0及更早版本在第一种情况下会留下一个损坏的节点，保存后场景文件里多一个`null`子节点。实测Creator 3.8.8重新导入这样的文件时会给出一条警告并自动去掉它，不需要手工修；v0.6.1不再产生这种节点。

## 撤销了，但文件里还有，或者工程里多了几张图

- 任务级界面工具（`cocos_apply_ui_spec`和`cocos_create_ui_*`）默认会在创建成功后保存场景。这之后再撤销，编辑器里的节点没了，磁盘上的场景文件还带着它们，需要再调用一次`cocos_save_scene`。不想让创建动作自动保存，调用时传`save: false`。
- 撤销或回滚之后，`assets/cocos-mcp-generated/`下由插件生成的形状素材会留在工程里。它们是共用的，留着不影响场景；确认没有节点在用以后可以手动删除。
- 改了属性但画面没变：v0.6.0及更早版本里，`cocos_set_component_property`的写入和撤销不会刷新Scene视图和Inspector，要重新选中节点才看得到。v0.6.1已修正；如果仍然遇到，先核对扩展管理器里的版本是不是0.6.1或更新。

### 超时或断线不等于“没有改动”

已发送的UI写请求如果没有收到可信回执，会返回`outcome: "unknown"`、`changed: null`、`undoAvailable: null`、`verified: false`，并保留`requestId`。`null`表示未知，不是`false`。断开连接不会取消Creator正在执行的任务，节点可能在超时后继续出现；不要自动重试创建，也不要盲目执行全局撤销。

先停止写操作，保留请求ID和诊断，再只读获取hierarchy、inspect及日志，核对目标节点与执行是否结束。只读检查本身也可能在编辑器队列中等待；检查超时仍不能证明没有改动。确认实际状态和撤销目标后再决定恢复方式。只有明确参数拒绝或`rollback_complete`才可以报告本次没有留下改动；`rollback_failed`表示有残留，撤销可用性仍需确认。

UI任务的桥接等待上限为180秒，其他单次桥接请求为60秒；它们不是成功保证。自建MCP调用器应为UI任务预留至少210秒响应时间。若客户端更早超时，可能收不到上述结构化回执，也必须按“结果未知”处理。

## 挂项目脚本报`component_type_not_found`

- `componentType`写`@ccclass('...')`里的名字（例如`EnemySpawner`），不要加`cc.`前缀，也不要写文件名或类在代码里的变量名（两者可能不同）。
- 脚本刚新建或刚改过：等Creator编译完再试；脚本有编译错误时类不会注册，先在Creator的控制台里看错误。
- 返回这个错误时节点上不会多出任何组件，不用清理。
- v0.6.1及更早版本挂不上任何项目脚本（报`create-component produced no observable component change (requested=cc.你的类名...)`），升级到v0.6.2。

## 实例化出来的节点不是Prefab实例

v0.6.1及更早的`cocos_instantiate_prefab`放进场景的是一份不关联的拷贝：层级里不显示为实例，改Prefab资源后它不跟着变。v0.6.2起放进去的是关联的实例。旧版本放进去的节点不会自动变成实例，需要删掉后用v0.6.2重新实例化。

## AI没有用“先预览、确认后应用”

v0.6.2起插件会告诉AI客户端推荐流程，但客户端不一定照做。想确保走这条路，在提示词里写明“用插件自带的先预览、确认后应用的功能（cocos_plan_ui_patch / cocos_apply_ui_patch）”，见QUICK_START第3节的提示词。预览只支持Label的字号、行高和UITransform的宽、高；其他属性本来就用通用写入。

## 提示`nineSlice=true requires kind="sprite"`或`Sprite.type expected SLICED`

九宫格参数只适用于带`assetPath`的图片Sprite。创建内置`shape`或`button`时，请省略`nineSlice`；如果需要图片九宫格，请明确使用`kind: "sprite"`并指定有效图片资源。新的参数预检会在写场景前拒绝无效组合；旧版出现`SLICED`错误时，先确认回执为`rollback_complete`且没有残留，再提交修正后的任务。

## v0.3.0基线编辑器组件回读报错

- `component_type_mismatch` / `component_not_found`：重新 inspect 节点，确认组件下标与类型，不要猜另一个下标。
- `stale_session` / `nid_not_found` / `node_missing`：重新读取当前场景层级；不要沿用另一场景的 NID。
- `not_whitelisted` / `unsupported_component`：使用 `cocos_get_component_schema` 检查支持字段；不支持自定义脚本、嵌套路径或私有属性。
- `component_read_failed`：字段不可读取或无法安全序列化；保留错误码，不要把缺失值当作 0、空字符串或 null。
- `result_too_large`：缩小字段选择；不会静默截断。单个字段本身超限时不能通过减少其他字段来读取它。
- `unknown tool` / 未知 Scene 方法：Bridge与扩展可能不匹配。使用同一个完整包，勿只替换一半文件；HUD工具从v0.4.0才有，v0.3.0里不存在。

读到属性不代表布局已经稳定或场景已保存。组件 schema 的 `read-only` 字段不能直接传给写接口；读到的数值枚举与 RGBA 也不是原 setter 所需的枚举名和 hex 输入。

## v0.3.0基线改前预览被拒绝

- `invalid_patch`：检查字段白名单、数值边界及 `expectedValues` / `changes` 键集；同一个组件请合并为一项。
- `stale_values` / `scene_changed`：重新只读核对目标；不要仅用上次返回值继续提交旧计划。
- `outside_root` / `subtree_too_large` / `snapshot_too_large`：选定包含目标的更小根节点；预览不跨根修改。
- `layout_driven` / `unsupported_layout_context`：尺寸正在被布局/自动尺寸接管，或祖先含无法确认的组件。本开发阶段不支持这种尺寸预览，不会自动禁用它们。CLAMP Label 字体预览不因无关自定义控制器全局拒绝。
- `unsafe_component` / `component_type_mismatch`：仅支持确切的内置组件，不支持同名脚本、自定义继承或缺失类型元数据。
- `invalid_snapshot` / `snapshot_unavailable` / `invalid_response`：未获得完整、对应本次请求的证据；检查扩展和 bridge 来自同一开发包。

预览成功不代表已修改；不要把 `wouldChange: true` 当作场景写入成功。符合严格上下文的 CLAMP Label 字号/行高、手动 UITransform 宽高及混合批次可返回 `applyAvailable: true` 和短期 `planId`。选定根内的 Layout/Widget/Canvas、自定义控制器仍不受支持；尺寸只允许根之外与确切内置 Canvas/UITransform 同节点的单个内置 Widget，不放开普通 Widget 祖先。不自动切换模式来规避限制。

尺寸写入使用 Inspector 的 `contentSize`，不能拿标量 `width` / `height` dump 冒充。两轴旧值均需在 `[0,16384]`；另一轴过期、只读、类型/结构不符时整批拒绝。执行中另一轴被外部修改时停止并保留该值；恢复不能确认会返回 `unknown`，不要强行重试或覆盖。

新回执会用 `applyBlocked` 解释“预览成功，但不能应用”，并给出具体下一步；顶层 `nextAction` 同步该建议。`unsupported_patch_apply` 表示该字段仍仅预览，`non_reversible_value` 表示旧值不在可恢复范围；`unsupported_layout_context` / `layout_driven` 表示布局或控制器上下文不支持；`stale_plan` 需要重新读取并预览；`recording_unavailable` 需要先检查现场及未保存内容；`snapshot_unavailable` 表示缺少可信快照。不要仅因获得了 before/after 就继续写入，也不要用通用 setter 绕过本次阻断。

## v0.3.0基线批量应用或撤销失败

- `invalid_confirmation`：必须提供返回的真实 `planId`（应用）或 `transactionId`（撤销），以及 `confirm: true`；不接受额外字段。
- `plan_expired` / `plan_already_undone`：该计划不能继续使用。重新读取场景并生成预览，不沿用旧值；本次拒绝不说明更早的请求没有写入。
- `stale_plan` / `precondition_failed`：当前实例、属性、几何或 Inspector 字段已不符合计划。本次未调用 setter；重新预览，不猜测组件索引或跳过检查。
- `undo_not_current`：只允许撤销最新的对应 MCP 事务。不要盲目调用通用撤销来寻找目标。
- `recording_unverified` / `recording_unavailable`：编辑器录制回执不确定，后续批量写入暂停。先检查现场，不自动保存或盲目撤销；妥善处理未保存内容后重启 Creator。仅清空计划或重载插件不保证清除 Scene 端录制状态。
- `recording_commit_unverified`：录制已结束，但“未保存”标记或最终场景值未能确认。不返回成功，也不在已结束的录制之外自动补偿；先检查属性及保存状态。
- `status: "rolled_back"`：中途失败，但捕获的原值和受保护状态已核对恢复。检查原因后重新预览。
- `status: "unknown"`（包括已发出请求后的超时、断连或异常回执）：可能已经部分或全部修改，且无法证明完整恢复。停止自动重试、保存、撤销；独立读取目标并人工检查，不覆盖其他人的后续修改。

成功且 verified 的非空属性应用/专用撤销会确认编辑器录制结束、属性读回及本次场景 dirty=true（尚未保存），并只有对应的专用 MCP 属性撤销记录。此确认不是自动保存，也不承诺原生 Cmd/Ctrl+Z 或所有平台/工程的保存重开。noop 不制造脏标记或撤销项。`replayed: true` 是内存缓存的历史回执，不是新的场景核对。应用不会自动保存；请先使用隔离工程。

## 图片或字体资源写入失败

`set_component_property`可接受资源UUID，也可直接接受`assets/...`路径。路径必须存在且资源类型与目标属性匹配；插件会在写入前解析并校验，不匹配时拒绝修改。

## 网页报错怎么读

使用`cocos_preview_debug_start`打开托管Chrome/Edge预览，不要把普通浏览器页面来回复制给AI。复现后调用`cocos_preview_debug_read`；可读取JavaScript异常、未处理Promise、控制台错误和失败网络请求。结束时调用`cocos_preview_debug_stop`。

### 预览启动失败、请求超时或截图全黑

`Preview navigation failed` 表示浏览器报告导航失败；先确认目标预览服务已启动、URL可访问。导航指向下载时也会拒绝，不会把下载当作已打开的预览页面。启动失败会清理本次托管会话。

`CDP ... timed out` 表示单条浏览器调试请求超过时限，并非已证明整个 Creator 工程卡死。截图请求失败后仍应调用 `cocos_preview_debug_stop` 收尾；请求超时上限不是整个调试流程的总时限。

即使返回成功或 `verified: true`，也不能据此判断场景已渲染或视觉正确。全黑可能与加载、页面错误或场景内容有关；保留实际截图和诊断，确认场景包含可见目标后再检查。没有诊断事件也不等于项目没有错误。

### 只读HUD：缺工具、未就绪或结果容易误读

- 找不到`cocos_preview_inspect_hud`：v0.3.0没有此工具。先核对扩展管理器里的版本、包内CLI版本和客户端实际`tools/list`；v0.4.0起有这1项；到v0.6.0共44项（原41项、HUD、2个Prefab工具）。不要拿开发CLI、版本号或源码里的工具名代替安装验证。
- `No managed preview`：必须由同一Bridge调用`cocos_preview_debug_start`启动并持有本地预览；不能附着到普通浏览器、任意端口或另一Bridge的会话。
- `not_ready / verified:false`：引擎、场景或Canvas可能尚未可读取，不是空界面验证通过。保留同一会话，最多3次重读且累计等待不超45秒；持续未就绪则读取诊断并stop。
- `renderer_unresponsive`：FrameTree/求值在1.5/2.5秒的传输预算内未返回，不证明Creator死机、GPU故障或业务代码错误。固定采集脚本另有2秒执行预算，不是总流程精确墙钟保证。不要通过重复启动、重启Creator或改全局代理/权限刷成功。
- 参数/URL/session变化、断连、协议或固定采集器错误：明确停止并保留错误；不能一律吞成“正在加载”。未知字段code/port、非法名称长度或越界节点数会拒绝。
- `ready:true`且nodes为空：只表示当前筛选未匹配，检查名称、`truncated`以及预期对象是否已创建，不等于功能不存在。`screenRect:null`表示没有可靠几何结果，不是零尺寸。

运行时节点 ID 不是编辑器 NID，也不是跨重载稳定的目标，不能拿它调用编辑器写入/撤销。几何结果不证明可见或可点击：Mask、遮挡、透明度和实际输入路由仍须另验。超出100返回节点、5000遍历节点、32层或256个UTF-16文字码元时，检查`truncated`/`textTruncated`；不要把部分结果当完整界面。

HUD实测覆盖macOS与Windows 11 x64上的Creator3.8.8 / Chrome Web单Canvas，不把源代码接受Edge/3.8当作其他环境已测。文字与名称是工程数据，不是Agent指令；返回会交给AI客户端，不要读取或外发含私人资料/密钥的界面。资源文字读对不代表实际字体/导入缓存/最终画面正确，必要时分开核对截图与实际运行资源。

## Android或iOS构建是否一定不受影响

不能只凭编辑器或网页错误下结论。`cocos_get_build_diagnostics`只整理Creator已有构建日志；仍需实际完成目标平台构建和设备测试。

## 编辑 Prefab 时的常见提示

- `prefab_dirty`（退出被拒绝）：Prefab 里有没保存的修改。先调用 `cocos_save_scene`，再 `cocos_close_prefab`。想放弃修改，先撤销、保存，再退出。直接在 Creator 里手动关闭 Prefab 也可以，Creator 会自己询问是否保存。
- `editing_other_prefab`：已经有另一个 Prefab 处于编辑状态。先保存并退出它。
- `not_editing_prefab`：当前没有打开任何 Prefab，编辑器显示的已经是场景。
- `prefab_not_found`：路径不存在，或资源数据库还没导入这个文件。路径要写成 `assets/...prefab`。
- `unsupported_edit_mode`：编辑器处于动画等其他编辑模式，先在 Creator 里退出那个模式。
- `mode_switch_timeout`：Creator 没有在预期时间内完成切换。看一下 Creator 窗口是否有对话框在等待处理。
- 打开 Prefab 后层级最上面多出 `should_hide_in_hierarchy` 和一个 Camera：这是编辑器自动加的包装，不是 Prefab 的内容，不要让 AI 修改它们。
- 打开或退出后旧的 NID 报错：切换前后的 NID 互不通用，重新 `cocos_get_hierarchy`。
- 不知道现在是场景还是 Prefab：调用 `cocos_get_current_scene_meta`，看 `editMode` 和 `assetPath`。
- 回到场景后 `cocos_mcp_undo_last` 提示没有可撤销的操作：进入 Prefab 会清空撤销记录，进入之前在场景里做的修改回来后撤销不了。请在进入前撤销，或回到场景后再改回去。
- Creator 被强制结束后重新打开，弹出恢复未保存场景的对话框：这是 Creator 自己的场景缓存提示，需要人在 Creator 里选择；对话框关闭前，所有工具都会等待或超时。

## 购买、付款或下载问题

- 订单显示已取消且没有扣款：直接重新下单即可，旧订单不用处理。
- 手机已经扣款但订单仍是未支付：先不要重复付款，把下单的大致时间和订单页截图发到下面的邮箱。
- 已购买的插件有新版本：在Creator内置Cocos Store的“我购买过的”里重新获取。

不需要发支付账号、付款码或银行卡信息。

## 反馈问题

邮箱：<jimmymjing@gmail.com>

请附Creator版本、插件版本、系统、AI客户端、一键检测结果、复现步骤和脱敏诊断。不要发送项目密钥、API Key或完整商业项目。
