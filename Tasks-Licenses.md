See the licenses you own, who has them, and assign or remove them.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [View all licenses (tenant SKUs)](#view-all-licenses-tenant-skus)
- [List users with a specific license](#list-users-with-a-specific-license)
- [Assign license(s)](#assign-licenses)
- [Remove license(s) (DESTRUCTIVE)](#remove-licenses-destructive)

---

### View all licenses (tenant SKUs)

Lists the license SKUs your tenant owns, with used/total counts and each SKU's id (needed for the tasks below).

Only reads - Can save to CSV or JSON.

```
m365 entra license list --output text
```

### List users with a specific license

Lists every user assigned a given license. Get the SKU id from 'View all licenses' (the skuId GUID).

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| License SKU id (GUID, from View all licenses) | Yes |  |

```
m365 entra user list --properties "displayName,userPrincipalName,assignedLicenses" --query "[?assignedLicenses[?skuId=='<License SKU id>']].{displayName:displayName,userPrincipalName:userPrincipalName}" --output text
```

### Assign license(s)

Assigns one or more license SKUs (comma-separated ids) to a user. The user must have a usage location set.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |
| License SKU id(s), comma-separated | Yes |  |

```
m365 entra user license add --userName <User> --ids <License SKU id(s)>
```

### Remove license(s) (DESTRUCTIVE)

Removes one or more license SKUs from a user.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |
| License SKU id(s), comma-separated | Yes |  |

```
m365 entra user license remove --userName <User> --ids <License SKU id(s)> --force
```
