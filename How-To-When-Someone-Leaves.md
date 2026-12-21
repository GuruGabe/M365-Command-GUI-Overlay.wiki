[Staff hand-off - someone is leaving](Tasks-Users-Entra-ID#staff-hand-off---someone-is-leaving) does the whole job in one run, in an order that
loses nothing.

## Step by step

1. Enter the person who leaves, and their manager, who receives the OneDrive files.
2. Set each step to *Yes* or *No*:
   - block sign-in
   - sign them out everywhere
   - copy their OneDrive files to the manager
   - set an automatic reply
   - remove them from every group
   - remove their licenses
3. Click **Run**. M365GUI saves a record of the person's groups and licenses, shows the plan and asks once.
4. Read the summary at the end.

## Good to know

- **Licenses stay** unless you choose *Yes*, because the mailbox is deleted 30 days after they are removed.
  A common order is: hand over now, look after the mailbox, and remove the licenses later.
- **The automatic reply** works for another person only when the CLI is signed in as an app. Otherwise set it
  in the Exchange admin center.
- **The record** is in the *Records* folder. Use it to give the groups back if the person returns.
- **Shared mailboxes, forwarding and mailbox access** are set in the Exchange admin center.

## After a while

1. Check with the manager that the files are complete.
2. Run [Remove license(s)](Tasks-Licenses#remove-licenses-destructive) if they are still there.
3. Run [Delete user](Tasks-Users-Entra-ID#delete-user-destructive). The account stays in the recycle bin for 30 days.
