<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# Sciam Auth Documentation

<p align="center">
  <strong>Comprehensive documentation for the Sciam Auth identity and access platform.</strong>
</p>

---

## About Sciam Auth

Sciam Auth is an open-source, self-hostable identity and access platform from Funbinet Inc. It delivers authentication, federation, and fine-grained authorization for applications, services, and APIs. Sciam Auth ships as a single all-in-one image: the Go backend, the admin console, and the hosted identity UI compiled into one binary. Bring PostgreSQL and Redis, and you have a full OAuth 2.0 / OpenID Connect provider and identity broker.

This documentation repository is the source of truth for understanding how Sciam Auth is designed, configured, operated, and troubleshooted. It covers the admin console, identity flows, security controls, APIs, integrations, and operational procedures.

## Screenshots

### Dashboard
![Dashboard](../assets/screenshots/dashboard.png)

### User Management
![User Management](../assets/screenshots/user_management.png)

### User Details
![User Details](../assets/screenshots/user_details.png)

### User Roles
![User Roles](../assets/screenshots/user_roles.png)

### User Role Details
![User Role Details](../assets/screenshots/user_roles_details.png)

### Authentication
![Authentication](../assets/screenshots/authentication.png)

### Multi-Factor Authentication
![MFA](../assets/screenshots/mfa.png)

### Applications / Clients
![Applications](../assets/screenshots/clients.png)

### APIs & Resources
![APIs & Resources](../assets/screenshots/apis_resources.png)

### Security - Registration
![Security Registration](../assets/screenshots/security_registration.png)

### Security - Password Policy
![Password Policy](../assets/screenshots/password_policy.png)

### Security - Sessions
![Sessions](../assets/screenshots/sessions.png)

### Security - Account Lockout
![Account Lockout](../assets/screenshots/account_lockout.png)

### Security - IP Restriction
![IP Restriction](../assets/screenshots/ip_restriction.png)

### Security - Threat Protection
![Threat Protection](../assets/screenshots/threat_protection.png)

### Branding
![Branding](../assets/screenshots/branding.png)

### Messaging
![Messaging](../assets/screenshots/messaging.png)

### Events & Webhooks
![Events & Webhooks](../assets/screenshots/events_webhooks.png)

### Monitoring - Sign-in Logs
![Monitoring Sign-in Logs](../assets/screenshots/monitoring_signin_logs.png)

### Monitoring - Audit Logs
![Monitoring Audit Logs](../assets/screenshots/monitoring_audit_logs.png)

### Tenants
![Tenants](../assets/screenshots/tenants.png)

### Settings
![Settings](../assets/screenshots/settings.png)

### Documentation Page
![Documentation](../assets/screenshots/documentation.png)

### API Reference Page
![API Reference](../assets/screenshots/api_refrence.png)

---

## Documentation Map

| Document | Description |
|---|---|
| [Architecture](architecture.md) | System architecture, components, data flow, and deployment topology. |
| [System Overview](system-overview.md) | High-level overview of Sciam Auth capabilities and concepts. |
| [Modules and Features](modules-and-features.md) | Console modules, pages, and feature inventory. |
| [Authentication and Authorization](authentication-and-authorization.md) | OAuth/OIDC flows, sessions, MFA, and authorization model. |
| [Identity and Access Management](identity-and-access-management.md) | Users, roles, permissions, groups/members, invites, and lifecycle. |
| [Applications and Integrations](applications-and-integrations.md) | OAuth clients, workload identity, and integration patterns. |
| [APIs and Resources](apis-and-resources.md) | Services, APIs, permissions, policies, and API reference guidance. |
| [Security](security.md) | Password policies, lockout, sessions, MFA, registration, threat controls. |
| [Branding and Configuration](branding-and-configuration.md) | Tenant branding, email branding, themes, and UI configuration. |
| [Messaging and Notifications](messaging-and-notifications.md) | Email templates, SMTP/API email delivery, and messaging operations. |
| [Events and Webhooks](events-and-webhooks.md) | Auth events, audit logs, webhooks, delivery, and signatures. |
| [User Guide](user-guide.md) | Admin console user guide with page-by-page workflows. |
| [Workflows and Permissions](workflows-and-permissions.md) | Common admin workflows and permission requirements. |
| [Troubleshooting](troubleshooting.md) | Common issues, diagnostics, and remediation steps. |
| [Error Reference](error-reference.md) | Common error patterns and where to look. |
| [Deployment and Operations](deployment-and-operations.md) | Docker deployment, environment config, backups, and operations. |
| [Glossary](glossary.md) | Key terms and definitions. |

