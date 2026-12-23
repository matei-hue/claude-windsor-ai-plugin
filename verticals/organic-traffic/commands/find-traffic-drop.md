---
name: find-traffic-drop
description: Find the pages, queries or channel behind a drop in organic clicks or sessions
---

# /find-traffic-drop

1. Unless the user gives periods, set explicit dates: read Search Console clicks by `date` for the last 10 days, and end the current 7-day window at the last day with data or 3 days before today, whichever is earlier, because Search Console's newest 2 to 3 days are often incomplete. The previous window is the 7 days before it. Read both windows with explicit `date_from` and `date_to`, and use the same two windows for every read below, GA4 included.
2. Compare the two windows in Search Console: clicks and impressions by page, then by query for the pages that lost most. Say whether impressions fell (visibility) or CTR fell (snippet or position).
3. If GA4 is connected, compare sessions by `session_default_channel_group`, then by landing page for Organic Search, to confirm the drop is organic and not tracking or another channel.
4. Name the step that explains most of the drop, with the numbers, and list the five pages that lost the most.
5. For up to five of those pages, offer to run Search Console `inspect_url` to check they are still indexed with the expected canonical.
6. Mention checks outside the data when they fit: site releases, redirects, Google updates.

This command is read-only.
