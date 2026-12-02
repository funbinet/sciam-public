<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# Applications and Integrations

## Overview

Applications in Sciam Auth represent OAuth 2.0 / OIDC clients and workload identities that use Sciam for authentication and authorization.

![Applications](../assets/screenshots/clients.png)

## Application Types

- **Web application**: Server-side app using authorization code flow.
- **SPA**: Browser app using authorization code + PKCE.
- **Native/mobile**: Public client using authorization code + PKCE.
- **Service/Machine**: Client credentials or workload identity for service-to-service.

## Key Configuration

- **Client ID / Client Secret**: Credentials for confidential clients.
- **Redirect URIs**: Exact allowed callback URLs.
- **Post-logout redirect URIs**: Allowed logout destinations.
- **Grant types**: Authorization code, refresh token, client credentials, device, etc.
- **Scopes/permissions**: What the client can request.
- **Token settings**: Lifetimes, audience, issuance behavior.

## Integration Checklist

1. Create application in console.
2. Configure exact redirect URIs.
3. Select minimal grant types/scopes.
4. Store client secret securely (if confidential).
5. Implement OIDC discovery/JWKS validation.
6. Validate ID token signature, issuer, audience, nonce, expiry.
7. Handle refresh token rotation and logout.
8. Test MFA/step-up scenarios if required.

## Troubleshooting

- **redirect_uri_mismatch**: URI must exactly match registered value.
- **invalid_client**: Check client ID/secret, auth method, tenant.
- **invalid_scope**: Scope not allowed for client/API.
- **consent/login issues**: Check tenant branding, IdP config, user status.

