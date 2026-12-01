---
title: Recommended base policy
sidebar_position: 6
description: The settings every new organisation starts with, and how to change them.
---

# Recommended base policy

A new Controller starts with a **recommended base policy**. It sits below every policy you write, so any policy replaces a
setting of the base for the computers it applies to. A setting saved as **off** is switched off.

| Setting | Starts as | Content |
|---|---|---|
| Application control | monitor | Categories: hacking tools, crypto mining, file sharing (peer-to-peer), VPN and proxy tunnels. Remote access tools are not included because many organisations use them legitimately. |
| Web protection | monitor | Categories: malware, phishing, hacking, cryptojacking, stalkerware, piracy |
| Device control | monitor | USB storage is reported (and blocked when you enforce) |
| Threat protection | monitor | Default detection rules |
| Malware signatures (YARA) | monitor | Known malware families in new and changed programs and scripts |
| Software inventory and vulnerability scan | on | Hourly |

Everything protective starts in **monitor** so that nothing breaks on the first day. When you are ready, set the mode to
**enforce** in a policy (see [Enforce blocking](enforcement.md)). The partner can adjust the base for the organisation.

The managed lists behind the categories are kept up to date by Nexwall; you choose categories, not individual programs or domains.
