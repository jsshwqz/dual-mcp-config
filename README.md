# 双 MCP 配置包（cua-hub + a7s）

下载后按你用的客户端选一种装。两个 MCP：
- **cua-hub**：本机 stdio，`npx -y cua-hub serve --tools super`（8 个超级入口；52 个细粒度工具经 `skill` 的 discover 按关键词发现、invoke 按名调用，功能全开但不堆上下文，schema 约 1.9k token）。npm `cua-hub@latest = 0.3.3` 起含动态发现。
- **a7s**：远程 `https://a7s.ai/mcp`，OAuth 登录授权，只勾只读 `stats:read`，不要勾 `intelligence:spend` 与 `site:write`。账号用 Google 登录 a7s.ai 注册（免费、无需绑卡）。

## Claude Code
```bash
claude mcp add cua-hub -- npx -y cua-hub serve --tools super
claude mcp add --transport http a7s https://a7s.ai/mcp
```
或把本仓库 `.mcp.json` 放到项目根目录。

## Cursor / 通用 JSON 客户端
把 `.mcp.json` 的 `mcpServers` 内容合并进客户端的 MCP 配置文件。

## Codex（~/.codex/config.toml）
```toml
[mcp_servers.cua-hub]
command = "npx"
args = ["-y", "cua-hub", "serve", "--tools", "super"]

[mcp_servers.a7s]
url = "https://a7s.ai/mcp"
```

## 验收
1. cua-hub 工具数 = 8（super）；用 skill discover 能搜到细粒度工具（如搜 screenshot）。
2. a7s 授权后看不到计费（intelligence:spend）与写（site:write）工具。
3. 工具总数以实查为准（交接文档称只读 20，a7s 官网称 46，未授权前无法核实）。

## 安全
本仓库不含任何密钥。a7s 走 OAuth，不要把 API Key 写进配置文件提交到任何仓库。

## 工具管控
cua-hub 三档预算 super≤8 / core≤18 / all≤60，新增工具一进一出，CI 有 schema 预算守卫，禁止无上限堆工具。
