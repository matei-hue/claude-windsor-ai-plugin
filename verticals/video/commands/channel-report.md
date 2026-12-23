---
name: channel-report
description: "YouTube channel report: views, watch time, subscribers gained and lost, and the top videos of the last 30 days"
---

# /channel-report

1. Call `list_connected_accounts`. If no `youtube` account is connected, hand off to /video-get-started. If the user named a channel, use its `youtube` `account_id` from that list on every call below. If several channels are connected and the user named none, report on each.
2. Call `get_channel_performance` (source `youtube`, with the `account_id` of a named channel) for the range the user gave, or the last 30 days. It returns at most 1,000 rows: if its summary says only the first 1,000 rows are shown, read consecutive shorter ranges (and one channel per call if needed) that together cover the whole original range, and add up totals only when every row is in.
3. Call `get_top_videos` with `source: "youtube"`, `metric: "views"`, `limit: 10` and the same range once per channel, each with its `account_id`: one call without `account_id` ranks the videos of all channels together.
4. Show totals per channel: views, minutes watched, likes, comments, shares, subscribers gained, lost and net. Compute the average view duration from minutes watched and views, not by averaging the daily values.
5. Show the top videos as a table: title, views, minutes watched, engagement. Point out the best day and any day that is far below the average, but leave the last two or three days out of that comparison, or mark them as provisional: YouTube Analytics can still add views to them.
6. Offer one follow-up: traffic sources (/video-insights) or a comparison with channels the user follows (`/competitor-channels`).
