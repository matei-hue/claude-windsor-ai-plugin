---
name: new-leads
description: New leads and contacts of the last 7 days with source, owner and stage, and the leads with no follow-up yet
---

# /new-leads

1. Call `get_connectors` and pick the connected CRM. Ask if several are connected.
2. Read field ids with `get_fields` (contact or lead name, created date, source, owner, stage or status, and the last activity date if the CRM has one).
3. Call `get_data` for contacts or leads created in the last 7 days (or the range the user gives).
4. Show a table sorted by created date: name, source, owner, stage. Below it, count the leads per source.
5. List the leads with no call, email, meeting or task after they were created, where the CRM returns activity data; otherwise say the CRM does not return it.

This command is read-only. Offer the crm-manage skill once if the user wants to assign, tag or update a lead.
