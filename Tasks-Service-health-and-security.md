The state of Microsoft's services, messages, alerts, apps, audit log, retention and sensitivity labels.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Service health right now](#service-health-right-now)
- [Current service issues](#current-service-issues)
- [Message center updates](#message-center-updates)
- [Security alerts](#security-alerts)
- [Organization info](#organization-info)
- [Microsoft Search connectors](#microsoft-search-connectors)
- [Custom attributes apps add to accounts (directory extensions)](#custom-attributes-apps-add-to-accounts-directory-extensions)
- [Apps in the organization (enterprise apps)](#apps-in-the-organization-enterprise-apps)
- [What an app is allowed to do (permission grants)](#what-an-app-is-allowed-to-do-permission-grants)
- [App-only permissions granted to an app](#app-only-permissions-granted-to-an-app)
- [App registrations made in the organization](#app-registrations-made-in-the-organization)
- [Permissions an app registration asks for](#permissions-an-app-registration-asks-for)
- [An app registration's details](#an-app-registrations-details)
- [Roles an app registration defines (app roles)](#roles-an-app-registration-defines-app-roles)
- [An enterprise app's details](#an-enterprise-apps-details)
- [AI agent identities (Entra Agent ID)](#ai-agent-identities-entra-agent-id)
- [AI agent blueprints (Entra Agent ID)](#ai-agent-blueprints-entra-agent-id)
- [AI agent blueprint principals (Entra Agent ID)](#ai-agent-blueprint-principals-entra-agent-id)
- [Group settings for the organization](#group-settings-for-the-organization)
- [Group setting templates](#group-setting-templates)
- [Multi-tenant organization](#multi-tenant-organization)
- [Are names hidden in usage reports?](#are-names-hidden-in-usage-reports)
- [Pronouns setting](#pronouns-setting)
- [Search the audit log](#search-the-audit-log)
- [Retention labels](#retention-labels)
- [Retention event types](#retention-event-types)
- [Retention events](#retention-events)
- [Sensitivity labels](#sensitivity-labels)

---

### Service health right now

The current health of every Microsoft 365 service.

Only reads - Can save to CSV or JSON.

```
m365 tenant serviceannouncement health list --output text
```

### Current service issues

Incidents and advisories Microsoft is working on. Name a service (e.g. Exchange Online) to see only its issues.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Only this service (optional) e.g. Microsoft Teams |  |  |

```
m365 tenant serviceannouncement healthissue list [--service <Only this service>] --output text
```

### Message center updates

Microsoft's announcements of upcoming changes.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Only this service (optional) e.g. SharePoint Online |  |  |

```
m365 tenant serviceannouncement message list [--service <Only this service>] --output text
```

### Security alerts

Security alerts raised for the organization.

Only reads - Can save to CSV or JSON.

```
m365 tenant security alerts list --output text
```

### Organization info

The tenant's ID, name and default domain.

Only reads - Can save to CSV or JSON.

```
m365 tenant info get --output text
```

### Microsoft Search connectors

The Microsoft Search (Graph) connectors that bring outside content into Microsoft Search and Copilot: id, name and state. Blank means none.

Only reads - Can save to CSV or JSON.

```
m365 external connection list --output text
```

### Custom attributes apps add to accounts (directory extensions)

The extra attributes apps have added to users, groups or devices in Entra ID (for example by a sync tool or a provisioning app): name, the app that owns it and the objects it applies to. Fill in an app's name to see only its attributes.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Only this app's attributes (app display name, optional) |  |  |

```
m365 graph directoryextension list [--appName <Only this app's attributes>] --output text
```

### Apps in the organization (enterprise apps)

Every app that has access to the organization - review these regularly.

Only reads - Can save to CSV or JSON.

```
m365 entra enterpriseapp list --output text
```

### What an app is allowed to do (permission grants)

The permissions people consented to for one app. Get its object id from 'Apps in the organization'.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| App's object id (service principal) | Yes |  |

```
m365 entra oauth2grant list --spObjectId <App's object id> --output text
```

### App-only permissions granted to an app

What one app may do on its own, without a signed-in person (application permissions such as reading every mailbox) - the most powerful kind. Use the app's display name from 'Apps in the organization'. An empty result means it has none.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| App display name | Yes |  |

```
m365 entra approleassignment list --appDisplayName <App display name> --output text
```

### App registrations made in the organization

The apps registered in this organization's own Microsoft Entra ID (scripts, integrations, tools such as this one), with when each was made and who can sign in to it.

Only reads - Can save to CSV or JSON.

```
m365 entra app list --properties "displayName,appId,createdDateTime,signInAudience" --output text
```

### Permissions an app registration asks for

The API permissions one app registration requests - delegated (acting as the signed-in person), application (acting on its own) or both. An empty result means it requests none.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| App registration display name | Yes |  |
| Which permissions | Yes | Choose: all; application; delegated. Starts as: all. |

```
m365 entra app permission list --appName <App registration display name> --type <Which permissions> --output text
```

### An app registration's details

One app registration: its name, application (client) ID, who can sign in to it, when it was made, its publisher domain and notes. Use the display name from 'App registrations made in the organization'.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| App registration display name | Yes |  |

```
m365 entra app get --name <App registration display name> --properties "displayName,appId,signInAudience,createdDateTime,publisherDomain,notes" --output text
```

### Roles an app registration defines (app roles)

The app roles one app registration defines - the roles its admins can give to people, groups or other apps. An empty result means it defines none.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| App registration display name | Yes |  |

```
m365 entra app role list --appName <App registration display name> --output text
```

### An enterprise app's details

One app from 'Apps in the organization': its name, application ID, whether it is turned on, whether people need to be assigned to it before they can use it, its type, publisher, who can sign in and its home page. The display name must be unique.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Enterprise app display name | Yes |  |

```
m365 entra enterpriseapp get --displayName <Enterprise app display name> --query "{displayName:displayName,appId:appId,accountEnabled:accountEnabled,appRoleAssignmentRequired:appRoleAssignmentRequired,servicePrincipalType:servicePrincipalType,publisherName:publisherName,signInAudience:signInAudience,homepage:homepage}" --output text
```

### AI agent identities (Entra Agent ID)

The AI agents registered in Microsoft Entra ID with their own identity (Entra Agent ID): name and id. Blank means none.

Only reads - Can save to CSV or JSON.

```
m365 entra agent list --output text
```

### AI agent blueprints (Entra Agent ID)

The blueprints (templates) that AI agent identities are made from in Microsoft Entra ID: name and id. Blank means none. Needs CLI for Microsoft 365 12.0 or newer.

Only reads - Can save to CSV or JSON.

```
m365 entra agent blueprint list --output text
```

### AI agent blueprint principals (Entra Agent ID)

The blueprint principals in your tenant - a blueprint's presence here, like an app's enterprise app: name and id. Blank means none. Needs CLI for Microsoft 365 12.0 or newer.

Only reads - Can save to CSV or JSON.

```
m365 entra agent blueprintprincipal list --output text
```

### Group settings for the organization

The organization-wide settings for Microsoft 365 groups (for example who may create groups, guest access, naming rules), if any were set. An empty result means the defaults are used.

Only reads - Can save to CSV or JSON.

```
m365 entra groupsetting list --output text
```

### Group setting templates

The templates the organization-wide group settings are made from (for example Group.Unified for Microsoft 365 groups, Group.Unified.Guest for guest access): name, id and the settings each one holds. Read-only.

Only reads - Can save to CSV or JSON.

```
m365 entra groupsettingtemplate list --output text
```

### Multi-tenant organization

Whether this tenant belongs to a multi-tenant organization (several Microsoft 365 tenants of one organization working together), with its name and state. Blank fields mean it does not.

Only reads - Can save to CSV or JSON.

```
m365 entra multitenant get --output text
```

### Are names hidden in usage reports?

Whether usage reports show people's names or hide them (Microsoft 365 admin center &gt; Settings &gt; Org settings &gt; Reports).

Only reads - Can save to CSV or JSON.

```
m365 tenant report settings get --output text
```

### Pronouns setting

Whether people in the organization can add pronouns to their profile.

Only reads - Can save to CSV or JSON.

```
m365 tenant people pronouns get --output text
```

### Search the audit log

Audit records of one kind (sign-ins and directory changes, Exchange, SharePoint...). Dates like 2026-10-01. Needs audit logging switched on.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Kind of records | Yes | Choose: AzureActiveDirectory; Exchange; SharePoint; General; DLP. |
| From (optional) e.g. 2026-10-01 |  |  |
| Until (optional) |  |  |

```
m365 purview auditlog list --contentType <Kind of records> [--startTime <From>] [--endTime <Until>] --output text
```

### Retention labels

The retention labels defined in Purview.

Only reads - Can save to CSV or JSON.

```
m365 purview retentionlabel list --output text
```

### Retention event types

The event types (for example 'Employee leaves') that event-based retention labels in Purview start counting from. Blank means none.

Only reads - Can save to CSV or JSON.

```
m365 purview retentioneventtype list --output text
```

### Retention events

The retention events recorded in Purview - each one starts the clock for the event-based retention labels of its event type (for example a staff member leaving). Blank means none have been recorded.

Only reads - Can save to CSV or JSON.

```
m365 purview retentionevent list --output text
```

### Sensitivity labels

The sensitivity labels defined in Purview. 'The resource could not be found' means the organization has none, or its licenses do not include them (Microsoft Purview Information Protection).

Only reads - Can save to CSV or JSON.

```
m365 purview sensitivitylabel list --output text
```
