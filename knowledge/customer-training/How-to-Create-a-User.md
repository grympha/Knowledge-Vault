---
tags: [customer-training, user-management, setup, cms]
category: customer-training
source: How+to+Create+a+User.doc
---

# How to Create a User

MW Content supports **role-based access control (RBAC)** — only a **Tenant Admin** can create and manage users.

## How to Create a User

1. Navigate to: **Setup → User**
2. Click **Create User**
3. Fill in details:

| Field | Required | Description |
|-------|----------|-------------|
| Username | ✓ | Username for login |
| Email | ✓ | Email address (also used for login) |
| First Name | ✓ | User's first name |
| Last Name | ✓ | User's last name |
| User Type | ✓ | Role: Tenant Admin, Project Admin, etc. |
| Language | ✓ | Preferred language |
| Status | ✓ | Enable or disable account |

4. Click **Add** to save

## Available User Roles

| Role | Access Scope |
|------|--------------|
| **Tenant Admin** | Full access — devices, users, content, all networks |
| **Project Admin** | Full access limited to assigned networks |
| **Content Creator** | Upload and schedule content; no publish/approve access |
| **Content Approver** | Approve/reject scheduled content; cannot publish post-approval |
| **Media Partner** | View and manage assigned playlists only |
| **Monitor User** | View-only — device status, real-time monitoring, remote restart |

> Only Tenant Admins can create or assign users to roles.

## User Management Actions

| Action | Description |
|--------|-------------|
| Edit | Modify name, role, or network access |
| Deactivate | Temporarily disable login |
| Reset Password | Send password reset to user |
| Delete | Permanently remove (if not linked to active schedules) |

## Best Practices

- Assign users only to networks they operate in
- Use **Content Creator + Approver** roles for workflow separation
- Regularly review and disable inactive accounts
- Use **Monitor User** role for technical/support staff

## Related Notes

- [[User-Roles-and-Permissions]]
- [[Create-a-Network]]
