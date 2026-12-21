Every release has seven downloads. Pick one from the [latest release](https://github.com/GuruGabe/M365-Command-GUI-Overlay/releases/latest); no Python is
needed for any of them.

| System | Installer | Portable copy (nothing is installed) |
|---|---|---|
| Windows | `M365GUI-0.29-Setup.exe` (recommended) | `M365GUI-0.29-Windows.zip` |
| macOS | `M365GUI-0.29.dmg` | `M365GUI-0.29-macOS.zip` |
| Linux, Debian / Ubuntu | `m365gui_0.29_amd64.deb` | `M365GUI-0.29-Linux.tar.gz` |
| Linux, Fedora / RHEL | `m365gui-0.29-1.x86_64.rpm` | `M365GUI-0.29-Linux.tar.gz` |

## Check the download

The release notes list a SHA-256 value for every file. If yours matches, the file is the one that
was published.

Windows (PowerShell):

```
Get-FileHash .\M365GUI-0.29-Setup.exe -Algorithm SHA256
```

macOS and Linux:

```
shasum -a 256 M365GUI-0.29.dmg
```

## Windows

1. Run `M365GUI-0.29-Setup.exe`. It needs administrator rights.
2. If Windows shows *Windows protected your PC*, click **More info**, then **Run anyway**. M365GUI
   is free and is not code-signed, so Windows does not recognize it.
3. Follow the installer. M365GUI goes into `C:\Program Files\M365GUI`, with shortcuts in the Start
   menu and on the desktop, and an entry in Add/Remove Programs.

### Why the installer is the safer choice

A program is only as safe as the folder it runs from. Only administrators can change
`C:\Program Files`. Most other folders - especially one made at the top of `C:`, such as
`C:\M365GUI` or `C:\Tools`, and most network shares - can be changed by every person who signs in to
the computer.

M365GUI runs the CLI, and the CLI signs in to Microsoft as you, usually an administrator. Someone who can
change the folder could replace the program, or add a file it loads when it starts, and their code
would run with your rights the next time you open it. Nothing would look different.

| | Setup.exe | Portable zip |
|---|---|---|
| Program folder | `C:\Program Files\M365GUI`, changed only by administrators | Wherever you unzip it |
| Settings and logs | `%LOCALAPPDATA%\M365GUI`, separate for each person | Next to the program |
| Updates | Runs the new Setup.exe, with one administrator prompt | Replaces the files in place |
| Removing it | Add/Remove Programs | Delete the folder |

### The portable copy

Unzip `M365GUI-0.29-Windows.zip` and keep the whole `M365GUI` folder together: `M365GUI.exe`
needs the `_internal` folder next to it. Put it in a folder only you can change, such as
`C:\Users\<you>\M365GUI`, or on a USB drive you keep. Do not put it at the top of `C:` or on a
shared network folder.

### The folder warning

A moment after it starts on Windows, M365GUI checks whether other people can change the folder that
M365GUI, the CLI or Node.js runs from. It only reads the permissions; it never changes them. If the folder is
open to others, a window names it and offers:

- **How to fix...** - install the program in Program Files, or keep the folder and secure it with
  the five `icacls` commands shown. **Copy the commands** puts them on the clipboard; paste them
  into a Command Prompt opened with *Run as administrator*.
- **Remind me next time** - closes the window.
- **Don't warn me about these folders** - you accept the risk for these folders. A different
  folder still warns.

Turn the check off or on with **Help > Warn at startup about folders other people can change**,
or run it any time with **Help > Check for folders other people can change...**.

## macOS

1. Open the `.dmg` and drag **M365GUI** to **Applications**.
2. Open it the first time. M365GUI is not signed with a paid Apple certificate, so macOS stops it
   once:
   - **macOS 15 and newer:** double-click M365GUI, click **Done** on the warning, then open
     **System Settings > Privacy & Security**, scroll down and click **Open Anyway**.
   - **macOS 14 and older:** Control-click M365GUI, choose **Open**, then **Open** again.
   - **Or in Terminal:** `xattr -dr com.apple.quarantine /Applications/M365GUI.app`

Only do this for a copy downloaded from this project's Releases page.

## Linux

```
sudo apt install ./m365gui_0.29_amd64.deb
```

```
sudo dnf install ./m365gui-0.29-1.x86_64.rpm
```

Either one installs to `/opt/M365GUI` and adds the `m365gui` command. For the portable copy, unpack `M365GUI-0.29-Linux.tar.gz`
and run `M365GUI` inside the folder.

## Running from the source code

M365GUI uses only Python's standard library. With Python 3.10 or newer and tkinter, download the
source from [GitHub](https://github.com/GuruGabe/M365-Command-GUI-Overlay) and run:

```
python M365GUI.py
```

tkinter comes with the python.org installers. On other systems add it first: `brew install
python-tk` (Homebrew), `sudo apt install python3-tk` (Debian / Ubuntu) or `sudo dnf install
python3-tkinter` (Fedora). Building your own app is described in the
[README](https://github.com/GuruGabe/M365-Command-GUI-Overlay#running-and-building-from-source-windows-macos-linux).

## Removing M365GUI

- **Windows installer:** Settings > Apps, M365GUI, Uninstall. Your settings and logs stay in
  `%LOCALAPPDATA%\M365GUI`; delete that folder too if you do not need them.
- **macOS:** drag M365GUI from Applications to the Trash. Settings are in
  `~/Library/Application Support/M365GUI`.
- **Linux packages:** `sudo apt remove m365gui` or `sudo dnf remove m365gui`.
- **Portable copies:** delete the folder.

Removing M365GUI does not remove the CLI or sign it out. To do that, run `m365 logout`, then
`npm uninstall -g @pnp/cli-microsoft365`.
