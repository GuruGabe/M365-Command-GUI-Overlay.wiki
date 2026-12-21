Reviews and quick actions that protect accounts.

How to run any of these: [Running a task](Running-a-Task). In the commands below, `<words in angle brackets>` come from your boxes, and a part in `[square brackets]` is left out when its box is blank.

## In this section

- [Conditional Access review](#conditional-access-review)
- [Compromised account response](#compromised-account-response)
- [Sign user out everywhere](#sign-user-out-everywhere)
- [Sign-in activity](#sign-in-activity)
- [Microsoft Entra policies (settings)](#microsoft-entra-policies-settings)

---

### Conditional Access review

Every Conditional Access policy in plain words - what it requires (MFA, a compliant device, block...), who it applies to and who is excluded, by name - and what is worth a second look: no policy that is ON requires MFA for everyone or for Global Administrators, nothing blocks legacy authentication, and who is excluded from policies that are ON. Changes nothing; a CSV is saved in the Records folder. Needs Policy.Read.All (Conditional Access needs Microsoft Entra ID P1 or P2).

Guided task (several steps).

### Compromised account response

For an account someone else got into: blocks sign-in, signs it out everywhere and sets a new random password (shown once, never saved), then saves evidence - recent sign-ins, MFA methods, groups, licenses - and a list of the next steps to do in the admin centers. Asks once before changing anything.

Guided task (several steps).

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |
| Block sign-in | Yes | Choose: Yes; No. Starts as: Yes. |
| Sign them out everywhere | Yes | Choose: Yes; No. Starts as: Yes. |
| Set a new random password | Yes | Choose: Yes; No. Starts as: Yes. |

### Sign user out everywhere

Revokes all sign-in sessions for the user - first move on a compromised account (they must sign in again).

**Asks "Are you sure?" first** - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra user session revoke --userName <User> --force
```

### Sign-in activity

Lists recent sign-ins for a user. REQUIRES the AuditLog.Read.All Graph permission AND a Microsoft Entra ID P1/P2 (premium) tenant - sign-in logs are a premium feature. If it fails with 'Error: \[object Object\]', that is the CLI hiding the real message; re-run the command with --debug (or add --verbose in Custom command) to see the actual reason.

Only reads - Can save to CSV or JSON - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| User (UPN) | Yes | *Pick...* lists them. |

```
m365 entra user signin list --userName <User> --output text
```

### Microsoft Entra policies (settings)

Shows one kind of Entra policy: who may invite guests or register apps (authorization), security defaults, sign-in methods, Conditional Access, device registration and more. Needs the Policy.Read.All permission.

Only reads - Can *Run for each CSV row*.

| Box | Required | What to enter |
|---|---|---|
| Policy type | Yes | Choose: authorization; identitySecurityDefaultsEnforcement; authenticationMethods; authenticationStrength; authenticationFlows; conditionalAccess; deviceRegistration; adminConsentRequest; permissionGrant; activityBasedTimeout; tokenLifetime; crossTenantAccess. Starts as: authorization. |

```
m365 entra policy list --type <Policy type>
```
