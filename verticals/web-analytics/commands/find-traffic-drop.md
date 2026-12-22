---
name: find-traffic-drop
description: Find the channel, source or landing page behind a drop in sessions or organic clicks
---

# /find-traffic-drop

1. Pick complete days first. Search Console data lags about 2 to 3 days, so treat today and yesterday as incomplete and find the latest date that has Search Console data. End the current window on that date, make the earlier window the same length and on the same weekdays, and use the same dates in GA4. Say the dates you used. Without Search Console, end on yesterday in GA4.
2. Compare the last 7 complete days with the 7 days before (or the periods the user gives) in GA4: sessions by channel group, then by session source and medium for the channels that fell, then by landing page.
3. If organic search fell, compare Search Console clicks and impressions for the same periods by page and by query, and say whether impressions fell (visibility) or CTR fell (snippet or position).
4. Name the step that explains most of the drop, with the numbers, and list the five pages that lost the most.
5. Mention checks outside the data when they fit: tracking changes, site releases, Search Console lag of about 2 to 3 days.

This command is read-only.
