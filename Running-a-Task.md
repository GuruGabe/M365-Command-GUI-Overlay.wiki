Every task works the same way.

1. **Find it** in the list, or type a word in **Search**.
2. **Read the description.** It says exactly what will happen and what you need for it.
3. **Fill in the boxes.** Stars mark the ones you must fill in. See
   [Filling in the boxes](Filling-In-the-Boxes).
4. **Read the command preview.**
5. **Click Run.**
6. **Read the result** in the output box.

## A worked example: add someone to a group

1. Open *Groups (Entra)* and click [Add member to group](Tasks-Groups-Entra#add-member-to-group).
2. Next to **Group display name** click **Pick...**, type part of the name and choose the group.
3. Next to **User (UPN)** click **Pick...** and choose the person.
4. Choose the role *Member*.
5. The preview shows something like this:

```
m365 entra group member add --groupName "Library Staff" --userNames jdoe@contoso.com --role Member
```

6. Click **Run**. The CLI prints nothing for this command when it works. `[exit code 0]` tells you that it
   did.

To check, run [List group members](Tasks-Groups-Entra#list-group-members).

## What the output tells you

| Line | Meaning |
|---|---|
| `[exit code 0]` | It worked. Many commands that change something print nothing else |
| Another number | Something failed. Read the message above it |
| `Error: [object Object]` | The CLI hid the real message. See [Troubleshooting](Troubleshooting#the-hidden-error) |

## Questions M365GUI asks

- **Are you sure?** appears before a task that deletes or removes, and shows the exact command. If it is
  not what you meant, click **No**.
- **Type a word** such as DELETE appears before the largest changes. Typing anything else cancels.

## Guided tasks

Tasks marked *Guided task* in the [Task reference](Task-Reference) run several steps in a sensible order,
save a record and ask once before they change anything. The reviews among them only read. **Stop** ends a
guided task after the step it is on.

## Changing the command by hand

The preview can be edited. What you see there is what runs. **Build** puts the original command back.
