<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# Messaging and Notifications

## Overview

Messaging manages email templates and delivery providers used for identity and operational notifications.

![Messaging](../assets/screenshots/messaging.png)

## Email Templates

Templates are used for flows such as invitation, verification, password reset, and security notifications (depending on configuration). Templates should be reviewed for branding, clarity, and correct links.

## Delivery Providers

### SMTP
- Host, port, username, password, TLS/STARTTLS settings.
- Suitable for Cloudflare Email Routing relay, SES SMTP, SendGrid SMTP, Postmark SMTP, etc.

### HTTP Email API
- Generic HTTP provider with bearer/API token.
- Resend-compatible JSON request format example is supported by the provider implementation.
- Uses the same rendered DB email templates as SMTP.

## Testing

- Use the console test/send controls after configuration.
- Verify sender/from name, subject, branding, and links.
- Check spam folder and provider logs for delivery issues.

## Troubleshooting

- **Auth failure**: verify username/token/password and provider permissions.
- **TLS errors**: verify port/TLS mode (`465` implicit TLS vs `587` STARTTLS).
- **Template issues**: verify template variables and rendering.
- **No delivery**: check provider suppression/bounce logs.

