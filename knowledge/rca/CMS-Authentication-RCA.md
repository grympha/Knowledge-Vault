---
tags: [rca, authentication, login, mfa, cms, root-cause]
category: rca
---

# RCA — CMS Authentication / Login Failure

This document identifies root causes behind users being unable to log into the LMX Content CMS platform.

## Root Causes

### 1. Incorrect Credentials
- **Cause:** Wrong username (email) or password entered
- **Effect:** Login rejected with authentication error
- **Common scenario:** User types personal email instead of registered work email; or Caps Lock active on password
- **Fix:** Use "Forgot Password" to reset; verify email address matches the one used at account creation

### 2. MFA Code Expired or Incorrect
- **Cause:** Google Authenticator or email OTP code entered after its 30-second validity window
- **Effect:** MFA step rejected; login fails even with correct password
- **Fix:** Wait for the next TOTP code cycle (30 seconds); ensure device clock is synced — MFA codes are time-based
- **Reference:** [[Enable-MFA-Tenant-Level]]

### 3. MFA Device Lost or Google Authenticator Cleared
- **Cause:** User's phone replaced, reset, or Google Authenticator data cleared; registered TOTP secret lost
- **Effect:** User can enter correct password but cannot pass MFA step; permanently locked out without admin intervention
- **Fix:** Tenant Admin must disable MFA for the affected user account; user re-enrols MFA
- **Prevention:** Save recovery codes at MFA setup time

### 4. Browser Cache or Cookie Conflict
- **Cause:** Stale session cookie or cached login state conflicts with a new login attempt
- **Effect:** Login page loops, shows errors, or redirects unexpectedly
- **Fix:** Open CMS in an incognito/private window; or clear browser cookies and cache for the CMS domain
- **Reference:** [[CMS-Platform-Stuck-on-Loading]]

### 5. Session Token Expired Without Graceful Redirect
- **Cause:** User session timed out server-side; client retains a stale token and attempts API calls that fail
- **Effect:** CMS appears to load but actions fail silently; user must log in again
- **Fix:** Log out explicitly and log back in; do not rely on back button after session timeout

### 6. Account Deactivated or Role Removed
- **Cause:** Tenant Admin deactivated the user account or removed the user's role/network access
- **Effect:** Login credentials are valid but access is denied at the authorisation layer
- **Example:** Employee moved to a different project; admin removed their network access before updating role
- **Fix:** Tenant Admin must reinstate the account or assign the correct role — see [[User-Roles-and-Permissions]]

### 7. Firewall or Network Blocking Auth Endpoints
- **Cause:** Venue or corporate network blocks HTTPS requests to CMS authentication servers
- **Effect:** Login request never reaches the server; page hangs or shows a generic error
- **Fix:** Test login from a mobile hotspot to rule out network restriction; whitelist CMS domains — see [[Firewall-and-Network-Requirements]]

### 8. CMS Platform Itself Unavailable
- **Cause:** Backend server outage, deployment failure, or database unavailability
- **Effect:** Login page loads but authentication cannot complete; all users affected simultaneously
- **Example:** MongoDB connection failure during a backend deployment prevents session creation
- **Fix:** Check CMS status with the DevOps/Infra team; this requires backend intervention
- **Reference:** [[CMS-Platform-Downtime-Backend-Error]]

### 9. Email Delivery Failure for OTP
- **Cause:** Email OTP for MFA or password reset sent to a spam folder, or email server delivery delayed
- **Effect:** User never receives login OTP or password reset link
- **Fix:** Check spam/junk folder; whitelist sender domain; use Google Authenticator instead of email OTP where possible

### 10. Account Not Yet Created
- **Cause:** User attempts to log in before Tenant Admin has created their account
- **Effect:** "User not found" or credential error at login
- **Fix:** Tenant Admin creates the user account — see [[How-to-Create-a-User]]

## Prevention

- Enforce Google Authenticator over email OTP for MFA (more reliable, not subject to email delivery delays)
- Require users to save recovery codes at MFA setup
- Document the admin escalation path for MFA lockout in the support runbook
- Set browser session timeout expectations in user onboarding documentation

## Related Notes

- [[Enable-MFA-Tenant-Level]]
- [[User-Roles-and-Permissions]]
- [[How-to-Create-a-User]]
- [[CMS-Platform-Stuck-on-Loading]]
- [[CMS-Platform-Downtime-Backend-Error]]
- [[Firewall-and-Network-Requirements]]
- [[Platform-Login-Failure-Incident]]
