## Create an account

1. Open [Create user](Tasks-Users-Entra-ID#create-user).
2. Type the display name and the sign-in name (UPN).
3. Leave the password blank for a random one. M365GUI shows it once, in its own window with a **Copy**
   button, and never writes it to a log.
4. Enter the **usage location**, such as `US`. Without it no license can be assigned.
5. Choose whether the person must change the password at the first sign-in.
6. Click **Run**.

Then [assign a license](How-To-Licenses) and add the person to their groups with
[Add member to group](Tasks-Groups-Entra#add-member-to-group).

For a list of people see [Doing it for many at once](Many-at-Once#creating-accounts-from-a-list).

## Reset a password

1. Open [Reset password](Tasks-Users-Entra-ID#reset-password).
2. Enter or pick the person, and leave the password blank for a random one.
3. Choose *No* for the change at the next sign-in if the person may not change their own password, such as
   a young student.
4. Click **Run** and copy the password from the window.

If accounts are synchronized from your own Active Directory, reset the password there, unless password
writeback is set up.

If you think someone else has the old password, use
[Compromised accounts](How-To-Compromised-Accounts) instead.

## Block and unblock

[Block sign-in](Tasks-Users-Entra-ID#block-sign-in) stops new sign-ins and keeps the account and its data. People who are
already signed in can stay so for a while; end that with [Sign user out everywhere](Tasks-Security#sign-user-out-everywhere).
[Unblock sign-in](Tasks-Users-Entra-ID#unblock-sign-in) reverses it.

For an account that is synchronized from Active Directory, disable it there as well, because Active
Directory remains in charge of it.

## Change details

- [Rename user](Tasks-Users-Entra-ID#rename-user-display--first--last-name) changes the display name, first name and last name.
- [Set job title / department / office](Tasks-Users-Entra-ID#set-job-title--department--office) sets those fields.
- [Set a user's manager](Tasks-Users-Entra-ID#set-a-users-manager) sets the manager, which the organization chart uses.

Change these details of synchronized accounts in Active Directory.

## Look someone up

- [Get user info](Tasks-Users-Entra-ID#get-user-info) shows the account.
- [Groups a user belongs to](Tasks-Users-Entra-ID#groups-a-user-belongs-to) and [A user's licenses](Tasks-Users-Entra-ID#a-users-licenses)
- [Teams a user is in](Tasks-Teams-M365-Groups#teams-a-user-is-in)
- [MFA / sign-in methods report](Tasks-Users-Entra-ID#mfa--sign-in-methods-report) shows who has registered for multifactor
  authentication.

## Delete and restore

[Delete user](Tasks-Users-Entra-ID#delete-user-destructive) moves the account to the recycle bin for 30 days.

1. [List deleted users](Tasks-Users-Entra-ID#list-deleted-users-recycle-bin) shows what is there, with each account's ID.
2. [Restore deleted user](Tasks-Users-Entra-ID#restore-deleted-user) brings one back.

[Permanently delete a user from the recycle bin](Tasks-Users-Entra-ID#permanently-delete-a-user-from-the-recycle-bin-destructive) and
[Empty the user recycle bin](Tasks-Users-Entra-ID#empty-the-user-recycle-bin-destructive) cannot be undone.

## Guests

- [Invite a guest](Tasks-Users-Entra-ID#invite-a-guest-external-user) emails an invitation. *Guest invitations not allowed for your
  company* means that your organization's settings forbid it.
- [List guest users](Tasks-Users-Entra-ID#list-guest-users) shows them.
- [Remove ALL guest users](Tasks-Users-Entra-ID#remove-all-guest-users-destructive) finds every guest, shows the number and asks you to type
  `DELETE`. Everything shared with those people stops working for them, so read the list first.
