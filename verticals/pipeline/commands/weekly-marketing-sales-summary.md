---
name: weekly-marketing-sales-summary
description: The last 7 days against the 7 days before - ad spend, leads, new deals, won deals and won revenue
---

# /weekly-marketing-sales-summary

1. Read ad spend per platform and account, with the account currency, from the connected ad accounts. Read leads, new deals, won deals and won revenue from the CRM with their source, UTM source and UTM medium fields and the deal currency. Do both for the last 7 days and the 7 days before.
2. Match CRM records to ad platforms as in /ad-spend-to-revenue: the source maps to a platform and the medium shows paid traffic. Records that do not match are organic or unknown.
3. Show one table: metric | last 7 days | previous 7 days | change %, with spend per platform as extra rows, and leads and won revenue split into ad-matched and other. Compute cost per lead and ROAS from the ad-matched leads and won revenue only, and only when spend and revenue are in the same currency; otherwise show both amounts and leave the ratio out. For example, 1,000 spend with 2,000 ad-matched and 8,000 other won revenue is a ROAS of 2, not 10.
4. Add two or three sentences on what moved most and the three largest deals won. Keep currencies separate.

This command is read-only.
