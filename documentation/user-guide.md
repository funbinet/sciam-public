<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# User Guide

## Getting Started

This guide walks administrators through common console tasks.

## Signing In

1. Open the console URL for your tenant.
2. Authenticate through the identity login flow.
3. Complete MFA if required.
4. If you lack console access, you will see access denied; contact a tenant admin for `console:access`.

## Dashboard
![Dashboard](../assets/screenshots/dashboard.png)

Review metrics, recent activity, and shortcuts. Use it as your daily operational starting point.

## Managing Users
![User Management](../assets/screenshots/user_management.png)

- **Create user**: User Management > Users > Create. Provide required identity/profile fields.
- **Edit user**: Open user details, update fields/roles/status.
- **Assign roles**: Use role assignment controls; apply least privilege.
- **Invite user**: Create invitation and send through configured messaging.
- **Review user**: Check sign-in logs, audit logs, role assignments.

## Managing Roles
![Roles](../assets/screenshots/user_roles.png)

- Create role with clear name/description.
- Assign only required permissions.
- Review role details and members.

## Configuring Authentication
![Authentication](../assets/screenshots/authentication.png)

- Add identity providers for federation.
- Configure registration flows.
- Validate callback/redirect settings.
- Test sign-in with a non-admin test account.

## Managing Applications
![Applications](../assets/screenshots/clients.png)

- Create client/application.
- Set redirect URIs exactly.
- Configure grant types and scopes.
- Store secrets securely.

## Managing APIs & Resources
![APIs & Resources](../assets/screenshots/apis_resources.png)

- Define services and APIs.
- Create permissions.
- Attach policies and assignments.

## Configuring Security
![Password Policy](../assets/screenshots/password_policy.png)

- Review password policy, lockout, sessions, MFA.
- Apply changes carefully in production.
- Test with a separate admin account to avoid lockout.

## Branding and Messaging
![Branding](../assets/screenshots/branding.png)
![Messaging](../assets/screenshots/messaging.png)

- Update branding assets and theme.
- Configure SMTP/Email API provider.
- Send test email and verify template rendering.

## Events, Webhooks, and Monitoring
![Events & Webhooks](../assets/screenshots/events_webhooks.png)
![Monitoring Sign-in Logs](../assets/screenshots/monitoring_signin_logs.png)

- Create webhooks for required event types.
- Verify endpoint signatures.
- Monitor sign-in and audit logs.
- Export logs for investigations.

