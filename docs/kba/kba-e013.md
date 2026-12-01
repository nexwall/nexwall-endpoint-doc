---
title: "KBA-E013: A program is not blocked although application control is in enforce mode"
sidebar_position: 13
description: Blocking is by program name and has a few exceptions.
---

# A program is not blocked although application control is in enforce mode

## Symptom
A program in the deny list still starts.

## Cause
- The computer's status is `MONITOR_ONLY` or `NON_COMPLIANT`; read the reason (for example: the kernel lacks fanotify permission events, or `nx-blocked.exe` is missing next to the agent on Windows).
- The program was renamed. Blocking is by name.
- The program is protected and is never blocked (the agent, shells, system services, remote administration).
- The policy has not reached the computer yet; check the last contact.

## What to do
Fix the cause in the status. For renamed copies use an allow-list of paths or hashes on Linux.
