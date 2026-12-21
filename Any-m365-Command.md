**Custom command** is the last line of the task list. Use it for the many parts of the CLI that have no
form.

1. Click it.
2. Type a command, without the word `m365` in front:

```
entra user get --userName jdoe@contoso.com
```

3. Click **Run**.

## Finding the syntax

- The [command reference](https://pnp.github.io/cli-microsoft365/cmd/docs/) lists every command, its
  options, the permissions it needs and examples.
- Add `--help` to a command to see its options in the output box.
- Another way: open the form that comes closest, fill it in, click **Copy**, then paste the command here and
  change it.

## Useful options

| Option | What it does |
|---|---|
| `--output text`, `csv` or `json` | The form of the answer |
| `--query "..."` | Picks parts of the answer. The CLI's guide explains the language, JMESPath |
| `--debug` | Shows what the CLI does, and the real reason of an error |

Commands go straight to the CLI, not through a command shell. Piping with `|` and redirecting with `>` do
not work here; use **Save results to** in a form, or a terminal.

> [!WARNING]
> `--debug` output can contain details of your tenant and sign-in. Read it before you send it to anyone.
