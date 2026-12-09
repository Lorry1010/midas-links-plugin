---
name: midas-links-domains-and-burn
description: Domain lifecycle & emergency burn-swap runbook for Midas Links — BYO-Cloudflare readiness checks, domain suggestions & live quotes, confirmed in-app purchases, external registrar connects, visual hop-page fingerprint refreshes, and zero-downtime burn swaps with bio checklists.
---

# Midas Links Domains & Burn-Swap Playbook

Use this skill whenever the user wants to find, buy, connect, refresh, audit, or swap a domain in **Midas Links**.

## 1. Pre-Flight Check (Always First)

1. Call `cloudflare_status` to check whether in-app Cloudflare Registrar purchasing is active (`can_buy_registrar`) and how the workspace's Cloudflare connection is configured.
2. Call `domains_list` to inspect all active, pending, reserve, and burned domains, their slot usage (`slots_used / slots_max`), health status, and model assignment.

## 2. Buying a New Domain In-App (Strict 2-Step Gate)

1. Check `can_buy_registrar` from `cloudflare_status`:
   - If `false`: Do NOT attempt `domain_buy`. Guide the user to **Dashboard → Settings → Cloudflare** to connect their own Cloudflare account (takes ~60 seconds with the pre-filled token link), OR offer to connect an externally bought domain via `domain_connect`.
2. Discover candidates:
   - Use `domains_suggest` (pass creator name / vibe / TLD preferences) or `domains_check` for specific user-supplied domain names.
   - Prefer clean, short, memorable `.com` domains that look natural in an Instagram/TikTok bio and have zero spam keywords.
3. Get a live price quote:
   - Call `domain_buy_quote` for the selected domain(s).
   - Present the **exact domain name**, **registrar price (USD/year)**, and **intended model/reserve assignment** clearly to the user.
4. **STOP and wait for explicit user approval.**
5. Only after the user explicitly confirms, call `domain_buy` with the exact `confirm_price_cents` from the quote (and `model_id` if assigning immediately, or omit to keep as a clean reserve domain).
6. Report the provisioning status and remind the user how many slots are ready once `status === "live"`.

## 3. Connecting an External Domain

If the user bought a domain at Namecheap, GoDaddy, Porkbun, or another registrar:
1. Call `domain_connect` with the domain name (and optional `model_id`).
2. Present the exact nameserver or CNAME/DNS instructions returned by the tool clearly in plain language.
3. Tell the user they can click **Check now** in Domains (or ask you to check via `domains_list`) once DNS propagates.

## 4. Reserve Hygiene & Visual Refresh

- **Reserve Buffer:** Keep at least **1–2 live reserve domains** ready so an emergency burn swap finishes in seconds instead of waiting on DNS/SSL propagation.
- **Visual Fingerprint Refresh (`domain_new_look`)**: If a domain's hop page looks stale or you want to rotate its visual HTML/CSS fingerprint without changing any social bio URLs, call `domain_new_look` on that domain.

## 5. Zero-Downtime Burn Swap Runbook

When a domain gets flagged/burned by Instagram/Meta, loses visitors suddenly, or triggers a burn alert:

1. **Inspect alerts & reserves:**
   - Call `alerts_list` and `domains_list`.
   - Confirm which domain is burned and verify a clean `live` reserve domain is available (if none is available, buy or connect a fresh domain first — see Sections 2–3).
2. **Preview first (Mandatory):**
   - Call `domain_burn_preview` on the burned domain.
   - Present clearly:
     - Affected social accounts & handles
     - Target reserve domain and exact new URLs
     - Forwarding setting (`forward_burned`: typically off to avoid linking the new clean domain to the burned one)
3. **STOP and wait for explicit user confirmation.**
4. **Execute swap:**
   - Call `domain_burn` once approved.
5. **Deliver Bio Update Checklist:**
   - Immediately call `bio_tasks_list` and present a crisp copy-paste table of every affected social handle + its **new live bio URL** so the user (or their VA / Midas Creator agent) can update each profile bio right away.
6. **Close the loop:**
   - As each bio is confirmed updated, call `bio_task_done`.
   - Once the swap is verified healthy (optionally spot-check with `account_test`), resolve the alert with `alert_resolve`.
