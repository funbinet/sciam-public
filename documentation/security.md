<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# Security

## Overview

Security settings protect tenant identities, sessions, and administrative operations.

## Registration
![Security Registration](../assets/screenshots/security_registration.png)

Controls who can register and how accounts are onboarded. Review for open registration abuse.

## Password Policy
![Password Policy](../assets/screenshots/password_policy.png)

Configure minimum length, complexity, history, expiry, and reset behavior. Balance security and usability.

## MFA
![MFA](../assets/screenshots/mfa.png)

Enable strong second factors for admins and sensitive users. Prefer TOTP/WebAuthn/passkeys where possible.

## Sessions
![Sessions](../assets/screenshots/sessions.png)

Configure session lifetime, idle timeout, and concurrent session behavior. Shorter sessions reduce exposure.

## Account Lockout
![Account Lockout](../assets/screenshots/account_lockout.png)

Protect against brute force. Set threshold and lockout duration; monitor for denial-of-service side effects.

## IP Restriction
![IP Restriction](../assets/screenshots/ip_restriction.png)

Use allow/deny controls for trusted networks where appropriate. Test carefully to avoid admin lockout.

## Threat Protection
![Threat Protection](../assets/screenshots/threat_protection.png)

Configure detection and mitigation controls for suspicious behavior. Monitor events and tune thresholds.

## Security Operations Checklist

- Require MFA for console admins.
- Use least privilege roles.
- Rotate secrets and keys.
- Monitor sign-in/audit logs.
- Test email/webhook delivery.
- Review lockout and threat events.
- Backup and test restore.

