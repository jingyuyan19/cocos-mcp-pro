# 兼容矩阵

Cocos MCP Pro（可撤销的 Cocos Creator MCP，Cocos Store 编号 8710）v0.6.2。

读法：**已实测**是有记录的真实运行；**内置适配**是插件知道配置文件位置和格式，但没有在该客户端上跑过完整接入；**未实测**就是没测，**不支持**是文档明确写了做不到。没有逐一验收的环境，请先在测试工程里试。

## Creator、系统、Node

| 项目 | 状态 | 说明 |
| --- | --- | --- |
| Cocos Creator 3.8.8 | 已实测 | 所有实测都在 3.8.8 上做，v0.6.2 也是。 |
| Cocos Creator 其他版本（含其他 3.8.x） | 未实测 | 随包文档写的是"没有逐一验收"。小版本的编辑器接口可能有差异，报告时请带完整版本号。 |
| Windows 11 x64 | 已实测 | v0.6.2 商店包：32 项真实 Creator 场景检查全部通过（见下方"功能"）；网址连接、Prefab 编辑、只读运行时 HUD、Chrome 预览诊断；v0.3.0 → v0.4.0 的升级流程也在此环境走过一次。 |
| macOS | 部分已实测 | 基础工具、事务 UI、预览与构建诊断、只读运行时 HUD 有验收记录（较早版本时）。v0.6.x 的网址连接、Prefab 编辑、挂项目脚本、关联实例**没有**在 macOS 上测。 |
| Linux | 未实测 | 没有任何验收记录。 |
| Node.js | 推荐 22；面板接受 18–24 | v0.6.2 验收用 Node 22.22.0；网址连接在 Node 24.3 上实测过（v0.6.0 时）。Node 18/20/24 在较早的版本上有兼容测试记录，没有在 v0.6.x 上重新验证。 |

## AI 客户端

| 客户端 | 接入方式 | 状态 |
| --- | --- | --- |
| Claude Code | 网址连接 | 已实测：Windows 11 + Creator 3.8.8 + Claude Code 2.1.311，列出工具并调用成功（v0.6.0）。v0.6.2 上改已有弹窗时走了"预览 → 确认应用 → 整批撤回"，少量样本（同一客户端、同一模型的 3 段对话），其中一次撤销第一下漏了必填参数，被参数校验挡回后自己补上 |
| Claude Code | 命令行 `mcp add` | 未实测 |
| Codex CLI | 网址连接 | 已实测（v0.6.0）：Windows 11 + Creator 3.8.8 + Codex CLI 0.163.0，只读沙箱、不弹审批的模式下读取和可撤销写入可直接调用，`cocos_delete_node` 按预期要求审批 |
| Codex CLI | 一键配置（`~/.codex/config.toml`） | 内置适配，未实测；Codex 完全访问模式未测 |
| PinK 0.0.2.1 | 网址连接 | 已实测（v0.6.0）：发现 44 个工具；Agent（Claude Haiku 5.5，Anthropic 提供方）在连着真实场景时调用 `cocos_ping`、`cocos_get_current_scene_meta`、`cocos_get_hierarchy` 成功，未弹审批。写入类工具在 PinK 里未测 |
| VS Code（Copilot 等） | 网址连接 | 未实测；PinK 基于 VS Code，同一套 `mcp.json` 机制，但 VS Code 本身没有测 |
| Trae 国际版 | 一键配置 | 已实测：macOS，Trae 3.5.91（Intel x64），较早版本时 |
| Zoo Code | 一键配置 | 已实测：macOS，VS Code 1.123.0 x64 + Zoo Code 3.80.0，较早版本时 |
| Cursor、Windsurf、Trae CN、Cline、Roo Code | 一键配置 | 内置适配，未实测 |
| Gemini CLI | 命令行 `mcp add` | 未实测 |
| 其他只能填网址的客户端 | 网址连接 | 未实测，取决于是否支持 Streamable HTTP（不支持只有 SSE 的客户端） |

每个客户端的配置原文见 [CLIENTS.md](./CLIENTS.md)。"内置适配"不代表该客户端的所有历史版本都已验证。v0.6.2 的服务器说明能不能让某个客户端走推荐流程，取决于客户端本身；除上面 Claude Code 的少量样本外没有测。

## 功能

v0.6.2 的真实环境检查都在 Windows 11 x64 / Creator 3.8.8 / 网址连接上做，由脚本直接调用工具（不经过模型客户端），每项结束后层级和 `assets/` 文件都与开始时一致。

