---
name: midas-links-revenue-and-scale
description: Revenue optimization, traffic diagnostics, and cross-plugin scaling playbook for Midas Links — rank accounts by real Fanvue net revenue, diagnose Meta crawl spikes & geo conversion rates, optimize direct vs. 3-photo hop funnels, scale winners in bulk, and coordinate bio links with Midas Creator.
---

# Midas Links Revenue & Scaling Playbook

Use this skill when auditing performance, diagnosing traffic drops, optimizing conversion rates, or scaling creator bio links across a fleet of social accounts.

## 1. Executive Revenue & Funnel Audit

1. Call `overview_get` (default `7d`; also compare `today` or `30d` when spotting trends) for workspace-wide visitors, gos (outbound clicks), Fanvue subs, net revenue, and alerts.
2. Call `accounts_list` to pull per-account metrics and rank accounts by:
   - **Fanvue Net Revenue** (primary KPI)
   - **Subs & Revenue per Visitor** (funnel quality)
   - **Visitor → Go Conversion Rate** (landing/hop friction vs. direct link speed)
   - **Active vs. Quiet Accounts** (spot accounts that dropped to 0 visitors)
3. If the user suspects stale Fanvue numbers, run `fanvue_sync` first, then re-read `overview_get` / `accounts_list`.

## 2. Deep Account & Risk Diagnostics (`account_stats`)

Use `account_stats` to inspect specific dimensions on top earners or underperforming accounts:
- **`crawls`**: Watch for sudden spikes in Meta/Instagram crawler hits compared to normal daily baseline — an early warning sign before a domain gets burned. If crawls spike sharply, proactively check `domains_list` for a ready reserve domain and alert the user.
- **`country`**: Identify top-converting Tier-1 countries vs. zero-revenue traffic. Recommend geo-blocking or geo-redirecting low-value regions via `workspace_settings_update` (ask before changing global geo rules).
- **`device`, `app`, `browser`, `referrer`**: Check Instagram in-app browser vs. Safari/Chrome behavior and whether traffic is real human clicks or bot/scraper noise.
- **`conversions` & `channels`**: Compare bio vs. story vs. reel/comment funnel channels.
- **`ab`**: Evaluate funnel variants (Direct Link `hop: false` vs. 3-Photo Profile Hop `hop: true`) using real Fanvue revenue & go-rate rather than raw clicks alone.

## 3. Scaling Winning Funnels

When an account or model is converting strongly:
1. Check domain slot headroom with `domains_list` (keep at most **5 accounts per domain** for safety isolation; buy or connect a fresh domain before crossing slot limits).
2. Use `accounts_bulk_create` to spin up clean per-account bio links (each with its own automatic Fanvue tracking link when the model is mapped to Fanvue).
3. Use `use_root: true` (clean apex `https://domain.com`) for the single highest-priority flagship account on a domain, and clean handle-based `/slug` URLs for all other accounts on that domain.
4. Spot-check newly deployed URLs with `account_test` before handing the final copy-paste table to the user.

## 4. Cross-Plugin Workflow with Midas Creator

If the **Midas Creator** plugin (`midas_midas`) is also connected in the user's session:
1. Read active Instagram/Facebook handles and phone assignments from Midas Creator (`list_accounts`, `list_phones`).
2. Match handles to the right creator model in Midas Links (`models_list`) and check which handles do not yet have a Midas Links bio URL (`accounts_list`).
3. Create missing bio links in one batch with `accounts_bulk_create` (automatic Fanvue tracking included).
4. Return the clean mapping (`@handle → https://domain.com/slug → Fanvue tracking link`) and, if the user asks, coordinate updating bios or Link-Story pools using Midas Creator's tools — always keeping Midas Creator's own safety confirmations intact.
