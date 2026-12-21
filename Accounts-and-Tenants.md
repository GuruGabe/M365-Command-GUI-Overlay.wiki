The CLI can be signed in with several accounts or tenants at once. Each one is a saved **connection**.

## Add a connection

1. Run [Sign in another account](Tasks-Diagnostics#sign-in-another-account-adds-a-connection).
2. Choose how to sign in. *deviceCode* shows a web address and a code that work on any device; *browser*
   opens a sign-in page here.
3. Give the connection a name you will recognize, such as `school` or `test tenant`.

The new connection becomes the active one.

## Switch

Choose a name in the **Connection** list at the top. Every command after that runs as that account.
**Signed in as** shows who it is.

> [!IMPORTANT]
> The active connection belongs to the CLI, not to the M365GUI window. If you switch it in M365GUI, an
> `m365` command in a terminal uses the new one too, and the other way around. Look at **Signed in as**
> before you make changes.

## Look after the list

- [List saved connections](Tasks-Diagnostics#list-saved-connections-accounts--tenants) shows them all.
- [Rename a connection](Tasks-Diagnostics#rename-a-connection) gives one a better name.
- [Remove a saved connection](Tasks-Diagnostics#remove-a-saved-connection) forgets one.
- [Sign out](Tasks-Diagnostics#sign-out) ends the sign-in. Do this on a computer you will no longer use.
