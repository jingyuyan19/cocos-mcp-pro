# 客户端接入

Cocos MCP Pro（可撤销的 Cocos Creator MCP，Cocos Store 编号 8710）v0.6.2 有三种接入方式。先在 Creator 里装好插件并打开面板（扩展 → Cocos MCP → Open MCP Panel），"一键检测"里 Node、Bridge、WebSocket、Creator Scene 通过后再配置客户端。

**实测状态怎么读**：「已实测」指有记录的真实客户端调用；「内置适配」指插件知道配置文件位置和格式，但没有在这个客户端上跑过完整接入；「未实测」就是没测。内置适配不代表该客户端的所有版本都能用。

| 客户端 | 接入方式 | 实测状态 |
| --- | --- | --- |
| Cursor | 一键配置 | 内置适配，未实测 |
| Windsurf | 一键配置 | 内置适配，未实测 |
| Trae CN | 一键配置 | 内置适配，未实测 |
| Trae 国际版 | 一键配置 | macOS：Trae 3.5.91（Intel x64）已实测（较早版本时） |
| Zoo Code | 一键配置 | macOS：VS Code 1.123.0 x64 + Zoo Code 3.80.0 已实测（较早版本时） |
| Cline | 一键配置 | 内置适配，未实测 |
| Roo Code | 一键配置 | 内置适配，未实测 |
| Codex（CLI） | 一键配置，或网址连接 | 网址连接：Windows 11 + Codex CLI 0.163.0 已实测；一键配置未实测 |
| PinK | 网址连接 | Windows 11 + PinK 0.0.2.1 已实测（发现 44 个工具，Agent 调用只读工具成功） |
| VS Code（Copilot 等） | 网址连接 | 未实测（PinK 基于 VS Code，机制相同） |
| Claude Code | 命令行 `mcp add`，或网址连接 | 网址连接：Windows 11 + Claude Code 2.1.311 已实测；命令行方式未实测 |
| Gemini CLI | 命令行 `mcp add` | 未实测 |
| 其他只能填网址的客户端 | 网址连接 | 未实测，取决于客户端是否支持 Streamable HTTP |

所有实测都在 Creator 3.8.8 上做。其他 Creator 版本没有验收。

## 接入后第一步验证（所有客户端通用）

1. 完全退出并重新打开 AI 客户端（只关窗口不够，它要重新加载 MCP 配置）。
2. 让 AI 调用 `cocos_ping`，再调用 `cocos_get_project_info`，核对返回的 `projectPath` 就是你打开的那个工程；再调用 `cocos_get_capabilities`。三个都返回真实结果才算接通。
3. 看客户端实际的 `tools/list`：应有 44 个工具。只看到 `cocos_get_capabilities` 的自述不算数。
4. 第一次写入请在测试工程里做，并采用"先预览、确认后应用"的流程（提示词见 [README](../README.md)）。

---

## 一、一键配置的客户端

在面板里点对应客户端的配置按钮。插件会备份原配置文件（同目录 `.cocos-mcp.bak`）、校验、原子替换；原文件格式损坏时会停止并报错。重新点一次也会迁移旧版启动器配置。配置里记录的是 Node 和 `bridge-cli.js` 的绝对路径，由面板生成，**不要手抄别人的路径**。

JSON 型客户端（除 Codex 外）写入 `mcpServers.cocos-creator`：

```json
{
  "mcpServers": {
    "cocos-creator": {
      "command": "<node 可执行文件的绝对路径>",
      "args": [
        "<工程>/extensions/cocos-mcp/dist/bridge-cli.js",
        "--project",
        "<你的 Creator 工程目录>"
      ]
    }
  }
}
```

（`bridge-cli.js` 的位置取决于扩展装在项目还是全局，以面板生成的为准。）

### Cursor

- 配置文件：`~/.cursor/mcp.json`（Windows 即 `%USERPROFILE%\.cursor\mcp.json`）
- 配置：上面的 JSON。
- 验证：重启 Cursor，在对话里让它调用 `cocos_ping`。状态：内置适配，未实测。

### Windsurf

- 配置文件：`~/.codeium/windsurf/mcp_config.json`
- 配置：上面的 JSON。
- 验证：重启 Windsurf 后调用 `cocos_ping`。状态：内置适配，未实测。

### Trae CN

- 配置文件：macOS `~/Library/Application Support/Trae CN/User/mcp.json`；Windows `%APPDATA%\Trae CN\User\mcp.json`
- 配置：上面的 JSON。
- 验证：重启 Trae CN 后调用 `cocos_ping`。状态：内置适配，未实测（Trae 国际版的实测不外推到 Trae CN）。

