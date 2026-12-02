<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# Architecture

## Overview

Sciam Auth is a single-binary identity and access platform. The runtime combines:

- **Go backend**: OAuth/OIDC endpoints, admin APIs, identity flows, policy evaluation, event delivery, and persistence.
- **Admin Console (React/Vite)**: Tenant administration UI for users, roles, applications, APIs, security, branding, messaging, events, monitoring, and settings.
- **Hosted Identity UI (React/Vite)**: End-user sign-in, registration, MFA, recovery, and account-related identity flows.

## Deployment Topology

```text
                        +----------------------+
                        |  Admin Console SPA   |
                        |  / (console host)    |
                        +----------+-----------+
                                   |
                                   v
+-------------------+     +--------+---------+     +------------------+
| Hosted Identity   |---->|  Sciam Auth API  |<----| OAuth/OIDC Apps  |
| /login, /oauth2   |     |  Go single binary|     | Services/Agents  |
+-------------------+     +---+----+----+----+     +------------------+
                              |    |    |
                              v    v    v
                        PostgreSQL Redis RabbitMQ(optional)
```

## Core Components

### API Server
- Serves admin/control-plane APIs.
- Serves identity/OAuth/OIDC endpoints.
- Handles authentication, token issuance, session management, and policy checks.
- Emits audit and auth events.

### Data Stores
- **PostgreSQL**: Primary persistent store for tenants, users, roles, clients, policies, configurations, templates, logs metadata, and webhooks.
- **Redis**: Cache/session/supporting ephemeral state where configured.
- **RabbitMQ**: Optional asynchronous/event workloads depending on deployment profile.

### Console
- React SPA used by administrators.
- Uses tenant-scoped API calls and authenticated sessions.
- Enforces console access through permission checks (`console:access`).

### Identity UI
- End-user facing flows for login, MFA, registration/invite, password reset, and consent-related flows.

## Multi-Tenancy

Tenants are the primary isolation boundary. Tenant-scoped data includes:
- Users and memberships.
- Roles and assignments.
- Clients/applications.
- Services/APIs/permissions/policies.
- Branding and email templates.
- Security and operational settings.
- Events, audit logs, and webhooks.

## Authentication Flow (High Level)

1. User accesses console or client application.
2. Client initiates OAuth/OIDC authorization flow.
3. Identity UI authenticates user (password, federation, MFA as required).
4. Sciam issues tokens/session according to client and policy config.
5. Console/API enforces permissions for requested action.

## Authorization Model

- **RBAC**: Roles grant permissions to users/members.
- **Console access**: Explicit `console:access` permission gates admin console.
- **Resource authorization**: Services/APIs/permissions/policies model fine-grained access.
- **Tenant scope**: Authorization decisions are evaluated within tenant context.

## Observability and Audit

- Auth events capture sign-in/security relevant activity.
- Management audit logs capture administrative changes.
- Webhooks can notify external systems.
- Monitoring UI provides sign-in and audit visibility, with export capabilities.

## Security Boundaries

- Do not expose admin console to untrusted users without proper role assignment.
- Keep secrets in configured secret manager/env, never in UI/docs.
- Use TLS in production and trusted proxy configuration.
- Verify webhook signatures on receivers.

