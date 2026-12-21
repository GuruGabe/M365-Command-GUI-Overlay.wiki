Check the CLI, its sign-in and the saved connections.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Login status](#login-status)
- [CLI version](#cli-version)
- [Tenant ID](#tenant-id)
- [Organization (tenant) details](#organization-tenant-details)
- [List saved connections (accounts / tenants)](#list-saved-connections-accounts--tenants)
- [Switch to another connection](#switch-to-another-connection)
- [Rename a connection](#rename-a-connection)
- [Remove a saved connection](#remove-a-saved-connection)
- [Sign in another account (adds a connection)](#sign-in-another-account-adds-a-connection)
- [Sign out](#sign-out)

---

### Login status

Shows whether the CLI is signed in and to which tenant.

Only reads.

```
m365 status
```

### CLI version

Shows the CLI for Microsoft 365 version.

Only reads.

```
m365 version
```

### Tenant ID

Shows the tenant's directory (tenant) id.

Only reads.

```
m365 tenant id get
```

### Organization (tenant) details

The organization's name, tenant id and type, and when directory sync (Entra Connect) last ran. Blank values are not shown.

Only reads - Can save to CSV or JSON.

```
m365 entra organization list --properties displayName,id,tenantType,countryLetterCode,onPremisesSyncEnabled,onPremisesLastSyncDateTime --output text
```

### List saved connections (accounts / tenants)

Lists every account the CLI is signed in with (a 'connection' each) and which one is active. The Connection list at the top of the window switches between them.

Only reads - Can save to CSV or JSON.

```
m365 connection list --output text
```

### Switch to another connection

Makes another saved connection the active one: every command after this runs as that account, in its tenant. Same as choosing it in the Connection list at the top of the window.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Connection name or ID (see List saved connections) | Yes | *Pick...* lists them. |

```
m365 connection use --name <Connection name or ID>
```

### Rename a connection

Gives a saved connection an easy name (e.g. 'school' or 'test tenant') instead of its long ID.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Connection name or ID (see List saved connections) | Yes | *Pick...* lists them. |
| New name | Yes |  |

```
m365 connection set --name <Connection name or ID> --newName <New name>
```

### Remove a saved connection

Forgets a saved connection and its sign-in on this computer. Nothing changes in Microsoft 365; sign in again to get it back.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Connection name or ID (see List saved connections) | Yes | *Pick...* lists them. |

```
m365 connection remove --name <Connection name or ID> --force
```

### Sign in another account (adds a connection)

Signs the CLI in with another account or tenant and keeps the current one as a saved connection. 'deviceCode': a web address and a code appear in the output - open the address on any device, type the code and sign in; 'browser': a sign-in page opens in this computer's web browser. The new connection becomes the active one.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| How to sign in | Yes | Choose: deviceCode; browser. |
| Name for the new connection (optional) e.g. school |  |  |

```
m365 login --authType <How to sign in> [--connectionName <Name for the new connection>]
```

### Sign out

Signs the CLI out of Microsoft 365 and removes its sign-in tokens from this computer. Run 'Sign in another account' (or 'm365 login') to sign in again.

**Asks "Are you sure?" first**.

```
m365 logout
```
