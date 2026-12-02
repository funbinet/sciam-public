<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# System Overview

## What Sciam Auth Provides

Sciam Auth is an identity platform for managing users, authentication, authorization, applications, and security policies. It is designed to be self-hosted and operated by teams that need control over identity infrastructure.

## Primary Capabilities

- **Authentication**: OAuth 2.0 / OIDC, login flows, MFA, session management.
- **Federation**: External identity providers over OIDC/OAuth/SAML.
- **Authorization**: RBAC, permissions, policies, services/APIs.
- **Multi-tenancy**: Isolated tenant configuration and data.
- **Administration**: Console for users, roles, apps, APIs, security, branding, messaging, events, monitoring.
- **Extensibility**: Webhooks, API access, email providers, secret providers.

## Main Personas

- **Platform Administrator**: Configures tenant, security, branding, providers, and integrations.
- **Identity Administrator**: Manages users, roles, invites, and access.
- **Security Administrator**: Reviews logs, policies, lockout/threat settings, and audit trails.
- **Developer / Integrator**: Creates applications, configures OAuth/OIDC, consumes APIs, validates webhooks.
- **End User**: Signs in through hosted identity UI, completes MFA, manages own account in identity app.

## Console Modules

| Module | Purpose |
|---|---|
| Dashboard | Operational overview and quick status. |
| User Management | Users, roles, invitations. |
| Authentication | Identity providers and registration flows. |
| Applications | OAuth clients and workload identity. |
| APIs & Resources | Services, APIs, permissions, policies. |
| Security | Password, lockout, session, MFA, registration, threat controls. |
| Branding | Visual identity and login/email branding. |
| Messaging | Email templates and delivery providers. |
| Events & Webhooks | Event subscriptions and delivery endpoints. |
| Monitoring | Sign-in logs and audit logs. |
| Tenants | Tenant lifecycle and members. |
| Settings | Rate limits, audit config, maintenance/operational settings. |
| Resources | Documentation and API reference inside console. |

## Core Objects

- **Tenant**: Top-level isolation boundary.
- **User**: Identity with profile, credentials, status, roles.
- **Role**: Named set of permissions.
- **Permission**: Action/resource capability.
- **Client/Application**: OAuth/OIDC relying party.
- **Service/API**: Protected resource model.
- **Policy**: Authorization rule set.
- **Webhook**: Event delivery endpoint.
- **Event/Auth Log**: Security and operational records.

