---
name: weekly-performance-report
description: Report how the user's published videos performed over a period, by default the last 7 days, with views, engagement and followers against the previous period, the best and weakest posts, and what the data suggests trying next. Use when the user asks how their videos or posts are doing, wants a weekly or monthly recap or performance report, or asks which post worked best.
---

# Performance report

The user wants a short, honest read of how their published videos are doing: the numbers, how they compare with the previous period, which posts led and which lagged, and what the data suggests next. This skill only reads. It never creates, exports or publishes anything.

## What the tools hold

- `get_publishing_stats`: totals across all connected accounts for a date range (default the last 7 days). Views, engagement and followers, current against the previous period, plus a daily series for one metric. It can filter by `platform` (youtube, tiktok, instagram, twitter, facebook, linkedin).
- `get_profile_stats`: the same for one profile (brand), by `profileId`.
- `list_published_projects`: the posts, with per-post analytics, sortable by `views`, `engagement` or `publishedAt`, for a date range and a platform.
- `get_publication`: one publication in full, by the `id` from `list_published_projects` (not a project id).

## What a good report does

- States the period and compares it with the one before, using the figures the tools return, per platform when more than one is connected.
- Names the best posts, and the weakest when the user wants a diagnosis, with their links and numbers.
- Keeps what the data shows apart from what you suspect. Label any idea for the next post as a suggestion, and do not invent causes the numbers cannot show.
- Says plainly when there is nothing to report (no connected accounts, no posts in the period) and what would change that, instead of filling the gap.
