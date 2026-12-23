M365GUI is a free, point-and-click window for the
[CLI for Microsoft 365](https://pnp.github.io/cli-microsoft365/), the command line tool `m365` that
administrators use to manage Microsoft 365 and Microsoft Entra ID. You pick a task, fill in a few
boxes and click **Run**. M365GUI writes the command, shows it to you, runs it and displays the result.

This manual describes **M365GUI 0.30**: 249 tasks in 14 sections.

**[Download this manual as a PDF](https://github.com/GuruGabe/M365-Command-GUI-Overlay/wiki/M365GUI-Manual.pdf)** - **[Download M365GUI](https://github.com/GuruGabe/M365-Command-GUI-Overlay/releases/latest)**

![M365GUI, browser version, with a task open](images/m365gui-web.png)

> [!IMPORTANT]
> M365GUI does not replace the CLI for Microsoft 365 - it drives it. The CLI must be installed and
> signed in on the same computer. M365GUI keeps no Microsoft password or sign-in of its own; it runs
> *your* `m365` and can do exactly what your `m365` can do.

## Requirements

- **A Microsoft 365 tenant** and an administrator account.
- **Node.js** and the **CLI for Microsoft 365**. M365GUI can install both and walk you through the
  sign-in: see [Setting up the CLI](Set-Up-the-CLI).
- **Windows 10 or 11, macOS or Linux.**
- Some tasks need more: a role such as SharePoint Administrator, a permission for the CLI's app, or
  Microsoft Entra ID P1 or P2. The task's description says so.

## How this manual is organized

| Part | What it covers |
|---|---|
| [Quick start](Quick-Start) | From nothing to your first task, in five steps |
| [Installation](Install-M365GUI) | Windows, macOS, Linux and browser versions, setting up the CLI, updating |
| [Using M365GUI](The-M365GUI-Window) | The window, running a task, CSV files, scripts, several tenants, settings |
| [How-to guides](How-To-User-Accounts) | Step-by-step instructions for the jobs administrators do most |
| [Safety and help](Safety-and-Security) | What to watch for, where files are kept, fixing problems |
| [Task reference](Task-Reference) | Every task: what it does, its boxes and the command it runs |
| [Update history](Update-History) | What changed in each version |

## Conventions in this manual

- **Bold** words are what you see on the screen: a button, a menu or a box.
- *Section > Task* means: open that section in the list on the left and click that task.
- *Menu > Item* means the menus at the top of the window.
- **UPN** (user principal name) is the name a person signs in with, such as `user@contoso.com`.
- `contoso.com` stands for your own domain.
- Every task name is a link to its full description in the [Task reference](Task-Reference).

## Getting help

- [Troubleshooting](Troubleshooting) lists the usual problems and their fixes.
- Report a problem with M365GUI, or ask for a feature, on the
  [Issues page](https://github.com/GuruGabe/M365-Command-GUI-Overlay/issues). Remove names, addresses and passwords first - the page is public.
- Questions about the CLI itself: the
  [CLI for Microsoft 365 documentation](https://pnp.github.io/cli-microsoft365/).

## About

M365GUI was created by Gabriel Clifton and is licensed under the
[Apache License 2.0](https://github.com/GuruGabe/M365-Command-GUI-Overlay/blob/main/LICENSE). It is provided as-is, without warranty. It is an
independent project, not affiliated with or endorsed by Microsoft or the CLI for Microsoft 365
project. Its counterpart for Google Workspace is
[GAMGUI](https://github.com/GuruGabe/GAM-GUI-Overlay/wiki).
