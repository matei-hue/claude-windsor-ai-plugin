---
name: competitor-channels
description: "Compare public YouTube channels you follow in Windsor.ai, such as competitors: subscribers, total views and the videos they published recently"
---

# /competitor-channels

1. Call `list_connected_accounts` and list the `youtube_public` channels the user follows. If none, or the user names a channel that is not followed, give the link from `get_connect_url` with source `youtube_public`, with any `notes` it returns (for example which Windsor.ai or Google account to sign in with), and stop until they confirm.
2. Call `compare_youtube_channels` with the channels the user named (or the followed ones, up to 10 channels per call), `videos_per_channel` 50 (the maximum) and the range they gave (default: the last 30 days). The videos come newest first; if a channel returns 50, it may have published more in the range, so say the count is at least 50.
3. Show a table per channel: subscribers, total videos and total views (current public totals, not values for the range), and the number of videos published in the range. Below it, each channel's newest videos with views, likes, comments and length.
4. Say that these are current public totals, not history. If the user's own channel is connected, call `get_top_videos` with `source: "youtube"`, its `account_id`, `limit: 50` and the same range, keep only the videos whose `published_at` falls inside the range, and say that their numbers are earned views from YouTube Analytics. `get_top_videos` ranks by views earned in the range, so an older video can rank and a new upload with few views can fall outside the 50: say the list may be incomplete when 50 videos come back.
5. Name every channel the summary reports as not followed or skipped, with the reason, and say the comparison leaves it out.
