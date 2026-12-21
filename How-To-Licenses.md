## See what you have

[View all licenses](Tasks-Licenses#view-all-licenses-tenant-skus) lists every license your organization owns, how many are used, and its
**skuId**. The other license tasks need that long code, so copy it from here.

## Assign a license

1. Check that the person has a usage location. If not, run
   [Set usage location](Tasks-Users-Entra-ID#set-usage-location) first.
2. Open [Assign license(s)](Tasks-Licenses#assign-licenses).
3. Enter the person and the skuId. Separate several with commas.
4. Click **Run**.

For a class or department use **Run for each CSV row...**: map the person to a column and leave the license
the same for all rows. If you do this every year, look at *group-based licensing* in Microsoft's admin
centers, which does it for you.

## Who has a license?

- [List users with a specific license](Tasks-Licenses#list-users-with-a-specific-license) takes a skuId.
- [A user's licenses](Tasks-Users-Entra-ID#a-users-licenses) works for one person.

## Take a license away

[Remove license(s)](Tasks-Licenses#remove-licenses-destructive) takes it from one person.

> [!WARNING]
> Removing a license removes the services that came with it. The mailbox is deleted 30 days later. Copy
> what is needed first: see [When someone leaves](How-To-When-Someone-Leaves).

## Find licenses nobody uses

- [Office activations - per person](Tasks-Reports-usage#office-activations---per-person) shows who never installed Office.
- [Active users - per person](Tasks-Reports-usage#active-users---per-person) shows when each person last used each service.
