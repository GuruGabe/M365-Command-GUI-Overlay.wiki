Who holds administrator rights, and administrative units.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Who holds admin roles](#who-holds-admin-roles)
- [List admin roles](#list-admin-roles)
- [What an admin role can do](#what-an-admin-role-can-do)
- [Admin role permissions (which are privileged)](#admin-role-permissions-which-are-privileged)
- [Give someone an admin role (whole organization)](#give-someone-an-admin-role-whole-organization)
- [List administrative units](#list-administrative-units)
- [Members of an administrative unit](#members-of-an-administrative-unit)
- [Add a user to an administrative unit](#add-a-user-to-an-administrative-unit)
- [Remove a user from an administrative unit (DESTRUCTIVE)](#remove-a-user-from-an-administrative-unit-destructive)

---

### Who holds admin roles

Every person and app that holds a Microsoft Entra admin role, by role - Global Administrators first - and what is worth a second look: too many or too few Global Administrators, an account with many roles, a blocked account that still holds one, and (v0.14) anyone with a role who has NO MFA method registered or has not signed in for the days you choose. Changes nothing; a CSV is saved in the Records folder. Works without Entra ID P2 (reads Microsoft Graph); needs RoleManagement.Read.Directory or Directory.Read.All, and AuditLog.Read.All (with Entra ID P1 or P2) for the MFA and sign-in checks.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Include apps (service principals) | Yes | Choose: Yes; No. Starts as: Yes. |
| Point out people who have not signed in for (days) |  | Starts as: 90. |

### List admin roles

Every Microsoft Entra admin role (Global Administrator, User Administrator...).

Only reads - Can save to CSV or JSON.

```
m365 entra roledefinition list --output text
```

### What an admin role can do

Every permission one Entra admin role grants, one per line (for example microsoft.directory/users/password/update). Use the exact name from 'List admin roles'. Read-only.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Role name e.g. Helpdesk Administrator | Yes |  |

```
m365 entra roledefinition get --displayName <Role name> --query "rolePermissions[].allowedResourceActions[]" --output text
```

### Admin role permissions (which are privileged)

Every permission Microsoft Entra admin roles are built from (for example microsoft.directory/users/password/update) and whether it is privileged - one that could be used to take over accounts or the organization. Choose true to see only the privileged ones. Read-only.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Only the privileged permissions? (blank = all) |  | Choose: (blank); true. |

```
m365 entra rolepermission list --resourceNamespace microsoft.directory [--privileged <Only the privileged permissions?>] --output text
```

### Give someone an admin role (whole organization)

Assigns an Entra admin role, e.g. 'Helpdesk Administrator', to a user. Get the exact name from 'List admin roles'.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Role name e.g. Helpdesk Administrator | Yes |  |
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra roleassignment add --roleDefinitionName <Role name> --principal <User>
```

### List administrative units

Administrative units (e.g. one per campus) used to limit what delegated admins can manage.

Only reads - Can save to CSV or JSON.

```
m365 entra administrativeunit list --output text
```

### Members of an administrative unit

Lists the users, groups or devices in one administrative unit.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Administrative unit name | Yes |  |
| Only this kind (blank = all) |  | Choose: (blank); user; group; device. |

```
m365 entra administrativeunit member list --administrativeUnitName <Administrative unit name> [--type <Only this kind>] --output text
```

### Add a user to an administrative unit

Puts a user under an administrative unit. The member list can take a short while (live: about 15 seconds) to show the change.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Administrative unit name | Yes |  |
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra administrativeunit member add --administrativeUnitName <Administrative unit name> --userName <User>
```

### Remove a user from an administrative unit (DESTRUCTIVE)

Takes a user out of an administrative unit. The account itself is not changed; admins scoped to that unit can no longer manage it. The member list can take a short while (live: about 15 seconds) to show the change.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Administrative unit name | Yes |  |
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra administrativeunit member remove --administrativeUnitName <Administrative unit name> --userName <User> --force
```
