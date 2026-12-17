---
name: ad-spend-to-revenue
description: Ad spend per platform next to the leads, deals and won revenue the CRM attributes to it, with cost per lead and return on ad spend
---

# /ad-spend-to-revenue

For the last 90 days (or the range the user gives), show what each ad platform cost and what it produced in the CRM.

1. Call `get_connectors` and list the connected ad accounts and CRM. Ask which CRM if several are connected.
2. Read spend per platform and account from each ad connector.
3. Read CRM contacts and deals with their source or UTM source fields, stage, amount and close date. Map each source value to a platform (for example `facebook`, `fb`, `ig` and `meta` to Meta Ads) and say which values you mapped.
4. Show one table: platform | spend | leads | deals | won deals | won revenue | cost per lead | ROAS, with an "Unmatched" row for CRM records whose source maps to no platform.
5. State the match rate, the currency, and that won revenue comes from the CRM, not from platform-reported conversions.

This command is read-only.
