---
title: Block a web category for all computers
sidebar_position: 3
description: Choose categories from a list instead of typing domains.
---

# Block a web category for all computers

1. Open **Policies** and choose **New policy**. Name it, for example *Office computers*.
2. Under **Applies to** tick **Everyone**.
3. In **Web protection** set the mode to **monitor** first.
4. Search the category list (for example *gambling*) and tick the categories. Categories with no domain list are marked and cannot be enforced.
5. Save. Computers receive the policy within a minute.
6. After a few days look at **Alerts** for what would have been blocked. Then change the mode to **enforce** and save.

In enforce mode the computer answers "no such name" for the category's domains on Linux and Windows. Categories are looked up at the Controller; see [Enforce blocking](../guide/enforcement.md) and KBA-E004.
