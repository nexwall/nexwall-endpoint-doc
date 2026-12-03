---
title: Try automatic response in dry run
sidebar_position: 8
description: See what automatic response would isolate before it changes anything.
---

# Try automatic response in dry run

1. Open **Response** and find **Automatic response**.
2. Set **Mode** to **Dry run (record only)**. Keep **Minimum severity** at 4 or higher and **Different detections needed** at 2 or more.
3. Choose **Save**. Nothing changes on any computer.
4. After a few days read the decision list: **Would isolate**, **Held by a limit** and **Excluded** rows show what Enforce would do and why.
5. Add computers that must never be isolated (servers, for example) to **Never isolate these computers**.
6. When the decisions are right, set **Mode** to **Enforce**. Every isolation ends by itself after **Isolate for (minutes)**, and you can release a computer earlier from **Response**.
