---
title: 'KBA-E002: The agent log says "controller has no policy for this tenant"'
sidebar_position: 2
description: This is normal until a policy exists; save any policy and it goes away.
---

# The agent log says "controller has no policy for this tenant"

## Symptom
`journalctl -u nexwall-agent` repeats `policy fetch failed ... controller has no policy for this tenant`.

## Cause
The organisation has no policy yet, so there is nothing to apply. The agent keeps asking every minute and works normally in the meantime; nothing is wrong with the computer.

## Fix
Open **Policies** and save the base policy or a named policy. The next fetch succeeds. Turning on software scanning in **Vulnerabilities** also creates the base policy.
