This page takes you from nothing to your first task. Most of the time goes to the one-time setup of the
CLI.

## 1. Install M365GUI

1. Open the [latest release](https://github.com/GuruGabe/M365-Command-GUI-Overlay/releases/latest).
2. Under **Assets**, download the file for your computer:
   - Windows: `M365GUI-0.30-Setup.exe`
   - macOS: `M365GUI-0.30.dmg`
   - Linux: the `.deb` or `.rpm` file
3. Run it, then start M365GUI from the Start menu, Applications or your application menu.

Windows and macOS may warn that the program is not signed. [Installing M365GUI](Install-M365GUI) shows
how to continue and how to check that the download is genuine.

## 2. Install the CLI and sign in

If `m365` already works on this computer, skip to step 3.

Otherwise choose **Settings > Set up the CLI (install / sign in)...** and do its four steps in order.
Creating the CLI's app in your tenant needs a Global Administrator. The details are in
[Setting up the CLI](Set-Up-the-CLI).

## 3. Check the top of the window

- **m365:** shows the CLI M365GUI uses. If it says *(not found)*, click **Locate m365...**.
- **Signed in as:** shows your administrator account. Click it to check again.

## 4. Run a task that only looks

1. In the list on the left, open **Diagnostics** and click [Login status](Tasks-Diagnostics#login-status).
2. Read the description on the right, and the command under **Command preview**.
3. Click **Run**.

The result appears in the output box, followed by `[exit code 0]`. Zero means it worked.

## 5. Look up a person

1. Open **Users (Entra ID)** and click [Get user info](Tasks-Users-Entra-ID#get-user-info).
2. Type the person's sign-in name, or click **Pick...** and choose someone.
3. Click **Run**.

That is how every task works: pick it, fill in the boxes, read the preview, click **Run**, read the
result.

## Where to go next

- [Running a task](Running-a-Task) explains the buttons and messages.
- [Doing it for many at once](Many-at-Once) covers spreadsheets.
- Read [Safety and security](Safety-and-Security) before you run anything that deletes.
