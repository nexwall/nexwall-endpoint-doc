---
title: "KBA-E006: The agent refuses the advisory feed"
sidebar_position: 6
description: A feed is refused whole if its signature, age, expiry or content fails a check.
---

# The agent refuses the advisory feed

## Symptom
The log says the advisory feed was refused, or the vulnerability module is not compliant.

## Causes
| Message | Meaning | Fix |
|---|---|---|
| signature does not verify | The feed was not signed by the key the agent trusts. | Give the agent the right public key (`NEXWALL_ADVISORY_KEY`) or re-sign the feed. During a key rotation list both key ids. |
| feed is older than the one already in use | The sequence number is lower than the one used before. | Publish a feed with a higher sequence. Sequences grow with every build. |
| feed has expired | The feed is older than its validity (21 days). | Rebuild and publish. A stopped build job is the usual reason. |
| invalid feed | An entry is malformed. | Rebuild; the builder validates before it signs. |

While a feed is refused the previous one stays in use, and no finding is closed.
