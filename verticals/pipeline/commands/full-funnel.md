---
name: full-funnel
description: The funnel from ad impressions to won deals - impressions, clicks, GA4 sessions, leads, deals and won deals with the rate between each step
---

# /full-funnel

For the last 30 days (or the range the user gives):

1. Read impressions, clicks and spend from each connected ad platform.
2. Read sessions and key events from GA4 (`googleanalytics4`) for paid traffic, by session source and campaign where `get_fields` has them.
3. Read leads, deals created and deals won with value from the CRM.
4. Show the funnel as one table: step | count | rate from previous step, for all channels together and, where the data matches, per platform.
5. Name the step with the biggest drop, and state that the steps come from different systems that count differently.

This command is read-only.
