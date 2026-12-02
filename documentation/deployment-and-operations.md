<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# Deployment and Operations

## Deployment Model

Sciam Auth runs as a single containerized app with PostgreSQL and Redis. Production should place TLS termination and trusted proxying in front.

## Docker Compose (Dev/Release Profiles)

In `sciam-dev`:
- `auth` profile: dev-oriented auth services.
- `auth-release` profile: release-like all-in-one `sciam-auth-release` image.

Typical operations:
```bash
docker compose --profile auth-release build sciam-auth-release
docker compose --profile auth-release up -d --force-recreate sciam-auth-release
docker compose logs -f sciam-auth
```

## Environment and Secrets

- Keep secrets out of git.
- Use secret manager or env injection.
- Rotate JWT keys, client secrets, SMTP/API credentials.
- Configure `TRUSTED_PROXY_CIDRS` correctly behind reverse proxy.

## Email Configuration

- SMTP and HTTP Email API providers supported.
- Test delivery after changes.
- Monitor provider bounces/suppressions.

## Backups

- Back up PostgreSQL regularly.
- Test restore procedure.
- Back up configuration/secrets according to secret manager policy.

## Upgrades

- Read release notes.
- Backup before upgrade.
- Apply migrations in controlled order.
- Validate login, console access, email, webhooks, and logs after upgrade.

## Observability

- Monitor app logs and health endpoints.
- Monitor auth failures, lockouts, webhook failures.
- Export audit/sign-in logs as needed.

