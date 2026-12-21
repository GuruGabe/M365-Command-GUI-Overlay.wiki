Create, look up, change, block, hand over and delete accounts, and manage guests.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [List users](#list-users)
- [List guest users](#list-guest-users)
- [Get user info](#get-user-info)
- [Create user](#create-user)
- [Reset password](#reset-password)
- [Rename user (display / first / last name)](#rename-user-display--first--last-name)
- [Set usage location](#set-usage-location)
- [Block sign-in](#block-sign-in)
- [Unblock sign-in](#unblock-sign-in)
- [Delete user (DESTRUCTIVE)](#delete-user-destructive)
- [List deleted users (recycle bin)](#list-deleted-users-recycle-bin)
- [Restore deleted user](#restore-deleted-user)
- [Staff hand-off - someone is leaving](#staff-hand-off---someone-is-leaving)
- [List members only (no guests)](#list-members-only-no-guests)
- [Get user info with their manager](#get-user-info-with-their-manager)
- [Groups a user belongs to](#groups-a-user-belongs-to)
- [A user's licenses](#a-users-licenses)
- [Set job title / department / office](#set-job-title--department--office)
- [Set a user's manager](#set-a-users-manager)
- [Remove a user's manager](#remove-a-users-manager)
- [Invite a guest (external user)](#invite-a-guest-external-user)
- [Check a password against the policy](#check-a-password-against-the-policy)
- [MFA / sign-in methods report](#mfa--sign-in-methods-report)
- [Permanently delete a user from the recycle bin (DESTRUCTIVE)](#permanently-delete-a-user-from-the-recycle-bin-destructive)
- [Empty the user recycle bin (DESTRUCTIVE)](#empty-the-user-recycle-bin-destructive)
- [Remove ALL guest users (DESTRUCTIVE)](#remove-all-guest-users-destructive)

---

### List users

Lists all users in the directory.

Only reads - Can save to CSV or JSON.

```
m365 entra user list --output text
```

### List guest users

Lists only external / guest accounts.

Only reads - Can save to CSV or JSON.

```
m365 entra user list --type Guest --output text
```

### Get user info

Shows the details of one user, found by their UPN.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) e.g. jdoe@contoso.com | Yes | *Pick...* lists them. |

```
m365 entra user get --userName <User> --output text
```

### Create user

Creates a new member account. Set the usage location so the account can be licensed later. Leave the password box blank for a random one (16 letters, digits and symbols), shown once in its own window with a Copy button and never saved in any log. Choose Yes to make the user change it at their first sign-in. Run for each CSV row needs a password in every row.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Display name e.g. John Doe | Yes |  |
| User (UPN) e.g. jdoe@contoso.com | Yes |  |
| Initial password (blank = a random one) |  |  |
| Usage location e.g. US (optional) |  |  |
| Require a password change at first sign-in |  | Choose: No; Yes. Starts as: No. |

```
m365 entra user add --displayName <Display name> --userName <User> --password <Initial password> [--usageLocation <Usage location>] [--forceChangePasswordNextSignIn <Require a password change at first sign-in>]
```

### Reset password

Sets a new password. Leave the password box blank for a random one (16 letters, digits and symbols), shown once in its own window with a Copy button and never saved in any log. Choose Yes to make the user change it at their next sign-in; leave No for accounts whose users may not change their own password (for example students). Run for each CSV row needs a password in every row.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |
| New password (blank = a random one) |  |  |
| Require a password change at next sign-in |  | Choose: No; Yes. Starts as: No. |

```
m365 entra user set --userName <User> --resetPassword --newPassword <New password> [--forceChangePasswordNextSignIn <Require a password change at next sign-in>]
```

### Rename user (display / first / last name)

Changes the user's names. The sign-in name (UPN) does not change.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |
| New display name (optional) |  |  |
| New first name (optional) |  |  |
| New last name (optional) |  |  |

```
m365 entra user set --userName <User> [--displayName <New display name>] [--firstName <New first name>] [--lastName <New last name>]
```

### Set usage location

Sets the country the account is used from (required before assigning licenses).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |
| Usage location e.g. US | Yes |  |

```
m365 entra user set --userName <User> --usageLocation <Usage location>
```

### Block sign-in

Disables the account so the user cannot sign in; keeps the account/data.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra user set --userName <User> --accountEnabled false
```

### Unblock sign-in

Re-enables a blocked account.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra user set --userName <User> --accountEnabled true
```

### Delete user (DESTRUCTIVE)

Deletes the account (recoverable from the Entra recycle bin for 30 days).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra user remove --userName <User> --force
```

### List deleted users (recycle bin)

Lists users that were deleted within the last 30 days.

Only reads - Can save to CSV or JSON.

```
m365 entra user recyclebinitem list --output text
```

### Restore deleted user

Restores a soft-deleted user by their object id (from the recycle bin list).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User object id (from recycle bin list) | Yes |  |

```
m365 entra user recyclebinitem restore --id <User object id>
```

### Staff hand-off - someone is leaving

Saves a record of the person's groups and licenses, then does the steps chosen below in a safe order: block sign-in, sign them out, copy their OneDrive files to their manager (while the license still exists), set an automatic reply, remove them from their groups, remove their licenses. Asks once before changing anything. Removing licenses deletes their mailbox 30 days later - it is No by default.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Leaver (UPN) | Yes | *Pick...* lists them. |
| Their manager (UPN) - gets the OneDrive files |  | *Pick...* lists them. |
| Block sign-in | Yes | Choose: Yes; No. Starts as: Yes. |
| Sign them out everywhere | Yes | Choose: Yes; No. Starts as: Yes. |
| Copy their OneDrive files to the manager | Yes | Choose: Yes; No. Starts as: Yes. |
| Set an automatic reply (needs an app-only CLI sign-in) | Yes | Choose: Yes; No. Starts as: No. |
| Automatic reply message |  |  |
| Remove them from every group | Yes | Choose: Yes; No. Starts as: No. |
| Remove their licenses (mailbox deleted 30 days later) | Yes | Choose: Yes; No. Starts as: No. |

### List members only (no guests)

Lists the organization's own accounts, without guests.

Only reads - Can save to CSV or JSON.

```
m365 entra user list --type Member --output text
```

### Get user info with their manager

Shows one user's details and who their manager is.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra user get --userName <User> --withManager --output text
```

### Groups a user belongs to

Lists every group the user is a member of.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra user groupmembership list --userName <User> --output text
```

### A user's licenses

Lists the licenses assigned to one user.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra user license list --userName <User> --output text
```

### Set job title / department / office

Changes a user's job title, department, office location or company name. Blank boxes are left as they are.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |
| Job title (optional) |  |  |
| Department (optional) |  |  |
| Office location (optional) |  |  |
| Company name (optional) |  |  |

```
m365 entra user set --userName <User> [--jobTitle <Job title>] [--department <Department>] [--officeLocation <Office location>] [--companyName <Company name>]
```

### Set a user's manager

Sets who the user reports to.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |
| Manager (UPN) | Yes | *Pick...* lists them. |

```
m365 entra user set --userName <User> --managerUserName <Manager>
```

### Remove a user's manager

Clears who the user reports to.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra user set --userName <User> --removeManager
```

### Invite a guest (external user)

Invites someone outside the organization and emails them the invitation. 'Guest invitations not allowed for your company' means the organization's settings do not allow it (Microsoft Entra admin center &gt; External Identities &gt; External collaboration settings).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Their email address | Yes |  |
| Display name (optional) |  |  |
| Welcome message (optional) |  |  |

```
m365 entra user guest add --emailAddress <Their email address> [--displayName <Display name>] [--welcomeMessage <Welcome message>] --sendInvitationMessage
```

### Check a password against the policy

Tells you whether a password meets the organization's password rules - nothing is changed. (Microsoft marks this API as preview.)

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Password to check | Yes |  |

```
m365 entra user password validate --password <Password to check> --output text
```

### MFA / sign-in methods report

Who has registered multi-factor authentication and which methods. Needs the AuditLog.Read.All permission and an Entra ID P1/P2 tenant.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Only users registered for MFA? (blank = everyone) |  | Choose: (blank); true; false. |
| Members or guests (blank = both) |  | Choose: (blank); member; guest. |

```
m365 entra user registrationdetails list [--isMfaRegistered <Only users registered for MFA?>] [--userType <Members or guests>] --output text
```

### Permanently delete a user from the recycle bin (DESTRUCTIVE)

Deletes a deleted user for good - it can NOT be restored afterwards. Get the id from 'List deleted users (recycle bin)'.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User object id (from recycle bin list) | Yes |  |

```
m365 entra user recyclebinitem remove --id <User object id> --force
```

### Empty the user recycle bin (DESTRUCTIVE)

Permanently deletes EVERY user in the recycle bin - none can be restored afterwards.

**Asks "Are you sure?" first**.

```
m365 entra user recyclebinitem clear --force
```

### Remove ALL guest users (DESTRUCTIVE)

Finds every guest account, shows you the count, asks you to type DELETE, then removes them one by one. Nothing is deleted until you confirm.

Guided task (several steps) - **Asks "Are you sure?" first**.
