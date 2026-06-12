---
tags: [faq, user-management, permissions, rbac]
category: faq
source: User+Roles+&+Permissions.doc
---

# User Roles & Permissions

## Role Overview

### 1. Tenant Admin
Highest level of access. Manages all tenant-wide configurations, user roles, devices, and full content workflows.

- Full access to all features
- Create/edit/delete content
- Schedule and publish content
- Approve content
- Restart devices
- Manage devices and users
- View full activity logs

### 2. Project Admin
Manages content and device control within assigned network scope only.

- Full access to assigned network settings
- Can manage screens and scheduling
- Can approve and publish content
- **Cannot** manage tenant-wide user permissions
- Can restart devices

### 3. Content Creator
Creates and prepares content for approval. Cannot push content live without approval.

- Can schedule content
- Can edit scheduled content **before** approval
- **Cannot** publish content
- **Cannot** restart devices
- **Cannot** delete approved or published content
- All scheduled content goes into **Pending** status
- No access to Device Manager

### 4. Content Approver
Reviews and approves pending content.

- Can approve content scheduled by Content Creators
- Can schedule and publish their own content
- **Cannot** edit or delete content once published
- No access to Device Manager

### 5. Media Partner
Restricted access to monitor assigned campaigns.

- View-only access to own network campaigns and content
- **Cannot** schedule, edit, or publish content
- **Cannot** restart devices

### 6. Monitor User
Strictly for monitoring — no control permissions.

- View-only: real-time screen status and device status
- Can view live playback data
- **Cannot** schedule or approve content
- **Cannot** restart devices

## Quick Reference

| Feature | Tenant Admin | Project Admin | Content Creator | Content Approver | Media Partner | Monitor User |
|---------|:---:|:---:|:---:|:---:|:---:|:---:|
| Create/Edit Content | ✓ | ✓ | ✓ (pre-approval) | ✓ | ✗ | ✗ |
| Publish | ✓ | ✓ | ✗ | ✓ (own) | ✗ | ✗ |
| Approve | ✓ | ✓ | ✗ | ✓ | ✗ | ✗ |
| Restart Devices | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| Manage Users | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Device Manager | ✓ | ✓ | ✗ | ✗ | ✗ | ✓ (view) |

## Related Notes

- [[How-to-Create-a-User]]
- [[Create-a-Network]]
