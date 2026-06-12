---
tags: [troubleshooting, cms, loading, browser, network]
category: troubleshooting
source: CMS+Platform+Stuck+on+Loading+Page.doc
---

# CMS Platform Stuck on Loading Page

## Issue Statement

CMS page stuck on loading and does not progress past the loading screen.

## Possible Causes

1. Unstable network connection
2. Browser cache or session conflicts
3. Backend server error or timeout

## Troubleshooting Steps

### 1. Basic Browser Checks

| Check | Action |
|-------|--------|
| Try Incognito Mode | Open CMS in an incognito/private window |
| Clear Browser Cache | Manually clear cache and cookies |
| Hard Refresh | `Ctrl + Shift + R` (Windows) / `Cmd + Shift + R` (Mac) |
| Try a Different Browser | Verify if issue is browser-specific |

### 2. Network & Server Checks

| Check | Action |
|-------|--------|
| Check internet connection | Ensure the network is stable |
| Browser Console (F12 → Console) | Look for JavaScript errors |
| Network Tab (F12 → Network) | Check if requests are stuck or failing |
| Ping the server | `ping yourcmsdomain.com` in terminal to check connectivity |
| Check server logs | Look for errors in backend logs (e.g., HTTP 500 errors) |

## If Issue Is Escalated (Backend Error)

If multiple users report the CMS loading slowly simultaneously, this may indicate a backend server issue. Escalate to DevOps/Infra team.

See [[CMS-Platform-Downtime-Backend-Error]] for a documented example of a backend outage.

## Related Notes

- [[CMS-Platform-Downtime-Backend-Error]]
- [[Heartbeat-Mechanism]]
