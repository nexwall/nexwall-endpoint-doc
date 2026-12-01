---
title: "KBA-E008: Alert e-mails are not arriving"
sidebar_position: 8
description: The route, the mail relay and the delivery list tell you where it stops.
---

# Alert e-mails are not arriving

## Check
1. **Settings**, **Notification routes**: the route exists, the address is right and the lowest severity is not higher than the alert you expect.
2. **Settings**, **Recent deliveries**: a failed delivery shows the last error. `connection refused` or `authentication failed` means the mail relay is not configured or not reachable.
3. The mail relay is chosen by the operator of the Controller, not by the organisation. On a Controller you run, set the relay in the alerting service; on a hosted Controller ask the partner or Nexwall support.
4. Look in the recipient's spam folder; the messages come from the address the operator configured.
5. A webhook that fails shows the HTTP status in the same list.
