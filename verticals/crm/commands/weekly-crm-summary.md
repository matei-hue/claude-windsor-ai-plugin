---
name: weekly-crm-summary
description: The last 7 days in the CRM against the 7 days before - new contacts, new deals, won deals, won revenue and open pipeline
---

# /weekly-crm-summary

1. Call `get_connectors` and pick the connected CRM. Ask if several are connected.
2. Read field ids with `get_fields`, then call `get_data` for the last 7 days and the 7 days before: new contacts, new deals, and deals won with value.
3. Open pipeline is a snapshot at each cutoff (now, and 7 days ago), not a count over the period. Read deals over a date range wide enough to include old deals that may still be open, with id, amount, stage or status, created date and its stage history. A deal was open at a cutoff if it was created before the cutoff and the last stage it entered before the cutoff is an open stage. Take that from stage history (Zoho `stage_history_stage` and `stage_history_modified_time`), not from the deal's current status: a deal that closed before the cutoff and reopened later was closed at the cutoff. A deal with no stage change before the cutoff was in the stage it was created in. An expected close date is never a stage change (Zoho `deals_closing_date`, Salesforce `CloseDate`). If the CRM has no stage history, show open pipeline now only and say the value 7 days ago cannot be rebuilt. Say that the earlier value uses today's deal amounts and leaves out deleted deals.
4. Show one table: metric | last 7 days | previous 7 days | change %. For open pipeline, show the value now and 7 days ago. State the currency and never add values across currencies.
5. Add two or three sentences on what moved most, and name the three largest deals won.

This command is read-only.
