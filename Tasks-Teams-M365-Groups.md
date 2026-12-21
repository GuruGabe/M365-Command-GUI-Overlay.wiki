Teams, their members, channels, settings and apps, and Microsoft 365 groups.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Add member to a Team](#add-member-to-a-team)
- [List Microsoft 365 groups](#list-microsoft-365-groups)
- [Microsoft 365 groups without owners](#microsoft-365-groups-without-owners)
- [Get a Team / Microsoft 365 group's info](#get-a-team--microsoft-365-groups-info)
- [List a Team's members and owners](#list-a-teams-members-and-owners)
- [Change someone's role in a Team](#change-someones-role-in-a-team)
- [Remove someone from a Team (DESTRUCTIVE)](#remove-someone-from-a-team-destructive)
- [Turn a Microsoft 365 group into a Team](#turn-a-microsoft-365-group-into-a-team)
- [Deleted Microsoft 365 groups (recycle bin)](#deleted-microsoft-365-groups-recycle-bin)
- [Restore a deleted Microsoft 365 group](#restore-a-deleted-microsoft-365-group)
- [List all Teams](#list-all-teams)
- [Teams a user is in](#teams-a-user-is-in)
- [Get a Team's settings](#get-a-teams-settings)
- [Team settings review](#team-settings-review)
- [Create a Team](#create-a-team)
- [Archive a Team](#archive-a-team)
- [Archive a Team and make its files read-only](#archive-a-team-and-make-its-files-read-only)
- [Unarchive a Team](#unarchive-a-team)
- [Delete a Team (DESTRUCTIVE)](#delete-a-team-destructive)
- [List a Team's channels](#list-a-teams-channels)
- [Add a channel to a Team](#add-a-channel-to-a-team)
- [Delete a channel (DESTRUCTIVE)](#delete-a-channel-destructive)
- [List a channel's members](#list-a-channels-members)
- [Apps installed in a Team](#apps-installed-in-a-team)
- [Teams apps in the organization's app catalog](#teams-apps-in-the-organizations-app-catalog)
- [Teams apps a person has installed](#teams-apps-a-person-has-installed)

---

### Add member to a Team

Adds a user to a Microsoft Team (M365 group) as Member or Owner.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team display name e.g. Engineering | Yes | *Pick...* lists them. |
| User (UPN) | Yes | *Pick...* lists them. |
| Role | Yes | Choose: Member; Owner. |

```
m365 entra m365group user add --teamName <Team display name> --userNames <User> --role <Role>
```

### List Microsoft 365 groups

Every Microsoft 365 group (every Team has one). For a group's SharePoint site, use SharePoint &gt; List team or communication sites.

Only reads - Can save to CSV or JSON.

```
m365 entra m365group list --output text
```

### Microsoft 365 groups without owners

Groups nobody owns - nobody can manage their members or settings.

Only reads - Can save to CSV or JSON.

```
m365 entra m365group list --orphaned --output text
```

### Get a Team / Microsoft 365 group's info

Shows one Microsoft 365 group (or Team).

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team / group display name | Yes | *Pick...* lists them. |

```
m365 entra m365group get --displayName <Team / group display name> --output text
```

### List a Team's members and owners

Lists who is in a Team / Microsoft 365 group. Choose a role to see only owners or members.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team / group display name | Yes | *Pick...* lists them. |
| Only this role (blank = everyone) |  | Choose: (blank); Owner; Member. |

```
m365 entra m365group user list --groupDisplayName <Team / group display name> [--role <Only this role>] --output text
```

### Change someone's role in a Team

Makes a Team member an owner, or an owner a member.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team display name | Yes | *Pick...* lists them. |
| User (UPN) | Yes | *Pick...* lists them. |
| New role | Yes | Choose: Owner; Member. |

```
m365 entra m365group user set --teamName <Team display name> --userNames <User> --role <New role>
```

### Remove someone from a Team (DESTRUCTIVE)

Removes a member or owner from a Team / Microsoft 365 group.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team display name | Yes | *Pick...* lists them. |
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra m365group user remove --teamName <Team display name> --userNames <User> --force
```

### Turn a Microsoft 365 group into a Team

Adds Microsoft Teams to an existing Microsoft 365 group.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group display name | Yes | *Pick...* lists them. |

```
m365 entra m365group teamify --displayName <Group display name>
```

### Deleted Microsoft 365 groups (recycle bin)

Microsoft 365 groups and Teams deleted in the last 30 days.

Only reads - Can save to CSV or JSON.

```
m365 entra m365group recyclebinitem list --output text
```

### Restore a deleted Microsoft 365 group

Brings back a deleted group or Team (within 30 days), with its files and mail. Fill in the name OR the id. If two deleted groups have that name, Microsoft lists both ids - run it again with the id.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Display name of the deleted group |  |  |
| OR its id (when two deleted groups have the same name) |  |  |

```
m365 entra m365group recyclebinitem restore [--displayName <Display name of the deleted group>] [--id <OR its id>]
```

### List all Teams

Every Microsoft Teams team in the organization.

Only reads - Can save to CSV or JSON.

```
m365 teams team list --output text
```

### Teams a user is in

The Teams one person is a direct member of.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 teams team list --joined --userName <User> --output text
```

### Get a Team's settings

Shows one Team's settings (messaging, guests, fun settings...).

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team display name | Yes | *Pick...* lists them. |

```
m365 teams team get --name <Team display name> --output text
```

### Team settings review

One Team - or every Team when the box is left blank - in plain words: who can find and join it, whether it is archived, how many owners, members and guests it has, and its guest, member, messaging and fun settings. Points out a Team with no owner, a public Team, guests, and guests who can create, edit or delete channels. Changes nothing; a CSV is saved in the Records folder.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Team display name (blank = every Team) |  | *Pick...* lists them. |

### Create a Team

Creates a new Team (with its Microsoft 365 group and SharePoint site) and waits until it is ready. Owners / members: comma-separated sign-in names.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team name | Yes |  |
| Description | Yes |  |
| Owners (UPNs, comma-separated, optional) |  |  |
| Members (UPNs, comma-separated, optional) |  |  |

```
m365 teams team add --name <Team name> --description <Description> [--ownerUserNames <Owners>] [--memberUserNames <Members>] --wait
```

### Archive a Team

Makes a Team read-only (e.g. a finished class or project). It can be restored with 'Unarchive a Team'.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team display name | Yes | *Pick...* lists them. |

```
m365 teams team archive --name <Team display name>
```

### Archive a Team and make its files read-only

Archives the Team AND makes its SharePoint files read-only for members. Needs the Team's SharePoint site: if Microsoft answers BadRequest ('... the team's site url is not available'), the site is not ready yet - try again later, or use 'Archive a Team'.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team display name | Yes | *Pick...* lists them. |

```
m365 teams team archive --name <Team display name> --shouldSetSpoSiteReadOnlyForMembers
```

### Unarchive a Team

Makes an archived Team active again.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team display name | Yes | *Pick...* lists them. |

```
m365 teams team unarchive --name <Team display name>
```

### Delete a Team (DESTRUCTIVE)

Deletes the Team, its group, files and conversations (recoverable for 30 days from 'Deleted Microsoft 365 groups').

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team display name | Yes | *Pick...* lists them. |

```
m365 teams team remove --name <Team display name> --force
```

### List a Team's channels

The channels in one Team. Choose a type to see only those.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team display name | Yes | *Pick...* lists them. |
| Only this type (blank = all) |  | Choose: (blank); standard; private; shared. |

```
m365 teams channel list --teamName <Team display name> [--type <Only this type>] --output text
```

### Add a channel to a Team

Adds a channel. A private or shared channel needs an owner.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team display name | Yes | *Pick...* lists them. |
| Channel name | Yes |  |
| Description (optional) |  |  |
| Type | Yes | Choose: standard; private; shared. |
| Owner (UPN) - needed for private / shared |  | *Pick...* lists them. |

```
m365 teams channel add --teamName <Team display name> --name <Channel name> [--description <Description>] --type <Type> [--owner <Owner>]
```

### Delete a channel (DESTRUCTIVE)

Deletes a channel and its conversations.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team display name | Yes | *Pick...* lists them. |
| Channel name | Yes |  |

```
m365 teams channel remove --teamName <Team display name> --name <Channel name> --force
```

### List a channel's members

Who is in one channel. Choose a role to see only those.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team display name | Yes | *Pick...* lists them. |
| Channel name | Yes |  |
| Only this role (blank = all) |  | Choose: (blank); owner; member; guest. |

```
m365 teams channel member list --teamName <Team display name> --channelName <Channel name> [--role <Only this role>] --output text
```

### Apps installed in a Team

The apps added to one Team (including the built-in ones such as Activity and Calling).

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team display name | Yes | *Pick...* lists them. |

```
m365 teams team app list --teamName <Team display name> --output text
```

### Teams apps in the organization's app catalog

Apps people can add in Teams. 'organization' = apps your organization uploaded for everyone; 'store' = Microsoft's store (thousands of apps); blank = all. An empty result means there are none of that kind.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Only these apps (blank = all) |  | Choose: organization; sideloaded; store; (blank). Starts as: organization. |

```
m365 teams app list [--distributionMethod <Only these apps>] --output text
```

### Teams apps a person has installed

The apps in one person's Teams (their personal apps, including the built-in ones).

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 teams user app list --userName <User> --output text
```
