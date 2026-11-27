[中文说明](./README.md)

# Cocos MCP Pro: an undoable MCP for Cocos Creator

Cocos Store item no. 8710 (可撤销, undoable). It lets AI clients such as Cursor, Claude Code, Codex and Trae edit the scene and existing prefabs of a Cocos Creator 3.8 project: **preview the change first, write only after you confirm, get a receipt after the write, and undo when it goes wrong.**

[Buy: Cocos Store no. 8710](https://go.jimmyjing.dev/cocos/github/readme-en) · ¥279 / $39 · one purchase; import the ZIP in Creator's Extension Manager, no `npm install`

> Current version: v0.6.2. This repository holds documentation, config examples and acceptance records only. It does not contain the product source or the ZIP. An index for AI assistants is in [llms.txt](./llms.txt). The main README is in Chinese; this page is a faithful summary.

Demo video (about 73 s, real run in Creator 3.8.8 at real speed with only waiting time cut; AI-generated Chinese narration): [AI edits a Cocos scene: plan first, apply on confirmation, roll back the whole batch](https://www.bilibili.com/video/BV1qD1xzPEPB)

## Who it is for

- You already use an MCP-capable AI client and want it to change an **existing** Creator project (resize text in a popup, adjust node sizes, edit a prefab, attach a project script to a node), not generate one from scratch.
- You care about being able to go back when the AI gets it wrong.
- **Tested environment**: Cocos Creator 3.8.8 on Windows 11 x64 and macOS. Node 22 recommended (the panel accepts 18-24). Features added in v0.6.x were tested on Windows 11 x64 only.
- **Not tested**: other Creator versions (including other 3.8.x), Linux, runtime reading in Edge / WeChat / on devices. Try those in a test project first.
- **Not a fit**: one-sentence game generation; use on any version other than 3.8.8 (only 3.8.8 was accepted).

## How it works

1. **Preview, then confirm.** For existing UI properties, `cocos_plan_ui_patch` only produces a plan (node name / NID / component / old → new value) and writes nothing. After you confirm, the returned `planId` plus `confirm:true` applies it. Since v0.6.2 the plugin also sends this workflow to AI clients as MCP server instructions; whether a client follows it is up to the client, so naming these tools in your prompt is the reliable way.
2. **Undoable.** An applied patch returns a `transactionId`; `cocos_undo_ui_patch` restores the whole batch. Task-level UI creation is undone as one step with `cocos_mcp_undo_last`, and a failed task rolls back what it created. This is the plugin's own undo, **not** native Ctrl/Cmd+Z, and it only targets the latest matching operation. Old plans and transactions become invalid after the scene is reopened. The plugin's undo and Creator's own undo are separate histories. Since v0.6.2 mixing them no longer leaves broken nodes, but the result may not be what you expect, so use one kind of undo per sequence of edits.
3. **Receipts, not a bare "success".** After a write the plugin reads the runtime value back. Receipts carry `status`, `verified` and `undoAvailable`. A timeout or disconnect returns `outcome: "unknown"`, which means "may have changed": stop, inspect, do not auto-retry.
4. **Saving is explicit.** Ordinary writes are not saved automatically; call `cocos_save_scene` to keep a change. Exception: the task-level UI tools (`cocos_apply_ui_spec`, `cocos_create_ui_*`) save the scene by default after a successful creation; pass `save: false` to leave it unsaved.

44 tools in total; see the [tool catalog](./docs/TOOL_CATALOG.md) (Chinese). Since v0.6.2, `cocos_add_component` attaches a project script by its `@ccclass('...')` name, and `cocos_instantiate_prefab` places a linked prefab instance.

## Three ways to connect

Install the plugin first: Creator → Extension → Extension Manager → import the original ZIP downloaded from the store (do not unzip it) → check that version 0.6.2 is enabled → Extension → Cocos MCP → Open MCP Panel → click the self-test and wait until Node, Bridge, WebSocket and Creator Scene all pass.

**A. One-click setup** (Cursor, Windsurf, Trae CN, Trae International, Zoo Code, Cline, Roo Code, Codex): click the client's button in the panel, then fully quit and reopen the client. The panel writes:

```json
{
  "mcpServers": {
    "cocos-creator": {
      "command": "<absolute path to the node executable>",
      "args": ["<extension dir>/dist/bridge-cli.js", "--project", "<your Creator project dir>"]
    }
  }
}
```

For Codex it writes `[mcp_servers.cocos-creator]` in `~/.codex/config.toml` with the same fields. Let the panel generate the paths.

**B. Command-line clients** (Claude Code, Gemini CLI; no one-click setup): run the command shown in the panel once in a terminal:

```bash
claude mcp add --scope user cocos-creator -- <absolute node path> "<extension dir>/dist/bridge-cli.js" "--project" "<project dir>"
# Gemini CLI has the same shape: gemini mcp add --scope user cocos-creator -- ...
```

**C. URL-only clients** (since v0.6.0): in the panel click "Start URL connection", then in the client choose the **HTTP** transport (Streamable HTTP, not SSE) and enter the URL the panel shows, like `http://127.0.0.1:<port>/mcp`. If the client has a Bearer Token field, enter `<token from the panel>`; otherwise use the panel's "URL with token" (`…/mcp?token=<token>`). The port on the panel's "Server" line is internal and fails with an initialize error. The token is a password.

Tested configs for Claude Code, Codex CLI and PinK (VS Code works the same way) are in [docs/CLIENTS.md](./docs/CLIENTS.md) (Chinese, config text is copy-paste ready).

## First step after connecting

Fully restart the client, then have the AI call `cocos_ping`, `cocos_get_project_info` (check that `projectPath` is the project you opened) and `cocos_get_capabilities`. If all three return real results it is connected; `tools/list` should show 44 tools.

## A first prompt (use a test project)

```text
Check the actual project path and current scene first, then read the hierarchy, the target component index, the schema and current properties.
Taking the existing popup I name as the root, propose changing the body font size to 26 and line height to 38; keep everything else.
Only produce a readable plan listing node name, NID, component index and each old → new value, then wait for my explicit confirmation.
If I do not confirm or I say cancel, do not apply, save or undo.
```

After reviewing the plan, send "confirm applying this plan". To restore, ask it to undo with the `transactionId` from that receipt. To keep the change, send "save the scene" separately.

## Tested and not tested

| Item | Status |
| --- | --- |
| Windows 11 x64 + Creator 3.8.8, v0.6.2 store package: 32 real-Creator scenario checks (reads, node and component writes with undo, preview/confirm/apply, task-level UI, prefabs, mixing the two undo histories, attaching project scripts, linked instances), all passed, driven by a script calling the tools directly | Tested |
| Windows 11 x64 + Creator 3.8.8: URL connection; Claude Code 2.1.311, Codex CLI 0.163.0 and PinK 0.0.2.1 via URL connection (on v0.6.0); Claude Code followed "preview → confirm and apply → undo the batch" when editing an existing popup (v0.6.2, small sample) | Tested |
| macOS + Creator 3.8.8: base tools, Zoo Code and Trae International setup (tested on earlier versions), read-only runtime HUD; the URL connection, prefab editing and project scripts added in v0.6.x | First three tested; the rest not tested |
| Nested prefabs, prefabs with custom scripts, adding/removing nodes inside a prefab, creating a prefab from a node, applying instance changes back to the asset | Not tested / not supported |
| Actual connection of Cursor, Windsurf, Trae CN, Cline, Roo Code, Gemini CLI | Built-in adapter, not tested |

Details are in the [compatibility matrix](./docs/COMPATIBILITY.md) and the [acceptance record](./docs/ACCEPTANCE.md).

## Known issues (v0.6.2)

- After removing a component and undoing with the plugin, the component comes back but its property values are back to defaults (for example a Label's text and font size), while the tool reports the undo as successful. A fix is planned for a later release.
- The task-level UI tools save the scene by default: after an undo the nodes are gone in the editor, but the file on disk only matches after another `cocos_save_scene`. Pass `save: false` to skip the automatic save. A fix is planned for a later release.
- Opening a prefab clears the plugin's undo history, so after returning to the scene you cannot undo changes made before the prefab was opened.
- Shape images the plugin generates (`assets/cocos-mcp-generated/`) stay in the project after an undo; they are shared between UIs.
- Renaming, moving or showing/hiding a node, and writing image or font references, do not always raise Creator's own "unsaved" marker; rely on `dirty` from `cocos_get_current_scene_meta` and save explicitly.

The two v0.6.0 known issues (the editor not refreshing after a plain property write; mixing the two undo histories leaving an invalid node and a `null` child) are fixed in v0.6.2; see the [Changelog](./CHANGELOG.md). Details are in the [compatibility matrix](./docs/COMPATIBILITY.md).

## When something goes wrong

[docs/TROUBLESHOOTING.md](./docs/TROUBLESHOOTING.md) (Chinese): `Connection closed`, 401 / initialize error on the URL connection, `node not found`, `prefab_dirty`, a project script that will not attach and more. Q&A for AI assistants: [docs/FAQ-FOR-AGENTS.md](./docs/FAQ-FOR-AGENTS.md). When reporting, include the Creator version, plugin version, OS, AI client, self-test result and a redacted diagnosis; never paste a token or API key. Contact: <jimmymjing@gmail.com>.

[Quick start](./docs/QUICK_START.md) · [Upgrade](./docs/UPGRADE.md) · [Tool catalog](./docs/TOOL_CATALOG.md) · [Compatibility](./docs/COMPATIBILITY.md) · [Security model](./docs/SECURITY_MODEL.md) · [Acceptance](./docs/ACCEPTANCE.md) · [Changelog](./CHANGELOG.md) · [Security policy](./SECURITY.md) · [Trademarks](./TRADEMARKS.md)

Templates and public validation scripts are MIT licensed. Documentation and public images are licensed under CC BY 4.0. The product name, logo and commercial source are excluded; see [Trademarks](./TRADEMARKS.md).
