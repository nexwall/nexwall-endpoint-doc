---
title: "KBA-E009: Firewall rules remain after uninstalling"
sidebar_position: 9
description: Switch the settings off first, then uninstall.
---

# Firewall rules remain after uninstalling

## Symptom
After removing the agent, Windows Firewall rules or USB blocks remain.

## Cause
The agent removes its rules when a setting is switched off. Uninstalling does not check that this happened.

## Fix
Switch the protection settings to **off** in the console and wait a minute before you uninstall. If rules remain on Windows: `Get-NetFirewallRule -Group "Nexwall HostFW","Nexwall Web" | Remove-NetFirewallRule`. On Linux delete the tables the agent made with `nft delete table inet nexwall_hostfw` and `nft delete table inet nexwall_web`; a USB device it blocked works again when it is plugged in again, or with `echo 1 > /sys/bus/usb/devices/<device>/authorized`. Then revoke the device in the console.
