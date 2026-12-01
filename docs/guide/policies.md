---
title: Policies
sidebar_position: 4
description: The base policy, named policies with priorities and targets, the seven protection settings and what each one really does today.
---

# Policies

A policy says how computers must be protected. Each protection setting is **off**, **monitor** (report only) or **enforce**.

## How policies combine

- The **base policy** applies to every computer of the organisation. A setting in the base policy can be **locked**, so that no
  other policy can change it.
- **Named policies** sit in an ordered list. Priority 1 is the highest. A policy applies to the computers it **targets**: everyone,
  a group, an organisational unit, a tag, a single computer, a user or a user group. Choose targets from the list (search, tick) instead of typing names.
- For one computer, the base policy and every matching policy are combined; the higher priority wins where they disagree, unless the base policy locked the setting.
- Open a computer and look at its **effective policy** to see which policies matched and which were skipped, and why.

![Policies](./img/en-policies.png)

## Creating a policy

Open **Policies**, choose **New policy**, name it, choose who it applies to and set the protection settings. Web categories and
applications are chosen from searchable lists.

![Policy editor](./img/en-policy-editor.png)

## The protection settings

| Setting | What it does today |
|---|---|
| Host firewall | An inbound allow-list; the Controller link is always kept. Enforcing without an allow rule is refused when you save. Rules made by other products are not removed. |
| Device control | Blocks USB storage devices by withdrawing their authorisation in the kernel; allowed vendor and product ids can be listed. |
| Web protection | In **enforce** the computer answers "no such name" for listed domains (and their subdomains), for wildcards such as `*.example.net` and for chosen **categories**, through a small DNS filter that runs on the computer. Everything else is forwarded unchanged to the DNS servers the computer already used. On Linux the address-level rules are kept as well. In **monitor** it only raises a finding. See [Enforce blocking](enforcement.md). |
| Malware signatures (YARA) | New and changed programs and scripts in the usual places are checked against known malware families. **Monitor** raises an alert, **enforce** also moves the file to quarantine. See [Malware scanning](malware-scanning.md). |
| Application control | In **monitor**, chosen applications and categories are reported when they start. In **enforce** they are refused at start, on Linux and on Windows. An allow-list of paths or hashes can be used instead. Blocking is by program name. See [Enforce blocking](enforcement.md). |
| Exclusions | Events from a path or process are dropped at the agent; alert rules can be excluded in the Controller. |
| Threat protection | Disable rules, set a minimum severity, choose rules for which isolation is requested (a person still approves). |
| Tamper | A changed firewall, USB or web setting is put back and reported; a computer that stops reporting raises an alert after five minutes. |

## Software scanning

Scanning installed software for known vulnerabilities is switched on from the **Vulnerabilities** page; see [Vulnerable software](vulnerabilities.md).
