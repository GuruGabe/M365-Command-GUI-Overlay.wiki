`m365_web.py` is M365GUI in a web browser. Use it where there is no desktop, such as Azure Cloud Shell or
a server you reach over SSH. It has the same tasks, search, Favorites, **Pick...** lists, CSV runs and
guided workflows as the desktop program, and it runs `m365` on the machine it is started on.

## Starting it

It needs Python 3 and the CLI, signed in. Get the source and start the server:

```
git clone https://github.com/GuruGabe/M365-Command-GUI-Overlay
cd M365-Command-GUI-Overlay
python3 m365_web.py
```

Open `http://127.0.0.1:8080/` on the same computer. For a remote server, forward the port first and open
the same address locally:

```
ssh -L 8080:127.0.0.1:8080 server
```

| Setting (environment variable) | Meaning |
|---|---|
| `PORT` | Another port, for example `PORT=8081 python3 m365_web.py` |
| `M365_PATH` | The full path of `m365`, if it is not found |
| `M365WEB_ALLOWED_HOSTS` | Extra host names the page may be opened under, separated by commas |

To update it later, run `git pull` in that folder and start it again.

## What is different from the desktop program

- **Save results to** a file becomes a download in your browser.
- For **Run for each CSV row...** you upload the CSV.
- **Set up the CLI...** installs the CLI and signs in with a code on the server. The steps that ask
  questions are shown as commands to paste into a terminal there.
- The **Manual** link at the top opens this manual (the desktop program has **Help > Manual**).

## Security

The server listens only on the computer it runs on. Every start makes a new secret that is built into its
own page, and requests without it are refused, so another web page cannot send it commands. It runs your
`m365` with your sign-in and stores no password. Stop it with Ctrl+C when you are finished.
