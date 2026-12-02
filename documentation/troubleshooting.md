<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# Troubleshooting

## General Diagnostics

- Check browser console/network for UI errors.
- Check API response status/body in Network tab.
- Check `sciam-auth` container logs.
- Check PostgreSQL/Redis/RabbitMQ health in compose deployment.
- Confirm tenant/domain and environment configuration.

## Authentication / Console Access

### Symptom: Can sign in but cannot access console
- Verify user has `console:access`.
- Verify role assignment and tenant membership.
- Check RouteGuard/API 403 responses.

### Symptom: OAuth callback fails
- Verify redirect URI exact match.
- Verify cookie domain/secure/same-site settings.
- Verify trusted proxy/TLS headers.
- Verify identity and console host configuration.

## Messaging

### Symptom: Test email fails
- Verify SMTP host/port/TLS mode.
- Verify credentials/API token.
- Check provider logs/suppression.
- Verify from address/domain configuration.

### Symptom: Email delivered but looks wrong
- Check template content and branding.
- Verify logo URL is reachable by mail clients.
- Send test after template updates.

## Webhooks

### Symptom: Webhook not delivered
- Endpoint must be reachable over HTTPS.
- Check subscribed event types.
- Inspect delivery logs and response codes.
- Verify receiver returns 2xx quickly.

## Monitoring / Export

### Symptom: Export fails or downloads wrong content
- Confirm endpoint path and API base URL.
- Check auth/session and permissions.
- Check backend logs for export errors.

## Security / Lockout

### Symptom: Legitimate user locked out
- Review lockout policy thresholds.
- Inspect sign-in logs for failure pattern.
- Unlock/reset per policy.

## UI Issues

### Symptom: Layout overflow/cutoff
- Check responsive breakpoints at mobile/tablet/desktop.
- Verify table containers, long text wrapping, and dialog widths.
- Clear cache/hard reload after deploy.

