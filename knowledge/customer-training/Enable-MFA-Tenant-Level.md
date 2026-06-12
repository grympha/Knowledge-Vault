---
tags: [customer-training, mfa, security, authentication]
category: customer-training
source: Enable+Multi-Factor+Authentication+(MFA)+–+Tenant+Level.doc
---

# Enable Multi-Factor Authentication (MFA) — Tenant Level

## Step 1 — Enable MFA for the Tenant

1. Login to the LMX Dashboard
2. Go to **My Account → Edit**
3. Enable the **MFA toggle**
4. Choose: **Google Authenticator** or **Email Authentication**
5. Click **Update**
6. You will be logged out and redirected to the login screen

---

## Option A — Google Authenticator Setup

### Step 2 — Install the Authenticator App

Download the **"Authenticator"** app on your phone or PC (also available as a Chrome Extension).

### Step 3 — Scan or Enter the Security Code

Open the app → scan the QR code, or enter manually:
1. Click **Edit → + (plus icon) → Manual entry**
2. Enter:
   - **Secret Code** from LMX
   - **Issuer** (e.g., your username)

### Step 4 — Enter Verification Code

1. Copy the 6-digit code from the app
2. Paste into the text box on LMX
3. Click **Continue** — MFA is now enabled

### Step 5 — Save Recovery Codes

1. Click **Download** to save a file with **10 one-time recovery codes**
2. Click **Done**

---

## Option B — Email Authentication

### Step 2 — Choose "Add Email"

1. Click **Continue**
2. A 6-digit verification code is sent to your email

### Step 3 — Enter Verification Code

1. Paste the code into the text box
2. Click **Continue** — Email MFA is now enabled

---

## Login Experience After MFA Setup

Upon future logins:
1. Enter username and password
2. Provide the 6-digit code via:
   - Google Authenticator, **or**
   - Email OTP (valid for 10 minutes)
3. Recovery codes can be used if needed

## Related Notes

- [[How-to-Create-a-User]]
- [[User-Roles-and-Permissions]]
