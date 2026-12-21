Plans and their tasks.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [A group's plans](#a-groups-plans)
- [Tasks in a plan](#tasks-in-a-plan)
- [Planner settings for the organization](#planner-settings-for-the-organization)

---

### A group's plans

The Planner plans of a Team / Microsoft 365 group.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Team / group display name | Yes | *Pick...* lists them. |

```
m365 planner plan list --ownerGroupName <Team / group display name> --output text
```

### Tasks in a plan

Every task in one plan.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Plan title | Yes |  |
| Team / group display name | Yes | *Pick...* lists them. |

```
m365 planner task list --planTitle <Plan title> --ownerGroupName <Team / group display name> --output text
```

### Planner settings for the organization

The organization-wide Planner settings: whether Planner is allowed, calendar sharing, Copilot in Planner, mobile push notifications, and the rest. Changed with Planner's own admin tools (the CLI's 'planner tenant settings set').

Only reads - Can save to CSV or JSON.

```
m365 planner tenant settings list --output text
```
