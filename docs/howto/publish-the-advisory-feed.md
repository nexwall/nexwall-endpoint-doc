---
title: Publish the vulnerability feed (operator)
sidebar_position: 10
description: Build, sign and publish the feed on the update channel.
---

# Publish the vulnerability feed (operator)

For the people who run the platform.

1. Make a signing key once: `nx-advisory keygen -out keys/` and keep `advisory.key` off the computers; give the computers `advisory.pub`.
2. Run the service: `nx-advisory-feed -serve :8480 -every 6h -out /data -key keys/advisory.key`. It rebuilds every six hours, serves the public website and writes `/data/feed.signed.json`.
3. Publish the signed feed on the update channel: `nx-controller -operator-db -update-op publish -update-component nx-advisories -update-os any -update-arch any -update-version 0.0.<sequence> -update-file feed.signed.json -update-stage canary`, then `promote` to `general`.
4. Computers with the update key and the advisory key receive it by themselves and re-scan at once.

The Kubernetes manifest `nx-advisories.yaml` runs step 2 as a service with the public website behind an ingress.
