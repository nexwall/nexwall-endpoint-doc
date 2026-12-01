---
title: "KBA-E014: A blocked website still opens"
sidebar_position: 14
description: Web blocking is a DNS filter; some traffic does not use it.
---

# A blocked website still opens

## Symptom
A domain or category in enforce mode still opens in a browser.

## Cause
- The browser uses encrypted DNS (DoH/DoT) or a proxy, so the computer's DNS filter is not asked.
- The page is already open or the name is cached; wait for the cache or restart the browser.
- The computer's status shows the filter did not start or the category lookup did not answer (the name is then allowed on purpose).
- The setting is still in **monitor**.

## What to do
Check the status on the device health page, turn off encrypted DNS in browsers, and keep the setting in enforce.
