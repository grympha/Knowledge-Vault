---
tags: [incident-library, authentication, login, cms-access, mfa]
category: incident-library
---

# Incident — Platform Login Failure: Users Cannot Access CMS

**Severity:** High (single user) / Critical (all users)
**Impact:** One or more users cannot authenticate and access the CMS platform

## Incident Summary

Users report being unable to log into the LMX Content CMS. The issue may affect a single user (credential or MFA issue) or all users simultaneously (backend authentication service failure). Blocked access prevents content management, scheduling, and device monitoring.

## Incident Classification

| Type | Scope | Likely Cause |
|------|-------|-------------|
| **Single user — wrong credentials** | Individual | Forgotten password, wrong email, Caps Lock |
| **Single user — MFA locked** | Individual | Lost authenticator device, expired OTP |
| **Single user — access revoked** | Individual | Admin deactivated account or removed role |
| **All users — platform down** | All | Backend auth service failure, database outage |

## Diagnosis Steps

### Step 1 — Determine Scope
1. Ask: can any other user log in?
2. If yes → single-user issue (proceed to Steps 2–4)
3. If no → platform-wide failure (skip to Step 5)

### Step 2 — Basic Credential Check (Single User)
1. Confirm the email address matches the registered account
2. Try password reset via "Forgot Password" link
3. Open CMS in incognito mode to rule out browser cache issues
4. Test on a different browser or device

### Step 3 — MFA Issues (Single User)
1. If MFA is enabled and OTP is failing:
   - Wait for the next 30-second TOTP cycle
   - Verify device clock is correctly synced (MFA codes are time-sensitive)
   - If authenticator app was reset or phone replaced → Tenant Admin must disable MFA for this user
2. If email OTP not arriving → check spam folder; ask admin to resend
- **Reference:** [[Enable-MFA-Tenant-Level]]

### Step 4 — Account Access Check (Single User)
1. Tenant Admin logs in → navigate to User Management
2. Verify user account is Active (not deactivated)
3. Verify user has a role assigned with access to the required network
4. Reinstate access if needed — see [[User-Roles-and-Permissions]]

### Step 5 — Platform-Wide Failure Investigation
1. Try logging in from multiple devices and networks (mobile hotspot, different ISP)
2. If login fails everywhere → escalate to DevOps immediately
3. Check CMS backend services: auth server, database connectivity, session service
4. Review server logs for auth endpoint errors (401, 500, timeout)
- **Reference:** [[CMS-Platform-Downtime-Backend-Error]]

## Resolution Actions

| Cause | Resolution |
|-------|-----------|
| Wrong password | User resets password via Forgot Password |
| MFA locked out | Tenant Admin disables MFA; user re-enrols |
| Account deactivated | Tenant Admin reactivates user account |
| Role/network access removed | Tenant Admin reassigns role |
| Platform-wide auth failure | DevOps restores auth service / database connectivity |

## Post-Incident Actions

1. Confirm affected users can log in successfully
2. If MFA-related: remind all users to store recovery codes
3. If platform-wide: document the outage duration and add to incident log
4. Review whether backup admin account exists for emergency access

## Prevention

- Every tenant should have at least 2 Tenant Admin accounts to handle lockouts
- Require MFA recovery code storage at setup time — see [[Enable-MFA-Tenant-Level]]
- Document escalation path for auth failures in the support runbook
- Implement health monitoring on the CMS auth endpoint

## Related Notes

- [[CMS-Authentication-RCA]]
- [[Enable-MFA-Tenant-Level]]
- [[User-Roles-and-Permissions]]
- [[How-to-Create-a-User]]
- [[CMS-Platform-Stuck-on-Loading]]
- [[CMS-Platform-Downtime-Backend-Error]]
