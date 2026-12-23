---
name: ad-spend-to-revenue
description: Ad spend per platform next to the leads, deals and won revenue the CRM attributes to it, with cost per lead and return on ad spend
---

# /ad-spend-to-revenue

For the last 90 days (or the range the user gives), show what each ad platform cost and what it produced in the CRM.

1. Call `get_connectors` and list the connected ad accounts and CRM. Ask which CRM if several are connected.
2. Read spend per platform and account from each ad connector, with the account id and name and the account currency.
3. Read CRM contacts and deals with their source, UTM source and UTM medium fields, stage, amount, currency and close date. Map each source value to a platform (for example `facebook`, `fb`, `ig` and `meta` to Meta Ads) and say which values you mapped. Count a record for a platform only when its medium shows paid traffic (for example `cpc`, `ppc`, `paid`, `paid_social` or `paidsearch`), or when the CRM's own source field marks it as paid (for example HubSpot `PAID_SEARCH` or `PAID_SOCIAL`). A `utm_source=facebook` record with `utm_medium=organic`, or with no medium, goes to the "Unmatched" row. Say which medium values you counted as paid.
4. Show one table: platform | spend | leads | deals | won deals | won revenue | cost per lead | ROAS, with an "Unmatched" row for CRM records whose source maps to no platform or whose medium is not paid. Compute ROAS and cost per lead only when spend and CRM amounts are in the same currency; otherwise show both amounts and leave the ratio out.
5. State the match rate, the currency, and that won revenue comes from the CRM, not from platform-reported conversions.

This command is read-only.
