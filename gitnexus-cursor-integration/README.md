# GitNexus — Cursor integration

Cursor plugin that brings GitNexus code intelligence into the agent loop.

> **Requires Cursor 2.4+ and a GitNexus index.**

## What you get

| Layer | What it does | How it's installed |
|-------|--------------|-------------------|
| **MCP** | `gitnexus` MCP server with 17+ tools (`query`, `context`, `impact`, `detect_changes`, `rename`, …) | Plugin `mcp.json` — runs `npx -y gitnexus mcp` |
| **Rules** | Always-on guidance to run impact analysis before editing symbols | `rules/gitnexus-always.mdc` |
| **Skills** | Markdown skills for exploring, debugging, impact analysis, refactoring, PR review | `skills/*/SKILL.md` |
| **Commands** | Slash-style commands for impact and analyze | `commands/` |
| **Agents** | `gitnexus-impact-reviewer` subagent for focused blast-radius review | `agents/` |
| **Hooks** | `postToolUse` hook that enriches `Shell` / `Read` / `Grep` with graph context | `hooks/hooks.json` |

## Install

### Option 1: Install from local repo (recommended while developing)

```bash
# From the GitNexus repo root
ln -s "$(pwd)/gitnexus-cursor-integration" ~/.cursor/plugins/local/gitnexus
```

Restart Cursor. The plugin loads from `~/.cursor/plugins/local/gitnexus`.

### Option 2: Let `npx gitnexus setup` install it

Run `npx gitnexus setup` and select **Cursor**. It will:

- Write the MCP entry to `~/.cursor/mcp.json`
- Copy skills to `~/.cursor/skills/gitnexus/`
- Print instructions for linking this plugin directory.

### Option 3: Marketplace (future)

When published, install from Cursor's plugin marketplace.

## MCP modes

The plugin ships a **stdio** MCP entry by default: it runs `npx -y gitnexus mcp`. This works without a pre-running server, but the first call may be slow while `npx` resolves the package.

To use a **faster/pinned binary**, run `npx gitnexus setup cursor` once — it writes a global `~/.cursor/mcp.json` entry pointing at your installed `gitnexus` binary. You can then disable the plugin's built-in MCP by deleting or renaming `mcp.json` in this directory.

To use **HTTP/SSE**, start the server separately:

```bash
gitnexus mcp --http --port 3000 --auth-token "$(openssl rand -hex 16)"
```

Then replace the plugin's `mcp.json` with:

```json
{
  "mcpServers": {
    "gitnexus": {
      "url": "http://127.0.0.1:3000/mcp",
      "headers": {
        "Authorization": "Bearer ${env:GITNEXUS_MCP_TOKEN}"
      }
    }
  }
}
```

## Project hooks

The plugin's `hooks/hooks.json` is loaded globally by Cursor. It fires in any workspace. The hook script receives the project `cwd` in the event payload and runs `gitnexus augment` against the project index.

## Verify

1. Index a project: `cd <repo> && npx gitnexus analyze`
2. Restart Cursor so it picks up the plugin.
3. Open the Cursor **Customize** panel → **Plugins** → confirm **GitNexus** is listed.
4. Ask the agent: "What breaks if I change `runFullAnalysis`?" It should call `gitnexus_impact`.
5. Trigger a `Read` or `Shell rg` — the hook appends a `[GitNexus]` block to the tool result.

## Troubleshooting

- **Plugin not loading** — Confirm the symlink points to `~/.cursor/plugins/local/gitnexus` and restart Cursor. Check Cursor's **Plugins** output channel for parse errors.
- **MCP not connecting** — Open **Output → MCP Logs**. If `npx` is slow, run `gitnexus setup cursor` to use a pinned binary instead.
- **Hooks not firing** — The plugin hooks are global. Verify `hooks/hooks.json` exists and the `command` resolves relative to the plugin directory.
- **No augmentation** — Set `GITNEXUS_DEBUG=1` and run a `Read` / `Grep` / `Shell rg` call; the hook logs its stdin payload to stderr.
