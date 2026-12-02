<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# APIs and Resources

## Overview

APIs & Resources model protected resources and fine-grained authorization.

![APIs & Resources](../assets/screenshots/apis_resources.png)

## Concepts

- **Service**: Logical grouping for APIs/resources.
- **API/Resource**: A protected interface or resource server.
- **Permission**: A named capability/action (e.g., `users:read`).
- **Policy**: Rules determining access based on roles, permissions, claims, or context.

## Design Guidelines

- Use clear permission names (`resource:action`).
- Keep permissions granular but manageable.
- Map roles to permissions; avoid hardcoding user checks.
- Separate console permissions from application/API permissions.
- Version or document breaking permission changes.

## API Reference in Console

The console includes an API Reference page under Resources for discovering platform endpoints and integration guidance. Use it alongside OpenAPI/spec artifacts where available.

## Troubleshooting

- **403 Forbidden**: Missing permission/role/policy assignment.
- **Token lacks scope/permission**: Check client allowed scopes and role mappings.
- **Service-to-service denied**: Check client credentials grant, audience, policy.

