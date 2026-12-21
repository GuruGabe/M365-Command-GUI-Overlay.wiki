Who uses Microsoft 365 and how much, and how full mailboxes and OneDrives are.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Active users per service (counts)](#active-users-per-service-counts)
- [Active users - per person](#active-users---per-person)
- [Teams activity - per person](#teams-activity---per-person)
- [Teams devices used - per person](#teams-devices-used---per-person)
- [OneDrive storage - per account](#onedrive-storage---per-account)
- [OneDrive activity - per person](#onedrive-activity---per-person)
- [Mailbox storage - per mailbox](#mailbox-storage---per-mailbox)
- [Email activity - per person](#email-activity---per-person)
- [SharePoint site usage - per site](#sharepoint-site-usage---per-site)
- [Mailboxes near their size limit (counts)](#mailboxes-near-their-size-limit-counts)
- [OneDrive storage used - whole organization](#onedrive-storage-used---whole-organization)
- [Office activations - per person](#office-activations---per-person)
- [Office activations - assigned vs activated (counts)](#office-activations---assigned-vs-activated-counts)
- [Office activations by device type (counts)](#office-activations-by-device-type-counts)

---

### Active users per service (counts)

How many people were active and inactive in each Microsoft 365 service.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Period | Yes | Choose: D7; D30; D90; D180. Starts as: D30. |

```
m365 tenant report servicesusercounts --period <Period> --output csv
```

### Active users - per person

Each person's last activity date in each service.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Period | Yes | Choose: D7; D30; D90; D180. Starts as: D30. |

```
m365 tenant report activeuserdetail --period <Period> --output csv
```

### Teams activity - per person

Chats, meetings and calls per person.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Period | Yes | Choose: D7; D30; D90; D180. Starts as: D30. |

```
m365 teams report useractivityuserdetail --period <Period> --output csv
```

### Teams devices used - per person

Which devices (Windows, Mac, iOS, Android, web) people use Teams on.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Period | Yes | Choose: D7; D30; D90; D180. Starts as: D30. |

```
m365 teams report deviceusageuserdetail --period <Period> --output csv
```

### OneDrive storage - per account

Files and storage used in each OneDrive.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Period | Yes | Choose: D7; D30; D90; D180. Starts as: D30. |

```
m365 onedrive report usageaccountdetail --period <Period> --output csv
```

### OneDrive activity - per person

Files viewed, edited, synced and shared per person.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Period | Yes | Choose: D7; D30; D90; D180. Starts as: D30. |

```
m365 onedrive report activityuserdetail --period <Period> --output csv
```

### Mailbox storage - per mailbox

Size and item counts of every mailbox.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Period | Yes | Choose: D7; D30; D90; D180. Starts as: D30. |

```
m365 outlook report mailboxusagedetail --period <Period> --output csv
```

### Email activity - per person

Mail sent, received and read per person.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Period | Yes | Choose: D7; D30; D90; D180. Starts as: D30. |

```
m365 outlook report mailactivityuserdetail --period <Period> --output csv
```

### SharePoint site usage - per site

Files, storage and activity of each SharePoint site.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Period | Yes | Choose: D7; D30; D90; D180. Starts as: D30. |

```
m365 spo report siteusagedetail --period <Period> --output csv
```

### Mailboxes near their size limit (counts)

For each day: how many mailboxes are under the limit, were warned, or can no longer send / receive.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Period | Yes | Choose: D7; D30; D90; D180. Starts as: D30. |

```
m365 outlook report mailboxusagequotastatusmailboxcounts --period <Period> --output csv
```

### OneDrive storage used - whole organization

Total OneDrive storage used each day (bytes).

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Period | Yes | Choose: D7; D30; D90; D180. Starts as: D30. |

```
m365 onedrive report usagestorage --period <Period> --output csv
```

### Office activations - per person

Each person's Microsoft 365 Apps (Office) activations: which product, when it was last activated and on how many Windows, Mac, iOS and Android devices, and shared computers.

Only reads - Can save to CSV or JSON.

```
m365 tenant report office365activationsuserdetail --output csv
```

### Office activations - assigned vs activated (counts)

For each Office product: how many people have it assigned, how many activated it, and how many activations are on shared computers.

Only reads - Can save to CSV or JSON.

```
m365 tenant report office365activationsusercounts --output csv
```

### Office activations by device type (counts)

For each Office product: how many activations are on Windows, Mac, Android and iOS.

Only reads - Can save to CSV or JSON.

```
m365 tenant report office365activationcounts --output csv
```
