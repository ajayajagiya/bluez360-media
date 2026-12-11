---
id: stitching-queue
title: The stitching queue
section: Stitching
summary: Waiting, in progress, done and failed, and what to do about a failure
app_version: 2.8.6
video: oItXT708dpw | 28 | Stitch a 360° on your phone
---

# The stitching queue

Tap **Queue** in the bar at the bottom of the screen. Tapping **View** after a capture, **View queue**, **Stitch Now**, or a stitching notification takes you there too. The Queue tab is always there, even with stitching set to **Capture only**.

There are three tabs, **Active**, **Completed** and **History**; tap or swipe between them. One 360 stitches at a time, because stitching needs a lot of the phone's memory.

Cards in **Active** show:

- **Stitching** — the picture shows each step of the stitch as it happens, with the percentage in its corner and the current step under it, like "3/10 · Finding where the photos overlap". **Choosing where to join the photos** is the slowest step; the percentage can sit still for minutes. When it's done, the card moves to **Completed**.
- **Waiting its turn** — queued behind another stitch.
- **Paused — waiting for you** — the queue is paused.
- **Failed** — the reason in red, with **Retry** and **Remove**.

**Cancel** stops a stitch or takes it out of the queue. **Pause the queue** lets the running stitch finish, then starts nothing new until you tap **Start stitching**.

Publishing a tour to Google Maps pauses the queue, because both need the whole phone (see [Publish to Google Maps](tour-publish.md)). While it publishes, **Start stitching** says **Publishing to Google Maps now · start stitching when it's done**. After it, if any 360°s are waiting, the queue stays paused until you tap **Start stitching**; with none waiting, it carries on as before.

In **Completed**, tap **Preview**, **Restitch** (costs 1 token) or **Remove**. Restitching is worth it after an app update, which can bring stitching fixes and improvements.

**History** lists every stitch you started and how it ended. It's kept on this phone only; **Clear all** empties it.

**If a stitch fails:**

- **The shots could not be lined up** — capture again, keeping the phone level and pausing on each dot.
- **The phone ran out of memory** — close other apps and tap **Retry**. If it was 4K, try HD.
- **Stitching was interrupted** — tap **Retry**.
- **Some of the captured photos are missing** — capture this 360 again.
- Anything else — tap **Retry**, or capture again.

A failed stitch uses no token.

See also: [Stitching on your phone](stitching.md), [HD or 4K](stitch-quality.md)
