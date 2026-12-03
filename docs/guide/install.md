---
title: Install the Controller and the agents
sidebar_position: 2
description: Install order, enrolment tokens, the Linux package and the Windows installer, and how to check that a computer is reporting.
---

# Install the Controller and the agents

## Before you start

- One server for the Controller. Debian 12 with systemd is the tested system. Partners can instead use the Controller that
  Nexwall hosts for them; the console and everything below work the same.
- One Linux computer and/or one Windows 10 x64 computer for the first test. A virtual machine is fine. **Do not use a production
  computer.**
- The computers must reach the Controller on TCP 8443 (the Controller address in the agent settings; hosted Controllers use 9443).
  Administrators reach the console in a browser.

## 1. Controller

Follow `INSTALL-SERVER.md` for one server (about five minutes), or the Kubernetes chart for a hosted Controller. Keep the backup
password the installer creates. Open the console address and sign in (hosted Controllers: from the Partner Portal).

## 1a. Download the installers

Open **Installers** in the console (Devices and Enrolment group). The page lists the Linux packages (`.deb`, `.rpm`) of this
release with their SHA-256. Download the one for your system and compare the checksum before installing. If the Windows
installer is not listed, your Controller does not carry it yet: ask your partner or Nexwall support.

![Installers page](./img/en-downloads.png)

## 2. Enrolment token

In the console open **Enrolment** and create a token. It is single use and expires. Make one token per computer. The page shows the
exact commands for Linux and Windows with your Controller address already filled in.

![Enrolment page](./img/en-enrol.png)

## 3. Linux agent

1. Install the `nexwall-agent` package (DEB or RPM).
2. Copy the agent bundle (`ca.pem`, `policy.pub`, `update.pub`) to `/etc/nexwall/`.
3. In `/etc/nexwall/agent.conf` set `NEXWALL_URL` and the key paths. To receive the vulnerability feed automatically also set
   `NEXWALL_ADVISORY_KEY` (see [Vulnerable software](vulnerabilities.md)).
4. Put the token in `/etc/nexwall/enrol-token` (mode 0600) and run `systemctl restart nexwall-agent`.

## 4. Windows agent

In an administrator PowerShell, with the bundle files on the computer:

```
msiexec /i nexwall-endpoint-<version>-x64.msi /qn NEXWALL_URL=https://<server>:8443 NEXWALL_CA_FILE=C:\path\ca.pem ^
  NEXWALL_POLICY_KEY_FILE=C:\path\policy.pub NEXWALL_POLICY_KEY_ID=<id> NEXWALL_ENROL_TOKEN_FILE=C:\path\token.txt
```

The service `NexwallAgent` starts, enrols and starts the Windows sensor. Windows Defender stays the antivirus; Nexwall never
registers itself as one. The installer is not code-signed yet, so SmartScreen may warn.

## Response channel (isolate, collect, end a process)

Response actions only reach a computer whose agent has the response channel on. Every order is signed and the agent checks it
with the policy key, so the channel needs `NEXWALL_POLICY_KEY`.

- **Agent builds up to 0.1.0-rc1.23:** the channel is **off** until you turn it on with `NEXWALL_RESPONSE=on`.
- **Later builds:** a **new** installation has it on once the policy key is configured. An upgrade keeps what the computer
  had. To keep it off, set `NEXWALL_RESPONSE=off` (Windows: `msiexec ... NEXWALL_RESPONSE=off`; Linux: set
  `NEXWALL_RESPONSE=off` in the environment of the first installation or in `agent.conf`).

To change it on an installed computer, edit the agent configuration (Linux `/etc/nexwall/agent.conf`, Windows
`C:\ProgramData\Nexwall\agent.conf`), set `NEXWALL_RESPONSE=on` or `off`, and restart the agent (`systemctl restart
nexwall-agent`, or `Restart-Service NexwallAgent`).

## 5. Check

Within a minute the computer appears under **Devices** with its operating system, agent version and the health of each sensor.

![Devices](./img/en-devices.png)

If it does not, see the knowledge base article *The computer does not appear after installation*.

## Mail relay (operator)

Alert and response e-mail is sent by the Controller's alerter. Without a relay the e-mail routes queue and wait. Set it in the Helm values:

```
mail:
  host: smtp.example.net      # relay address
  port: 587                   # 587 STARTTLS, 465 with implicitTLS, 25 with plaintextPrivate
  from: endpoint@example.net  # sender address
  plaintextPrivate: false     # true only for a relay on a private address (for example a VPN) with no TLS and no login
  implicitTLS: false
```

Apply it with `helm upgrade --reuse-values --set mail.host=... --set mail.from=...`. Then add an e-mail route in the console and check **Recent deliveries**.
