## Updating M365GUI

When M365GUI starts and a newer version is out, it asks whether to update.

- **Yes** - M365GUI closes, updates itself and opens again on the new version. An installed copy on
  Windows shows the usual administrator prompt.
- **No** - nothing changes; it asks again next time.

M365GUI installs a download only if its SHA-256 matches the value in the release notes. Your settings,
Favorites, Recent list and logs are kept.

| How it was installed | What an update does |
|---|---|
| Windows Setup.exe | Runs the new Setup.exe, with one administrator prompt |
| Portable folder | Replaces the program files in the folder |
| macOS app | Downloads the new app and swaps it in |
| Linux `.deb` / `.rpm` | Saves the checked package and gives you the one command to install it |

### The update choices in the Help menu

| Menu item | What it does |
|---|---|
| **Check for updates now** | Looks right away and tells you the answer |
| **Check for updates at startup** | Turns the startup check off or on |
| **Install updates automatically (no question)** | Installs an update found at startup straight away. It still asks when an answer is needed, such as the administrator prompt of an installed copy |
| **Show What's new after an update** | Turns that window off or on for the first start after an update |
| **What's new** | Lists what changed in the newest versions |
| **Releases page (all versions)** | Opens the download page |

The complete list of changes is on the [Update history](Update-History) page.

## Updating the CLI

The CLI is a separate program with its own versions. Update it in a terminal:

```
npm install -g @pnp/cli-microsoft365@latest
```

If npm needs administrator rights on your computer, open the terminal with *Run as administrator*.

> [!NOTE]
> Since version 12 the CLI keeps its sign-in in the computer's own credential store and does not take
> over an older one. After that update everyone signs in once more: **Settings > Set up the CLI (install
> / sign in)...**, step 4.
