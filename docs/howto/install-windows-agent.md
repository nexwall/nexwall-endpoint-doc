---
title: Install the agent on Windows
sidebar_position: 2
description: Run the installer from an administrator PowerShell.
---

# Install the agent on Windows

1. Create an enrolment token in **Enrolment** and save it in a text file on the computer.
2. Copy the installer and the bundle files (`ca.pem`, `policy.pub`) to the computer.
3. In an administrator PowerShell:
   ```
   msiexec /i nexwall-endpoint-<version>-x64.msi /qn NEXWALL_URL=https://<server>:8443 NEXWALL_CA_FILE=C:\path\ca.pem ^
     NEXWALL_POLICY_KEY_FILE=C:\path\policy.pub NEXWALL_POLICY_KEY_ID=<id> NEXWALL_ENROL_TOKEN_FILE=C:\path\token.txt
   ```
4. The service `NexwallAgent` starts and enrols. Check `Get-Service NexwallAgent`.
5. The computer appears in **Devices**. The installer is not code-signed yet (KBA-E003).
