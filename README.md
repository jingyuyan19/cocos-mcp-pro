[English](./README.en.md)

# Cocos MCP Pro：可撤销的 Cocos Creator MCP

Cocos Store 编号 8710。让 Cursor、Claude Code、Codex、Trae 等 AI 客户端改 Cocos Creator 3.8 工程的场景和已有 Prefab：**先预览改动，你确认才写入，写入后有回执，改错可撤销。**

[购买：Cocos Store 编号 8710](https://go.jimmyjing.dev/cocos/github/readme) · ¥279 / $39 · 一次购买，在 Creator 扩展管理器里导入 ZIP，不需要 `npm install`

> 当前版本 v0.6.2。本仓库只放文档、配置示例和验收记录，不含产品源码和 ZIP。给 AI 助手的索引在 [llms.txt](./llms.txt)。

演示视频（约 73 秒，Creator 3.8.8 实录，原速，只剪去等待；旁白为 AI 合成）：[让 AI 改 Cocos 场景：先看计划再写入，改坏了一键整批退回](https://www.bilibili.com/video/BV1qD1xzPEPB)

## 适合谁

- 已经在用支持 MCP 的 AI 客户端，想让它改**已有**的 Creator 工程（改弹窗字号、调节点尺寸、编辑 Prefab、给节点挂项目脚本），而不是从零生成。
- 在意"改错了能不能退回去"。
- **已实测环境**：Cocos Creator 3.8.8，Windows 11 x64 和 macOS；Node 推荐 22（面板接受 18–24）。v0.6.x 新增的功能只在 Windows 11 x64 上实测。
- **没测过**：Creator 的其他版本（含 3.8.8 以外的 3.8.x）、Linux、Edge/微信/真机上的运行时读取。这些环境请先在测试工程里试。
- **不适合**：想要一句话生成整个游戏；需要在 3.8.8 以外的版本上使用（只验收了 3.8.8）。

## 它的做法

1. **先预览再确认。** 改已有 UI 属性时，`cocos_plan_ui_patch` 只生成"节点名 / NID / 组件 / 旧值→新值"的计划，不写入；你确认后才用返回的 `planId` 加 `confirm:true` 应用。v0.6.2 起插件会把这个流程作为服务器说明告诉 AI 客户端；客户端照不照做由客户端决定，提示词里点名这组工具最稳妥。
2. **可撤销。** 应用后返回 `transactionId`，用 `cocos_undo_ui_patch` 整批恢复；任务级创建用 `cocos_mcp_undo_last` 整体撤销，失败时自动回滚本次创建的内容。这是插件自己的撤销，**不是**原生 Ctrl/Cmd+Z；撤销只针对最近一次对应的操作，重开场景后旧计划和旧事务作废。插件的撤销和 Creator 自己的撤销是两套记录，v0.6.2 起混用不会再留下坏节点，但结果可能和预期不同，建议一段操作里只用一种。
3. **有回执，不信一句"成功"。** 写入后读回运行态值核对；回执带 `status`、`verified`、`undoAvailable`；超时或断线返回 `outcome: "unknown"`，要求 AI 先停手检查，不自动重试。
4. **保存要明确说。** 普通写入不会自动保存，要保留改动需调用 `cocos_save_scene`。例外：任务级界面工具（`cocos_apply_ui_spec`、`cocos_create_ui_*`）默认在创建成功后保存，不想保存就传 `save: false`。

共 44 个工具，完整分组见 [工具目录](./docs/TOOL_CATALOG.md)。`cocos_add_component` 可以按 `@ccclass('...')` 里的名字挂项目脚本，`cocos_instantiate_prefab` 放进场景的是关联的 Prefab 实例（都是 v0.6.2 起）。

## 三种接入方式

先装好插件：Creator → 扩展 → 扩展管理器 → 导入商店下载的原始 ZIP（不要解压）→ 确认版本 0.6.2 并启用 → 扩展 → Cocos MCP → Open MCP Panel → 点"一键检测"，Node / Bridge / WebSocket / Creator Scene 都通过再继续。

**A. 一键配置**（Cursor、Windsurf、Trae CN、Trae 国际版、Zoo Code、Cline、Roo Code、Codex）：在面板里点对应客户端的配置按钮，完全退出并重开客户端。写入的配置形如：

```json
{
  "mcpServers": {
    "cocos-creator": {
      "command": "<node 可执行文件的绝对路径>",
      "args": ["<插件目录>/dist/bridge-cli.js", "--project", "<你的 Creator 工程目录>"]
    }
  }
}
```

Codex 写的是 `~/.codex/config.toml` 里的 `[mcp_servers.cocos-creator]`，字段相同。路径让面板生成，不要手抄别人的。

**B. 命令行客户端**（Claude Code、Gemini CLI，没有一键配置）：把面板里显示的命令在终端执行一次：

```bash
claude mcp add --scope user cocos-creator -- <node 绝对路径> "<插件目录>/dist/bridge-cli.js" "--project" "<工程目录>"
# Gemini CLI 同形：gemini mcp add --scope user cocos-creator -- ...
```

**C. 只能填网址的客户端**（v0.6.0 起）：面板里"网址连接"点"启动网址连接"，客户端里传输类型选 **HTTP**（Streamable HTTP，不是 SSE），填面板显示的网址，形如 `http://127.0.0.1:<端口>/mcp`。客户端有 Bearer Token 一栏就填 `<面板里的令牌>`，没有就填面板的"带令牌的网址"（`…/mcp?token=<令牌>`）。面板上方"服务"一行的端口是内部用的，填进去会报初始化失败。令牌相当于密码，不要贴到公开的地方。

Claude Code、Codex CLI、PinK（VS Code 同理）经网址连接的配置原文，以及每个客户端的配置文件位置、实测状态和接入后第一步，见 [docs/CLIENTS.md](./docs/CLIENTS.md)。

## 接上后第一步

完全重启客户端，然后让 AI 依次调用 `cocos_ping`、`cocos_get_project_info`（核对 `projectPath` 就是你打开的工程）、`cocos_get_capabilities`。都返回真实结果才算接通；`tools/list` 里应有 44 个工具。

## 第一次使用的提示词（在测试工程里试）

```text
先核对实际工程路径和当前场景，再读取层级、目标组件索引、schema 及当前属性。
以我指定的已有弹窗为根，提议把正文字号改为 26、行高改为 38；其他属性保持。
只生成可读计划，列出节点名称、NID、组件索引及逐项旧值→新值，然后等我明确确认。
未确认或我说取消时，不应用、不保存、不撤销。
```

审阅计划后再发"确认应用这份计划"；要恢复就让它用本次回执的 `transactionId` 撤销；要保留就另发"保存场景"。

## 已测和没测

| 项目 | 状态 |
| --- | --- |
| Windows 11 x64 + Creator 3.8.8，v0.6.2 商店包：32 项真实 Creator 场景检查（读取、节点与组件写入及撤销、预览确认应用、任务级界面、Prefab、两种撤销混用、挂项目脚本、关联实例）全部通过，由脚本直接调用工具 | 已实测 |
| Windows 11 x64 + Creator 3.8.8：网址连接；Claude Code 2.1.311、Codex CLI 0.163.0 与 PinK 0.0.2.1 经网址连接调用（v0.6.0 时）；Claude Code 改已有弹窗时走了"预览 → 确认应用 → 整批撤回"（v0.6.2，少量样本） | 已实测 |
| macOS + Creator 3.8.8：基础工具、Zoo Code 与 Trae 国际版接入（较早版本时测的）、只读运行时 HUD；v0.6.x 新增的网址连接、Prefab 编辑、挂项目脚本 | 前三项已测；后几项未测 |
| 嵌套 Prefab、带自定义脚本的 Prefab、在 Prefab 内增删节点、从节点新建 Prefab、把实例改动应用回资源 | 未测 / 不支持 |
| Cursor、Windsurf、Trae CN、Cline、Roo Code、Gemini CLI 的实际接入 | 内置适配，未实测 |

细节和日期见 [兼容矩阵](./docs/COMPATIBILITY.md) 与 [验收记录](./docs/ACCEPTANCE.md)。

## 已知问题（v0.6.2）

- 移除组件后用插件撤销，组件会回来，但属性值回到默认值（例如 Label 的文字和字号），工具仍报告撤销成功。计划后续版本修复。
- 任务级界面工具默认保存场景：之后撤销，编辑器里的节点没了，磁盘上的文件要再 `cocos_save_scene` 一次才一致。不想自动保存就传 `save: false`。计划后续版本修复。
- 进入 Prefab 会清空插件的撤销记录，回到场景后撤销不了进入前的修改。
- 撤销后，插件生成的形状素材（`assets/cocos-mcp-generated/`）留在工程里，它们被各个界面共用。
- 节点改名、移动、显示隐藏，以及图片和字体引用的写入，不一定让 Creator 自己的"未保存"标记亮起；以 `cocos_get_current_scene_meta` 的 `dirty` 为准，改完显式保存。

v0.6.0 的两个已知问题（普通属性写入后画面不刷新；两种撤销混用留下无效节点和 `null` 子节点）已在 v0.6.2 修复，见 [CHANGELOG](./CHANGELOG.md)。详情见 [兼容矩阵](./docs/COMPATIBILITY.md)。

## 出问题先看

[docs/TROUBLESHOOTING.md](./docs/TROUBLESHOOTING.md)：`Connection closed`、网址连接 401 / 初始化失败、`node not found`、`prefab_dirty`、项目脚本挂不上等。给 AI 助手的问答在 [docs/FAQ-FOR-AGENTS.md](./docs/FAQ-FOR-AGENTS.md)。反馈时请附 Creator 版本、插件版本、系统、AI 客户端、一键检测结果和脱敏诊断；不要贴令牌或 API Key。联系：<jimmymjing@gmail.com>。

[快速开始](./docs/QUICK_START.md) · [升级](./docs/UPGRADE.md) · [工具目录](./docs/TOOL_CATALOG.md) · [兼容矩阵](./docs/COMPATIBILITY.md) · [安全模型](./docs/SECURITY_MODEL.md) · [验收记录](./docs/ACCEPTANCE.md) · [Changelog](./CHANGELOG.md) · [安全披露](./SECURITY.md) · [许可与商标](./TRADEMARKS.md)

本仓库接受文档、翻译、脱敏示例和验收说明的 PR；核心功能需求请提 Issue，由私有产品仓库排期。安全问题不要公开披露，见 [SECURITY.md](./SECURITY.md)。配置模板和公开检查脚本采用 MIT 许可，文档和公开图片采用 CC BY 4.0；`Cocos MCP Pro` 名称、Logo 与商业源码不在授权范围内。