### Trae 国际版

- 配置文件：macOS `~/Library/Application Support/Trae/User/mcp.json`；Windows `%APPDATA%\Trae\User\mcp.json`
- 配置：上面的 JSON。
- 验证：重启后调用 `cocos_ping` 和 `cocos_get_capabilities`。状态：macOS 上 Trae 3.5.91 已实测；Windows 未实测。

### Zoo Code

- 配置文件：`…/User/globalStorage/zoocodeorganization.zoo-code/settings/mcp_settings.json`，位于 Trae、Code、Cursor、Windsurf 之一的数据目录下（macOS 在 `~/Library/Application Support/<宿主>/`，Windows 在 `%APPDATA%\<宿主>\`）。插件优先用已存在的文件，都不存在时默认写 Trae 目录。
- 配置：上面的 JSON。
- 验证：重启宿主（如 VS Code）后调用 `cocos_ping`。状态：macOS 上 VS Code 1.123.0 + Zoo Code 3.80.0 已实测。

### Cline

- 配置文件：`…/User/globalStorage/saoudrizwan.claude-dev/settings/cline_mcp_settings.json`，宿主目录规则同 Zoo Code（Code、Cursor、Trae、Windsurf，取已存在的第一个）。
- 配置：上面的 JSON。
- 验证：重启宿主后调用 `cocos_ping`。状态：内置适配，未实测。

### Roo Code

- 配置文件：`…/User/globalStorage/rooveterinaryinc.roo-cline/settings/mcp_settings.json`，宿主目录规则同上。
- 配置：上面的 JSON。
- 验证：重启宿主后调用 `cocos_ping`。状态：内置适配，未实测。

### Codex（一键配置）

- 配置文件：`~/.codex/config.toml`（Windows 即 `%USERPROFILE%\.codex\config.toml`）
- 配置（TOML）：

```toml
[mcp_servers.cocos-creator]
command = "<node 可执行文件的绝对路径>"
args = ["<工程>/extensions/cocos-mcp/dist/bridge-cli.js", "--project", "<你的 Creator 工程目录>"]
```

- 验证：新开一个 Codex 会话，调用 `cocos_ping`。一键配置方式未实测；经网址连接（第三节）已在 Codex CLI 0.163.0 上实测。
- 审批提示：从 0.6.0 起工具声明了"只读 / 可撤销写入 / 删除保存"。实测 Codex CLI 0.163 在只读沙箱、不弹审批的模式下，`cocos_ping`、`cocos_get_hierarchy`、`cocos_set_node_name`、`cocos_mcp_undo_last` 可直接完成，`cocos_delete_node` 仍要求审批。完全访问模式没有测。

---

## 二、命令行客户端：Claude Code、Gemini CLI

这两个没有一键配置。面板里会生成现成的命令，在终端执行一次：

```bash
claude mcp add --scope user cocos-creator -- <node 绝对路径> "<工程>/extensions/cocos-mcp/dist/bridge-cli.js" "--project" "<你的 Creator 工程目录>"
gemini mcp add --scope user cocos-creator -- <node 绝对路径> "<工程>/extensions/cocos-mcp/dist/bridge-cli.js" "--project" "<你的 Creator 工程目录>"
```

直接复制面板里的命令，别自己拼路径。`--scope user` 是用户级，换工程时需要用对应工程的命令重新添加。

- 验证：执行后重启 Claude Code / Gemini CLI，调用 `cocos_ping`。
- 状态：命令行方式两者都未实测。Claude Code 经网址连接已实测（见第三节，配置原文也在那里）。

---

## 三、网址连接（v0.6.0 起）

适用于只能填 URL 的客户端，也可以用于 Claude Code、Codex、PinK 等。

1. 面板里找到"网址连接"，点"启动网址连接"。启动过一次后，下次打开工程会自动启动。
2. 面板会显示三项：网址（形如 `http://127.0.0.1:<端口>/mcp`）、令牌、带令牌的网址（`http://127.0.0.1:<端口>/mcp?token=<令牌>`）。
3. 在客户端里：传输类型选 **HTTP**（Streamable HTTP；只支持 SSE 的旧客户端目前不能连）。
   - 客户端有 Bearer Token 一栏或能设请求头：网址填 `http://127.0.0.1:<端口>/mcp`，令牌填 `<面板里的令牌>`（等价于请求头 `Authorization: Bearer <面板里的令牌>`）。
   - 没有这一栏：填"带令牌的网址"。
4. 保存后新开会话，调用 `cocos_ping`。

要点：

