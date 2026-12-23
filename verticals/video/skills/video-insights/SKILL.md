---
name: video-insights
description: Report on YouTube channels through Windsor.ai - daily views, watch time, average view duration, likes, comments, shares and subscribers gained and lost; top videos by views, watch time or engagement; audience by age and gender, country, device and subscribed status; traffic sources and the search terms behind them; the retention curve of one video; and a comparison of public channels the user follows, such as competitors. Use for "how is my YouTube channel doing", "which videos performed best", "where do my views come from", "where do viewers drop off" or "how do I compare with these channels". Read-only.
---

# YouTube and video insights

Read YouTube data through the Windsor.ai video server and turn it into a clear report. This server only reads: it cannot upload, edit, comment on or delete anything.

## The tools on this server
- `get_channel_performance` (source `youtube`): one row per channel and day with views, minutes watched, average view duration in seconds, likes, comments, shares, subscribers gained and lost.
- `get_top_videos` (source `youtube`): the channel's videos ranked by `metric` = `views`, `watch_time` or `engagement` (likes + comments + shares) earned in the range, with `limit` (1 to 50, default 10). It ranks; it does not filter by publication date, and without `account_id` it ranks the videos of all channels together.
- `get_video_audience` (source `youtube`): one `breakdown` per call: `age_gender` (viewer percentages), `country`, `device` or `subscribed_status` (views and minutes watched).
- `get_video_traffic_sources` (source `youtube`): views by traffic source (search, suggested videos, external and so on) for the channel, or for one video with `video_id`; without `video_id`, also the top details per source, such as YouTube search terms (at most 25 per source).
- `get_video_retention` (no `source` argument): the audience retention curve of one video (`video_id`) of the user's own channel. An empty result means YouTube has no retention report for it (too few views yet, or not the user's video); say that, never report it as zero.
- `compare_youtube_channels` (no `source` argument): `channels`, a required list of 1 to 10 followed channels (`youtube_public` account ids, @handles or UC... channel ids), and `videos_per_channel` (1 to 50, default 10): subscribers, videos, views and each channel's newest videos published in the range. Channels that are not followed or cannot be read are named in the summary; report them as missing, not as part of a complete answer.
- `list_connected_accounts` and `get_connect_url`: what is connected, and the link to connect more (see /video-get-started).

## Resolve scope and time
- Call `list_connected_accounts` first. For the `youtube` tools, pass `account_id` from it to read one channel; omit it to read every connected channel. `compare_youtube_channels` takes `channels` instead.
- `get_channel_performance` returns at most 1,000 rows. If its summary says only the first 1,000 rows are shown, read consecutive shorter ranges (or one channel per call) that together cover the whole range before adding up totals.
- Use the date range the user gave. If none, the tools default to the last 30 days; say so. The range does not include today.

## Accuracy guardrails
- Views, watch time and engagement are earned inside the date range, not lifetime totals. Say so when a video is older than the range.
- Average view duration and viewer percentage must not be summed across rows. Compute totals from views and minutes watched.
- Subscriber change = gained minus lost over the range; it is not the channel's subscriber total.
- Public channel counts from `compare_youtube_channels` (subscribers, total videos and total views) are current totals, not history and not values for the range; only its list of videos is limited to the range. They come from public data, so they cannot be compared with the user's own watch time.
- YouTube Analytics data for the last two or three days can still change. Mention it when the answer depends on them.
- If "best" or "top" lacks a metric, ask whether views, watch time or engagement should define it.

## Answer with evidence
Lead with the requested result, then the channel, the date range and the numbers behind it. Keep raw JSON out of the answer unless the user asks for it.

## Out of scope
- Instagram, TikTok and Facebook reports, publishing or replying to comments: point the user to the Windsor.ai for Social Media plugin.
- YouTube ads: point the user to the Windsor.ai for Paid Media plugin or the main Windsor.ai plugin.
