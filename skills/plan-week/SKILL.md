---
name: plan-week
description: Plan a week (or any period) of social media posts in Pubkite. Use when the user asks for a content plan, content calendar, posting schedule or several posts at once.
---

# Plan a week of posts with Pubkite

1. **Look at what exists.** Call `list_channels`, then `list_posts` with `status: ["scheduled", "queued", "needs_approval"]` for the period, so the plan fills gaps instead of doubling up. Call `list_ideas` for saved ideas and `get_best_times` for when posts do well.
2. **Draft the plan.** Propose one row per post: day and time (workspace time zone), channel, topic, and the caption. Spread posts across the week, use the best times, and draw on the ideas board. Keep each caption within the network's style; `ai_repurpose` can adapt one caption per network and `ai_hashtags` can suggest hashtags (each uses one Pubkite AI credit).
3. **Review with the user.** Show the plan as a table. Let them change, drop or add posts. Don't schedule anything yet.
4. **Save or schedule, as the user chooses:**
   - "Save as drafts": call `create_draft` for each post.
   - "Schedule it": call `schedule_post` with `when: "at"` and the agreed time for each post. Ideas used in a post can be linked with `idea_id`.
5. **Report** every post with its outcome line from Pubkite (scheduled, queued or sent for approval), and anything that failed with the reason.
