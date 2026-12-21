---
name: weekly-crm-summary
description: The last 7 days in the CRM against the 7 days before - new contacts, new deals, won deals, won revenue and open pipeline
---

# /weekly-crm-summary

1. Call `get_connectors` and pick the connected CRM. Ask if several are connected.
2. Read field ids with `get_fields`, then call `get_data` for the last 7 days and the 7 days before: new contacts, new deals, deals won with value, and open deals with value.
3. Show one table: metric | last 7 days | previous 7 days | change %. State the currency and never add values across currencies.
4. Add two or three sentences on what moved most, and name the three largest deals won.

This command is read-only.
