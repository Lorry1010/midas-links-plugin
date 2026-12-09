# Midas Links Plugin

Connect **Antigravity, Claude Code, Claude Desktop & Web, ChatGPT, Cursor, or Codex** to your live **Midas Links** workspace in 30 seconds — with native **OAuth 2.1 (Dynamic Client Registration + PKCE S256)** and **zero manual API keys**.

- **MCP Endpoint:** `https://links.midascreator.com/mcp`
- **Auth:** 1-click browser OAuth 2.1 sign-in (PKCE S256, automatic token rotation, instant disconnect in Dashboard → MCP & AI)
- **Bundled Skills (3 Operator Playbooks):**
  1. `midas-links-operator` — Workspace discovery, creator models, Fanvue creator mapping, single & bulk social bio link rollout (including root-domain vs. `/slug` coexistence), live link testing, and strict cost/destructive confirmation gates.
  2. `midas-links-domains-and-burn` — BYO-Cloudflare status check, domain suggestions, live quotes & confirmed purchases, external registrar connect, visual hop-page refreshes, and zero-downtime burn swaps with bio checklists.
  3. `midas-links-revenue-and-scale` — Real Fanvue net-revenue ranking, deep traffic/geo/crawl diagnostics, direct-link vs. 3-photo hop optimization, bulk winner rollout, and cross-plugin workflows with **Midas Creator**.

---

## 30-Second Install

### Antigravity (Plugin + Logo + All 3 Skills)
```bash
agy plugin install https://github.com/Lorry1010/midas-links-plugin
```
Then open **Customizations → Installed → Midas Links** and click **Authenticate** to complete 1-click OAuth 2.1 sign-in in your browser.

### Claude Code (Plugin + All 3 Skills)
In Claude Code, run:
```text
/plugin marketplace add Lorry1010/midas-links-plugin
/plugin install midas-links@midas-links
```
Or connect the MCP server only from your terminal:
```bash
claude mcp add --transport http midas-links https://links.midascreator.com/mcp
```
Then run `/mcp`, select `midas-links`, and click **Allow** in your browser.

### Claude Desktop & Web
1. Open **Settings → Connectors → Add custom connector**.
2. Name: `Midas Links`, URL: `https://links.midascreator.com/mcp`.
3. Click **Connect** and approve in your browser.

### ChatGPT (Desktop & Web)
1. Open **Settings → Apps & Connectors → Create connector**.
2. Name: `Midas Links`, URL: `https://links.midascreator.com/mcp`, Authentication: **OAuth**.
3. Click **Connect** and approve in your browser.

### Cursor
Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):
```json
{
  "mcpServers": {
    "midas-links": {
      "url": "https://links.midascreator.com/mcp"
    }
  }
}
```
Click **Connect** to complete OAuth 2.1 sign-in in your browser. Copy `skills/` from `https://github.com/Lorry1010/midas-links-plugin` into `.cursor/skills/` to enable all 3 playbooks.

### Codex
```bash
codex mcp add midas-links --url https://links.midascreator.com/mcp
codex mcp login midas-links
```

---

## Plan Requirements & Safety

- **Plan:** MCP & AI Agents are included on **Starter ($19/mo)**, **Pro ($49/mo)**, and **Agency ($129/mo)** plans.
- **Zero static secrets:** Never paste bearer tokens into chat or config files.
- **Cost & destructive confirmation gates:** Domain purchases always require `domain_buy_quote` first + explicit confirmation (`confirm_price_cents`). Burn swaps always require `domain_burn_preview` + explicit approval.
- **Strictly human-only (web dashboard only):** Stripe billing & checkout, team invites, Cloudflare API token connect/disconnect, Fanvue OAuth "Allow", token management, and Admin.
