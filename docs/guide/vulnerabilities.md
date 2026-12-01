---
title: Vulnerable software
sidebar_position: 5
description: How Nexwall Endpoint finds installed programs with known vulnerabilities, how the advisory feed is built and delivered, and how to read and act on the results.
---

# Vulnerable software

:::tip A feature to remember
Nexwall Endpoint keeps an **inventory of every program installed on every computer, with its version**, and compares it with a
continuously updated list of known vulnerabilities. You see, on one page and on the dashboard, **how many computers are affected and
which programs need an update**, and you can be told by e-mail when a serious one appears. Nexwall also publishes the list itself
as a public website for partners and customers.
:::

## What is collected

The agent reads the software that is installed, without scanning files or the network:

| Platform | Source of the inventory |
|---|---|
| Linux | The package database: dpkg, apk or RPM. |
| Windows | The programs registered for the whole machine (64-bit and 32-bit). Updates, hotfixes and hidden system components are left out; programs installed for one user only are not read. |
| macOS | The application bundles in `/Applications` and `/System/Applications`. |

The inventory is compared on the computer itself with a signed advisory feed. Only the findings leave the computer.

## The advisory feed

A feed is a signed list of vulnerabilities, each with the affected package, the distribution release and the **first version that fixes it**.
Nexwall builds it every six hours from the **Debian Security Tracker**, the **Ubuntu Security Notices** and the **CISA catalogue of vulnerabilities exploited in the wild**,
and rates it with the **Exploit Prediction Scoring System** (EPSS). The result is:

- **Critical**: known to be exploited by attackers now.
- **High**: the tracker rates it high, or the prediction score says exploitation is likely (50% or more).
- **Medium**: the tracker rates it medium or has not triaged it, and a security update exists.

The feed contains fixes that were released as security updates after a distribution release, and unfixed vulnerabilities that are rated
or exploited. Fixes already included in the release are not listed, because every installation has them.

The agent trusts a feed only if its signature verifies under a key it was given, it is not older than the one it already uses, it has not
expired, and every entry is well formed. A feed that fails any check is refused whole and the previous one stays; a computer never reports
"not vulnerable" because a feed was damaged.

## Turn it on

Open **Vulnerabilities** and choose **Turn on software scanning**. This enables the settings `vuln.scan` and `inventory.device` in the
base policy. The first results arrive within a few minutes, and then each time the software or the feed changes.

![Vulnerabilities](./img/en-vulnerabilities.png)

On the computers, the agent needs the key that signs the feed (`NEXWALL_ADVISORY_KEY` in `agent.conf`, or the installer property
`NEXWALL_ADVISORY_KEY_FILE` on Windows). With the update key set as well, the feed is received through the update channel and needs no further action.

## Read the page

- **Endpoints affected**: computers with at least one vulnerable program.
- **Software to update**: distinct programs and versions that need a fix.
- **Advisories**: how many, and how many have no published fix.
- **Exploited in the wild**: the ones to handle first.

The table of advisories is ordered by urgency: exploited first, then severity, then the number of computers. The table of software lists each
program and version, the version that fixes it, and the number of computers. The same figures appear on the **Dashboard**.

## Alerts and e-mail

A finding that is **high, critical or exploited** also raises an alert for that computer and advisory, so it appears under **Alerts** and is sent to
the notification routes of the organisation (see [Alerts and response](alerts-response.md)). The alert resolves itself when the program is updated or removed.
Medium findings appear on the Vulnerabilities page and the dashboard without an alert.

## The public advisory website

The same list is published as a website that anybody can search by CVE, package or text, filtered by severity, release (Debian or Ubuntu) or "exploited".
Partners can point their customers to it. It is rebuilt every six hours and lists the update time and the sources.

## What it does not cover yet

- Advisories exist for **Debian 12 and 13** and **Ubuntu 20.04, 22.04, 24.04 and 25.10** packages (Debian 11 is no longer listed by the Debian tracker). Fixes that need Ubuntu Pro are not offered, because a normal update cannot install them. RPM-based distributions and Alpine are not in the feed yet.
- **Windows and macOS applications are inventoried**, but advisories for them are not in the feed yet. Until they are, those computers show no findings; that
  means "not covered", not "not vulnerable".
- Severity comes from the distribution rating (Debian or Canonical), the exploited list and the prediction score. A CVSS score is shown in the text of Ubuntu advisories only.
- The scan reports and does not update software. Updating is a decision for the administrator.
