---
title: Alerts and response
sidebar_position: 7
description: Alerts, e-mail and webhook notifications, and response actions that need an approval.
---

# Alerts and response

## Alerts

An alert groups the findings of one computer for one rule. It has a severity, the MITRE ATT&CK technique when the rule has one, and the **source and licence of the rule**.
Acknowledge an alert when you are handling it, resolve it when done, reopen it if it returns.

![Alerts](./img/en-alerts.png)

## Notifications

Open **Settings**, **Notification routes**, and add a route:

- **E-mail**: the recipient address. The operator of the Controller chooses the mail relay; you choose only who receives.
- **Webhook**: an https address. Every delivery is signed with a secret shown once when you create the route (`X-Nexwall-Signature`).

Choose the lowest severity that should be sent. Every step of a response action (requested, approved, succeeded, failed) is sent too; see [Automatic response](automatic-response.md). **Recent deliveries** below the routes shows what was sent and why one failed.

![Settings](./img/en-settings.png)

## Response actions

From a computer you can request: **isolate** (cut it off except from the Controller), **release**, **kill a process tree**, **quarantine a file** and **collect** information.
Destructive actions need a second administrator to approve when **Require a second approver** is on in Settings. Every request and decision is in the **Audit**.

![Response](./img/en-response.png)

Isolation on Windows does not cover ICMPv6 and DHCP, and a firewall rule made by another product can keep a port open.
