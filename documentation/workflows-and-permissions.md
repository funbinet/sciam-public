<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# Workflows and Permissions

## Overview

This document describes common administrative workflows and the permissions/controls involved.

## Console Access

- Users must authenticate through identity.
- User must have `console:access` permission (directly or through role).
- Tenant membership and role assignments determine visible/allowed actions.

## Common Workflows

### Onboard a New Admin
1. Create/invite user.
2. Assign appropriate admin role.
3. Ensure role includes `console:access` and required permissions.
4. Require MFA enrollment.
5. Verify sign-in and audit log entries.

### Register an Application
1. Create application/client.
2. Configure redirect URIs and grant types.
3. Assign scopes/permissions.
4. Provide credentials securely to developer.
5. Test authorization code flow and token validation.

### Configure Email Delivery
1. Open Messaging > Email delivery/provider settings.
2. Configure SMTP or HTTP Email API.
3. Save and send test email.
4. Verify template branding and links.
5. Monitor provider errors/bounces.

### Investigate Suspicious Sign-in
1. Open Monitoring > Sign-in Logs.
2. Filter by user/IP/event/result.
3. Review audit logs for related admin changes.
4. Check lockout/threat protection settings.
5. Rotate credentials/revoke sessions if needed.

### Configure Webhook Integration
1. Create webhook endpoint (HTTPS).
2. Subscribe to event types.
3. Store secret securely.
4. Verify signature on receiver.
5. Monitor delivery status and retries.

## Permission Design Recommendations

- Least privilege by default.
- Separate duties: user admin, security admin, developer/integration admin.
- Use named roles for job functions.
- Audit role changes.
- Review permissions after feature rollout.

