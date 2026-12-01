---
title: Console tour
sidebar_position: 3
description: Every page of the console and what it is for, with screenshots.
---

# Console tour

The console has the same look as the Partner Portal and the Firewall Controller, in English, Spanish, Portuguese and Italian, with a
light and a dark theme. Every page has a one-line description under its title.

## Dashboard

Fleet health (computers online, offline, stale), open alerts by severity, alerts over time, top rules and most affected computers,
and the **Vulnerable software** panel: how many computers run software with known vulnerabilities and how many programs need an update.

![Dashboard](./img/en-dashboard.png)

## Devices

Every enrolled computer. Search by name, open one to see its alerts, the protection settings and whether each is in force, and
the response actions.

![Devices](./img/en-devices.png)
![Device detail](./img/en-device-detail.png)

## Alerts

Detections grouped by computer and rule, with severity, the MITRE ATT&CK technique and the source and licence of the rule.
Acknowledge, resolve or reopen. Serious vulnerabilities in installed software also raise alerts here.

![Alerts](./img/en-alerts.png)

## Vulnerabilities

The installed programs with known vulnerabilities across the whole fleet. See [Vulnerable software](vulnerabilities.md).

![Vulnerabilities](./img/en-vulnerabilities.png)

## Events

Search every event the agents send, by free text or by field.

![Events](./img/en-events.png)

## Response

Actions on computers (isolate, release, kill a process tree, quarantine a file, collect) and their approvals.

![Response](./img/en-response.png)

## Policies

The base policy and the ordered list of named policies. See [Policies](policies.md).

![Policies](./img/en-policies.png)

## Directory

What the directory sync has delivered: groups, organisational units, users and which computers they contain. See [Directory sync](directory.md).

![Directory](./img/en-directory.png)

## Reports, Audit and Settings

**Reports** produce a summary of the fleet, alerts and activity for a period. **Audit** is the tamper-evident record of what
administrators did, and can be verified. **Settings** holds the response and notification settings.

![Reports](./img/en-reports.png)
![Audit](./img/en-audit.png)
![Settings](./img/en-settings.png)
