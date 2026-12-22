# ToolSnap plugin for Antigravity

Deterministic web and document extraction for [Google Antigravity](https://antigravity.google)
(Antigravity CLI `agy`, Antigravity IDE, Antigravity 2.0), via the
[ToolSnap](https://toolsnap.app) MCP server: exact parsing instead of loading
raw pages into context (median ~98% fewer tokens than raw HTML). 50 tools, 36 of
them free.

## Install

```bash
git clone https://github.com/ToolSnap-app/toolsnap-antigravity-plugin ~/.gemini/antigravity-cli/plugins/toolsnap
agy plugin install ~/.gemini/antigravity-cli/plugins/toolsnap
```

ToolSnap is a remote MCP server (streamable HTTP) on Cloudflare: nothing runs
locally, and the free tools need no account or API key. The tool list shows a
curated core of 17 tools; the full catalog is one call away via `tool_catalog` +
`use_tool`.

Migrating from Gemini CLI and already had the
[ToolSnap Gemini CLI extension](https://github.com/ToolSnap-app/toolsnap-gemini-extension)
installed? Antigravity's first-launch onboarding auto-converts it to this same
plugin shape, with no separate install.

## What you get

- `fetch_extract`: a page's text, exact and clean, at a fraction of the tokens.
- `fetch_html`: clean DOM for rebuilding or migrating a page.
- `csv_query` / `json_query`: query a large dataset server-side; only matching rows return.
- `pdf_text_extract`, `rss_parse`, `sitemap_parse`, `fetch_metadata`, and more.

Discover everything with `tool_catalog`.

## Files on your machine

The plugin connects to a remote server, which cannot see your disk. To work with
local PDFs, CSVs and documents, run the local companion instead: the
[`toolsnap`](https://www.npmjs.com/package/toolsnap) package on npm (Node.js 20
or later). It reads files by path on your machine and forwards every other tool
to the server, so it takes the place of the plugin's connection.

Add it under `toolsnap_toolsnap`, the name Antigravity gives the plugin's server,
so that it replaces the remote connection instead of running next to it. Pass one
`--root` per folder it may read, then restart Antigravity:

```bash
agy mcp add toolsnap_toolsnap -- npx -y toolsnap --root ~/Documents/contracts
```

Or add the same entry to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "toolsnap_toolsnap": {
      "command": "npx",
      "args": ["-y", "toolsnap", "--root", "/Users/you/Documents/contracts"]
    }
  }
}
```

The plugin's rule stays active. To go back to the remote connection, run
`agy mcp remove toolsnap_toolsnap`. **Disable** in `/mcp` is not enough: in
Antigravity CLI 1.6.2 it leaves a plugin's server connected.

Online is the companion's default mode: an agent that can read local files and
also ask the server to fetch a URL could put what it read into that URL, and
`doc_find`, `doc_ask` and `doc_extract` with a local `path` send the document's
text to the server (never the file). For sensitive data, add `--offline`: only
the local tools, with no network connection of any kind. Folders, limits and
other options:
[`local/README.md`](https://github.com/ToolSnap-app/toolsnap-mcp/blob/main/local/README.md).

## Paid tools (optional)

14 tools cost money per call: rendered pages and screenshots, keyword research,
background removal, AI media, large-file queries and AI document tools. Call the
free `pricing` tool for current prices. Buy credits with a card at
<https://mcp.toolsnap.app/checkout>, then add your key to `mcp_config.json` in
this plugin's directory:

```json
{
  "mcpServers": {
    "toolsnap": {
      "serverUrl": "https://mcp.toolsnap.app/mcp",
      "headers": { "Authorization": "Bearer sk_live_..." }
    }
  }
}
```

For x402 (USDC on Base), point `command`/`args` at the local
[pay-proxy](https://github.com/ToolSnap-app/toolsnap-mcp#paid-tools--connect-through-the-pay-proxy)
instead of `serverUrl`.

## Links

- ToolSnap docs: <https://mcp.toolsnap.app/docs>
- ToolSnap server (source): <https://github.com/ToolSnap-app/toolsnap-mcp>

MIT licensed.
