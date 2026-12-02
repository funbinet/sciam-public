<p align="center">
  <img src="../assets/banner.png" alt="Sciam Auth" height="120">
</p>

# Identity and Access Management

## Users
![User Management](../assets/screenshots/user_management.png)

Users represent identities in a tenant. Admins can create, invite, update, disable, and review users depending on permissions.

### User Lifecycle
1. Create or invite user.
2. User completes registration/invite/sign-in flow.
3. Assign roles and access.
4. Monitor sign-in/audit activity.
5. Disable/remove access when no longer needed.

### User Details
![User Details](../assets/screenshots/user_details.png)

Use user details for:
- Profile and account status.
- Role assignments.
- Security troubleshooting.
- Audit/investigation context.

## Roles and Permissions
![User Roles](../assets/screenshots/user_roles.png)
![User Role Details](../assets/screenshots/user_roles_details.png)

- Roles bundle permissions.
- Assign roles based on job function.
- Separate high-privilege admin roles from regular roles.
- Review console access roles carefully.

## Invitations
- Invitations onboard users by email/invite flow.
- Track pending/accepted/expired invitations.
- Revoke or resend as needed.

## Tenant Members
- Tenant members are users with access to a tenant.
- Membership role affects administrative capabilities.
- Ownership transfer should be controlled and audited.

## Access Reviews

Recommended periodic checks:
- Users with console access.
- Users with owner/admin roles.
- Inactive users.
- Failed sign-ins and lockouts.
- Audit log changes to roles/members.

