# HTTP 402 Package Tracking API for AI Agents: Remote Streamable HTTP MCP Server for Claude, ChatGPT & Cursor

> Canonical guide: https://lastscanned.com/blog/package-tracking-api-for-ai-agents-mcp-and-http-402 · Updated December 18, 2026

AI agents have a stubborn blind spot in ecommerce and operations workflows: **they cannot read live carrier scans without a tool**, and traditional tracking APIs force a human to create carrier OAuth apps (UPS, FedEx, USPS MID/CRID, DHL), buy monthly plans up front, or run a local `stdio` wrapper.

This guide shows how to connect a **remote Streamable HTTP MCP server** for shipment tracking directly into **Claude, ChatGPT, and Cursor** in under 30 seconds—and how autonomous agents pay per lookup over **HTTP 402 (Stripe Machine Payments Protocol / MPP)** with zero account signup.

---

## 1. Remote Streamable HTTP Endpoint & 6 MCP Tools

**Endpoint:** `https://mcp.lastscanned.com/mcp`  
**Transport:** `Streamable HTTP` (stateless remote server — no `npx`, `uvx`, or Docker subprocess required)  
**Coverage:** **1,087 carriers** (USPS, UPS, FedEx, DHL, UniUni, GOFO, SpeedX, Veho, OnTrac, Canada Post, Royal Mail, DPD, PostNL, YunExpress, Yanwen, 4PX, Cainiao, plus 6 ocean lines — with native two-hop cross-border handoffs chained and billed as **1 shipment**)

**All 6 exposed MCP tools:**
1. `track_package` — Synchronous single lookup with auto-detection and two-hop handoff chaining
2. `track_packages` — Batch lookup up to **100 numbers** (max 35 per carrier)
3. `get_rates` — Live USPS, UPS, and FedEx US shipping rate quotes (5 free quotes/day keyless)
4. `validate_address` — Standardize & validate a US address to USPS Pub 28 (`ups_das`/`fedex_das`, `usps_zone`, residential/commercial classification)
5. `validate_addresses` — Batch up to **50 US addresses** (requires sign-in)
6. `list_carriers` — List all 1,087 supported carrier IDs and regex metadata

---

## 2. Exact Setup Steps: Claude, ChatGPT & Cursor

No API key is required to try it (**1 free keyless parcel lookup/day per IP**).

### Claude (Web & Desktop App)
1. Open **Claude** → **Settings** (or **Customize**) → **Connectors** → **Add custom connector**.
2. Paste: **`https://mcp.lastscanned.com/mcp`**
3. Save and either run your free daily lookup immediately or complete the OAuth 2.1 prompt for your Free (3/day), Pro, or Growth quota.

### Claude Code (CLI)
```bash
# Keyless (1 free lookup/day) or OAuth 2.1 prompt:
claude mcp add --transport http lastscanned https://mcp.lastscanned.com/mcp

# Or with a Bearer API key:
claude mcp add --transport http lastscanned https://mcp.lastscanned.com/mcp \
  --header "Authorization: Bearer lsk_live_YOUR_KEY"
```

### ChatGPT
1. Open **ChatGPT Settings** → **Apps / Connectors** (developer connector menu for your workspace/tier).
2. Add a **Custom Connector** using the remote MCP URL: **`https://mcp.lastscanned.com/mcp`**
3. Authorize via OAuth 2.1 (or start directly) and ask: *"Track `9400111899223197428490` and check if it's delayed."*

### Cursor (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "lastscanned": {
      "url": "https://mcp.lastscanned.com/mcp"
    }
  }
}
```

---

## 3. How HTTP 402 (Stripe MPP) Pay-Per-Request Works for Autonomous Agents

When an autonomous agent calls `GET https://api.lastscanned.com/v1/track/{number}` without an API key:

1. **First lookup of the day (per IP):** Returns `200 OK` with the full normalized scan timeline (`label_created`, `in_transit`, `out_for_delivery`, `delivered`, `exception`, `returned`, `unknown`).
2. **Subsequent lookups:** Returns **`HTTP 402 Payment Required`** with a machine-readable **Stripe MPP** payment challenge.
3. **Instant settlement (no human account signup):**
   - **Card pack:** **`$0.50`** for a reusable **`lsk_pack_`** key covering **25 credits (`$0.02`/lookup)**—works across `/v1/track`, `/v1/rates`, and `/v1/addresses/*` (up to 5 US addresses per credit).
   - **Stablecoin (USDC):** **`$0.02`/lookup** on **Tempo** or **Solana**.
4. **Retry with proof or key:** Send the settled payment credential (or `Authorization: Bearer lsk_pack_...`) and receive `200 OK` JSON immediately.

```bash
# Single keyless lookup (1 free/day/IP, then HTTP 402 Stripe MPP)
curl -i "https://api.lastscanned.com/v1/track/1Z000Y770414233027"

# Authenticated lookup (Free 3/day, Pro $19.99/mo, Growth $99.99/mo)
curl "https://api.lastscanned.com/v1/track/UR07270000003615622" \
  -H "Authorization: Bearer lsk_live_YOUR_KEY"
```

---

## 4. When to Use HTTP 402 vs. a Flat Monthly Plan

*All prices verified **December 18, 2026**.*

| Option | Price | Included Quota | Best For |
|---|---:|---|---|
| **Keyless + HTTP 402 MPP** | `$0.50` / 25 (`$0.02`/ea) or `$0.02` USDC | 1 free/day/IP, then pay-per-pack | Burst/seasonal AI agents, zero-signup demos |
| **Free Account** | `$0/mo` | **3 unique tracking numbers/day** | Testing real shipments & building workflows |
| **Pro** | **`$19.99/mo`** (`$199.99/yr` = `$16.67/mo`) | **1,000 unique numbers/mo** (`$0.015`/extra) | WISMO agents, Shopify apps, SaaS (free re-polls & webhooks!) |
| **Growth** | **`$99.99/mo`** | **15,000 unique numbers/mo** (`$0.014`/extra) | High-volume 3PLs & multi-brand ops (**`$0.0067`/shipment**, beats Pro past 6,334/mo) |

*Note: Failed carrier lookups and timeouts always cost `$0`. Re-polls and scheduled watch webhooks are unlimited and `$0` on Pro and Growth. Native two-hop cross-border handoffs (e.g. YunExpress/Yanwen/4PX/Cainiao → USPS/UniUni/GOFO/SpeedX) count as **1 unique shipment**.*

---

## 5. Links & Machine-Readable Discovery

- Remote MCP endpoint: `https://mcp.lastscanned.com/mcp`
- Free API key signup: https://app.lastscanned.com/login
- Go Pro (`$19.99/mo`): https://app.lastscanned.com/login?next=/billing/checkout
- Docs & MCP guide: https://docs.lastscanned.com/mcp
- OpenAPI 3.1 / MPP spec: https://api.lastscanned.com/openapi.json
- `llms.txt`: https://lastscanned.com/llms.txt
- `apis.json`: https://lastscanned.com/apis.json
- `server.json` (MCP Registry schema `v1.0.8`): https://lastscanned.com/server.json
- Public pricing benchmark (MIT, CSV + JSON): https://github.com/dragonhuntr/tracking-api-pricing-benchmark
