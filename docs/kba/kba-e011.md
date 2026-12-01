---
title: "KBA-E011: Collect a diagnostic bundle for support"
sidebar_position: 11
description: One command on the computer and one on the server; no keys or tokens are included.
---

# Collect a diagnostic bundle for support

## Computer
Linux: `nx-agent diag` writes `nexwall-diag-<time>.tar.gz`. Windows: the service logs to the Event Log, source `NexwallAgent`; export the last hour.

## Server
`nexwall-ctl diag` on a Controller you run. On a hosted Controller the partner or support can read the service logs.

Send the bundle with the time of the problem, what you did and what you expected.
