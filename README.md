<p align="center">
  <img src="assets/banner.png" alt="Sciam Auth" height="120">
</p>

<h1 align="center">Sciam Auth</h1>

<p align="center">
  <strong>Open-source, self-hostable identity and access platform for applications, services, and APIs.</strong>
</p>

<p align="center">
  Sciam Auth delivers authentication, federation, fine-grained authorization, multi-tenancy, and admin operations in a single deployable platform.
</p>

---

## What Is Sciam Auth?

Sciam Auth is an identity and access management (IAM) platform built by Funbinet Inc. It provides the core capabilities needed to secure modern products:

- **Authentication** for users and services using OAuth 2.0 / OpenID Connect.
- **Federation** with external identity providers over OIDC, OAuth 2.0, and SAML 2.0.
- **Authorization** with RBAC, permissions, policies, services, and APIs.
- **Multi-tenancy** with isolated tenant configuration, users, branding, and security policies.
- **Operations** with audit logs, sign-in logs, webhooks, email delivery, and admin controls.

It ships as a single all-in-one image: Go backend + admin console + hosted identity UI, compiled into one binary. Bring PostgreSQL and Redis, and you have a full identity provider and identity broker.

## Why Sciam Auth?

- **Self-hosted control**: Keep identity data and policy enforcement in your infrastructure.
- **Single platform**: Avoid stitching separate login, admin, MFA, audit, and webhook systems.
- **Standards-based**: Integrate with common OAuth/OIDC/SAML ecosystems.
- **Tenant isolation**: Operate multiple organizations/environments with scoped configuration.
- **Operational visibility**: Monitor sign-ins, audit admin actions, and export logs.
- **Extensible delivery**: Configure SMTP or HTTP Email API; integrate downstream systems via webhooks.

## Key Features

- **OAuth 2.0 + OIDC**: Authorization Code (PKCE), Client Credentials, Device, Token Exchange, PAR, CIBA, Dynamic Client Registration, DPoP.
- **JWT (RS256)**: JWKS and key rotation.
- **MFA**: TOTP, WebAuthn/passkeys, SMS OTP, backup codes, step-up auth.
- **Federation**: OIDC/OAuth/SAML identity providers, JIT provisioning, identity linking, home-realm discovery.
- **Fine-grained access control**: RBAC, permissions, services/APIs, policies, service-to-service authorization.
- **Multi-tenant**: Tenant isolation, per-tenant config, invites, tenant members.
- **Session management**: Refresh token rotation, family revocation, reuse detection, concurrent session limits.
- **Webhooks**: Signed auth-event delivery with replay protection.
- **Audit logging**: Structured auth/admin events, retention, isolation, PII-aware handling.
- **Secret management**: Env vars, AWS Secrets Manager/SSM, Vault, Azure Key Vault, GCP Secret Manager, files.
- **Email delivery**: SMTP and HTTP Email API providers, shared DB templates, test delivery controls.
- **Observability**: OpenTelemetry traces/metrics and Prometheus endpoint.

## Screenshots

### Dashboard
![Dashboard](assets/screenshots/dashboard.png)

### Identity & Access
| User Management | User Details | Roles |
|---|---|---|
| ![User Management](assets/screenshots/user_management.png) | ![User Details](assets/screenshots/user_details.png) | ![User Roles](assets/screenshots/user_roles.png) |

| Role Details | Authentication | MFA |
|---|---|---|
| ![User Role Details](assets/screenshots/user_roles_details.png) | ![Authentication](assets/screenshots/authentication.png) | ![MFA](assets/screenshots/mfa.png) |

### Applications & APIs
| Applications | APIs & Resources |
|---|---|
| ![Applications](assets/screenshots/clients.png) | ![APIs & Resources](assets/screenshots/apis_resources.png) |

### Security
| Registration | Password Policy | Sessions |
|---|---|---|
| ![Security Registration](assets/screenshots/security_registration.png) | ![Password Policy](assets/screenshots/password_policy.png) | ![Sessions](assets/screenshots/sessions.png) |

| Account Lockout | IP Restriction | Threat Protection |
|---|---|---|
| ![Account Lockout](assets/screenshots/account_lockout.png) | ![IP Restriction](assets/screenshots/ip_restriction.png) | ![Threat Protection](assets/screenshots/threat_protection.png) |

### Branding, Messaging, Operations
| Branding | Messaging | Events & Webhooks |
|---|---|---|
| ![Branding](assets/screenshots/branding.png) | ![Messaging](assets/screenshots/messaging.png) | ![Events & Webhooks](assets/screenshots/events_webhooks.png) |

