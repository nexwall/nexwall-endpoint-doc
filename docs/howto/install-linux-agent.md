---
title: Install the agent on Linux
sidebar_position: 1
description: Install the package, the bundle and the token, and see the computer in the console.
---

# Install the agent on Linux

1. In the console open **Enrolment** and create a token for this computer.
2. Install the package: `apt install ./nexwall-agent_<version>_amd64.deb` (Debian, Ubuntu) or `dnf install ./nexwall-agent-<version>.x86_64.rpm`.
3. Copy `ca.pem`, `policy.pub` and `update.pub` to `/etc/nexwall/`.
4. Edit `/etc/nexwall/agent.conf`:
   ```
   NEXWALL_URL=https://controller.example:8443
   NEXWALL_POLICY_KEY=/etc/nexwall/policy.pub
   NEXWALL_UPDATE_KEY=/etc/nexwall/update.pub
   ```
5. Save the token: `install -m 0600 /dev/stdin /etc/nexwall/enrol-token <<< "<token>"`.
6. Start it: `systemctl restart nexwall-agent`.
7. Open **Devices**: the computer appears within a minute. If not, see KBA-E001.