---

## Platform Overview

Sciam Auth is built around a few core concepts:

- **Tenant**: The isolation boundary for users, clients, roles, policies, branding, email config, and security settings. Most admin operations are tenant-scoped.
- **Admin Console**: The management UI used by authorized administrators. It authenticates through the identity system but requires console authorization (`console:access`).
- **Identity / Hosted Login**: The end-user facing authentication experience and OAuth/OIDC endpoints used by applications.
- **Applications (Clients)**: OAuth/OIDC clients that authenticate users or services.
- **Services and APIs**: Resource definitions used for fine-grained authorization and permission modeling.
- **Roles and Permissions**: RBAC controls for console and application authorization.
- **Security Policies**: Password, lockout, session, MFA, registration, and threat protection configuration.
- **Events and Webhooks**: Operational and security event streams for audit and integration.

## Console Structure

The console navigation is organized into:

- **Overview**: Dashboard.
- **Identity & Access**: User Management, Authentication.
- **Applications & APIs**: Applications, APIs & Resources.
- **Security**: Security settings.
- **Branding & Messaging**: Branding, Messaging.
- **Operations**: Events & Webhooks, Monitoring.
- **Resources**: Documentation, API Reference.
- **Administration**: Tenants, Settings.

## Page-by-Page Guide

### Dashboard
The Dashboard provides a high-level operational view of the tenant. It surfaces key identity metrics, recent activity, and quick access to important areas. Use it to confirm system health, review trends, and navigate to areas needing attention.

![Dashboard](../assets/screenshots/dashboard.png)

**What to check:**
- Recent sign-in/authentication activity.
- User/client/application counts and trends.
- Alerts or anomalies requiring investigation.
- Quick links to management areas.

### User Management
User Management is the central place for managing users, roles, and invitations. It supports listing, searching, filtering, creating, editing, and reviewing identity records.

![User Management](../assets/screenshots/user_management.png)

**Capabilities:**
- View and search users.
- Create and update users.
- Manage role assignments.
- Invite users and track invitation status.
- Inspect user details and access.

### User Details
The user details page provides a detailed view of an individual user, including profile information, status, roles, and related actions.

![User Details](../assets/screenshots/user_details.png)

**Use when:**
- Troubleshooting user sign-in or access.
- Reviewing assigned roles/permissions.
- Updating profile or account state.
- Auditing user lifecycle changes.

### Roles
Roles group permissions for administrative or application access. Role details show assigned permissions and usage.

![User Roles](../assets/screenshots/user_roles.png)
![User Role Details](../assets/screenshots/user_roles_details.png)

**Best practices:**
- Use least privilege.
- Separate console admin roles from end-user/application roles.
- Review role assignments during tenant audits.

### Authentication
Authentication configuration manages identity providers, registration flows, and sign-in behavior.

![Authentication](../assets/screenshots/authentication.png)

**Includes:**
- Identity providers (OIDC/OAuth/SAML federation).
- Registration flows and onboarding behavior.
- Authentication-related tenant configuration.

### MFA
Multi-factor authentication strengthens account security with additional verification.

![MFA](../assets/screenshots/mfa.png)

**Common controls:**
- TOTP/authenticator apps.
- WebAuthn/passkeys.
- SMS OTP where configured.
- Backup/recovery codes.
- Step-up authentication policies.

### Applications
Applications represent OAuth/OIDC clients and workload identities that integrate with Sciam Auth.

![Applications](../assets/screenshots/clients.png)

**Manage:**
- Client IDs and secrets.
- Redirect URIs and logout URIs.
- Grant types and token settings.
- Application access and assignments.

### APIs & Resources
APIs & Resources define services, APIs, permissions, and policies for fine-grained authorization.

![APIs & Resources](../assets/screenshots/apis_resources.png)

**Use for:**
- Modeling protected APIs.
- Defining permissions/scopes.
- Creating authorization policies.
- Service-to-service access control.

### Security
Security contains tenant security controls. Configure carefully and test changes in a controlled way.

