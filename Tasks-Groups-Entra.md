Security and Microsoft 365 groups and their members.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [List groups](#list-groups)
- [List groups by type](#list-groups-by-type)
- [Rename a group / change its description](#rename-a-group--change-its-description)
- [Make a member an owner (or back to member)](#make-a-member-an-owner-or-back-to-member)
- [Get group info](#get-group-info)
- [Create group](#create-group)
- [List group members](#list-group-members)
- [Add member to group](#add-member-to-group)
- [Remove member from group (DESTRUCTIVE)](#remove-member-from-group-destructive)
- [Delete group (DESTRUCTIVE)](#delete-group-destructive)

---

### List groups

Lists all groups in the directory.

Only reads - Can save to CSV or JSON.

```
m365 entra group list --output text
```

### List groups by type

Lists only one kind of group.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Type | Yes | Choose: microsoft365; security; distribution; mailEnabledSecurity. |

```
m365 entra group list --type <Type> --output text
```

### Rename a group / change its description

Gives a group a new display name and/or description. Blank boxes are left as they are.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group display name | Yes | *Pick...* lists them. |
| New display name (optional) |  |  |
| New description (optional) |  |  |

```
m365 entra group set --displayName <Group display name> [--newDisplayName <New display name>] [--description <New description>]
```

### Make a member an owner (or back to member)

Changes a group member's role.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group display name | Yes | *Pick...* lists them. |
| User (UPN) | Yes | *Pick...* lists them. |
| New role | Yes | Choose: Owner; Member. |

```
m365 entra group member set --groupName <Group display name> --userNames <User> --role <New role>
```

### Get group info

Shows the details of one group, found by its name.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group display name | Yes | *Pick...* lists them. |

```
m365 entra group get --displayName <Group display name> --output text
```

### Create group

Creates a Microsoft 365 or security group. A Microsoft 365 group needs 'Who can see and join it': Private (only people added), Public (anyone in the organization can join) or HiddenMembership (members are not shown to others). Leave it blank for a security group.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group display name | Yes |  |
| Type | Yes | Choose: microsoft365; security. |
| Who can see and join it (needed for Microsoft 365 groups) |  | Choose: (blank); Private; Public; HiddenMembership. |
| Mail nickname (M365 groups) e.g. sales (optional) |  |  |
| Description (optional) |  |  |

```
m365 entra group add --displayName <Group display name> --type <Type> [--visibility <Who can see and join it>] [--mailNickname <Mail nickname>] [--description <Description>]
```

### List group members

Lists the members of a group.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group display name | Yes | *Pick...* lists them. |

```
m365 entra group member list --groupName <Group display name> --output text
```

### Add member to group

Adds a user to a group with the chosen role.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group display name | Yes | *Pick...* lists them. |
| User (UPN) | Yes | *Pick...* lists them. |
| Role | Yes | Choose: Member; Owner. |

```
m365 entra group member add --groupName <Group display name> --userNames <User> --role <Role>
```

### Remove member from group (DESTRUCTIVE)

Removes a user from a group - as a member, an owner, or both. Microsoft does not let you remove a group's LAST owner ("The group must have at least one owner") - add another owner first.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group display name | Yes | *Pick...* lists them. |
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra group member remove --groupName <Group display name> --userNames <User> --suppressNotFound --force
```

### Delete group (DESTRUCTIVE)

Deletes a group (not its members' accounts).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Group display name | Yes | *Pick...* lists them. |

```
m365 entra group remove --displayName <Group display name> --force
```
