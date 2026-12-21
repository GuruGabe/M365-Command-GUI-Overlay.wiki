**Run for each CSV row...** runs a task once for every row of a spreadsheet. It works with nearly every
task; it is not available for guided tasks and **Custom command**.

## Step by step

1. Save your list as a CSV file. The first row must hold the column names, for example `UPN`, `Name`,
   `Title`.
2. Open the task, for example [Set job title / department / office](Tasks-Users-Entra-ID#set-job-title--department--office), and fill in the
   boxes that are the same for everyone.
3. Click **Run for each CSV row...**, then **Browse...**, and choose the file.
4. For each box choose the column that holds its value, or leave the form's value. M365GUI matches columns
   with obvious names for you.
5. Click **Show the first row's command** and read it.
6. Type `2` in **Test run - only the first ... rows** and click **Run**.
7. Check the two results. If they are right, do steps 3 to 6 again with that box empty.

M365GUI checks every row before it starts. If a required value is missing, it lists the rows and runs
nothing.

## While it runs

Rows run one after another. **Stop** ends the run after the current row. If one row fails, the others
still run. The result of every row is saved as a CSV in the *Logs* folder: the row, the result, the
command and the message. To repeat only the failures, make a new CSV from those rows.

## Creating accounts from a list

[Create user](Tasks-Users-Entra-ID#create-user) works well this way. Two things are different from a single run:

- The file needs a **password** in every row. Treat it like the passwords themselves: keep it where only
  you can read it, and delete it when the accounts are made.
- Set the **usage location** for everyone, or licenses cannot be assigned afterwards.
