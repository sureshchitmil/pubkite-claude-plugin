---
name: performance-report
description: Report on social media performance from Pubkite analytics. Use when the user asks how their posts, channels or campaigns are doing, what worked best, or what to post next.
---

# Social media performance report with Pubkite

1. **Get the numbers.** Call `get_analytics` with the period the user asked for (`days`, default 28) and `channel_id` if they named one channel. It compares with the same length of time before.
2. **Write a short report:**
   - Headline: posts published, impressions, engagement rate and link clicks, each with the change from the previous period.
   - By channel: which channel grew or slipped, and by how much.
   - Top posts: the best two or three, with what they have in common (topic, format, time).
   - Best times to post, from the same result.
3. **Recommend** two or three concrete next steps based only on these numbers, for example more posts like the top one, or moving posts to the best times.
4. Offer to turn a recommendation into drafts or a plan (see the plan-week skill). Don't schedule anything without the user's go-ahead.

Never invent numbers: if there's too little data, say so.
