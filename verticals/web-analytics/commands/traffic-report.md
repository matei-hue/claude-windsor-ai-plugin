---
name: traffic-report
description: Website traffic by channel for the last 30 days against the 30 days before - sessions, users, engaged sessions and key events
---

# /traffic-report

1. Call `get_connectors` and pick the GA4 property. Ask if several are connected. If there is no GA4 but Plausible, Matomo or Piwik PRO is connected, use that and say so.
2. Read field ids with `get_fields`, then call `get_data` for the last 30 days and the 30 days before (or the periods given): channel group, sessions, users, engaged sessions, key events, and revenue if the property has it.
3. Show one table: channel | sessions | change % | users | engagement rate | key events | conversion rate. Compute rates from the totals.
4. Add two or three sentences on what moved most, and the sessions GA4 recorded from AI assistants (chatgpt.com, copilot, perplexity, gemini) if there are any.

This command is read-only.
