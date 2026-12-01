---
title: "KBA-E012: The agent runs out of memory on a small virtual machine"
sidebar_position: 12
description: The agent itself uses about 40 MB; the sensors use the rest.
---

# The agent runs out of memory on a small virtual machine

## Symptom
A virtual machine with about 1 GB of memory becomes slow after the agent and its sensors start.

## Cause
The agent is small, but Falco and osquery each use memory, and the advisory feed is loaded for matching. On a 1 GB computer there is little left for the system.

## Fix
Give the computer 2 GB, or run only one sensor (`NEXWALL_SENSORS=osquery`). Check with `ps -o rss,cmd -C nx-agent`.
