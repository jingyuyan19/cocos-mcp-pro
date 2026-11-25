# FAQ

Cocos MCP Pro（可撤销的 Cocos Creator MCP，Cocos Store 编号 8710）常见问题。给 AI 助手的版本见 [FAQ-FOR-AGENTS.md](./FAQ-FOR-AGENTS.md)。

## 这是开源版吗

不是。本仓库公开文档、配置示例和验收记录，商业核心源码和产品 ZIP 不在这里分发。

## 现在是哪个版本，和旧版有什么区别

以 Cocos Store 商品页显示的版本为准，当前是 v0.6.2。v0.6.0 在 v0.4.0 的基础上新增：网址连接（只能填网址的客户端也能接入）、打开已有 Prefab 编辑的两个工具、每个工具的 MCP 声明（让客户端只在值得问的地方弹审批）。v0.6.2 是修正版，工具数量和参数不变：普通属性写入后编辑器立即刷新；两种撤销混用不再留下坏节点；`cocos_add_component` 能挂项目脚本；`cocos_instantiate_prefab` 放进的是关联实例；插件会把"先预览、确认后应用"的推荐流程告诉 AI 客户端。完整记录见 [CHANGELOG](../CHANGELOG.md)。

## 能撤销到什么程度

三种撤销：任务级 UI 创建用 `cocos_mcp_undo_last` 整体撤销一次，失败时自动回滚；已有 UI 的批量属性修改用 `cocos_undo_ui_patch` 和 `transactionId` 整批恢复；其他 MCP 写入用 `cocos_mcp_undo_last` 恢复最近一次。这是插件自己的撤销，不是原生 Ctrl/Cmd+Z。它和 Creator 自己的撤销是两套记录，v0.6.2 起混用不会再留下坏节点，但结果可能和预期不同，建议一段操作里只用一种。重开场景后旧计划和旧事务作废。几处限制（移除组件后撤销不恢复属性值、进入 Prefab 会清空撤销记录等）见 [兼容矩阵](./COMPATIBILITY.md) 的"已知问题"。普通写入不自动保存，任务级界面工具默认保存；重要项目仍应使用版本控制。

## 会不会完全不出错

不会做这种承诺。产品做的是：写入前先读真实层级、已有 UI 先预览再确认、写后读回核对、重要写入可撤销、危险操作有护栏，并在失败时给出明确诊断。超时或断线返回 `outcome: "unknown"` 时，要当作"可能已经改动"处理，先只读检查。

## 买完还需要自己安装依赖吗

不需要。商店 ZIP 已包含运行依赖。在 Creator 扩展管理器里直接导入从商店下载的原始 ZIP（不要解压或重新打包），打开面板，运行一键检测，再配置客户端。不要在扩展目录运行 `npm install`。

## 我的 AI 客户端能接吗

八个客户端有一键配置（Cursor、Windsurf、Trae CN、Trae 国际版、Zoo Code、Cline、Roo Code、Codex），Claude Code 和 Gemini CLI 用面板生成的命令，只能填网址的客户端用面板的"网址连接"。实测过哪些、没测哪些，见 [CLIENTS.md](./CLIENTS.md) 和 [兼容矩阵](./COMPATIBILITY.md)。

## 填了网址还是连不上

最常见的原因是填了面板上方"服务"一行的端口，那是插件内部用的。要填"网址连接"一栏里显示的网址。其他情况见 [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) 的"客户端只能填网址"一节。令牌相当于密码，不要贴到公开的地方。

## NID 是什么

NID 是当前会话中的短数字节点标识，用来减少长 UUID 和大段上下文传输。切换场景、打开或退出 Prefab、大改层级后要重新读取，不要猜 NID。

## 能直接做一个红圆和蓝方吗

可以。任务级 UI 工具由插件创建托管图形，读取运行态验证，保存场景，并支持一次撤销。AI 不应再临时写脚本后要求用户手动挂载。

## 能编辑已有的 Prefab 吗

能：`cocos_open_prefab` 打开、用和场景相同的工具修改、`cocos_save_scene` 保存、`cocos_close_prefab` 退出。v0.6.2 起 `cocos_instantiate_prefab` 放进场景的是关联实例，改 Prefab 资源后跟着变。不能从场景节点新建 Prefab，也不能把实例改动应用回资源。嵌套 Prefab 和带自定义脚本组件的 Prefab 没有验收。详见 [QUICK_START.md](./QUICK_START.md)。

## 能给节点挂我自己写的脚本吗

能，v0.6.2 起。`cocos_add_component` 写 `@ccclass('...')` 里的名字（例如 `EnemySpawner`，不要加 `cc.` 前缀）。脚本的属性（`@property`）目前不能通过插件写。v0.6.1 及更早版本挂不上项目脚本。详见 [QUICK_START.md](./QUICK_START.md)。

## 能读取网页预览里的报错吗

可以读取插件托管 Chrome/Edge 会话中的 JavaScript 异常、未处理 Promise、控制台错误、失败网络请求并截图。它不是任意外部浏览器的远程控制，也不包含移动端运行时调试。

## 能判断 Android 或 iOS 构建一定没问题吗

不能。插件可以整理 Creator 构建日志，但仍应实际构建目标平台并在设备上验证。

## 有没有免费版

目前没有。

## 在哪里购买

[Cocos Store 购买页（编号 8710）](https://go.jimmyjing.dev/cocos/github/release)。已购买用户在 Creator 内置商店的"我购买过的"里获取新版本。购买、付款或下载遇到问题，发邮件到 <jimmymjing@gmail.com>，写明下单的大致时间和卡在哪一步，附订单页或报错截图；不需要发支付账号、付款码或银行卡信息。
