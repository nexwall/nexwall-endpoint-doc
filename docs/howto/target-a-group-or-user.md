---
title: Apply a policy to a group or a user
sidebar_position: 5
description: Choose targets from the directory instead of typing names.
---

# Apply a policy to a group or a user

1. Make sure the [directory sync](../guide/directory.md) has run; **Directory** lists the groups and users it delivered.
2. In **Policies** open the policy. Under **Applies to** choose the kind (group, OU, tag, computer, user or user group) and tick the entries from the list.
3. Save. Open a computer and look at its **effective policy**: it lists the policies that matched and the ones that were skipped, and why.
