---
title: "KBA-E010: Directory sync shows no users or groups"
sidebar_position: 10
description: The connector needs the permissions, the computer labels and an owner on each computer.
---

# Directory sync shows no users or groups

## Check
1. The report line of `nx-dirsync` says how many computers were matched to a device. Computers match by the **label of the enrolment token**, which must equal the computer name.
2. Groups: the service account must be able to read group membership. In Entra ID the application needs `Group.Read.All` with administrator consent.
3. Users: Active Directory uses the `managedBy` attribute of the computer account; Entra uses the registered owners and needs `User.Read.All`. A computer without an owner has no user.
4. A snapshot that is empty or loses more than 30% of the computers is refused; run once with `-dry-run` and read the report.
5. Run one source per organisation: each push replaces the previous snapshot.