| 功能 | 状态 |
| --- | --- |
| 读取层级、检视、搜索；节点改名、新建、移动、删除及撤销；组件增删、属性写入及撤销 | 已实测（v0.6.2，Windows） |
| 已有 UI 的预览、确认应用、专用撤销（Label `fontSize`/`lineHeight`，UITransform `width`/`height`） | 已实测（v0.6.2，Windows）：预览、应用后用事务撤销还原、子树里有 Widget 时拒绝应用并说明原因 |
| 任务级 UI 创建、整体撤销、失败回滚 | 已实测（v0.6.2，Windows）；macOS 有较早版本的验收记录 |
| 两种撤销混用（插件撤销与 Creator 撤销按不同顺序交替） | 已实测（v0.6.2，Windows）：引擎里没有无效节点，保存后的文件里没有 `null` 子节点。结果不一定符合直觉，建议一段操作里只用一种 |
| 挂项目脚本（按 `@ccclass` 名）、类型校验移除、撤销 | 已实测（v0.6.2，Windows）。撤销移除后属性值不恢复，见"已知问题"。带点的类名（如 `game.Enemy`）只有自动测试覆盖 |
| `cocos_instantiate_prefab` 放进关联实例，改 Prefab 资源后跟着变，能撤销 | 已实测（v0.6.2，Windows） |
| Prefab 编辑（打开、预览与应用、专用撤销、保存、退出、实例同步） | 已实测：仅 Windows 11 + Creator 3.8.8，结束后 Prefab 文件与开始时逐字节一致 |
| 嵌套 Prefab、带自定义脚本组件的 Prefab、在 Prefab 编辑状态里挂项目脚本、在 Prefab 内增删节点和组件、任务级 UI 工具在 Prefab 内使用 | 未测 |
| 从场景节点新建 Prefab、把实例改动应用回资源、还原实例 | 不支持 |
| 脚本组件的属性（`@property`）写入 | 不支持 |
| 只读运行时 HUD（实验） | Windows 11、macOS 上的 Creator 3.8.8 + Chrome Web 单 Canvas；Edge、微信、真机、其他 Creator 版本未验收 |
| 预览诊断（托管 Chrome/Edge 会话） | Chrome 有验收记录；Edge 仅源码支持，未验收 |
| 构建诊断 | 只整理 Creator 日志，不替代实际构建和真机测试 |
| 资源路径（图片、字体） | 接受 `assets/...` 路径或 UUID，写入前校验类型 |

## 已知问题

v0.6.2 仍有下面几项。标明"计划后续版本修复"的已经定位；其余是当前版本的行为，随包文档已写明。修复以商店页显示的版本和 [CHANGELOG](../CHANGELOG.md) 为准，这里不把未发布的修复写成已修好。

- **移除组件后撤销不恢复属性值。** `cocos_remove_component` 之后用 `cocos_mcp_undo_last` 撤销，组件会回来（类型和位置都对），但属性值回到默认值：测试中 Label 的文字和字号变回新建时的默认值，项目脚本的属性也变回默认值。工具仍报告撤销成功。不损坏场景文件。移除配置过的组件之前，请先记下要保留的属性值。计划后续版本修复。
- **任务级界面工具默认保存场景。** `cocos_apply_ui_spec` 和 `cocos_create_ui_*` 默认在创建成功后保存。之后撤销，编辑器里的节点没了，磁盘上的场景文件还是保存时的样子，要再调用一次 `cocos_save_scene` 两边才一致。不想自动保存就传 `save: false`。计划后续版本修复。
- **进入 Prefab 会清空插件的撤销记录。** 回到场景后，`cocos_mcp_undo_last` 撤销不了进入之前在场景里做的修改。需要撤销的话，请在进入 Prefab 之前撤销，或者回到场景后再改回去。
- **形状素材留在工程里。** 撤销或回滚之后，插件为内置形状生成的素材（`assets/cocos-mcp-generated/` 下的图片和它们的 `.meta`）不会删除，它们被各个界面共用。你会在版本管理里看到这几个新文件。
- **部分写入不点亮 Creator 的"未保存"标记。** 节点改名、移动、显示隐藏，以及图片和字体引用的写入，不一定让 Creator 自己的"未保存"标记亮起，这时直接关闭 Creator 可能不提示保存。`cocos_get_current_scene_meta` 的 `dirty` 会如实反映插件做过但未保存的写入；改完请显式调用 `cocos_save_scene`。

v0.6.0 的两个已知问题已在 v0.6.2 修复：普通属性写入（`cocos_set_component_property`）和它的撤销现在会让画面、Inspector 和"未保存"标记立即更新；插件撤销与 Creator 撤销混用不再留下无效子节点或 `null` 子节点。见 [CHANGELOG](../CHANGELOG.md)。

验收记录见 [ACCEPTANCE.md](./ACCEPTANCE.md)。