![Security Registration](../assets/screenshots/security_registration.png)
![Password Policy](../assets/screenshots/password_policy.png)
![Sessions](../assets/screenshots/sessions.png)
![Account Lockout](../assets/screenshots/account_lockout.png)
![IP Restriction](../assets/screenshots/ip_restriction.png)
![Threat Protection](../assets/screenshots/threat_protection.png)

**Areas:**
- **Registration**: Who can sign up, verification, and onboarding constraints.
- **Password Policy**: Complexity, length, rotation/age, reuse, and reset behavior.
- **Sessions**: Session lifetime, idle timeout, concurrent session behavior.
- **Account Lockout**: Failed-attempt thresholds and lockout duration.
- **IP Restriction**: Allow/deny network controls where applicable.
- **Threat Protection**: Detection/prevention controls for abuse patterns.

### Branding
Branding controls the tenant visual identity in console and identity experiences.

![Branding](../assets/screenshots/branding.png)

**Includes:**
- Logo, favicon, company name.
- Theme/colors.
- Login/identity branding.
- Email branding.

### Messaging
Messaging manages email templates and delivery configuration.

![Messaging](../assets/screenshots/messaging.png)

**Includes:**
- Email templates for system notifications.
- SMTP delivery configuration.
- HTTP Email API provider configuration.
- Test/send verification controls.

### Events & Webhooks
Events & Webhooks provide visibility and integration hooks for auth/system events.

![Events & Webhooks](../assets/screenshots/events_webhooks.png)

**Use for:**
- Webhook endpoint registration.
- Event subscriptions.
- Delivery inspection and retries.
- Security/integration automation.

### Monitoring
Monitoring provides sign-in/auth event logs and management audit logs.

![Monitoring Sign-in Logs](../assets/screenshots/monitoring_signin_logs.png)
![Monitoring Audit Logs](../assets/screenshots/monitoring_audit_logs.png)

**Sign-in logs:** Authentication events, outcomes, IP, user agent, categories.
**Audit logs:** Administrative actions, actor, resource, outcome, changes.

### Tenants
Tenants are isolation boundaries and administrative units.

![Tenants](../assets/screenshots/tenants.png)

**Manage:**
- Tenant creation and settings.
- Tenant status/lifecycle.
- Tenant members and ownership.
- Tenant-scoped configuration.

### Settings
Settings contains tenant-level operational configuration.

![Settings](../assets/screenshots/settings.png)

**Includes:**
- Rate limits.
- Audit configuration.
- Maintenance mode / operational controls.

## Operational Checklist

Before production rollout:
- Configure TLS and trusted proxy settings.
- Set strong secrets and key management.
- Configure SMTP/Email API and test templates.
- Review password, MFA, lockout, and session policies.
- Configure webhook endpoints with signature verification.
- Set audit retention and monitoring exports.
- Review role assignments and console access.
- Back up PostgreSQL and validate restore procedure.

## Security Checklist

- Enforce least privilege for console roles.
- Require MFA for administrators.
- Use short-lived access tokens and secure refresh rotation.
- Restrict redirect URIs exactly.
- Rotate client secrets/keys on schedule.
- Monitor sign-in and audit logs.
- Verify webhook signatures.
- Protect SMTP/API credentials and secrets.

## Troubleshooting Quick Reference

| Symptom | Likely Area | First Checks |
|---|---|---|
| Cannot sign in to console | Identity/OAuth config, console access, tenant host | Check redirect URI, cookies, tenant domain, `console:access` role |
| Email not delivered | Messaging config, provider credentials, templates | Test email, check provider logs, SMTP/API config, template rendering |
| Webhook not received | Endpoint availability, event subscription, signature verification | Check delivery logs, endpoint response, secret/signature, network reachability |
| User locked out | Lockout policy, failed attempts | Review lockout settings and sign-in logs; follow unlock/reset policy |
| Token/API access denied | Client config, scopes/permissions, policy | Verify client grant, audience/scope, role/policy assignment |
| Unexpected UI branding | Tenant branding/theme config | Check tenant branding, theme selection, logo/favicon/email branding |

## Contributing to Documentation

When updating docs:
- Keep screenshots in `assets/screenshots/`.
- Use centered banner in each markdown file.
- Prefer clear operational language.
- Include remediation steps for troubleshooting topics.
- Update both markdown docs and console UI docs pages when behavior changes.

