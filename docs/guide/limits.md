---
title: Limits of this release
sidebar_position: 8
description: What the release candidate does not do yet, and what has and has not been tested.
---

# Limits of this release

| In this candidate | Not in it (later releases) |
|---|---|
| Linux agent (DEB, RPM) and Windows agent (MSI, service) | macOS; Windows 11 and Server are not tested |
| Controller on one server and on the hosted lab cluster, console, administration API | High availability |
| Telemetry: Linux osquery and Falco; Windows Fibratus | Network sensors, antivirus engine |
| Alerts with e-mail and webhook; response with approval | Isolation through the Nexwall firewall |
| Seven protection settings (see [Policies](policies.md)); blocking of programs and web names in enforce mode (see [Enforce blocking](enforcement.md)) | Blocking by file content (a renamed copy of a blocked program starts); encrypted DNS (DoH/DoT) is not filtered |
| Software inventory and vulnerability advisories for Debian and Ubuntu packages | Advisories for Windows, macOS, RPM-based and Alpine software |
| Signed updates with rollback | Signed Windows binaries |

Also:

- Web protection by name is a DNS filter: a browser that uses its own encrypted DNS (DoH/DoT) is not filtered, and a program that connects to a fixed address without a lookup is not filtered. On Linux the address-level rules add some protection and can block other sites on the same address.
- Application blocking is by program name, not by file content. Windows needs the agent's `nx-blocked.exe` next to it. Linux needs root and a kernel with fanotify permission events; if the kernel lacks them the state says so.
- There is no kernel component; a local administrator can stop the agent (tamper protection reports and restores settings).
- Directory users and groups were tested automatically, not against a production directory.
- Console languages: English, Spanish, Portuguese and Italian.

## Support matrix

| Component | Tested | Expected to work, not tested |
|---|---|---|
| Controller | Debian 12 (one server), k3s | Ubuntu 22.04 and 24.04 |
| Linux agent | Debian 12 | Debian 13, Ubuntu 22.04 and 24.04, Rocky and Alma 9 |
| Windows agent | Windows 10 Pro x64 | Windows 11 |
