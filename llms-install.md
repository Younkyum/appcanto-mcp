# Installing Appcanto MCP in Cline / AI Coding Agents

Appcanto MCP is a hosted remote Streamable HTTP MCP server (`https://api.appcanto.com/mcp`). No local build, clone, or Node/Python runtime is required.

## Step 1: Ask the user for their Appcanto API key

Ask the user to create a personal API key (`act_...`) in the Appcanto iOS app or Web Console (`https://console.appcanto.com`) under **Settings > Integrations > Create API Key** (Finance read-only tier is recommended for analytics queries).

## Step 2: Add the remote MCP server configuration

Add the following entry to the MCP client settings (such as `cline_mcp_settings.json`, `~/.cursor/mcp.json`, or Claude Code):

```json
{
  "mcpServers": {
    "appcanto": {
      "type": "streamableHttp",
      "url": "https://api.appcanto.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APPCANTO_API_KEY"
      }
    }
  }
}
```

## Step 3: Verify connection

Call `list_apps` to verify authentication and list the user's connected apps.
