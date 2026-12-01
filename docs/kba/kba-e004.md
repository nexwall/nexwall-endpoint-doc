---
title: "KBA-E004: A web category rule does not block anything on a Linux computer"
sidebar_position: 4
description: Category blocking on Linux needs the policy in enforce mode and a reachable Controller.
---

# A web category rule does not block anything on a Linux computer

## Symptom
A policy with web categories shows no findings and blocks nothing on a Linux computer.

## Cause
Check the protection status of the computer in the console (device health):

- The mode is **monitor**. Monitor only reports; switch **Web protection** to **enforce** to block (see [Enforce blocking](../guide/enforcement.md)).
- The status says the category service could not be reached. Categories are looked up at the Controller when a name is asked for. When the lookup does not answer within about 1.5 seconds the name is allowed (fail open) and the status says so. Check the network path to the Controller.
- The status says the local DNS filter could not start, for example because another program already uses the port. The status text gives the reason.
- The browser uses encrypted DNS (DoH/DoT), which the filter does not see. Turn it off in the browser or block it with a firewall.

## What to do
Fix the cause shown in the status. Earlier release candidates had no DNS source on Linux; the local DNS filter replaces it.
