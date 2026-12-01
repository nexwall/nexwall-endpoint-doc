---
title: "KBA-E007: A computer is isolated and cannot reach the network"
sidebar_position: 7
description: Release it from Response; it can always reach the Controller.
---

# A computer is isolated and cannot reach the network

## Symptom
A computer lost network access after a response action.

## Cause
Someone requested **isolate** and it was approved. Isolation keeps only the link to the Controller.

## Fix
Open **Response**, find the isolate action and request **release**, then approve it (a second administrator if that setting is on). The computer reconnects within a minute. If the Controller cannot be reached either, remove the rules on the computer: Linux: `nft delete table inet nexwall_isolate`; Windows, remove the firewall rule group "Nexwall Isolate" with `Get-NetFirewallRule -Group "Nexwall Isolate" | Remove-NetFirewallRule`.
