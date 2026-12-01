---
title: "KBA-E015: Malware scanning raises no alert on a computer"
sidebar_position: 15
description: What to check when the scanner does not report the self-test file.
---

# Malware scanning raises no alert on a computer

## Symptom
The self-test file (see [Test the malware scanner](../howto/test-the-scanner.md)) is created and no alert appears after ten minutes.

## Cause
- The setting is **off**, or the policy has not reached the computer (check the last contact and the policy revision).
- No rule set has arrived yet: the status says it is waiting for the YARA rule set. The computer must reach the Controller and have
  the update key configured.
- The YARA programs are missing from the computer ("the YARA programs are not installed"). Reinstall the current agent package.
- The file is in a folder that is not scanned or is excluded, or it is larger than the size limit.
- The same file content was already reported in the last 24 hours (one alert per file and rule per day).
- Linux: an older agent service ran with a private `/tmp` and could not see files there. Upgrade to the current package.

## What to do
Open the computer's health page and read the status of **Malware signatures (YARA)**: it says which of the above applies. Run the test
again with a file in a user folder such as `/root` or `C:\Users\Public`. If the status is healthy and the alert still does not appear,
collect the diagnostic bundle ([KBA-E011](./kba-e011.md)) and contact support.
