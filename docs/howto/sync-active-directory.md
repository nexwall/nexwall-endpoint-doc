---
title: Connect Active Directory
sidebar_position: 9
description: Connect Active Directory from the console, or run nx-dirsync inside your network.
---

# Connect Active Directory

If the Controller can reach your domain controller (VPN or published LDAPS), connect it in the console: see [Directory sync](../guide/directory.md).
Otherwise run the connector on a computer inside your network:

1. Create a read-only service account and save its password in a file with mode 0600.
2. Save an administrator API token in another 0600 file.
3. Run `nx-dirsync` with your LDAP address, base DN, account and the Controller address (see [Directory sync](../guide/directory.md)). Add `-dry-run` the first time.
4. Open **Directory**: the groups, OUs, users and computers appear. Use them in **Applies to**.
