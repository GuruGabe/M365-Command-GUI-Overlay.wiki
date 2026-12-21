Sites, permissions, sharing, recycle bins, files, lists and organization settings.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [List sites](#list-sites)
- [Add user to a SharePoint group](#add-user-to-a-sharepoint-group)
- [List team or communication sites](#list-team-or-communication-sites)
- [List every site, OneDrives included](#list-every-site-onedrives-included)
- [Get a site's info](#get-a-sites-info)
- [Create a team site](#create-a-team-site)
- [Create a communication site](#create-a-communication-site)
- [Delete a site (DESTRUCTIVE)](#delete-a-site-destructive)
- [Deleted sites (recycle bin)](#deleted-sites-recycle-bin)
- [Restore a deleted site](#restore-a-deleted-site)
- [Site collection admins of a site](#site-collection-admins-of-a-site)
- [Add a site collection admin](#add-a-site-collection-admin)
- [Remove a site collection admin (DESTRUCTIVE)](#remove-a-site-collection-admin-destructive)
- [Lock a site or make it read-only](#lock-a-site-or-make-it-read-only)
- [Change who a site can be shared with](#change-who-a-site-can-be-shared-with)
- [A site's recycle bin](#a-sites-recycle-bin)
- [Restore everything in a site's recycle bin](#restore-everything-in-a-sites-recycle-bin)
- [External (guest) users files were shared with](#external-guest-users-files-were-shared-with)
- [SharePoint organization settings](#sharepoint-organization-settings)
- [SharePoint groups on a site](#sharepoint-groups-on-a-site)
- [Members of a SharePoint group](#members-of-a-sharepoint-group)
- [Lists and libraries on a site](#lists-and-libraries-on-a-site)
- [Subsites of a site](#subsites-of-a-site)
- [Features turned on for a site](#features-turned-on-for-a-site)
- [A list's details (items, versions)](#a-lists-details-items-versions)
- [Views of a list](#views-of-a-list)
- [Content types in a list](#content-types-in-a-list)
- [Languages a site can use](#languages-a-site-can-use)
- [Columns in a list](#columns-in-a-list)
- [Folders in a library](#folders-in-a-library)
- [Webhooks on a list](#webhooks-on-a-list)
- [Event receivers on a site or list](#event-receivers-on-a-site-or-list)
- [A site's property bag](#a-sites-property-bag)
- [Custom actions on a site](#custom-actions-on-a-site)
- [Apps installed on a site](#apps-installed-on-a-site)
- [Site designs applied to a site](#site-designs-applied-to-a-site)
- [Columns of a content type in a list](#columns-of-a-content-type-in-a-list)
- [Default column values in a library](#default-column-values-in-a-library)
- [Retention label of a list](#retention-label-of-a-list)
- [Retention labels available on a site](#retention-labels-available-on-a-site)
- [Web parts available on a site](#web-parts-available-on-a-site)
- [Files in a folder](#files-in-a-folder)
- [Every file in a folder, subfolders included](#every-file-in-a-folder-subfolders-included)
- [Sharing links on a file](#sharing-links-on-a-file)
- [Who can open a file (sharing details)](#who-can-open-a-file-sharing-details)
- [Hub sites](#hub-sites)
- [Home sites](#home-sites)
- [Organization news sites](#organization-news-sites)
- [Term store groups (managed metadata)](#term-store-groups-managed-metadata)
- [Term sets in a term group](#term-sets-in-a-term-group)
- [Terms in a term set](#terms-in-a-term-set)
- [Site designs](#site-designs)
- [Site scripts](#site-scripts)
- [Site design tasks waiting to run](#site-design-tasks-waiting-to-run)
- [SharePoint Embedded container types](#sharepoint-embedded-container-types)
- [Knowledge hub site](#knowledge-hub-site)
- [SharePoint Premium content centers](#sharepoint-premium-content-centers)
- [Custom themes](#custom-themes)
- [Are SharePoint's default themes hidden?](#are-sharepoints-default-themes-hidden)
- [Office 365 CDN on or off](#office-365-cdn-on-or-off)
- [Office 365 CDN origins](#office-365-cdn-origins)
- [Office 365 CDN policies](#office-365-cdn-policies)
- [Tenant app catalog address](#tenant-app-catalog-address)
- [Organization assets libraries](#organization-assets-libraries)
- [Brand center settings](#brand-center-settings)
- [Owners, members and visitors of a site](#owners-members-and-visitors-of-a-site)
- [People and groups added to a site](#people-and-groups-added-to-a-site)
- [Permission levels on a site](#permission-levels-on-a-site)
- [Version history settings of a site](#version-history-settings-of-a-site)
- [Earlier versions of a file](#earlier-versions-of-a-file)
- [Sharing links on a folder](#sharing-links-on-a-folder)
- [Pages on a site](#pages-on-a-site)
- [Navigation links on a site](#navigation-links-on-a-site)
- [Content types on a site](#content-types-on-a-site)
- [Items in a list](#items-in-a-list)
- [API permissions approved for SharePoint](#api-permissions-approved-for-sharepoint)
- [Apps in the SharePoint app catalog](#apps-in-the-sharepoint-app-catalog)
- [Extensions added to every site](#extensions-added-to-every-site)
- [Apps given access to a site](#apps-given-access-to-a-site)
- [List buttons added for everyone (tenant-wide command sets)](#list-buttons-added-for-everyone-tenant-wide-command-sets)
- [Sites with their own app catalog](#sites-with-their-own-app-catalog)
- [API permission requests waiting for approval](#api-permission-requests-waiting-for-approval)
- [Files shared by link in a folder](#files-shared-by-link-in-a-folder)

---

### List sites

Lists SharePoint sites in the tenant.

Only reads - Can save to CSV or JSON.

```
m365 spo site list --output text
```

### Add user to a SharePoint group

Adds a user to a SharePoint group on a specific site.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| SharePoint group name | Yes |  |
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 spo group member add --webUrl <Site URL> --groupName <SharePoint group name> --userNames <User>
```

### List team or communication sites

Only one kind of modern site.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Kind of site | Yes | Choose: TeamSite; CommunicationSite. |

```
m365 spo site list --type <Kind of site> --output text
```

### List every site, OneDrives included

All sites plus every person's OneDrive.

Only reads - Can save to CSV or JSON.

```
m365 spo site list --withOneDriveSites --output text
```

### Get a site's info

Owner, storage, sharing and lock state of one site.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo site get --url <Site URL> --output text
```

### Create a team site

A team site with its own Microsoft 365 group. The alias becomes part of the address and the group's email.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site title | Yes |  |
| Alias e.g. hr-team | Yes |  |
| Description (optional) |  |  |
| Owners (UPNs, comma-separated, optional) |  |  |

```
m365 spo site add --type TeamSite --title <Site title> --alias <Alias> [--description <Description>] [--owners <Owners>]
```

### Create a communication site

A site for publishing to many people (no group).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site title | Yes |  |
| Site URL e.g. https://contoso.sharepoint.com/sites/News | Yes |  |
| Description (optional) |  |  |

```
m365 spo site add --type CommunicationSite --title <Site title> --url <Site URL> [--description <Description>]
```

### Delete a site (DESTRUCTIVE)

Deletes a site - it goes to the SharePoint recycle bin for 93 days ('Deleted sites').

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL | Yes |  |

```
m365 spo site remove --url <Site URL> --force
```

### Deleted sites (recycle bin)

Sites deleted in the last 93 days.

Only reads - Can save to CSV or JSON.

```
m365 spo tenant recyclebinitem list --output text
```

### Restore a deleted site

Brings a deleted site back from the recycle bin.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL | Yes |  |

```
m365 spo tenant recyclebinitem restore --siteUrl <Site URL>
```

### Site collection admins of a site

Who has full control of a site.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL | Yes |  |

```
m365 spo site admin list --siteUrl <Site URL> --asAdmin --output text
```

### Add a site collection admin

Gives a user full control of a site.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL | Yes |  |
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 spo site admin add --siteUrl <Site URL> --userName <User> --asAdmin
```

### Remove a site collection admin (DESTRUCTIVE)

Takes a user's full control of a site away.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL | Yes |  |
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 spo site admin remove --siteUrl <Site URL> --userName <User> --asAdmin --force
```

### Lock a site or make it read-only

ReadOnly = nothing can change; NoAccess = nobody can open it; Unlock = back to normal.

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL | Yes |  |
| Lock state | Yes | Choose: ReadOnly; NoAccess; Unlock. |

```
m365 spo site set --url <Site URL> --lockState <Lock state>
```

### Change who a site can be shared with

Disabled = only people in the organization; the others allow guests (new or existing).

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL | Yes |  |
| Sharing | Yes | Choose: Disabled; ExistingExternalUserSharingOnly; ExternalUserSharingOnly; ExternalUserAndGuestSharing. |

```
m365 spo site set --url <Site URL> --sharingCapability <Sharing>
```

### A site's recycle bin

Deleted files, folders and list items of one site.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL | Yes |  |
| Only this kind (blank = all) |  | Choose: (blank); files; folders; listItems. |

```
m365 spo site recyclebinitem list --siteUrl <Site URL> [--type <Only this kind>] --output text
```

### Restore everything in a site's recycle bin

Restores every item in the site's (first-stage) recycle bin.

Makes a change - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL | Yes |  |

```
m365 spo site recyclebinitem restore --siteUrl <Site URL> --allPrimary
```

### External (guest) users files were shared with

People outside the organization who were given access - for every site, or one. If nothing at all is shown, the CLI may be hiding the list (a CLI v11.11 problem: it shows the people only when SharePoint also sends a count above 0 - fixed in CLI 12.0; update the CLI in Settings &gt; Set up the CLI) - or use 'List guest users' in Users to see every guest account.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Only this site (optional) |  |  |

```
m365 spo externaluser list [--siteUrl <Only this site>] --output text
```

### SharePoint organization settings

The SharePoint / OneDrive settings for the whole organization.

Only reads - Can save to CSV or JSON.

```
m365 spo tenant settings list --output text
```

### SharePoint groups on a site

The SharePoint groups of one site (usually its Owners, Members and Visitors groups). Use 'Members of a SharePoint group' to see who is in one.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo group list --webUrl <Site URL> --output text
```

### Members of a SharePoint group

Who is in one SharePoint group on a site. The group name is shown by 'SharePoint groups on a site'.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| SharePoint group name e.g. Team Members | Yes |  |

```
m365 spo group member list --webUrl <Site URL> --groupName <SharePoint group name> --output text
```

### Lists and libraries on a site

The lists and document libraries people can see on one site (SharePoint's hidden system lists are left out).

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo list list --webUrl <Site URL> --filter "Hidden eq false" --output text
```

### Subsites of a site

The subsites directly under one site (not their own subsites). Blank means it has none - most modern sites do not.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo web list --url <Site URL> --output text
```

### Features turned on for a site

The SharePoint features turned on: 'Site' lists the site collection's features, 'Web' lists the features of this one site.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| Which features | Yes | Choose: Site; Web. Starts as: Site. |

```
m365 spo feature list --webUrl <Site URL> --scope <Which features> --output text
```

### A list's details (items, versions)

One list or library: how many items it holds, when it was made and last changed, whether it keeps versions and how many, whether it is hidden and its type. Use the name from 'Lists and libraries on a site', e.g. Documents.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| List or library name e.g. Documents | Yes |  |

```
m365 spo list get --webUrl <Site URL> --title <List or library name> --properties "Title,ItemCount,Created,LastItemModifiedDate,EnableVersioning,MajorVersionLimit,Hidden,BaseTemplate" --output text
```

### Views of a list

The views of one list or library (the saved ways of showing it): name, whether it is the default view and whether it is hidden.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| List or library name e.g. Documents | Yes |  |

```
m365 spo list view list --webUrl <Site URL> --listTitle <List or library name> --output text
```

### Content types in a list

The content types one list or library uses (for example Document or Folder), and whether each one is hidden, read-only or sealed.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| List or library name e.g. Documents | Yes |  |

```
m365 spo list contenttype list --webUrl <Site URL> --listTitle <List or library name> --output text
```

### Languages a site can use

The languages installed for one site - the ones its owners can turn on for SharePoint's own menus and pages.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo web installedlanguage list --webUrl <Site URL> --output text
```

### Columns in a list

Every column of one list or library - also SharePoint's built-in hidden ones (Hidden = true): its display name, internal name and id.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| List or library name e.g. Documents | Yes |  |

```
m365 spo field list --webUrl <Site URL> --listTitle <List or library name> --output text
```

### Folders in a library

The folders in one folder of a site. The Documents library's folder is 'Shared Documents'; a folder inside it is e.g. 'Shared Documents/Reports'. Choose true to include the folders inside folders too (a big library takes a while).

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| Folder e.g. Shared Documents | Yes | Starts as: Shared Documents. |
| Include folders inside folders? (blank = this level only) |  | Choose: (blank); true. |

```
m365 spo folder list --webUrl <Site URL> --parentFolderUrl <Folder> [--recursive <Include folders inside folders?>] --output text
```

### Webhooks on a list

The webhook subscriptions on one list or library - outside services SharePoint tells when something changes: the address it calls and when each one expires. Blank means none.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| List or library name e.g. Documents | Yes |  |

```
m365 spo list webhook list --webUrl <Site URL> --listTitle <List or library name> --output text
```

### Event receivers on a site or list

Code SharePoint runs when something happens on one site - or on one list or library when its name is filled in. SharePoint adds some itself; others come from add-ins and older solutions.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| List or library name (blank = the site itself) |  |  |

```
m365 spo eventreceiver list --webUrl <Site URL> [--listTitle <List or library name>] --output text
```

### A site's property bag

The settings stored in one site's property bag (key and value) - used by SharePoint, site templates and add-ins.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo propertybag list --webUrl <Site URL> --output text
```

### Custom actions on a site

Custom actions on one site: SharePoint Framework extensions (headers, footers, command buttons), scripts and menu items added by apps or admins. 'Site' is the whole site collection, 'Web' this one site. Blank means none.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| Where | Yes | Choose: All; Site; Web. Starts as: All. |

```
m365 spo customaction list --webUrl <Site URL> --scope <Where> --output text
```

### Apps installed on a site

The SharePoint apps (add-ins and SharePoint Framework solutions) installed on one site. Blank means none.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo app instance list --siteUrl <Site URL> --output text
```

### Site designs applied to a site

Each time a site design (site template) was applied to one site: which one and when. Blank means none was ever applied.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo sitedesign run list --webUrl <Site URL> --output text
```

### Columns of a content type in a list

The columns one content type uses in one list or library (for example the 'Document' content type of Documents): name, internal name, id and whether it is hidden. See 'Content types in a list' for the names.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| List or library name e.g. Documents | Yes |  |
| Content type name e.g. Document | Yes | Starts as: Document. |

```
m365 spo contenttype field list --webUrl <Site URL> --listTitle <List or library name> --contentTypeName <Content type name> --output text
```

### Default column values in a library

The default values set for columns in one document library (filled in automatically for files added to a folder). Blank means none are set.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| List or library name e.g. Documents | Yes |  |

```
m365 spo list defaultvalue list --webUrl <Site URL> --listTitle <List or library name> --output text
```

### Retention label of a list

The retention label set as the default for one list or library (applied to new items), if any. Blank means none is set.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| List or library name e.g. Documents | Yes |  |

```
m365 spo list retentionlabel get --webUrl <Site URL> --listTitle <List or library name> --output text
```

### Retention labels available on a site

The retention labels that can be applied in one site (published to it from Microsoft Purview): name, id and how long items are kept. Blank means none.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo web retentionlabel list --webUrl <Site URL> --output text
```

### Web parts available on a site

The web parts people can add to pages on one site - Microsoft's own and any your organization deployed: id, name and title.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo web clientsidewebpart list --webUrl <Site URL> --output text
```

### Files in a folder

The files directly in one folder of a site (not in its subfolders). The folder is relative to the site, e.g. 'Shared Documents' or 'Shared Documents/Reports'. For a OneDrive, use its address as the site and 'Documents' as the folder.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| Folder e.g. Shared Documents | Yes | Starts as: Shared Documents. |

```
m365 spo file list --webUrl <Site URL> --folderUrl <Folder> --output text
```

### Every file in a folder, subfolders included

Every file in a folder and all of its subfolders. A big library or OneDrive can take many minutes.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| Folder e.g. Shared Documents | Yes | Starts as: Shared Documents. |

```
m365 spo file list --webUrl <Site URL> --folderUrl <Folder> --recursive --output text
```

### Sharing links on a file

The sharing links made for one file. 'anonymous' = anyone with the link, 'users' = specific people, 'organization' = everyone in the organization; blank = all. An empty result means the file has no links of that kind.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| File e.g. /sites/Team/Shared Documents/report.docx | Yes |  |
| Only this kind of link (blank = all) |  | Choose: (blank); anonymous; users; organization. |

```
m365 spo file sharinglink list --webUrl <Site URL> --fileUrl <File> [--scope <Only this kind of link>] --output text
```

### Who can open a file (sharing details)

Everyone who can open one file and how: sharing links (with who used them), people and groups given access, and the site admins. Shown as JSON - the CLI gives these details only in that form.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| File e.g. /sites/Team/Shared Documents/report.docx | Yes |  |

```
m365 spo file sharinginfo get --webUrl <Site URL> --fileUrl <File> --output json
```

### Hub sites

The organization's hub sites (sites that join other sites together). An empty result means there are none.

Only reads - Can save to CSV or JSON.

```
m365 spo hubsite list --output text
```

### Home sites

The organization's SharePoint home sites (the landing sites people see first, also used by Viva Connections). Blank means none.

Only reads - Can save to CSV or JSON.

```
m365 spo homesite list --output text
```

### Organization news sites

Sites marked as official news sources for the organization - their news is highlighted everywhere. Blank means none. You need to be a SharePoint or Global administrator.

Only reads - Can save to CSV or JSON.

```
m365 spo orgnewssite list --output text
```

### Term store groups (managed metadata)

The groups in the SharePoint term store, where the organization keeps its shared lists of terms (departments, locations...): name and id. Use 'Term sets in a term group' to see what one holds.

Only reads - Can save to CSV or JSON.

```
m365 spo term group list --output text
```

### Term sets in a term group

The term sets (lists of terms) in one term store group. Get the group's name from 'Term store groups'.

Makes a change - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Term group name | Yes |  |

```
m365 spo term set list --termGroupName <Term group name> --output text
```

### Terms in a term set

The terms in one term set (for example every department in a Department set): name and id. Get the names from 'Term store groups' and 'Term sets in a term group'.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Term group name | Yes |  |
| Term set name | Yes |  |

```
m365 spo term list --termGroupName <Term group name> --termSetName <Term set name> --output text
```

### Site designs

The organization's custom site designs (templates people can pick when they create or apply a site). Blank means none.

Only reads - Can save to CSV or JSON.

```
m365 spo sitedesign list --output text
```

### Site scripts

The site scripts (the actions behind site designs). Blank means none.

Only reads - Can save to CSV or JSON.

```
m365 spo sitescript list --output text
```

### Site design tasks waiting to run

Site designs that were asked to run on one site and have not finished yet. Blank means none are waiting.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo sitedesign task list --webUrl <Site URL> --output text
```

### SharePoint Embedded container types

The SharePoint Embedded container types in the organization (the kinds of storage apps such as Loop or third-party apps keep their files in). Blank means none.

Only reads - Can save to CSV or JSON.

```
m365 spe containertype list --output text
```

### Knowledge hub site

The site set as the organization's knowledge hub (used by Viva Topics / SharePoint knowledge features). Blank means none is set.

Only reads - Can save to CSV or JSON.

```
m365 spo knowledgehub get --output text
```

### SharePoint Premium content centers

The SharePoint Premium (Syntex) content centers - the sites that hold document understanding models. Blank means none.

Only reads - Can save to CSV or JSON.

```
m365 spp contentcenter list --output text
```

### Custom themes

The organization's own SharePoint color themes. Blank means none.

Only reads - Can save to CSV or JSON.

```
m365 spo theme list --output text
```

### Are SharePoint's default themes hidden?

true = people can pick only the organization's own themes; false = SharePoint's built-in themes are offered too.

Only reads - Can save to CSV or JSON.

```
m365 spo hidedefaultthemes get --output text
```

### Office 365 CDN on or off

Whether the Office 365 content delivery network (faster loading of site assets) is turned on: true or false.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Which CDN | Yes | Choose: Public; Private. Starts as: Public. |

```
m365 spo cdn get --type <Which CDN> --output text
```

### Office 365 CDN origins

The libraries / folders the Office 365 CDN serves files from. Blank means none.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Which CDN | Yes | Choose: Public; Private. Starts as: Public. |

```
m365 spo cdn origin list --type <Which CDN> --output text
```

### Office 365 CDN policies

The Office 365 CDN's policies - which file types it serves and which site classifications it leaves out.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Which CDN | Yes | Choose: Public; Private. Starts as: Public. |

```
m365 spo cdn policy list --cdnType <Which CDN> --output text
```

### Tenant app catalog address

The address of the SharePoint app catalog site (where SharePoint apps and add-ins are uploaded for the whole organization). Blank means there is none.

Only reads - Can save to CSV or JSON.

```
m365 spo tenant appcatalogurl get --output text
```

### Organization assets libraries

Libraries registered as organization assets (shared images, templates, fonts offered in Office apps and SharePoint). Blank means none.

Only reads - Can save to CSV or JSON.

```
m365 spo orgassetslibrary list --output text
```

### Brand center settings

The SharePoint brand center: whether it is turned on, its site and its colors / fonts libraries.

Only reads - Can save to CSV or JSON.

```
m365 spo brandcenter settings list --output text
```

### Owners, members and visitors of a site

Who is in a site's own Owners, Members and Visitors groups (for a Team's site: the Team's owners and members). Choose one role to see only those.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| Only this role (blank = all) |  | Choose: (blank); Owner; Member; Visitor. |

```
m365 spo site membership list --siteUrl <Site URL> [--role <Only this role>] --output text
```

### People and groups added to a site

Everyone SharePoint knows on one site - people, guests and groups that were given access or have opened it. You need to be able to open the site (e.g. as its site admin); otherwise SharePoint answers 'unauthorized operation'.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo user list --webUrl <Site URL> --output text
```

### Permission levels on a site

The permission levels a site uses (Full Control, Edit, Read...) and any custom ones. You need to be able to open the site.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo roledefinition list --webUrl <Site URL> --output text
```

### Version history settings of a site

How many earlier versions of each file a site keeps and for how long (blank = SharePoint's default). You need to be able to open the site.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo site versionpolicy get --siteUrl <Site URL> --output text
```

### Earlier versions of a file

The earlier versions SharePoint kept of one file (when, by whom, size). An empty result means the file has only its current version.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| File e.g. /sites/Team/Shared Documents/report.docx | Yes |  |

```
m365 spo file version list --webUrl <Site URL> --fileUrl <File> --output text
```

### Sharing links on a folder

The sharing links made for one folder. 'anonymous' = anyone with the link, 'users' = specific people, 'organization' = everyone in the organization; blank = all. An empty result means the folder has no links of that kind.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| Folder e.g. /sites/Team/Shared Documents/Projects | Yes |  |
| Only this kind of link (blank = all) |  | Choose: (blank); anonymous; users; organization. |

```
m365 spo folder sharinglink list --webUrl <Site URL> --folderUrl <Folder> [--scope <Only this kind of link>] --output text
```

### Pages on a site

The pages on one site (its Site Pages): title, file name, address and when each was last changed.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo page list --webUrl <Site URL> --query "[].{Title:Title,FileName:FileName,Url:Url,Modified:Modified}" --output text
```

### Navigation links on a site

The links in a site's menu: QuickLaunch = the menu down the left side, TopNavigationBar = the menu across the top.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| Which menu | Yes | Choose: QuickLaunch; TopNavigationBar. Starts as: QuickLaunch. |

```
m365 spo navigation node list --webUrl <Site URL> --location <Which menu> --output text
```

### Content types on a site

The content types a site's lists and libraries can use (Document, Item, and any your organization added), with whether each is hidden, read-only or sealed. Choose a group to see only that group, e.g. Document Content Types.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| Only this group (optional) e.g. Document Content Types |  |  |

```
m365 spo contenttype list --webUrl <Site URL> [--category <Only this group>] --output text
```

### Items in a list

Every item in one list or library on a site (the list's name as 'Lists and libraries on a site' shows it). Shows the ID and title; name other columns to see them too, e.g. Id,Title,Modified.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| List name e.g. Announcements | Yes |  |
| Columns (optional, comma-separated) e.g. Id,Title,Modified |  |  |

```
m365 spo listitem list --webUrl <Site URL> --listTitle <List name> [--fields <Columns>] --output text
```

### API permissions approved for SharePoint

The Microsoft Graph and other API permissions approved for SharePoint Framework (SPFx) solutions and scripts - every one applies to the whole organization. Worth checking for wide ones such as Sites.FullControl.All. ResourceId is the API the permission is for.

Only reads - Can save to CSV or JSON.

```
m365 spo serviceprincipal grant list --query "[].{Scope:scope,ResourceId:resourceId,Id:id}" --output text
```

### Apps in the SharePoint app catalog

The SharePoint Framework (SPFx) apps uploaded to the organization's app catalog: title, id, whether it is deployed and its version. Blank means none (or there is no app catalog).

Only reads - Can save to CSV or JSON.

```
m365 spo app list --output text
```

### Extensions added to every site

SharePoint extensions installed for the whole organization (tenant-wide), which run on every site they are set for - worth knowing about, as they can change what people see. Blank means none.

Only reads - Can save to CSV or JSON.

```
m365 spo tenant applicationcustomizer list --output text
```

### Apps given access to a site

Apps given their own access to one site (the Sites.Selected way of granting an app a single site instead of all of them): the app's name and id and its access (read, write, manage, fullcontrol). Blank means none.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |

```
m365 spo site apppermission list --siteUrl <Site URL> --output text
```

### List buttons added for everyone (tenant-wide command sets)

Command sets installed for the whole organization: extra buttons that show on the toolbar of the lists and libraries they are set for. Blank means none.

Only reads - Can save to CSV or JSON.

```
m365 spo tenant commandset list --output text
```

### Sites with their own app catalog

Sites that have their own (site collection) app catalog, where that site's owners can add SharePoint Framework apps without the organization's app catalog. Blank means none.

Only reads - Can save to CSV or JSON.

```
m365 spo site appcatalog list --output text
```

### API permission requests waiting for approval

API permissions that SharePoint Framework (SPFx) solutions have asked for and that no admin has approved or rejected yet. An empty result means nothing is waiting.

Only reads - Can save to CSV or JSON.

```
m365 spo serviceprincipal permissionrequest list --output text
```

### Files shared by link in a folder

Checks every file in one folder of a site (and its subfolders) for sharing links - by default only 'anyone with the link' links, which open the file without signing in - and points out the ones that allow editing or never expire. Changes nothing; a CSV is saved in the Records folder (without the link addresses). One check per file, so a big library takes a while.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| Site URL e.g. https://contoso.sharepoint.com/sites/Team | Yes |  |
| Folder e.g. Shared Documents | Yes | Starts as: Shared Documents. |
| Include subfolders | Yes | Choose: Yes; No. Starts as: Yes. |
| Which links | Yes | Choose: Anyone-with-the-link links only; Every sharing link. Starts as: Anyone-with-the-link links only. |
