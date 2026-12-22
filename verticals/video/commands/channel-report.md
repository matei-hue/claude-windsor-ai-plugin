---
name: channel-report
description: "YouTube channel report: views, watch time, subscribers gained and lost, and the top videos of the last 30 days"
---

# /channel-report

1. Call `list_connected_accounts`. If no `youtube` account is connected, hand off to /video-get-started. If several channels are connected and the user named none, report on each.
2. Call `get_channel_performance` (source `youtube`) for the range the user gave, or the last 30 days. If its summary says rows were cut, read a shorter range or one channel per call before adding up totals.
3. Call `get_top_videos` with `source: "youtube"`, `metric: "views"` and `limit: 10` for the same range.
4. Show totals per channel: views, minutes watched, likes, comments, shares, subscribers gained, lost and net. Compute the average view duration from minutes watched and views, not by averaging the daily values.
5. Show the top videos as a table: title, views, minutes watched, engagement. Point out the best day and any day that is far below the average.
6. Offer one follow-up: traffic sources (/video-insights) or a comparison with channels the user follows (`/competitor-channels`).
