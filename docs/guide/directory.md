---
title: Directory sync
sidebar_position: 6
description: Use computers, groups, organisational units and users from Active Directory, LDAP or Microsoft Entra ID as policy targets.
---

# Directory sync

Computers, security groups, organisational units and, where the directory knows them, **the users of each computer** come from Active Directory,
LDAP or Microsoft Entra ID. Policies can then target a group, an OU, a user or a user group, chosen from lists in the console.

The Controller can read the directory itself. When it cannot reach your directory, the `nx-dirsync` connector sends the same data from a server inside
your network. Use one of the two for an organisation: each sync replaces the previous one.

![Directory](./img/en-directory.png)

## Before you start

1. Issue each computer's enrolment token with the **computer name as its label** (`PC-0042`). This is how a computer in the directory is matched to a device.
2. For Active Directory or LDAP, create a read-only service account (no write rights, no administrator groups).
3. For Entra ID, register an application with the application permissions `Device.Read.All`, `Group.Read.All` and `User.Read.All` (administrator consent) and create a client secret.

## Connect from the console

1. Open **Directory** and select **Connect a directory**.
2. Choose the type and enter the server address, search base, account and password, or the tenant ID, application ID and client secret.
3. Select **Test connection**. The test reports what it found and stores nothing.
4. Select **Save and sync**. The Controller then repeats the sync on the interval you chose (5 minutes to 24 hours).

The Controller must be able to reach the directory. Entra ID is reached over the internet; an on-premises server needs a VPN or a published LDAPS port.
Connections without encryption are refused. The saved password or secret is stored encrypted and is never shown again.

If a sync would remove more than 30% of the devices, nothing is changed and the page asks you to check the directory. If the directory refuses the
credentials, scheduled syncs stop until you correct them.

## Connector for private networks (nx-dirsync)

### Prepare

1. Create a read-only service account in the domain (no write rights, no administrator groups).
2. Put its password in a file (mode 0600) and an administrator API token in another.
3. Issue each computer's enrolment token with the **computer name as its label** (`PC-0042`).

### Run (Active Directory or LDAP)

```
nx-dirsync -ldap-url ldaps://dc1.corp.example:636 -ldap-base DC=corp,DC=example \
  -ldap-bind-dn svc-nexwall@corp.example -ldap-password-file /etc/nexwall/ldap.pw -ldap-ca /etc/nexwall/dc-ca.pem \
  -api-url https://controller.example:8443 -api-token-file /etc/nexwall/api.tok -interval 15m
```

`-once` runs one sync (for cron) and `-dry-run` shows what would be pushed. A snapshot that is empty or loses more than 30% of the computers is refused.

### Microsoft Entra ID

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
