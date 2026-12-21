### Is M365GUI free?

Yes. It is open source under the Apache License 2.0. The CLI for Microsoft 365 is free too.

### Does it work without the CLI?

No. M365GUI builds commands and `m365` does the work.

### Can M365GUI see my password?

No. You sign in on Microsoft's own page, and the CLI keeps the sign-in. M365GUI never reads it.

### Do I have to be a Global Administrator?

Only once, to approve the CLI's app. After that an account needs the role for the job, such as User
Administrator or SharePoint Administrator. M365GUI shows every task, but Microsoft refuses the ones the
account may not do.

### Does it work with several tenants?

Yes. See [Several accounts and tenants](Accounts-and-Tenants).

### Can it manage mailboxes?

Partly. It can send mail, show mailbox settings, calendars and folders, and set automatic replies. It has no tasks
for shared mailboxes, mailbox permissions, forwarding or mail flow. Use the Exchange admin center or Exchange
Online PowerShell for those.

### Does it work with accounts synchronized from Active Directory?

Yes, for looking at them, blocking them, signing them out, licensing them and adding them to cloud groups. Change
names, titles and passwords in Active Directory, which is in charge of them.

### Will it make changes I did not ask for?

No. It runs a command only when you click **Run**. At startup it only reads: the CLI's version, who is signed in
and whether there is an update.

### Can I undo something?

There is no general undo, but Microsoft keeps deleted accounts, groups and sites for a while. See
[What cannot be undone](Safety-and-Security#what-cannot-be-undone).

### Is there something like this for Google Workspace?

Yes: [GAMGUI](https://github.com/GuruGabe/GAM-GUI-Overlay/wiki), which does the same for GAM7.
