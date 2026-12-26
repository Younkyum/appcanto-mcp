# Installing Appcanto MCP in Cline / AI Coding Agents

Appcanto MCP is a hosted remote Streamable HTTP MCP server (`https://api.appcanto.com/mcp`). No local build, clone, or Node/Python runtime is required.

Current server version: `1.4.0`. Authentication uses a static personal Bearer key (`act_...`). OAuth 2.1 is not supported yet, so do not start an OAuth flow.

## Step 1: Ask the user for their Appcanto API key

Ask the user to create a personal API key (`act_...`) in the Appcanto iOS app or Web Console (`https://console.appcanto.com`) under **Settings > Integrations > Create API Key** (Finance read-only tier is recommended for analytics queries). Choose Admin only if the user wants to manage apps, keywords, or connections.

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

A Finance key lists 12 tools. An Admin key lists all 21.

## Available tools (21)

**Read-only (12, Finance and Admin keys):**

- Apps and metrics: `list_apps`, `get_metrics`, `get_subscriptions`
- Payouts and daily updates: `get_payouts`, `get_insights`, `list_alerts`
- Ranks and reviews: `get_ranks`, `list_reviews`
- App Store keywords: `list_keywords`, `get_keyword`, `get_keyword_advice`
- Revenue and GA4 flows: `list_flows`

**Management (9, Admin key only):**

- Apps and flows: `create_app`, `rename_app`, `attach_flow`, `detach_flow`
- App Store keywords: `add_keywords`, `remove_keyword`
- Platform connections: `create_connect_link`, `connect_app_store`, `connect_google_play`

Before calling a management tool, show the user what will change and get their confirmation. Prefer `create_connect_link` for connections, because it keeps store credentials out of the chat.

## Reading results (v1.4.0)

`list_apps`, `get_metrics`, `get_payouts`, and `get_subscriptions` include metadata about their numbers:

- `data_as_of`: when Appcanto last fetched the data (UTC). Quote this time when reporting numbers.
- `latest_finalized_report_date`: last closed reporting date, calculated from each platform's usual schedule. Later dates can still change.
- `sources`: the same dates per platform.
- `amount_basis`: currently always `estimated`, because settlement reports are not imported yet. Never present an amount as a confirmed payout. Omitted for non-money metrics.
- `fx_as_of`: most recent exchange-rate date used to convert amounts to KRW, or `null`. Omitted for non-money metrics.
- `comparison`: exact date ranges behind the month-to-date comparison (`list_apps` only).

All MCP amounts are in KRW. If the user wants another currency, say that you converted the amount and which rate you used.
