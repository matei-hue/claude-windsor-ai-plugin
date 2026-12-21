---
name: find-traffic-drop
description: Find the pages, queries or channel behind a drop in organic clicks or sessions
---

# /find-traffic-drop

1. Compare the last 7 days with the 7 days before (or the periods the user gives) in Search Console: clicks and impressions by page, then by query for the pages that lost most. Say whether impressions fell (visibility) or CTR fell (snippet or position).
2. If GA4 is connected, compare sessions by `session_default_channel_group`, then by landing page for Organic Search, to confirm the drop is organic and not tracking or another channel.
3. Name the step that explains most of the drop, with the numbers, and list the five pages that lost the most.
4. For up to five of those pages, offer to run Search Console `inspect_url` to check they are still indexed with the expected canonical.
5. Mention checks outside the data when they fit: site releases, redirects, Google updates, Search Console lag of two to three days.

This command is read-only.
