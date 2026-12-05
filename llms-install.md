# Installing the Respira WordPress MCP server (for AI agents)

This server connects an AI agent to a WordPress site that runs the Respira plugin. It cannot work on its own: the site needs the plugin and a Respira API key.

## 1. Ask the user for two values

- `WORDPRESS_URL`: the site address, for example `https://example.com` (include the subfolder for a subfolder install).
- `WORDPRESS_API_KEY`: a key that starts with `respira_`. The user creates it in wp-admin under **Respira > API Keys** after installing the plugin from https://www.respira.press/plugin. A licence or the free trial is required.

Never invent these values and never print the key back in full.

## 2. Add the server to the MCP settings

```json
{
  "mcpServers": {
    "respira-wordpress": {
      "command": "npx",
      "args": ["-y", "@respira/wordpress-mcp-server"],
      "env": {
        "WORDPRESS_URL": "https://example.com",
        "WORDPRESS_API_KEY": "respira_..."
      }
    }
  }
}
```

Node.js 20 or newer is required. For several sites, use `RESPIRA_CONFIG_FILE` (path to a config JSON) instead of the two variables; run `npx @respira/wordpress-mcp-server --setup` to create it interactively.

## 3. Check the connection

Call `respira_get_site_context`. A working setup returns the site name, theme and page builder. If it fails, call `respira_diagnose_connection` and show the user its answer.

## Notes for the agent

- Edits to a published page land on a draft copy first; publish with `respira_approve_duplicate` only after the user says yes.
- Every page write saves a snapshot; `respira_restore_snapshot` undoes it.
- If `npx` fails with `ENOENT` errors, the npx cache is damaged: run `npm cache clean --force` or install globally with `npm i -g @respira/wordpress-mcp-server` and use `respira-wordpress-mcp` as the command.
