<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# Events and Webhooks

## Overview

Events & Webhooks provide auditability and integration for security and administrative activity.

![Events & Webhooks](../assets/screenshots/events_webhooks.png)

## Event Types

- **Sign-in/Auth events**: login success/failure, MFA, session, security-related events.
- **Management audit events**: admin actions on users, roles, clients, settings, etc.
- **Webhook deliveries**: outbound notifications to configured endpoints.

## Webhooks

### Configuration
- Endpoint URL.
- Subscribed event types.
- Secret/signature configuration.
- Active/disabled status.

### Security
- Verify HMAC signatures on receiver.
- Use HTTPS endpoints.
- Implement replay protection/timestamp tolerance.
- Return 2xx quickly; process asynchronously.

### Delivery Troubleshooting
- Check endpoint reachability and TLS cert.
- Inspect delivery logs and response codes.
- Confirm event subscription includes the fired event.
- Verify signature calculation and secret.

## Monitoring
![Sign-in Logs](../assets/screenshots/monitoring_signin_logs.png)
![Audit Logs](../assets/screenshots/monitoring_audit_logs.png)

Use Monitoring for investigation and export CSV/JSON for offline analysis.

