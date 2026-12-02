<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# Error Reference

## Overview

This reference lists common error patterns and where to investigate. Exact messages may vary by version/configuration.

## HTTP/API Errors

| Status | Meaning | Common Causes | Where to Check |
|---|---|---|---|
| 400 | Bad Request | Invalid form input, missing fields, invalid config | UI validation, API response body, backend logs |
| 401 | Unauthorized | Missing/expired session, invalid token | Auth cookies/tokens, login flow, identity config |
| 403 | Forbidden | Missing permission/role/console access | Role assignments, `console:access`, policies |
| 404 | Not Found | Wrong route/resource ID/tenant scope | URL, resource existence, tenant context |
| 409 | Conflict | Duplicate name/slug/state conflict | Existing records, unique constraints |
| 429 | Too Many Requests | Rate limit exceeded | Rate limit settings, client retry behavior |
| 500 | Server Error | Backend exception/config/db issue | `sciam-auth` logs, DB/Redis connectivity |

## OAuth/OIDC Errors

| Error | Likely Cause | Fix |
|---|---|---|
| `redirect_uri_mismatch` | Redirect URI not registered exactly | Update client redirect URI |
| `invalid_client` | Bad client credentials/auth method | Verify client ID/secret/auth method |
| `invalid_grant` | Code/token/refresh reuse or expired | Check flow, code expiry, refresh rotation |
| `invalid_scope` | Scope not allowed | Configure client/API scopes |
| `access_denied` | User denied or policy denied | Check consent/policy/user status |

## Messaging Errors

- **SMTP auth failed**: wrong username/token, provider blocked auth.
- **TLS handshake failed**: wrong port/security mode/cert trust.
- **Template render error**: missing variable or invalid template data.

## Webhook Errors

- **Signature invalid**: receiver using wrong secret/body/encoding.
- **Timeout**: receiver too slow; acknowledge quickly and process async.
- **Repeated retries**: receiver returning non-2xx.

