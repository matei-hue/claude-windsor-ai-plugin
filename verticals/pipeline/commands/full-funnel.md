---
name: full-funnel
description: The funnel from ad impressions to won deals - impressions, clicks, GA4 sessions, leads, deals and won deals with the rate between each step
---

# /full-funnel

For the last 30 days (or the range the user gives):

1. Read impressions, clicks and spend from each connected ad platform, by account and campaign.
2. Read sessions and key events from GA4 (`googleanalytics4`) by session source, medium and campaign where `get_fields` has them, and keep the paid mediums (for example `cpc`, `ppc`, `paid_social`).
3. Read leads, deals created and deals won with value and currency from the CRM, with their source, UTM source, UTM medium and UTM campaign fields. Match them to platforms as in /ad-spend-to-revenue (source maps to a platform and the medium is paid), and count the rest as unmatched.
4. Show the funnel as one table: step | count | rate from previous step, for the ad-matched records of all platforms together, then per platform where the source and campaign values match. Show unmatched leads and deals as their own row and leave them out of the rates. Never add values across currencies.
5. Name the step with the biggest drop, and state that the steps come from different systems that count differently.

This command is read-only.
