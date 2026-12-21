Send mail, look at mailbox settings and calendars, automatic replies and meeting rooms.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Send an email](#send-an-email)
- [A user's mailbox settings](#a-users-mailbox-settings)
- [A user's calendars](#a-users-calendars)
- [A user's calendar groups](#a-users-calendar-groups)
- [A user's calendar events](#a-users-calendar-events)
- [Messages in a user's mail folder](#messages-in-a-users-mail-folder)
- [Turn on automatic replies (until turned off)](#turn-on-automatic-replies-until-turned-off)
- [Turn on automatic replies for dates (scheduled)](#turn-on-automatic-replies-for-dates-scheduled)
- [Turn off automatic replies](#turn-off-automatic-replies)
- [Meeting rooms](#meeting-rooms)
- [Room lists (buildings)](#room-lists-buildings)

---

### Send an email

Sends a plain-text email FROM YOUR account (the one m365 is signed in as).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| To (addresses, comma-separated) | Yes | *Pick...* lists them. |
| Subject | Yes |  |
| Message | Yes |  |
| Cc (optional) |  |  |

```
m365 outlook mail send --to <To> --subject <Subject> --bodyContents <Message> [--cc <Cc>]
```

### A user's mailbox settings

Automatic replies, time zone, language and working hours. Another person's settings can be read only when the CLI is signed in app-only (a certificate or client secret) - signed in as yourself, you see only your own.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 outlook mailbox settings get --userName <User> --output text
```

### A user's calendars

Every calendar in one user's mailbox (name, color, default). Signed in as yourself, you see another person's calendars only if they shared them with you (otherwise 'Access is denied') - or when the CLI is signed in app-only.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 outlook calendar list --userName <User> --output text
```

### A user's calendar groups

The calendar groups in one user's mailbox (for example 'My Calendars' and 'Other Calendars'). Signed in as yourself, you see another person's only if they shared them with you (otherwise 'Access is denied') - or when the CLI is signed in app-only.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 outlook calendargroup list --userName <User> --output text
```

### A user's calendar events

Events in one user's default calendar. Give a date range (YYYY-MM-DD) to see only those days. Signed in as yourself, you see another person's events only if they shared their calendar with you (otherwise 'Access is denied') - or when the CLI is signed in app-only.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |
| From date (optional, YYYY-MM-DD) |  |  |
| To date (optional, YYYY-MM-DD) |  |  |

```
m365 outlook event list --userName <User> [--startDateTime <From date>] [--endDateTime <To date>] --properties "subject,start,end,organizer,isCancelled" --output text
```

### Messages in a user's mail folder

The messages in one folder of a user's mailbox (e.g. inbox, sentitems, deleteditems, archive). Signed in as yourself, you need Full Access to that mailbox - or the CLI must be signed in app-only.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |
| Folder | Yes | Choose: inbox; sentitems; drafts; deleteditems; archive; junkemail. Starts as: inbox. |

```
m365 outlook message list --userName <User> --folderName <Folder> --output text
```

### Turn on automatic replies (until turned off)

Out of office for a user, starting now, until someone turns it off. The internal message goes to people in your organization; choose who outside it gets the external one. Works for ANOTHER person only when the CLI is signed in app-only (a certificate or client secret) - signed in as yourself, Microsoft lets you change only your own. Otherwise set it in the Exchange admin center on that person's mailbox.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |
| Message to people in your organization | Yes |  |
| Who outside the organization gets a reply | Yes | Choose: none; contactsOnly; all. Starts as: none. |
| Message to people outside (optional) |  |  |

```
m365 outlook mailbox settings set --userName <User> --autoReplyStatus alwaysEnabled --autoReplyInternalMessage <Message to people in your organization> --autoReplyExternalAudience <Who outside the organization gets a reply> [--autoReplyExternalMessage <Message to people outside>]
```

### Turn on automatic replies for dates (scheduled)

Out of office between two dates and times, in the time zone you name (a Windows time zone name such as Central Standard Time, or an IANA name such as America/Chicago). Works for ANOTHER person only when the CLI is signed in app-only (a certificate or client secret) - signed in as yourself, Microsoft lets you change only your own. Otherwise set it in the Exchange admin center on that person's mailbox.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |
| Start - date and time (e.g. 2026-11-02T08:00:00) | Yes |  |
| End - date and time (e.g. 2026-11-06T17:00:00) | Yes |  |
| Time zone (e.g. Central Standard Time) | Yes |  |
| Message to people in your organization | Yes |  |
| Who outside the organization gets a reply | Yes | Choose: none; contactsOnly; all. Starts as: none. |
| Message to people outside (optional) |  |  |

```
m365 outlook mailbox settings set --userName <User> --autoReplyStatus scheduled --autoReplyStartDateTime <Start> --autoReplyStartTimeZone <Time zone> --autoReplyEndDateTime <End> --autoReplyEndTimeZone <Time zone> --autoReplyInternalMessage <Message to people in your organization> --autoReplyExternalAudience <Who outside the organization gets a reply> [--autoReplyExternalMessage <Message to people outside>]
```

### Turn off automatic replies

Stops a user's out-of-office replies. Works for ANOTHER person only when the CLI is signed in app-only (a certificate or client secret) - signed in as yourself, Microsoft lets you change only your own. Otherwise set it in the Exchange admin center on that person's mailbox.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 outlook mailbox settings set --userName <User> --autoReplyStatus disabled
```

### Meeting rooms

Every room mailbox.

Only reads - Can save to CSV or JSON.

```
m365 outlook room list --output text
```

### Room lists (buildings)

The room lists rooms are grouped in.

Only reads - Can save to CSV or JSON.

```
m365 outlook roomlist list --output text
```
