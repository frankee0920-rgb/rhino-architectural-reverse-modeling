# Rhino MCP 首次连接 / First-run setup

此 Skill 是建模说明，不包含 Rhino、许可证或 MCP 服务。先确认当前 AI 会话运行在哪里，再检查它能否实际读取目标 Rhino 文档。已配置且可用就复用，不重装。

## 1. 先读，不改

在当前宿主的可用工具里寻找 Rhino MCP，不假定工具前缀。实际调用一次只读文档摘要（例如 `get_document_summary`，或已确认的等效工具），核对文档名或可用的路径和单位；多实例或文档不符时，先让用户确认。工具出现在列表、配置文件有条目或端口已打开，都不代表验证通过。已验证且会话、目标文档和连接没有变化时不重复跑；切换文档或重连后再核对。

| 状态 | 下一步 |
|---|---|
| 能读到目标文档 | 直接继续，不动配置。 |
| 有工具但调用失败 | 先确认 Rhino 已打开、桥已启动、连接端口与实例一致；不先重装。 |
| 本机缺配置、插件或启动器 | 只补缺的一项；先说明要装什么、从哪里来、改哪个配置及是否需要重启。用户确认后，在宿主有权限时协助操作，否则给手动步骤。 |
| 纯云端会话够不到本机 | 不在云沙箱里盲装，也不把云端的 localhost 当成用户电脑。切到运行 Rhino 的本地会话，或使用用户或管理员已配置并授权的远程连接。 |

## 2. 本地缺依赖时

以下示例针对与本文工具示例相符的 [jingcheng-chen/rhinomcp](https://github.com/jingcheng-chen/rhinomcp)。不同实现的命令和能力不通用；先复用能工作的实现。该示例的上游当前要求 Rhino 8.20+（Windows 或 macOS）及 .NET 8。安装或改配置前先核对上游版本说明和已有条目，避免覆盖、重复注册或自动更新现有环境。

1. 在运行 Rhino 的电脑上，在 Rhino 的 Package Manager 搜索 `rhinomcp` 并安装，保存手头工作后重启 Rhino。打开目标文档，在 Rhino 命令行运行 `mcpstart`；用 `mcpstatus` 核对文档、端口和连接。若插件不能加载，先按上游说明检查 Rhino 版本、.NET 和插件状态。
2. 检查本机是否已能运行 `uvx`；缺少才按 [uv 安装文档](https://docs.astral.sh/uv/getting-started/installation/) 补装。不自动执行远程安装脚本，不使用管理员权限作为默认方案。
3. 只在当前**本地**宿主新增缺失的 MCP 条目。已有同名配置先比较，不覆盖。下面是经用户确认后可采用的配置示例，默认连接本机，非默认端口时按 `mcpstatus` 核对后设置 `RHINO_MCP_PORT`。

| 本地宿主 | 示例 |
|---|---|
| Codex | `codex mcp add rhino --env RHINO_MCP_HOST=127.0.0.1 -- uvx rhinomcp` |
| Claude Code | `claude mcp add --transport stdio --env RHINO_MCP_HOST=127.0.0.1 rhino -- uvx rhinomcp` |
| Cursor 或兼容 JSON 配置的本地宿主 | 把下方 `rhino` 条目合并进宿主的 `mcpServers`；不替换整个文件。 |

```json
{
  "mcpServers": {
    "rhino": {
      "command": "uvx",
      "args": ["rhinomcp"],
      "env": { "RHINO_MCP_HOST": "127.0.0.1" }
    }
  }
}
```

4. 按宿主要求刷新 MCP 或重新启动会话，再执行第 1 节的只读检查。无法验证时，说明缺的是宿主工具、Rhino 插件、桥连接还是目标文档。可先继续理解输入、整理建模计划，但不声称已生成或保存模型。不擅自改用其他建模软件，不公开端口或自行建隧道。

## English quick path

Discover Rhino MCP in the current session; make a real read-only document summary call and confirm the intended document and units. Reuse a working setup. If the bridge is down, diagnose the app, bridge, port and document before reinstalling. If a local dependency is missing, propose the smallest change, list its source and wait for user approval before installation or configuration changes. Follow the upstream setup above and rerun the read-only check. A cloud-only session cannot reach desktop Rhino on localhost; use a local client or an existing authorized remote connection. Do not silently switch modeling applications or claim a delivered model while blocked.

For a first external acceptance run, use a disposable file and confirm a simple named solid can be saved, reopened and edited as a native `.3dm`. A successful read proves connectivity only, not model delivery.
