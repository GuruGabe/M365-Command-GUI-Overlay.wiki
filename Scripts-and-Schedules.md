**Save as script...** turns the command in the preview into a file you can run later without opening
M365GUI: a PowerShell script (`.ps1`) on Windows or a bash script (`.sh`) on macOS and Linux.

1. Set up the task and run it once to be sure it does what you want.
2. Click **Save as script...** and choose where to keep it.

A guided task runs several commands with checks in between, so it cannot be saved as one script.

## Things to know

- The script uses the sign-in of the CLI for **the person who runs it**. A scheduled script needs an
  account that is signed in on that computer, or better an app-only sign-in with a certificate. The CLI's
  guide explains how:
  [connecting to Microsoft 365](https://pnp.github.io/cli-microsoft365/user-guide/connecting-microsoft-365/).
- Windows PowerShell 5.1 cannot pass a value that contains a double quote unchanged, so the script stops
  instead of changing it. Use PowerShell 7 for those.
- Do not save a command that contains a password. It would be stored as plain text.
- A script does not ask *Are you sure?*.

## Scheduling it on Windows

1. Open **Task Scheduler** and choose **Create Task...**.
2. **General:** give it a name and choose the account that is signed in to the CLI.
3. **Triggers:** add the day and time.
4. **Actions:** *Start a program*, with `powershell.exe` as the program and
   `-File "C:\Scripts\your-script.ps1"` as the arguments.
5. Right-click the new task, choose **Run**, and check the result.

If your organization allows only signed scripts, sign it first. Keep the script in a folder only you or
administrators can change.

## Scheduling it on macOS and Linux

Run the script once by hand, then add it to `crontab -e` with its full path:

```
0 6 * * * /home/admin/scripts/list-users.sh
```
