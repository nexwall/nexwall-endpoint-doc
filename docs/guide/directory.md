---
title: Directory sync
sidebar_position: 6
description: Use computers, groups, organisational units and users from Active Directory, LDAP or Microsoft Entra ID as policy targets.
---

# Directory sync

`nx-dirsync` copies computers, security groups, organisational units and, where the directory knows them, **the users of each computer**, to the
Controller. Policies can then target a group, an OU, a user or a user group, chosen from lists in the console.

![Directory](./img/en-directory.png)

## Prepare

1. Create a read-only service account in the domain (no write rights, no administrator groups).
2. Put its password in a file (mode 0600) and an administrator API token in another.
3. Issue each computer's enrolment token with the **computer name as its label** (`PC-0042`).

## Run (Active Directory or LDAP)

```
nx-dirsync -ldap-url ldaps://dc1.corp.example:636 -ldap-base DC=corp,DC=example \
  -ldap-bind-dn svc-nexwall@corp.example -ldap-password-file /etc/nexwall/ldap.pw -ldap-ca /etc/nexwall/dc-ca.pem \
  -api-url https://controller.example:8443 -api-token-file /etc/nexwall/api.tok -interval 15m
```

`-once` runs one sync (for cron) and `-dry-run` shows what would be pushed. A snapshot that is empty or loses more than 30% of the computers is refused.

## Microsoft Entra ID

Register an application with the application permissions `Device.Read.All`, `Group.Read.All` and `User.Read.All` (administrator consent) and create a client secret.

```
nx-dirsync -source entra -entra-tenant <tenant-id-or-domain> -entra-client-id <app-id> -entra-secret-file /etc/nexwall/entra.secret \
  -api-url https://controller.example:8443 -api-token-file /etc/nexwall/api.tok -interval 15m
```

## Users

The user of a computer is read from the directory: the `managedBy` attribute in Active Directory, the registered owners in Entra ID. A computer with no owner
has no user, and a policy aimed at a user never applies to it.

:::note Tested with
The connector is covered by automated tests. It has not yet been tried against a production Active Directory or Entra tenant; report differences you find.
:::
