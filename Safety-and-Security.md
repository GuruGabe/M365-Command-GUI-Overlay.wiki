The CLI can change every account you have. M365GUI adds questions and records, but you decide. These habits
prevent nearly all accidents.

## Before you change something

1. **Check who and where.** Look at **Signed in as** and **Connection** at the top.
2. **Look first.** Run a task that lists the same accounts, files or groups.
3. **Test on one.** One test account, or the first two rows of the CSV. If you have a test tenant, use it
   while you learn.
4. **Read the question.** The confirmation shows the exact command. If it is not what you meant, click **No**.

## What cannot be undone

| Action | Can you get it back? |
|---|---|
| Delete a user | Yes, for 30 days, with [Restore deleted user](Tasks-Users-Entra-ID#restore-deleted-user) |
| Delete a Microsoft 365 group or Team | Yes, for 30 days, with [Restore a deleted Microsoft 365 group](Tasks-Teams-M365-Groups#restore-a-deleted-microsoft-365-group) |
| Delete a site | Yes, for 93 days, with [Restore a deleted site](Tasks-SharePoint#restore-a-deleted-site) |
| Remove a license | The license, yes. The mailbox is deleted after 30 days |
| Permanently delete, or empty a recycle bin | No |
| Remove all guests | One by one from the recycle bin, for 30 days |

## Passwords

- Leave the password box blank when you can. M365GUI makes a strong random one and shows it once.
- Passwords are shown as `********` in the session log.
- Do not save a script that contains a password.
- Give people their password by phone or in person, not in a group chat.

## Protecting the CLI

Anyone who can use your signed-in CLI can act as you.

- Lock your computer when you leave it, and use [Sign out](Tasks-Diagnostics#sign-out) on one you will not use again.
- Keep M365GUI, the CLI and Node.js in folders only you or administrators can change. See
  [the folder warning](Install-M365GUI#the-folder-warning).
- Use a separate administrator account, with multifactor authentication, for this work.
- Give the CLI's app only the permissions you need.

## Privacy

Exports, logs and records hold personal information, and in a school that includes student records. Keep them
only as long as you need them, in a place only the right people can open. Remove names and addresses before
you post a problem report in public.

## What M365GUI sends out

M365GUI starts `m365` on your computer, and the CLI talks to Microsoft. M365GUI itself contacts only GitHub, to
look for a new version and to download it when you agree. It sends no usage data and nothing about your
organization.
