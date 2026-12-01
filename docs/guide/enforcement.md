---
title: Enforce blocking
sidebar_position: 5
description: How application control and web protection block in enforce mode, how to switch safely, and what they cannot do.
---

# Enforce blocking

Application control and web protection have three modes: **off**, **monitor** and **enforce**. Computers start in **monitor**:
they report what they would block and block nothing. Nothing is blocked until you, or the partner who manages the Controller,
set **enforce**.

## Switch safely

1. Leave the setting in **monitor** for a few days and read the findings and alerts.
2. Add exclusions or remove entries that were legitimate.
3. Set **enforce** for one test group first (see [Policies](policies.md)), then for everyone.
4. Open the computer's **health** page: each setting shows `COMPLIANT`, `NON_COMPLIANT` or `MONITOR_ONLY` with a reason. A setting
   that cannot be enforced on a computer says so; it is never reported as enforced when it is not.

## Application control

| | Linux | Windows |
|---|---|---|
| How a start is refused | The kernel asks the agent before a program runs (fanotify) | Windows starts `nx-blocked.exe` instead (Image File Execution Options) |
| What the person sees | The program does not start | A message says the program is blocked by policy |
| Allow-list | Paths and SHA-256 hashes; anything else is refused | Not available in this release |
| Never blocked | The agent, shells, system services and remote administration tools | The agent and system programs |

Blocking is by **program name**. A copy renamed to another name starts, and is reported as a new application in monitor mode.

## Web protection

The agent runs a small DNS filter on the computer. In enforce mode the computer's DNS is sent to it. Listed names (and their
subdomains), wildcards and categories get "no such name"; every other question is forwarded unchanged to the DNS servers the
computer used before. Turning the setting off restores the computer's DNS.

- Categories are looked up at the Controller. If the lookup does not answer in about 1.5 seconds the name is allowed and the
  status says so.
- The filter does not see encrypted DNS (DoH/DoT) or connections to a fixed address.
- If the agent is stopped or killed, the next start clears the redirect, so the computer does not lose DNS.

See also [KBA-E004](../kba/kba-e004.md), [KBA-E013](../kba/kba-e013.md) and [KBA-E014](../kba/kba-e014.md).
