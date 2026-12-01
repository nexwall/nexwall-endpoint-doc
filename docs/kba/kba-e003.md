---
title: "KBA-E003: Windows SmartScreen warns about the installer"
sidebar_position: 3
description: The release candidate installers are not code-signed yet.
---

# Windows SmartScreen warns about the installer

## Symptom
Running `nexwall-endpoint-<version>-x64.msi` shows "Windows protected your PC" or "Unknown publisher".

## Cause
The Windows binaries of the release candidate are not signed with a code-signing certificate. This is a known limit and is planned before general availability.

## What to do
In a lab, choose **More info** and **Run anyway**, or install silently with `msiexec /i ... /qn` from an administrator PowerShell. Do not install the candidate on production computers. Verify the installer's SHA-256 against the value published with the release before you run it.
