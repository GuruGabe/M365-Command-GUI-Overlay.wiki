These tasks need the SharePoint or Global Administrator role, and a CLI that is signed in with
[its own app](Set-Up-the-CLI#why-the-cli-needs-its-own-app).

## Give someone's OneDrive files to another person

[Copy a user's OneDrive files to another user](Tasks-OneDrive#copy-a-users-onedrive-files-to-another-user) copies everything and takes nothing away.

1. Enter whose files, and who gets the copy.
2. Give the new folder a name, or keep the one it suggests: *Files from*, the name and the date.
3. Click **Run**. M365GUI counts the files and asks.
4. Read the last lines: they say how many files arrived.

M365GUI gives you access to both OneDrives for the copy and takes it away afterwards. The person who
receives the files must have opened their OneDrive at least once.

Do this *before* you remove the leaver's license or delete the account.

## Move someone's files to a Team or site

[Move a user's OneDrive files to a Team or SharePoint site](Tasks-OneDrive#move-a-users-onedrive-files-to-a-team-or-sharepoint-site) puts them where they belong to the
organization instead of one person. The files leave the OneDrive. Sharing does not move with them, so a list
of who had access is saved first.

## Create and look after a site

- [Create a team site](Tasks-SharePoint#create-a-team-site) and [Create a communication site](Tasks-SharePoint#create-a-communication-site)
- [Site collection admins of a site](Tasks-SharePoint#site-collection-admins-of-a-site), [Add a site collection admin](Tasks-SharePoint#add-a-site-collection-admin) and
  [Remove a site collection admin](Tasks-SharePoint#remove-a-site-collection-admin-destructive)
- [Owners, members and visitors of a site](Tasks-SharePoint#owners-members-and-visitors-of-a-site) and
  [Add user to a SharePoint group](Tasks-SharePoint#add-user-to-a-sharepoint-group)
- [Lock a site or make it read-only](Tasks-SharePoint#lock-a-site-or-make-it-read-only) for a project that is finished

## Get something back

- [A site's recycle bin](Tasks-SharePoint#a-sites-recycle-bin) shows deleted files, and
  [Restore everything in a site's recycle bin](Tasks-SharePoint#restore-everything-in-a-sites-recycle-bin) brings them all back.
- [Deleted sites](Tasks-SharePoint#deleted-sites-recycle-bin) and [Restore a deleted site](Tasks-SharePoint#restore-a-deleted-site) do it for a whole site.
- [Earlier versions of a file](Tasks-SharePoint#earlier-versions-of-a-file) lists the versions SharePoint kept.

## Find out what is shared

- [Files shared by link in a folder](Tasks-SharePoint#files-shared-by-link-in-a-folder) checks every file in a folder and its subfolders for
  links. It points out links that allow editing or never expire. It only reads.
- [Who can open a file](Tasks-SharePoint#who-can-open-a-file-sharing-details) shows the details for one file.
- [External (guest) users files were shared with](Tasks-SharePoint#external-guest-users-files-were-shared-with) lists outside people.
- [Change who a site can be shared with](Tasks-SharePoint#change-who-a-site-can-be-shared-with) sets the limit for one site.
