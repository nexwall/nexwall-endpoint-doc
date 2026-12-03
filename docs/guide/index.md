---
title: Administrator guide
sidebar_position: 1
description: How to deploy Nexwall Endpoint, enrol computers, protect them with policies and respond to what it finds. Written from the release candidate running in the lab.
---

# Administrator guide

Nexwall Endpoint protects the computers of an organisation (Linux and Windows) and reports what it sees to a **Controller**
that the organisation, or its partner, runs. You work in the Controller's **console**, in a browser.

This guide follows the order of a first day:

1. [Install the Controller and the agents](install.md) and see the first computer appear.
2. [Take a tour of the console](console-tour.md): what each page is for.
3. [Policies](policies.md): the base policy, named policies, who they apply to, and the seven protection settings.
4. [Vulnerable software](vulnerabilities.md): which installed programs have known vulnerabilities and what to update.
5. [Directory sync](directory.md): use groups and users from Active Directory, LDAP or Microsoft Entra ID in policies.
6. [Enforce blocking](enforcement.md) and the [recommended base policy](recommended-policy.md): turn monitoring into blocking safely.
7. [Alerts and response](alerts-response.md): e-mail and webhook notifications, isolating a computer, approvals.
8. [Automatic response and the Response Desk](automatic-response.md): isolate by itself within limits, dry run first.
9. [Limits of this release](limits.md): what is not in the release candidate, so that you test what exists.

Short answers to specific problems are in the **Knowledge base**, and step by step procedures in **How-to guides** (top menu).

:::note Release candidate
This is a release candidate for lab and partner testing, not for production computers. Windows installers and binaries are not
code-signed yet, and some protection settings only report (see [Limits](limits.md)). Every statement in this guide describes
what the candidate does today.
:::

![The dashboard](./img/en-dashboard.png)
