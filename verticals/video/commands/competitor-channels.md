---
name: competitor-channels
description: "Compare public YouTube channels you follow in Windsor.ai, such as competitors: subscribers, total views and the videos they published recently"
---

# /competitor-channels

1. Call `list_connected_accounts` and list the `youtube_public` channels the user follows. If none, or the user names a channel that is not followed, give the link from `get_connect_url` with source `youtube_public` and stop until they confirm.
2. Call `compare_youtube_channels` with the channels the user named (or the followed ones, up to 10 channels per call), `videos_per_channel` 5 and the range they gave (default: the last 30 days).
3. Show a table per channel: subscribers, total videos, total views, videos published in the range. Below it, each channel's newest videos with views, likes, comments and length.
4. Say that these are current public totals, not history. If the user's own channel is connected, add its videos published in the same range from `get_top_videos` for comparison, and say that its numbers are earned views from YouTube Analytics.
5. Name any channel the tool could not read, as its summary reports.
