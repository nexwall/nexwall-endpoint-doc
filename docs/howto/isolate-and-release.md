---
title: Isolate a computer and release it
sidebar_position: 8
description: Two administrators, one decision each.
---

# Isolate a computer and release it

Before you start: the computer's agent must have the response channel on (see
[Install](../guide/install.md#response-channel-isolate-collect-end-a-process)). Builds up to 0.1.0-rc1.23 have it off until
you turn it on.

1. Open the computer under **Devices** and choose **Isolate**. Give a reason.
2. If **Require a second approver** is on, a second administrator opens **Response** and approves.
3. The computer keeps only its link to the Controller.
4. When it is clean, request **Release** and approve it. The audit trail records every step.
