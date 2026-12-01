---
title: "KBA-E001: The computer does not appear after installation"
sidebar_position: 1
description: Check, in order, the token, the address, the certificate bundle and the clock.
---

# The computer does not appear after installation

## Symptom
The agent is installed but the computer is not listed under **Devices** after several minutes.

## Cause and fix
Check these in order on the computer.

1. **Token.** An enrolment token is used once and expires. Create a new one in **Enrolment**. On Linux the token file is removed after a successful enrolment, so a missing file with a computer that never appeared means the enrolment failed: look at the log (step 4).
2. **Address.** `NEXWALL_URL` in `agent.conf` must be the Controller address, with `https://` and the right port (8443 for a Controller you run, 9443 for a hosted one). Hosted Controllers also need `NEXWALL_SERVER_NAME`.
3. **Certificate bundle.** `ca.pem` and `policy.pub` must come from the same Controller. A different CA makes the connection fail.
4. **Log.** Linux: `journalctl -u nexwall-agent -n 50`. Windows: Event Viewer, source `NexwallAgent`. A line with `enrolment failed` and a reason names the cause.
5. **Clock.** A clock that is wrong by more than a few minutes makes certificates look invalid. Fix the time and restart the agent.
6. **Network.** The computer must reach the Controller on the port above; a proxy or firewall that inspects TLS breaks the connection.
