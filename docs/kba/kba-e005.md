---
title: "KBA-E005: The Vulnerabilities page is empty"
sidebar_position: 5
description: Software scanning is off, the feed has not arrived or the platform is not covered.
---

# The Vulnerabilities page is empty

## Symptom
**Vulnerabilities** shows no findings, or a banner says scanning is off.

## Check
1. The banner "Software scanning is off": choose **Turn on software scanning**. Wait a few minutes.
2. The computer has the advisory key. Linux: `NEXWALL_ADVISORY_KEY` in `/etc/nexwall/agent.conf`. Windows: the installer property `NEXWALL_ADVISORY_KEY_FILE`. Without it the agent cannot trust a feed and reports nothing.
3. The feed has reached the computer: `/var/lib/nexwall-agent/advisories/feed.json` exists on Linux. If the update key is configured the feed arrives by itself; otherwise copy the signed feed there.
4. The platform is covered. Advisories exist for Debian 12 and 13 and Ubuntu 20.04, 22.04, 24.04 and 25.10 packages. Windows, macOS, RPM-based and Alpine computers are inventoried but have no advisories yet, so they show nothing. That means "not covered", not "not vulnerable".
5. The log: `journalctl -u nexwall-agent | grep -i advisory` names a refused feed (see KBA-E006).
