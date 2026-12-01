---
title: "KBA-E004: A web category rule does not block anything on a Linux computer"
sidebar_position: 4
description: Category blocking needs a DNS source, which Linux does not have in this release.
---

# A web category rule does not block anything on a Linux computer

## Symptom
A policy with web categories in monitor or enforce mode shows no findings and blocks nothing on a Linux computer, while it works on Windows.

## Cause
Category rules look the domain up when the computer asks for it, so they need the computer's DNS queries. In this release only the Windows sensor reports DNS queries. A Linux computer states this in its protection status ("categories are not enforced: this platform has no sensor that reports DNS queries"). Rules with specific domains are still resolved and blocked at the address level.

## What to do
Use specific domains on Linux computers, or use Windows computers for category blocking. A DNS source for Linux is planned.
