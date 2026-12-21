M365GUI needs the CLI for Microsoft 365 installed and signed in, once for each person on each computer.
You can do it from M365GUI, as described here, or in a terminal with the CLI's own
[installation guide](https://pnp.github.io/cli-microsoft365/user-guide/installing-cli/).

## The four steps

Choose **Settings > Set up the CLI (install / sign in)...**. The window shows each step, whether it is
already done, and buttons for it.

1. **Node.js.** The CLI runs on it. **Install Node.js...** uses *winget* on Windows and opens the
   download page on macOS and Linux.
2. **CLI for Microsoft 365.** **Install the CLI...** runs `npm install -g @pnp/cli-microsoft365`. If
   you have it already in an unusual place, click **Locate m365...**.
3. **The CLI's app in your tenant.** **Run m365 setup** opens a terminal window and asks a few
   questions. Let it **create a new app registration**, choose the **full** set of permissions, and
   *scripting* as the way you will use it. A Global Administrator has to approve the app.
4. **Sign in.** **Sign in (web browser)** opens Microsoft's sign-in page. **Sign in with a code** shows
   a web address and a code that you can use on any device.

Steps 3 and 4 have their own window. When one is done, come back and click **Check again**.

The setup window opens by itself only when it is needed: the CLI or Node.js is missing, nobody is signed
in, or a command failed because of the sign-in.

## Why the CLI needs its own app

You can sign in with other apps, such as the one the Azure CLI uses. User and group tasks then work, but
every SharePoint and OneDrive task fails with `invalid_request`. Step 3 prevents that.

## In a terminal instead

```
npm install -g @pnp/cli-microsoft365
m365 setup
m365 login
```

## Checking that it works

- [Login status](Tasks-Diagnostics#login-status) shows the account.
- [CLI version](Tasks-Diagnostics#cli-version) shows the version.
- [List sites](Tasks-SharePoint#list-sites) shows whether SharePoint tasks work.

## When a task needs more

- **A permission.** The CLI works with the permissions its app has. If a task needs another one, add it
  to the app in the Microsoft Entra admin center (*App registrations > API permissions*) and grant admin
  consent. The task's description names it.
- **A role.** OneDrive and SharePoint tasks need the SharePoint or Global Administrator role; flow and
  app tasks need the Power Platform or Global Administrator role.
- **A license.** Sign-in activity and Conditional Access need Microsoft Entra ID P1 or P2.
- **An app-only sign-in.** Changing *another* person's automatic reply works only when the CLI is signed
  in as an app, with a certificate or secret. Signed in as yourself you can change only your own.

> [!WARNING]
> The CLI's app can hold powerful permissions. Give it only the ones you need, do not share its secret or
> certificate, and remove the app from Entra when you no longer use the CLI.
