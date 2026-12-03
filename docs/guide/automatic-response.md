---
title: Automatic response and the Response Desk
sidebar_position: 8
description: Let the Controller isolate a computer by itself within limits you set, start in dry run, and know what is sent and e-mailed.
---

# Automatic response and the Response Desk

Nexwall Endpoint detects and contains. **Automatic response** lets the Controller isolate a computer by itself when
several different detections fire on it. It is off by default.

## Automatic response

Open **Response**, section **Automatic response**.

| Setting | Meaning |
|---|---|
| **Mode** | **Off** does nothing. **Dry run** records what would have happened and changes nothing. **Enforce** isolates. |
| **Minimum severity (4 to 6)** | Only detections at or above this severity count. |
| **Different detections needed** within **Within (minutes)** | Corroboration: one noisy rule is not enough. |
| **Isolate for (minutes)** | Every isolation ends by itself after this time. |
| **Most isolations per hour**, **Most per computer per day** | Rate limits. A decision above a limit is recorded as held by a limit. |
| **Only these rule ids** | Empty means any detection. |
| **Never isolate these computers** | Device ids that are always excluded. |

Start with **Dry run** for a few days and read the decision list below the settings: each row shows the computer, the
decision (isolated, would isolate, held by a limit, excluded) and the reason. Switch to **Enforce** when the decisions
are what you would have chosen yourself.

Vulnerable software findings, health alerts and the records Nexwall makes about its own response steps never count as
detections. Isolation keeps the connection to the Controller, so you can release the computer from the console.

## Response Desk (optional assistant)

The Response Desk is an assistant service operated by Nexwall. In **Response**, choose how it works:

- **Off**: nothing is sent.
- **Recommend**: the assistant proposes an isolation or a release and a person approves it in the console.
- **Act**: requests inside your limits are approved by themselves.

When it is on, the Controller sends the detections of each computer (rule, severity, title, techniques and recent
response actions). It never sends files, commands, users or events, and never vulnerability findings. The assistant can
ask only for an isolation with a time limit or for a release; your limits still apply and every request is in the
**Audit**. Switch it off at any time.

## E-mail about every step

Alerts and every step of a response action (requested, approved, rejected, cancelled, succeeded, failed) are sent to your
notification routes (**Settings**, **Notification routes**). The message names the action, the state and who requested it.
The reason and the result stay in the console.

The operator of the Controller sets the mail relay (see [Mail relay](install.md#mail-relay-operator)).
