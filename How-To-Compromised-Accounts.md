## Someone got into an account

[Compromised account response](Tasks-Security#compromised-account-response) does the urgent steps.

1. Enter the person's sign-in name.
2. Leave the three steps on *Yes*: block sign-in, sign them out everywhere, set a new random password.
3. Click **Run** and confirm.
4. The new password is shown once, in its own window. Copy it now; it is not saved anywhere.

Then M365GUI saves evidence in the *Records* folder: recent sign-ins, sign-in methods, groups and licenses,
and a file `NEXT-STEPS.txt`.

## Do the next steps by hand

Do these in the admin centers:

1. **Inbox rules and forwarding.** Attackers often forward mail to themselves or hide replies.
2. **Sign-in methods.** Remove a phone or authenticator the person does not know.
3. **Apps with access.** Remove apps the person did not add.
4. **Sent mail.** Find out who received messages from the attacker, and warn them.
5. **The computer.** Scan it, and remove passwords saved in the browser.

Then run [Unblock sign-in](Tasks-Users-Entra-ID#unblock-sign-in), give the person the new password, and have them set up
multifactor authentication again.

If the account comes from Active Directory, reset the password and disable the account there too.

## Just end the sessions

[Sign user out everywhere](Tasks-Security#sign-user-out-everywhere) is enough for a lost phone or a session left open. Apps can take a
while to notice.

## Look for more

- [Sign-in activity](Tasks-Security#sign-in-activity) shows sign-ins. It needs Microsoft Entra ID P1 or P2.
- [Security alerts](Tasks-Service-health-and-security#security-alerts) shows Microsoft's own alerts.
- [Search the audit log](Tasks-Service-health-and-security#search-the-audit-log) shows what was done.
