Start with two questions: does **Signed in as** show your account, and does
[Login status](Tasks-Diagnostics#login-status) work? If not, fix that first with **Settings > Set up the CLI (install / sign
in)...**.

## Starting and signing in

| What you see | What to do |
|---|---|
| `m365: (not found)` | Click **Locate m365...**, or install the CLI with **Settings > Set up the CLI** |
| *Windows protected your PC* | **More info > Run anyway**. See [Installing M365GUI](Install-M365GUI#windows) |
| The folder warning appears | See [The folder warning](Install-M365GUI#the-folder-warning) |
| The program does not start after unzipping | Keep `M365GUI.exe` and its `_internal` folder together |
| A command says you are not signed in | **Settings > Set up the CLI**, step 4 |
| *Signed in as: (no answer ...)*, or a sign-in page opens by itself, after updating the CLI | CLI 12 and newer want one new sign-in. Sign in again |
| *The CLI is missing a part it needs to sign in*, or `Cannot find package '@azure/msal-node-extensions'` | npm could not install that part, often because a policy blocked it. Open a Command Prompt **as administrator**, run `npm install -g @pnp/cli-microsoft365`, and sign in again |
| *Node.js is not ready - no version chosen in nvm* | Run `nvm install <version>`, then `nvm use <version>` |

## Errors from a task

| What you see | What it means and what to do |
|---|---|
| Every SharePoint and OneDrive task fails with `invalid_request` | The CLI is signed in through another program's app. Run `m365 setup` and sign in again. See [Setting up the CLI](Set-Up-the-CLI#why-the-cli-needs-its-own-app) |
| `Access denied` or `Insufficient privileges` | Your account lacks the role, or the CLI's app lacks the permission. The task's description says what it needs |
| `Could not read who can manage ...` in a OneDrive copy | You need the SharePoint or Global Administrator role |
| A Teams task with a team *name* fails with an access error | The CLI's app needs the permission `Team.ReadBasic.All` |
| *Guest invitations not allowed for your company* | Your organization's settings forbid guests |
| A person is not found | Use the sign-in name (UPN). It can differ from the email address |
| A license cannot be assigned | Set the usage location first, and check that a license is free |
| Names are codes in a report | See [Reports](How-To-Reports#if-the-names-are-replaced-by-codes) |

## The hidden error

Sometimes the CLI prints only `Error: [object Object]`. To see the real message:

1. Click **Copy** to copy the command.
2. Open **Custom command** and paste it, without the word `m365`.
3. Add `--debug` at the end and click **Run**.
4. Look for *code* and *message* near the end. Usually a permission or a license is missing.

## A change does not show

Microsoft 365 needs time. A new Team, license or member can take a while to appear everywhere. Look again with a
listing task before you repeat the change.

## Reporting a problem

1. Note the M365GUI version (**Help > About**) and the CLI version ([CLI version](Tasks-Diagnostics#cli-version)).
2. Copy the command and the message.
3. Remove names, addresses, tenant names, IDs and passwords.
4. Open an issue on [GitHub](https://github.com/GuruGabe/M365-Command-GUI-Overlay/issues).
