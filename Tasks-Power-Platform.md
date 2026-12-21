Look at flows, apps, environments, gateways and connectors. These tasks only read.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Power Platform environments](#power-platform-environments)
- [Power Automate flows and Power Apps review](#power-automate-flows-and-power-apps-review)
- [Owners of a flow](#owners-of-a-flow)
- [Run history of a flow](#run-history-of-a-flow)
- [Deleted flows (can be restored for 21 days)](#deleted-flows-can-be-restored-for-21-days)
- [Who can use a Power App](#who-can-use-a-power-app)
- [Power Platform tenant settings](#power-platform-tenant-settings)
- [Copilot Studio agents in an environment](#copilot-studio-agents-in-an-environment)
- [Solutions in an environment](#solutions-in-an-environment)
- [Dataverse tables in an environment](#dataverse-tables-in-an-environment)
- [Solution publishers in an environment](#solution-publishers-in-an-environment)
- [AI Builder models in an environment](#ai-builder-models-in-an-environment)
- [On-premises data gateways](#on-premises-data-gateways)
- [Custom connectors in an environment](#custom-connectors-in-an-environment)
- [Apps allowed to manage Power Platform](#apps-allowed-to-manage-power-platform)

---

### Power Platform environments

Lists the Power Platform environments (where Power Automate flows and Power Apps live): name, whether it is the default one, type and region. The Name column is what other Power Platform commands need. You need to be a Power Platform or Global administrator.

Only reads - Can save to CSV or JSON.

```
m365 flow environment list --query "[].{Environment:properties.displayName,Default:properties.isDefault,Type:properties.environmentSku,Region:location,Name:name}" --output text
```

### Power Automate flows and Power Apps review

Every flow and every app in every environment, read as an administrator: who made it, whether it is on, when it last changed and - unless you choose the faster list - each flow's trigger and connectors. Points out flows and apps made by a guest or by an account that was deleted, ones that can send data outside Microsoft 365 (Gmail, Google Drive, Dropbox, FTP...), flows that call web addresses or start when someone calls theirs, and flows Microsoft suspended. Changes nothing; a CSV is saved in the Records folder. You need to be a Power Platform or Global administrator.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| How much to read | Yes | Choose: Read each flow's trigger and connectors (slower); List the flows only (faster - nothing is pointed out about connectors). |

### Owners of a flow

Who owns one Power Automate flow (and can change it). Id is the person's or group's Entra object id; Type says which. CLI versions before 12.1 refuse some real flow ids with 'flowName: Invalid UUID' (fixed in 12.1.0) - update the CLI (Settings &gt; Set up the CLI) if you see it. You need to be a Power Platform or Global administrator.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Environment name (the Name column of 'Power Platform environments') | Yes |  |
| Flow id (the id column of the flows review's CSV) | Yes |  |

```
m365 flow owner list --environmentName <Environment name> --flowName <Flow id> --asAdmin --output text
```

### Run history of a flow

When one Power Automate flow ran and whether each run worked. Blank means it has not run (or not in the time Microsoft keeps run history). CLI versions before 12.1 refuse some real flow ids with 'flowName: Invalid UUID' (fixed in 12.1.0) - update the CLI (Settings &gt; Set up the CLI) if you see it. You need to be a Power Platform or Global administrator.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Environment name (the Name column of 'Power Platform environments') | Yes |  |
| Flow id (the id column of the flows review's CSV) | Yes |  |
| Only runs that (blank = all) |  | Choose: (blank); Failed; Succeeded; Running; Cancelled. |

```
m365 flow run list --environmentName <Environment name> --flowName <Flow id> [--status <Only runs that>] --asAdmin --output text
```

### Deleted flows (can be restored for 21 days)

Power Automate flows deleted in the last 21 days, which can still be restored. Flows that are part of a solution are not listed. Blank means none. You need to be a Power Platform or Global administrator.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Environment name (the Name column of 'Power Platform environments') | Yes |  |

```
m365 flow recyclebinitem list --environmentName <Environment name> --output text
```

### Who can use a Power App

The people and groups who own, can edit or can run one Power App. Owner = the owner, CanEdit = co-owners, CanView = can run it. PrincipalId is their Entra object id. You need to be a Power Platform or Global administrator.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| App id (the id column of the flows and apps review's CSV) | Yes |  |
| Environment name (the Name column of 'Power Platform environments') | Yes |  |
| Only this kind (blank = all) |  | Choose: (blank); Owner; CanEdit; CanView. |

```
m365 pa app permission list --appName <App id> --environmentName <Environment name> [--roleName <Only this kind>] --asAdmin --output text
```

### Power Platform tenant settings

The organization-wide Power Platform settings worth checking: whether only admins may create environments (production, trial, developer) and portals, whether apps may be shared with everyone, whether guests may make apps, whether Copilot is off in Power Apps / Power Automate, and the weekly admin digest. 'true' / 'false' answer the name on the left. Changed in the Power Platform admin center. You need to be a Power Platform or Global administrator.

Only reads - Can save to CSV or JSON.

```
m365 pp tenant settings list --query "{OnlyAdminsCreateEnvironments:disableEnvironmentCreationByNonAdminUsers,OnlyAdminsCreateTrialEnvironments:disableTrialEnvironmentCreationByNonAdminUsers,OnlyAdminsCreateDeveloperEnvironments:powerPlatform.governance.disableDeveloperEnvironmentCreationByNonAdminUsers,OnlyAdminsCreatePortals:disablePortalsCreationByNonAdminUsers,AppsCannotBeSharedWithEveryone:powerPlatform.powerApps.disableShareWithEveryone,GuestsCanMakeApps:powerPlatform.powerApps.enableGuestsToMake,CopilotInPowerAppsOff:powerPlatform.powerApps.disableCopilot,CopilotInPowerAutomateOff:powerPlatform.powerAutomate.disableCopilot,WeeklyAdminDigestOff:powerPlatform.governance.disableAdminDigest}" --output text
```

### Copilot Studio agents in an environment

The Copilot Studio agents (bots) in one environment, read as an administrator: name, when each was made, published and last changed. Blank means none. You need to be a Power Platform or Global administrator.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Environment name (the Name column of 'Power Platform environments') | Yes |  |

```
m365 pp copilot list --environmentName <Environment name> --asAdmin --output text
```

### Solutions in an environment

The solutions (packages of apps, flows, tables and other parts) installed in one environment: name, version and publisher. You need access to the environment's Dataverse, or to be a Power Platform or Global administrator.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Environment name (the Name column of 'Power Platform environments') | Yes |  |

```
m365 pp solution list --environmentName <Environment name> --output text
```

### Dataverse tables in an environment

Every Dataverse table in one environment (hundreds - most are Microsoft's own): schema name, logical name and whether it is part of a managed solution. You need access to the environment's Dataverse, or to be a Power Platform or Global administrator.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Environment name (the Name column of 'Power Platform environments') | Yes |  |

```
m365 pp dataverse table list --environmentName <Environment name> --output text
```

### Solution publishers in an environment

The publishers of the solutions in one environment (the company or person each solution says it comes from): id, unique name and display name. Microsoft's own publishers are left out. You need access to the environment's Dataverse, or to be a Power Platform or Global administrator.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Environment name (the Name column of 'Power Platform environments') | Yes |  |

```
m365 pp solution publisher list --environmentName <Environment name> --output text
```

### AI Builder models in an environment

The AI Builder models (forms processing, prediction, text and other AI models) people built in one environment. Blank means none. You need access to the environment's Dataverse, or to be a Power Platform or Global administrator.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Environment name (the Name column of 'Power Platform environments') | Yes |  |

```
m365 pp aibuildermodel list --environmentName <Environment name> --output text
```

### On-premises data gateways

The on-premises data gateways that let Power Platform and Power BI reach servers inside your network - only the ones YOU are a gateway admin of (the CLI cannot list the others; the Power Platform admin center shows all of them to a Global administrator). Blank means none of yours.

Only reads - Can save to CSV or JSON.

```
m365 pp gateway list --output text
```

### Custom connectors in an environment

Custom connectors made in one environment (connections to outside services that someone built themselves) - only the ones YOU can use (the CLI asks as you, not as an administrator, so even a Global administrator sees only their own). Blank means none of those.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Environment name (the Name column of 'Power Platform environments') | Yes |  |

```
m365 pa connector list --environmentName <Environment name> --output text
```

### Apps allowed to manage Power Platform

App registrations given administrator access to Power Platform (management apps): each one's application id, which 'App registrations made in the organization' can name. Blank means none. You need to be a Power Platform or Global administrator.

Only reads - Can save to CSV or JSON.

```
m365 pp managementapp list --output text
```
