---
name: schedule-post
description: Write and schedule a social media post with Pubkite. Use when the user wants to post, publish or schedule something to Instagram, LinkedIn, Facebook, X, Threads, TikTok, Pinterest or Google Business Profile through Pubkite. YouTube is not available through AI apps.
---

# Schedule a post with Pubkite

Scheduling publishes to the user's real social accounts. Never schedule without the user's clear go-ahead on the exact text, channels and time.

1. **Find the channels.** Call `list_channels` (and `list_workspaces` first if the connection has more than one workspace). Match the networks the user named. If a channel's status isn't `active`, tell the user it needs reconnecting in Pubkite.
2. **Write the caption.** Use the user's text as given. If they asked for help, call `ai_write_caption` with a short brief (or write it yourself if they'd rather not use AI credits). For several networks, `ai_repurpose` adapts one caption per network.
3. **Pick the time.**
   - "Next slot" or no time given: use `when: "queue"` (the channel's next free posting slot).
   - A specific time: use `when: "at"` with ISO 8601. A time without an offset, like `2026-12-09T10:00`, is read in the workspace's time zone.
   - If the user wants the best time, call `get_best_times` and suggest one.
   - "Now": use `when: "now"` with `confirm: true`, only after the user confirms.
4. **Confirm.** Show the user the final text for each channel, the channels, and the time with its time zone. Wait for a yes.
5. **Schedule.** Call `schedule_post` with `channel_ids`, `caption`, per-channel `captions` if they differ, and the timing.
6. **Report** exactly what the reply says, per channel: scheduled with time, added to the queue, or sent for approval (some workspaces require review for editors).

If the user isn't sure yet, save it with `create_draft` instead and say it isn't scheduled.