| Sign-in Logs | Audit Logs | Tenants |
|---|---|---|
| ![Sign-in Logs](assets/screenshots/monitoring_signin_logs.png) | ![Audit Logs](assets/screenshots/monitoring_audit_logs.png) | ![Tenants](assets/screenshots/tenants.png) |

### Settings
![Settings](assets/screenshots/settings.png)

### Resources
| Documentation | API Reference |
|---|---|
| ![Documentation](assets/screenshots/documentation.png) | ![API Reference](assets/screenshots/api_refrence.png) |

## Architecture

```text
                        +----------------------+
                        |  Admin Console SPA   |
                        +----------+-----------+
                                   |
                                   v
+-------------------+     +--------+---------+     +------------------+
| Hosted Identity   |---->|  Sciam Auth API  |<----| OAuth/OIDC Apps  |
| UI / OAuth flows  |     |  Go single binary|     | Services/Agents  |
+-------------------+     +---+----+----+----+     +------------------+
                              |    |    |
                              v    v    v
                        PostgreSQL Redis RabbitMQ(optional)
```

### Design Principles

- **Single deployable unit** for core identity platform.
- **Tenant-first isolation** for data and configuration.
- **Explicit authorization** for console access (`console:access`).
- **Secure defaults** with configurable hardening.
- **Auditability** for admin and authentication activity.

## Console Modules

| Module | What it does |
|---|---|
| Dashboard | Tenant overview, activity, and quick status. |
| User Management | Users, roles, invitations, and access lifecycle. |
| Authentication | Identity providers and registration flows. |
| Applications | OAuth/OIDC clients and workload identities. |
| APIs & Resources | Services, APIs, permissions, and policies. |
| Security | Password, MFA, session, lockout, IP restriction, threat protection, registration. |
| Branding | Tenant/identity/email branding and theme configuration. |
| Messaging | Email templates and SMTP/HTTP Email API delivery. |
| Events & Webhooks | Event subscriptions, endpoint delivery, signatures. |
| Monitoring | Sign-in logs and management audit logs with export. |
| Tenants | Tenant lifecycle, members, ownership. |
| Settings | Rate limits, audit config, maintenance controls. |
| Resources | In-console Documentation and API Reference. |

## Quick Start

> For local testing. In production, place Sciam Auth behind TLS and your reverse proxy.

1. Prepare PostgreSQL and Redis.
2. Configure environment/secrets (JWT keys, DB, Redis, trusted proxies, email provider).
3. Run the Sciam Auth container/image.
4. Open console and complete first-run setup (tenant + admin).
5. Configure security, branding, messaging, and applications.

Example development/release workflow in this workspace:

```bash
# from sciam-dev
docker compose --profile auth-release build sciam-auth-release
docker compose --profile auth-release up -d --force-recreate sciam-auth-release
docker compose logs -f sciam-auth
```

## Documentation

Detailed documentation is included in [`documentation/`](documentation/README.md):

- [Architecture](documentation/architecture.md)
- [System Overview](documentation/system-overview.md)
- [Modules and Features](documentation/modules-and-features.md)
- [Authentication and Authorization](documentation/authentication-and-authorization.md)
- [Identity and Access Management](documentation/identity-and-access-management.md)
- [Applications and Integrations](documentation/applications-and-integrations.md)
- [APIs and Resources](documentation/apis-and-resources.md)
- [Security](documentation/security.md)
- [Branding and Configuration](documentation/branding-and-configuration.md)
- [Messaging and Notifications](documentation/messaging-and-notifications.md)
- [Events and Webhooks](documentation/events-and-webhooks.md)
- [User Guide](documentation/user-guide.md)
- [Workflows and Permissions](documentation/workflows-and-permissions.md)
- [Troubleshooting](documentation/troubleshooting.md)
- [Error Reference](documentation/error-reference.md)
- [Deployment and Operations](documentation/deployment-and-operations.md)
- [Glossary](documentation/glossary.md)

## Security Notes

- Require MFA for admin accounts.
- Apply least-privilege RBAC and review console access.
- Use exact redirect URIs and rotate client secrets/keys.
- Verify webhook signatures.
- Protect SMTP/API credentials and secrets.
- Monitor sign-in/audit logs and configure retention.

## Contact

- Project: [https://github.com/funbinet](https://github.com/funbinet)
- Email: [info@dancan.tech](mailto:info@dancan.tech)
- Security: [security@dancan.tech](mailto:security@dancan.tech)

## License

Apache-2.0 (see project repositories for license details).
