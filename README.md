# I ran an access review of Grafana and WordPress through Authentik, checked it against HR records and login history, and exported the evidence.

## The scenario
The company uses Authentik as the identity provider for Grafana and WordPress. I needed to review who has access to each app, check that access against HR records in OrangeHRM and the login history, and collect evidence of the results.

## What I built
An entitlement inventory for both apps, a list of dormant and orphaned accounts, a check of the audit trail, and an evidence package exported as data. The review turned up four findings:

- A terminated employee's account is still active and can reach Grafana.
- Grafana has no group binding, so any user with an account can get in, including users in no groups.
- Dormant accounts with access have had no login in 30+ days.
- WordPress has no role mapping, so everyone defaults to Subscriber.

![Authentik users with last login](screenshots/07-last-login.png)

## How I did it

### 1. Built the entitlement inventory
The Authentik dashboard is where everything starts. From there I listed the users, groups and applications.

![Authentik dashboard](screenshots/01-authentik-dashboard.png)

Grafana has no binding, so anyone can access it by signing in.

![Grafana has no policy bound](screenshots/02-grafana-no-binding.png)

Grafana roles come from groups: Grafana Admins get Admin, Grafana Editors get Editor, and everyone else gets Viewer.

![Grafana users and roles](screenshots/03-grafana-roles.png)

WordPress has a binding, so only members of the group can sign in.

![WordPress binding](screenshots/04-wordpress-binding.png)

But every SSO account in WordPress gets the same default role, Subscriber. Authentik decides who gets in, but WordPress still decides on its own what they can do.

![WordPress users are all Subscribers](screenshots/05-wordpress-users.png)

### 2. Found the dormant accounts
Event retention is 365 days, which limits how far back login history goes.

![Event retention setting](screenshots/06-event-retention.png)

I filled in each user's last login from the Events log and cross-checked it on the Users page. A never-used account with app access is a finding.

### 3. Reconciled against HR
OrangeHRM shows 9 current employees and 11 current and past employees.

![OrangeHRM current and past employees](screenshots/08-orangehrm-employees.png)

Jessica.Jones isn't in any groups, but she still gets access. That access comes from an application nobody secured.

![Jessica Jones has no groups](screenshots/09-jessica-no-groups.png)

### 4. Read the audit trail
The log shows akadmin impersonating kate.bishop and how long it lasted. Every impersonation should have a reason and a ticket behind it.

![Impersonation in the log](screenshots/10-impersonation.png)

Downloading the self-signed certificate logs a "secret was viewed" event.

![Secret viewed](screenshots/11-secret-viewed.png)

Password resets are logged too. Impersonation, secret views and unexplained password resets are where account takeover hides.

![Password resets](screenshots/12-password-resets.png)

The log can't tell you whether a manager approved a change, whether anyone verified the person's identity before a password reset, or which member was added to a group.

### 5. Produced the evidence package
I exported users, events and applications from the API as data, so the review can be repeated and checked.

## What broke and how I fixed it
When I exported the applications list, the count said 2, but only Grafana came back. WordPress was missing and nothing warned me. The export only returns the full list to a superuser when you ask for it, so I added `superuser_full_list=true` to the export link, and then both applications came back.

![Without the flag, only Grafana comes back](screenshots/13-export-missing-wordpress.png)

![With the flag, WordPress comes back too](screenshots/14-export-with-flag.png)

## What I'd do differently in a real company
Require approvals. The log doesn't show whether a manager approved a change, so every impersonation, password reset and group change should have a reason and a ticket behind it.

## Tools
Authentik, Grafana, WordPress (miniOrange SAML SSO), OrangeHRM
