<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# Authentication and Authorization

## Authentication

Sciam Auth supports standards-based authentication for users and services.

### OAuth 2.0 / OIDC
- Authorization Code with PKCE.
- Client Credentials for service-to-service.
- Device flow, Token Exchange, PAR, CIBA, Dynamic Client Registration, DPoP (as supported by deployment/config).
- JWT access/ID tokens (RS256) with JWKS and key rotation.

### Console Authentication
- Console users authenticate through identity/OAuth flow.
- Console access is authorized separately from end-user access.
- `console:access` permission is required for admin console entry.

### MFA
![MFA](../assets/screenshots/mfa.png)

- TOTP/authenticator apps.
- WebAuthn/passkeys.
- SMS OTP (if configured).
- Backup codes.
- Step-up authentication for sensitive actions.

### Sessions
![Sessions](../assets/screenshots/sessions.png)

- Session lifetime and idle timeout controls.
- Refresh token rotation and revocation.
- Reuse detection and family revocation.
- Concurrent session limits.

## Authorization

### RBAC
- Roles contain permissions.
- Users/members receive roles.
- Least privilege should be applied, especially for console roles.

### Fine-Grained Resource Authorization
![APIs & Resources](../assets/screenshots/apis_resources.png)

- Services define logical resource groups.
- APIs define protected interfaces.
- Permissions define actionable capabilities.
- Policies define allow/deny conditions and assignments.

### Console vs End-User Authorization
- End users may authenticate successfully but still be denied console access.
- Console access requires explicit authorization.
- Tenant membership/roles determine what admin actions are permitted.

## Troubleshooting Auth Issues

- **Login loop / callback error**: verify redirect URIs, cookies, host/domain, TLS/proxy headers.
- **403 on console**: verify `console:access` and tenant role assignment.
- **MFA failures**: verify time sync for TOTP, WebAuthn origin/RP ID, SMS provider config.
- **Token invalid**: verify issuer/audience, key rotation/JWKS, expiration, clock skew.

