# Appcanto MCP Server

[![Appcanto MCP connector](https://glama.ai/mcp/connectors/io.github.Younkyum/appcanto-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Younkyum/appcanto-mcp)

English | [한국어](README.ko.md)

**Appcanto** is an app revenue, payout, and ASO analytics dashboard for indie developers and small app studios. The official **Appcanto MCP server** (`https://api.appcanto.com/mcp`) connects your **App Store Connect**, **Google Play**, **AdMob**, **AdSense**, and **Google Analytics 4 (GA4)** data directly to AI assistants, including **Claude Code**, **Claude Desktop**, **Cursor**, **Windsurf**, and **VS Code**, over stateless Streamable HTTP, with no local server installation required.

- **Server Version:** `1.4.0`
- **Remote Endpoint:** `https://api.appcanto.com/mcp`
- **Transport:** Streamable HTTP (stateless JSON-RPC 2.0 over `POST`)
- **MCP Protocol Versions:** `2025-06-18`, `2025-03-26`, `2024-11-05`
- **REST API Mirror (read-only):** `https://api.appcanto.com/v1/{endpoint}`
- **Auth:** Static personal Bearer key (`Authorization: Bearer act_...`). OAuth 2.1 is not supported yet.

---

## Quick Start

### 1. Create an Appcanto API Key

1. Sign in to the [Appcanto iOS app](https://apps.apple.com/app/id6839913002) or the [Appcanto Web Console](https://console.appcanto.com).
2. Open **Settings › Integrations** (`설정 › 통합`).
3. Click **Create API Key** and choose an access level:
   - **Finance (Read-only, recommended):** Read revenue, downloads, payouts, chart ranks, ASO keywords, reviews, subscriptions, GA4 usage, alerts, and daily insights.
   - **Admin (Read + Manage):** Everything in Finance, plus creating/renaming apps, organizing revenue/analytics flows, managing tracked keywords, and generating platform connection links.
4. Copy the generated token (`act_...`). You can create up to 10 keys per account and revoke any key at any time.

---

### 2. Connect Your AI Client

Replace `YOUR_API_KEY` with your `act_...` token.

#### Claude Code

```bash
claude mcp add --transport http appcanto https://api.appcanto.com/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

#### Cursor / Windsurf / VS Code

Add to `~/.cursor/mcp.json` (Cursor) or your editor's MCP configuration file:

```json
{
  "mcpServers": {
    "appcanto": {
      "type": "http",
      "url": "https://api.appcanto.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

#### Claude Desktop

Claude Desktop's local config launches stdio servers, so bridge the remote endpoint with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) (requires Node.js) in `claude_desktop_config.json`, then fully quit and reopen Claude Desktop:

```json
{
  "mcpServers": {
    "appcanto": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://api.appcanto.com/mcp",
        "--header",
        "Authorization: Bearer YOUR_API_KEY"
      ]
    }
  }
}
```

#### ChatGPT, Custom GPT Actions & Scripts (REST API)

Some hosted web connectors (such as ChatGPT / claude.ai custom connectors) only support OAuth or unauthenticated endpoints and cannot send a static `Authorization: Bearer` header. For Custom GPT Actions, Raycast/Shortcut automations, or scripts, every read-only tool is also available via plain HTTP `GET`:

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  "https://api.appcanto.com/v1/apps"

curl -H "Authorization: Bearer YOUR_API_KEY" \
  "https://api.appcanto.com/v1/metrics?metric=revenue&group_by=platform&from=2026-12-01&to=2026-12-20"
```

Available read-only REST paths: `/v1/apps`, `/v1/metrics`, `/v1/ranks`, `/v1/alerts`, `/v1/reviews`, `/v1/payouts`, `/v1/insights`, `/v1/flows`, `/v1/keywords`, `/v1/keyword`, `/v1/keyword-advice`, `/v1/subscriptions`.

---

## Available Tools

MCP and REST amounts are always returned in **KRW** (net of store fees), whatever display currency you use in the app. Amounts in other currencies are converted at each report date's exchange rate. Date ranges use **Korea Standard Time (KST, UTC+9)**; `data_as_of` is in UTC. If a workspace owner hides revenue on a shared app, revenue fields return `null`.

### Read-Only Tools (12, Finance & Admin Keys)

| Tool | Description | Key Parameters |
| --- | --- | --- |
| `list_apps` | Lists all accessible apps (owned and shared) with this month's vs. last month's same-period revenue, downloads, connected platforms, GA4 status, and watched chart ranks. | *(none)* |
| `get_metrics` | Aggregates revenue or usage metrics over a date range (default 30 days, max 400 days; Free plan returns last 90 days). | `metric` (`revenue`, `sales`, `ad_revenue`, `installs`, `active_users`, `new_users`, `sessions`, `engagement_seconds`), `from`, `to`, `app`, `group_by` (`day`, `month`, `app`, `platform`, `total`) |
| `get_ranks` | Returns App Store & Google Play top-100 chart rankings (`free`, `paid`, `grossing`) across 175 App Store / 171 Google Play countries, day-over-day rank deltas (`before`, `change`), summary, and watched alert ranks. | `app`, `store` (`app_store`, `play`), `country` (2-letter ISO), `chart` (`free`, `paid`, `grossing`), `limit` (1-300, default 50) |
| `list_alerts` | Returns recent rank-change, payout, and connection alerts in reverse chronological order. | `limit` (1-50, default 20) |
| `list_reviews` | Returns recent App Store & Google Play reviews (rating, title, body, country, app version) and country ratings *(Pro & Max plans)*. | `app`, `store` (`app_store`, `play`), `country`, `limit` (1-50, default 20) |
| `get_payouts` | Returns upcoming estimated payouts by platform with expected dates (App Store: 4th of +2 months; Google Play: 15th of +1 month; AdMob/AdSense: 21st of +1 month) and amounts. | `app` |
| `get_insights` | Returns daily automated insights covering spikes, drops, ad efficiency, and emerging markets *(Starter: 1/day, Pro & Max: up to 3/day)*. | *(none)* |
| `list_flows` | Lists revenue flows (App Store apps, Play apps, AdMob apps, AdSense sites) and GA4 streams. Defaults to unassigned flows. | `unassigned_only` (boolean, default `true`) |
| `list_keywords` | Lists tracked App Store search keywords with current rank (1-200; `201` = outside top 200), day-over-day change, top-3 apps, and workspace slot quota *(Starter 10 / Pro 50 / Max 200)*. | `app`, `country` |
| `get_keyword` | Returns historical search rank data (`7`, `30`, or `90` days) and the current top-5 competing apps for a tracked keyword. | `id` or `app` + `term` (+ `country`), `days` (`7`, `30`, `90`) |
| `get_keyword_advice` | Returns the latest AI ASO keyword recommendations generated in the Appcanto app (suggested terms, removal candidates, and 100-char keyword field draft) *(Pro & Max plans)*. | `app` *(required)*, `country` |
| `get_subscriptions` | Summarizes App Store & Google Play subscription metrics: active paid subscribers, free trials, billing issues, trial-to-paid conversion rate, renewals, voluntary/involuntary churn, cancel reasons, refunds, revenue, and daily series. | `app`, `from`, `to` |

### Freshness and Amount Metadata (v1.4.0)

`list_apps`, `get_metrics`, `get_payouts`, and `get_subscriptions` say how current their numbers are and how amounts were calculated. All v1.3.0 fields keep their names and shapes.

| Field | Meaning |
| --- | --- |
| `data_as_of` | When Appcanto last fetched the underlying data (ISO 8601, UTC), not the time of your request. With several connections, this is the oldest fetch time; `null` if any is unknown. `list_apps` also returns it per app. |
| `latest_finalized_report_date` | Last date whose platform reporting period should be closed. Appcanto calculates it from each platform's usual reporting schedule; it is not a confirmation sent by the platform. Later dates can still change. With several connections, this is the earliest date; `null` if any is unknown. `list_apps` also returns it per app. |
| `sources[]` | The same information per platform: `provider`, `data_as_of`, `latest_report_date` (last date with report data), and `latest_finalized_report_date`. |
| `amount_basis` | `estimated` or `settled`. **Currently always `estimated`**, because Appcanto does not import settlement reports yet. Omitted for non-money metrics. `get_payouts` also returns it per payout. |
| `fx_as_of` | Most recent exchange-rate date used to convert amounts to KRW. `null` if nothing was converted or the rate date could not be checked. Each day's amount uses that day's rate; the `fx` object has the date range and method. Omitted for non-money metrics. |
| `comparison` | `list_apps` only. The exact `from`, `to`, and `days` of the `current` and `previous` month-to-date periods, in the `Asia/Seoul` time zone. |

- A date on or before `latest_finalized_report_date` does not mean the amount equals your bank deposit. Check `amount_basis` for that.
- In `get_payouts`, `settled` is a calendar rule about the earning month. It does not mean the amount is confirmed.

Shortened `get_metrics` example (illustrative values):

```json
{
  "metric": "revenue",
  "from": "2026-12-01",
  "to": "2026-12-20",
  "unit": "KRW",
  "total": 1250000,
  "data_as_of": "2026-12-20T03:00:00.000Z",
  "latest_finalized_report_date": "2026-11-30",
  "sources": [
    {
      "provider": "admob",
      "data_as_of": "2026-12-20T03:00:00.000Z",
      "latest_report_date": "2026-12-19",
      "latest_finalized_report_date": "2026-11-30"
    }
  ],
  "amount_basis": "estimated",
  "fx_as_of": "2026-12-19"
}
```

### Management Tools (9, Admin Key Only)

Admin tools require an **Admin** API key and workspace editor/owner permissions. The server instructs AI clients to confirm every write action with you before executing.

| Tool | Description | Key Parameters |
| --- | --- | --- |
| `create_app` | Creates a new app in a workspace and optionally attaches revenue or GA4 flows (respects plan app limits). | `name` *(required)*, `flows[]`, `workspace` |
| `rename_app` | Renames an existing app. | `app` *(required)*, `name` *(required)* |
| `attach_flow` | Attaches a revenue flow or GA4 stream to an app within the same workspace. | `flow` *(required)*, `app` *(required)* |
| `detach_flow` | Detaches a flow from an app without deleting its historical data. | `flow` *(required)* |
| `add_keywords` | Adds App Store search keywords across countries (respects workspace slot limits). | `app` *(required)*, `keywords[]` *(required)*, `countries[]` *(required)* |
| `remove_keyword` | Removes a tracked keyword for a country to free up a slot. | `id` or `app` + `term` (+ `country`) |
| `create_connect_link` | Generates a short-lived, account-bound URL (30 min for App Store, 10 min for Google OAuth) so you can connect a store/ad account without pasting keys into AI chat *(recommended, owner only)*. | `provider` (`asc`, `play`, `admob`, `adsense`, `ga4`), `bucket`, `fee_rate`, `workspace` |
| `connect_app_store` | Connects App Store Connect directly via API key credentials (validated with Apple and encrypted server-side; owner only). | `issuer_id`, `key_id`, `private_key`, `vendor_number`, `workspace` |
| `connect_google_play` | Connects Google Play directly via service account JSON and Play Console report bucket (validated and encrypted server-side; owner only). | `service_account`, `bucket`, `fee_rate`, `workspace` |

---

## Example Prompts

Once connected, try asking your AI assistant:

1. **Monthly revenue check:** *"Show me this month's revenue across all my apps and compare it to the same period last month."*
2. **Platform breakdown:** *"Compare my App Store, Google Play, and AdMob revenue over the last 30 days by platform."*
3. **Upcoming payouts:** *"When are my next App Store, Google Play, and AdMob payouts arriving, and how much is expected for each?"*
4. **Chart rank movers:** *"Which countries did my apps jump or drop the most in App Store and Google Play charts today?"*
5. **ASO keyword audit:** *"Check my tracked App Store keywords in the US and KR. Which ones improved over the last 30 days, and who ranks top 5?"*
6. **Subscription health:** *"Give me a 30-day subscription breakdown for [App Name]: trial conversion rate, renewals, churn, and top cancellation reasons."*
7. **Review triage:** *"Summarize the latest 1- and 2-star reviews for [App Name] and group recurring bugs or feature requests."*
8. **Morning briefing:** *"Pull today's Appcanto insights and recent alerts, and tell me what needs my attention first."*

---

## Security & Privacy

- **Read-Only by Default:** Choose a **Finance** API key if you only want AI tools to read numbers. No write tools are exposed.
- **No Destructive Operations:** Neither Finance nor Admin keys can delete apps, remove store connections, wipe revenue history, or trigger manual syncs.
- **Database Row-Level Security (RLS):** Every MCP request runs under PostgreSQL RLS as the token owner. Shared-app revenue masking is strictly enforced.
- **Zero Plaintext Token Storage:** API keys are stored as SHA-256 hashes on the server and can be deleted immediately from **Settings › Integrations**.
- **Tool Call Log:** Each tool call is logged on the server with the key's internal ID (`credential_id`), account ID, tool name, result, and duration. This record does not include the `act_...` key itself, tool arguments, or error messages, and `credential_id` is not part of tool responses.
- **Read-Only Store Scopes:** Upstream Google Play, AdMob, AdSense, and GA4 connections use read-only scopes; App Store Connect recommends a Finance-role team key. Store credentials are encrypted individually per connection.
- Read the full [Security Architecture](https://appcanto.com/en/security).

---

## Pricing Overview

MCP access works on **all Appcanto plans** (feature quotas such as history length, keyword slots, reviews, and daily insights follow your workspace plan):

| Plan | Monthly (USD) | Apps | Connections | History | Keyword Slots | Highlights |
| --- | --- | --- | --- | --- | --- | --- |
| **Free** | $0 | 1 | 2 | Last 90 days | 0 | Daily refresh, 1 viewer |
| **Starter** | $2.99 | 3 | 4 | Full | 10 | 3-hour refresh, rank & payout alerts, 1 insight/day, CSV export |
| **Pro** *(7-day free trial)* | $5.99 | 10 | 8 | Full | 50 | Hourly refresh, reviews, AI keyword advice, 3 insights/day |
| **Max** | $17.99 | 30 | 20 | Full | 200 | Unlimited viewers, editor invites, unlimited alert countries |

Yearly billing includes a discount. Prices can vary by country; the App Store or Google Play shows the final price. Full details: [appcanto.com/en/pricing](https://appcanto.com/en/pricing).

---

## Free Standalone Web Tools (No Sign-Up)

- **[2026-2027 App Store, Google Play & AdMob Payout Calendar](https://appcanto.com/en/payout-calendar):** Fiscal month windows and estimated payout dates across all three platforms.
- **[App Store & Google Play Fee Calculator](https://appcanto.com/en/fee-calculator):** Net take-home calculator for 15% Small Business Program vs 30% standard tier with regional VAT/GST.
- **[App Store 100-Character Keyword Field Checker](https://appcanto.com/en/aso-keyword-checker):** Spots duplicated title/subtitle words and wasted spaces before submitting a release.
- **[AI Agent Auto-Install Guide (`llms-install.md`)](llms-install.md):** Drop-in setup instructions for Cline, Claude Code, and Cursor.

---

## Links

- **Website:** [appcanto.com/en](https://appcanto.com/en) ([한국어](https://appcanto.com))
- **Web Console:** [console.appcanto.com](https://console.appcanto.com)
- **iOS App (App Store):** [Appcanto on the App Store](https://apps.apple.com/app/id6839913002)
- **Android Pre-registration:** [appcanto.com/en#waitlist](https://appcanto.com/en#waitlist)
- **Security:** [appcanto.com/en/security](https://appcanto.com/en/security)
- **2026-2027 Payout Calendar:** [appcanto.com/en/payout-calendar](https://appcanto.com/en/payout-calendar)
- **Pricing:** [appcanto.com/en/pricing](https://appcanto.com/en/pricing)
- **Support:** `support@appcanto.com`

## License

Documentation and configuration templates in this repository are licensed under the [MIT License](LICENSE).
