## Where they are

| How M365GUI is installed | Folder |
|---|---|
| Windows Setup.exe | `%LOCALAPPDATA%\M365GUI` |
| macOS app | `~/Library/Application Support/M365GUI` |
| Linux `.deb` / `.rpm` | `~/.local/share/M365GUI` |
| Portable copy | Next to the program |

On Windows, paste `%LOCALAPPDATA%\M365GUI` in the address bar of File Explorer to open it.

## What is in it

| File or folder | What it holds |
|---|---|
| `m365gui.ini` | Your settings |
| `Logs\M365GUI_<date>_<time>.log` | One file per session: every command and what the CLI answered. Passwords are masked |
| `Logs\Bulk_...csv` | The result of every row of a CSV run |
| `Logs\OneDrive-Copy_...csv` | Every file of a OneDrive copy |
| `Records` | What the guided tasks save: hand-off records, evidence and reviews |

## How long to keep them

M365GUI deletes none of these by itself. They hold names, addresses and file names, so delete old ones from time
to time. Keep hand-off records and evidence until you are sure the matter is finished.

## Starting fresh

Close M365GUI and rename `m365gui.ini`. M365GUI makes a new one and looks for the CLI again.
