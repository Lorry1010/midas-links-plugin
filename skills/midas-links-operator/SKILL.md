---
name: midas-links-operator
description: Safe core operations playbook for Midas Links — workspace discovery, creator models, Fanvue creator mapping, social bio link creation & bulk rollout (including root-domain vs. /slug coexistence), live link testing, workspace defaults, and strict cost/destructive confirmation gates.
---

# Midas Links Operator Playbook

Use this skill whenever operating a user's **Midas Links** workspace via the `midas-links` MCP server.

## 1. Session-Start Discovery (Always First)

Never guess workspace IDs, model IDs, domain IDs, or account IDs. Start by discovering live state:
1. Call `workspace_get` first to inspect plan tier (`free` / `starter` / `pro` / `agency` / `internal`), active limits, timezone, Cloudflare status, and Fanvue readiness.
   - If the workspace is on `free`, MCP access is paywalled — politely tell the user to upgrade to **Starter ($19/mo)** or higher in Dashboard → Billing.
2. Call `models_list`, `domains_list`, and `accounts_list` as needed for the user's request.

## 2. Hard Safety & Confirmation Gates

NEVER bypass these gates:
- **Domain Purchases (`domain_buy`)**: ALWAYS call `domain_buy_quote` first, display the exact domain name and live USD/year price, and wait for explicit user approval before calling `domain_buy` with `confirm_price_cents`.
- **Burn Swaps (`domain_burn`)**: ALWAYS call `domain_burn_preview` first, show every affected account and target reserve domain, and wait for explicit user approval.
- **Destructive Deletes**: ALWAYS confirm with the user before calling `account_delete`, `model_delete`, or `domain_delete` (explain what links or traffic will stop working).
- **Secrets**: Never ask the user to paste passwords, Stripe cards, or Cloudflare tokens into chat.

## 3. Strictly Human-Only Boundaries

These actions are intentionally blocked from MCP and must be done by the user in the Midas Links web dashboard (`https://links.midascreator.com`):
- **Stripe Billing & Plan Upgrades** (`Dashboard → Billing`)
- **Team Invites & Workspace Membership** (`Dashboard → Settings → Team`)
- **Cloudflare Credential Connect / Disconnect** (`Dashboard → Settings → Cloudflare`)
- **Fanvue OAuth "Allow" Consent** (`Dashboard → Settings → Fanvue`)
- **Manual API Token Creation / Revocation & OAuth App Disconnect** (`Dashboard → MCP & AI`)
- **Admin Controls**

When a task requires one of these, tell the user the exact dashboard menu path and wait for them to confirm completion before continuing.

## 4. Creator Models & Fanvue Mapping

1. List existing models with `models_list`. Create or update models via `model_create` / `model_update`.
2. Check Fanvue status via `fanvue_connections_list`.
   - If no Fanvue connection exists, instruct the user to connect Fanvue in **Dashboard → Settings → Fanvue** (1-click OAuth).
   - To pull newly added agency creators, call `fanvue_creators_refresh`.
   - Map a Fanvue creator to a Midas Links model with `fanvue_creator_map` (or unlink via `fanvue_creator_unmap`).
   - Trigger an on-demand stats sync with `fanvue_sync` when the user wants fresh subscriber & net-revenue numbers right away.
3. Once a model is mapped to Fanvue, new accounts created under that model automatically get dedicated Fanvue tracking links (zero manual tracking URL setup).

## 5. Social Bio Links & Bulk Rollout

- **Single link:** `account_create` (specify `model_id`, `platform`, `handle`, optional `domain_id`, `slug`, `use_root`, `hop`, `destination_url`).
- **Batch rollout:** `accounts_bulk_create` to create multiple social account links in one call while automatically respecting `slots_per_domain` (recommended: **5 accounts/domain** to keep Meta blast radius tiny).
- **Root Domain vs. `/slug` Coexistence (Option B):**
  - Each live domain can have **one flagship account on the clean root domain** (`use_root: true` → `https://domain.com`) while all other accounts on the same domain coexist cleanly on `https://domain.com/<slug>`.
  - When updating an existing account to `use_root: true` via `account_update`, Midas Links automatically installs a 301 redirect from its old `/slug` so existing bio clicks never break.
  - Only use `use_root: true` when the user wants the flagship/main account to show the bare domain without a slug.
- **Updates & Maintenance:**
  - Edit handle, slug, root toggle, destination URL, or hop mode (`hop: false` direct deep-link vs. `hop: true` 3-photo profile page) with `account_update`.
  - Move an account to another live domain with `account_move`.
  - Temporarily disable or re-enable traffic with `account_pause` / `account_resume`.
- **Live Verification:** After creating or updating a critical bio link, run `account_test` to confirm DNS, SSL, edge routing, and destination redirect health, then return clean ready-to-paste URLs to the user.

## 6. Workspace Defaults

Use `workspace_settings_update` for safe operational tuning:
- `slots_per_domain` (recommended `5`, options `5` / `10` / `25` / `200`)
- `spare_domains` (recommended at least `1` clean reserve domain per active creator cluster)
- `separate_models` (keep different creators isolated on separate domains)
- `forward_burned` (usually `false` so burned domains do not leak link equity to fresh reserve domains)
- `timezone` and geo rules (block/redirect non-converting countries)
