---
name: traffic-report
description: Website traffic by channel for the last 30 days against the 30 days before - sessions, users, engaged sessions and key events
---

# /traffic-report

1. Call `get_connectors` and pick the GA4 property. Ask if several are connected. If there is no GA4 but Plausible, Matomo or Piwik PRO is connected, use that and say so.
2. For GA4, read field ids with `get_fields`, then call `get_data` for the last 30 days and the 30 days before (or the periods given): channel group, sessions, users, engaged sessions, key events, and revenue if the property has it.
3. Without GA4, use the closest fields from `get_fields` and name them: Piwik PRO `channel` with `sessions`, `visitors` and `goal_conversions`; Matomo has no table with visits by channel: count the rows of the visit log by `referrer_type_name` for visits per channel, and read `nb_visits` and `nb_visits_converted` for the totals; Plausible has no channel breakdown, so show total `stats__visits` and `stats__visitors` for both periods. Leave out the columns the source does not have and say so.
4. Show one table. For GA4: channel | sessions | change % | users | engagement rate | key events | conversion rate. For another tool, use its own metric names and only the columns step 3 read. Compute rates from the totals.
5. Add two or three sentences on what moved most, and the sessions GA4 recorded from AI assistants (chatgpt.com, copilot, perplexity, gemini) if there are any.

This command is read-only.
