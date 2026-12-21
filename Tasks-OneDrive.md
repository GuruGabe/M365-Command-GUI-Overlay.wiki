Find people's OneDrives and copy or move their files.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [List every OneDrive](#list-every-onedrive)
- [Find a user's OneDrive address](#find-a-users-onedrive-address)
- [A user's OneNote notebooks](#a-users-onenote-notebooks)
- [Copy a user's OneDrive files to another user](#copy-a-users-onedrive-files-to-another-user)
- [Move a user's OneDrive files to a Team or SharePoint site](#move-a-users-onedrive-files-to-a-team-or-sharepoint-site)

---

### List every OneDrive

Every person's OneDrive, with its owner, size and address (SharePoint administrator).

Only reads - Can save to CSV or JSON.

```
m365 onedrive list --output text
```

### Find a user's OneDrive address

Shows the web address of a user's OneDrive (empty if their OneDrive has never been set up - it is created the first time they open it).

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra user get --userName <User> --properties userPrincipalName,mySite --output text
```

### A user's OneNote notebooks

The OneNote notebooks in one user's OneDrive: name, when each was made and its id. Signed in as yourself, you see another person's only if they shared them with you (otherwise 'Access denied') - or when the CLI is signed in app-only.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 onenote notebook list --userName <User> --output text
```

### Copy a user's OneDrive files to another user

For a person who is leaving: copies EVERYTHING in their OneDrive into a new folder in another person's OneDrive (e.g. their manager). Nothing is removed from the original owner, and files with the same name are renamed, never overwritten. Shows the file count and asks before copying; afterwards counts the files that arrived and saves a CSV record in the Logs folder. You need to be a SharePoint or Global administrator: M365GUI gives you access to both OneDrives for the copy and takes it away again afterwards (unless you choose to keep it).

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| From: whose files (UPN) e.g. jdoe@contoso.com | Yes | *Pick...* lists them. |
| To: who gets a copy (UPN) e.g. manager@contoso.com | Yes | *Pick...* lists them. |
| Folder name in their OneDrive (optional - default 'Files from &lt;name&gt; &lt;date&gt;') |  |  |
| Afterwards | Yes | Choose: Remove my temporary access when done; Keep my access to both OneDrives. |

### Move a user's OneDrive files to a Team or SharePoint site

MOVES everything in one person's OneDrive into a new folder in a Team's files (its SharePoint library) or any SharePoint site - the Microsoft version of moving files to a Google Shared Drive. The files leave the OneDrive. Fill in EITHER the Team OR the Site URL. First it saves who has access to every item shared on its own (sharing does not carry over to another site), shows the file count and asks; afterwards it counts the files that arrived. Files with the same name are renamed, never overwritten. You need to be a SharePoint or Global administrator: M365GUI gives you access to both sites for the move and takes it away afterwards (unless you choose to keep it). Records in the Records folder. New in 0.15 and not yet run against a real tenant - try it first on a test account with a few files.

Guided task (several steps) - **Asks "Are you sure?" first**.

| Box | Required | What to enter |
|---|---|---|
| From: whose files (UPN) e.g. jdoe@contoso.com | Yes | *Pick...* lists them. |
| Team (its display name) - OR the Site URL below |  | *Pick...* lists them. |
| Site URL (instead of a Team) e.g. https://contoso.sharepoint.com/sites/Office |  |  |
| Library on that site (optional - default Documents) |  |  |
| New folder name (optional - default 'Files from &lt;name&gt; &lt;date&gt;') |  |  |
| Afterwards | Yes | Choose: Remove my temporary access when done; Keep my access to both OneDrives. |
