---
name: Product check integration
description: How product_page_issue and homepage_issue_product_ok statuses are derived and propagated across the monitoring stack.
---

## The rule
Two new OverallStatus values are integrated into the automatic monitoring lifecycle:
- `product_page_issue` — homepage is reachable but runProductCheck() returns failed/error
- `homepage_issue_product_ok` — homepage is down but runProductCheck() returns ok/warning

## Why
Product check was manual-only. Integrating it gives NOC operators a first-class status without a parallel monitoring system.

## How to apply

### engine.ts — applyProductCheckOverride()
- Called from runAndStoreCheck() AFTER applyShopOverride() and BEFORE DB insert.
- runFullCheck and runProductCheck start concurrently via `Promise.all` — cuts total time from base+product to max(base, product).
- Only runs when `site.productCheckEnabled` is true AND productResult.status is not "skipped" or "unknown".
- Persists productCheckResult to sitesTable (fire-and-forget) so the site-detail diagnostics page always shows current data.

### incidents.ts — isFailure
Both new statuses count as `isFailure` (open/update incidents). Severity is "warning" for both.
Incident types: product_page_issue → "product_page_issue"; homepage_issue_product_ok → "homepage_issue".

### alerts.ts — transition alerts
New alert blocks fire on FIRST transition into each new status (not_stable/cooldown style).
alertType: "product_page_issue" and "homepage_issue_product_ok", 30-min cooldown.

### sites.ts — buildSiteStatus()
- FAILURE_STATUSES Set includes "down", "product_page_issue", "homepage_issue_product_ok" for consecutive failure counting.
- uptime24h counts "up", "slow", "product_page_issue" as up (homepage reachable) but NOT "homepage_issue_product_ok".
- deriveDisplayStatus passes new statuses through unchanged (only "down" triggers not_stable).

### Generated types
Manually updated (not re-generated):
- lib/api-zod/src/generated/types/overallStatus.ts
- lib/api-zod/src/generated/api.ts (6 zod.enum calls — use node script with split/join for global replace)
- lib/api-client-react/src/generated/api.schemas.ts

### Frontend
- status-badge.tsx: product_page_issue = pink-600 + ShoppingCart icon; homepage_issue_product_ok = rose-700 + AlertTriangle
- dashboard.tsx StatsBar: product_page_issue grouped into degradedSites; homepage_issue_product_ok grouped into downSites
- console-events.ts: added "product" ConsoleEventType