- **端口以面板当前显示为准。** 默认 3847，被占用时顺延尝试后面 9 个端口并记住；同时开多个工程，端口各不相同。
- **不要填面板上方"服务"一行的端口**，那是插件内部通信用的，不是 MCP 网址，会报 `initialize returned an error`。
- 只监听本机 `127.0.0.1`，不能从别的电脑访问；每个请求都要带令牌。令牌保存在工程的 `temp/.cocos-mcp-http.json`，删掉 `temp` 目录后会重新生成，客户端里要更新。令牌当密码对待，写了令牌的配置文件不要提交到版本库，截图要遮住。
- 常见提示：401 = 令牌没填或错了；连接被拒绝或超时 = Creator 没开这个工程，或状态不是"运行中"；状态"启动失败" = 看括号里的原因，常见是没装 Node 或版本不在 18–24。
- 网址连接的名字请和一键配置写入的 `cocos-creator` 区分开（下面用 `cocos-creator-http`），避免同名条目互相覆盖。

下面三段是真实实测过的配置，令牌一律是占位符。

### Claude Code（网址连接，已实测）

Windows 11 + Creator 3.8.8 + Claude Code 2.1.311。把下面的内容存成一个 JSON 文件（例如 `cocos-mcp.json`，放在工程之外，别提交），用 `--mcp-config` 指过去启动：

```json
{
  "mcpServers": {
    "cocos-creator-http": {
      "type": "http",
      "url": "http://127.0.0.1:<面板显示的端口>/mcp",
      "headers": { "Authorization": "Bearer <面板里的令牌>" }
    }
  }
}
```

```bash
claude --mcp-config ./cocos-mcp.json
```

验证：新会话里让它调用 `cocos_ping`、`cocos_get_project_info`；`/mcp` 里应能看到这个服务器及其工具。

### Codex CLI（网址连接，已实测）

Windows 11 + Creator 3.8.8 + Codex CLI 0.163.0。`~/.codex/config.toml` 里写网址，令牌不写进文件，放在环境变量里：

```toml
[mcp_servers.cocos-creator-http]
url = "http://127.0.0.1:<面板显示的端口>/mcp"
bearer_token_env_var = "COCOS_MCP_TOKEN"
```

在启动 Codex 的同一个终端里先设环境变量（`COCOS_MCP_TOKEN` 是这里随意起的名字，和 `bearer_token_env_var` 对上即可）：

```powershell
$env:COCOS_MCP_TOKEN = "<面板里的令牌>"
codex
```

```bash
export COCOS_MCP_TOKEN="<面板里的令牌>"
codex
```

验证：新开会话，让它调用 `cocos_ping`。实测在只读沙箱、不弹审批的模式下，读取和可撤销写入可直接完成，`cocos_delete_node` 仍要求审批；完全访问模式没有测。

### PinK（网址连接，已实测；VS Code 同样适用，未实测）

PinK 0.0.2.1（VS Code 的改版）使用 VS Code 原生的 `mcp.json`，不需要为 PinK 做任何适配。工作区级配置放在 `<工作区>/.vscode/mcp.json`，注意这里的顶层键是 `servers`，不是 `mcpServers`：

```json
{
  "servers": {
    "cocos-creator-http": {
      "type": "http",
      "url": "http://127.0.0.1:<面板显示的端口>/mcp",
      "headers": { "Authorization": "Bearer <面板里的令牌>" }
    }
  }
}
```

步骤：

1. 用 PinK 打开你的 Cocos 工程作为工作区（PinK 的 Agent 在普通文件夹里会直接拒绝，提示当前工作区不是 Cocos 工程），Creator 里同一个工程开着并已启动网址连接。
2. 命令面板运行 `MCP: List Servers`，找到 `cocos-creator-http`，选 `Start Server`。输出面板应显示 `Connection state: Running`，随后 `Discovered 44 tools`。
3. 用 Agent 模式让它依次调用 `cocos_ping`、`cocos_get_current_scene_meta`、`cocos_get_hierarchy`。

实测记录：PinK 0.0.2.1，Agent 模式，Claude Haiku 5.5（Anthropic 提供方），连着打开了测试场景的 Creator 3.8.8：三个只读调用都成功，没有弹审批，测完场景文件没有变化。没有测的：PinK 默认模型、写入类工具在 PinK 里是否弹审批、VS Code + Copilot 本身。

两点提醒：`.vscode/mcp.json` 里有令牌，不要提交到版本库；PinK 的 Agent 在转述工具返回时可能把"Cocos Creator"改写成"PinK"，以工具返回框里的原文为准。

### 其他客户端

没有逐个核对过它们的表单字段名，以客户端自己的界面为准：传输类型选 HTTP，网址和令牌按上面的规则填。
