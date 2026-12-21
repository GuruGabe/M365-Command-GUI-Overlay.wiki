These guided tasks only read. Each says in plain words what it found, points out what is worth a second look,
and saves a CSV in the *Records* folder. Running them two or three times a year is a good habit.

| Review | What it points out |
|---|---|
| [Who holds admin roles](Tasks-Roles-and-admin-units#who-holds-admin-roles) | Too many or too few Global Administrators, blocked accounts that still hold a role, administrators without MFA or without a recent sign-in |
| [Conditional Access review](Tasks-Security#conditional-access-review) | No policy that requires MFA for everyone or for administrators, old sign-in methods that are not blocked, people who are excluded |
| [Team settings review](Tasks-Teams-M365-Groups#team-settings-review) | Teams without an owner, public Teams, what guests may do |
| [Files shared by link in a folder](Tasks-SharePoint#files-shared-by-link-in-a-folder) | Links that work for anyone, allow editing or never expire |
| [Power Automate flows and Power Apps review](Tasks-Power-Platform#power-automate-flows-and-power-apps-review) | Flows by guests or deleted accounts, and ones that can send data outside Microsoft 365 |

## Apps that can reach your data

- [Apps in the organization](Tasks-Service-health-and-security#apps-in-the-organization-enterprise-apps) lists every enterprise app.
- [What an app is allowed to do](Tasks-Service-health-and-security#what-an-app-is-allowed-to-do-permission-grants) and
  [App-only permissions granted to an app](Tasks-Service-health-and-security#app-only-permissions-granted-to-an-app) show the permissions of one app.
- [App registrations made in the organization](Tasks-Service-health-and-security#app-registrations-made-in-the-organization) lists your own.

Look for apps nobody recognizes and for permissions that end in `ReadWrite.All`.

## Give out administrator rights carefully

- [Give someone an admin role](Tasks-Roles-and-admin-units#give-someone-an-admin-role-whole-organization) gives a role for the whole organization. Choose the
  smallest role that does the job; [What an admin role can do](Tasks-Roles-and-admin-units#what-an-admin-role-can-do) describes each one.
- [List administrative units](Tasks-Roles-and-admin-units#list-administrative-units) and
  [Add a user to an administrative unit](Tasks-Roles-and-admin-units#add-a-user-to-an-administrative-unit) help to split a large organization, such as
  one unit for each campus.
- Keep between two and four Global Administrators, all with MFA.
