---
name: salesforce
description: Analyze and update Salesforce through Windsor.ai. Use when the user asks about Salesforce leads, contacts, accounts, opportunities, stages, amounts, owners, campaigns, tasks or custom objects, or wants to create, update or delete a record, update or upsert records in bulk, add leads or contacts to a campaign, or convert leads. Do not use for other CRMs (HubSpot, Pipedrive, GoHighLevel) or ad platform data.
---

# Salesforce via Windsor.ai

Salesforce data and write actions are on the `salesforce` connector.

## Reading
- Call `get_connectors` for the connected org, then `get_fields` for field ids. Salesforce fields are grouped by object; never guess a field id, and read custom fields (names ending in `__c`) from `get_fields` too.
- For pipeline questions read opportunities with name, stage, amount, close date, owner and lead source. Amounts are in the org currency; state it.
- Keep one object per question where you can, and request only the fields you need.

## Write actions
Call `list_actions` for `salesforce` and build params from the returned schema. Today it offers:
- `create_object`: create a record of any object type with field API names (for example `LastName`, `Company`, `Amount`, `My_Field__c`); required fields depend on the object
- `update_object`: change the given fields of one record; pass null to clear a field
- `delete_object`: delete one record by id; it goes to the Recycle Bin for 15 days, where it can be restored in the Salesforce UI but not through Windsor.ai
- `bulk_update`: update many records of one object type by record id
- `bulk_upsert`: create or update many records of one object type, matched by a custom External ID field
- `add_campaign_members`: add leads or contacts to a campaign, with an optional member status
- `convert_lead`: turn up to 100 leads into a contact and an account (new ones, or existing ones the lead merges into), and optionally an opportunity. Conversion cannot be undone.

## Rules
- Resolve each record with a `get_data` read first, so a change points at an id, not a name.
- Show the object type, record id, the old and new values, and wait for an explicit yes before `execute_action`. For a bulk change, list every record and get one yes for the exact list.
- Name the object type, the record and its id before a delete, and say it can be restored from the Recycle Bin in the Salesforce UI for 15 days, not through Windsor.ai.
- Before a lead conversion, say it cannot be undone. For each lead, show the id and name, the converted status, the account and contact it merges into or creates, and whether it creates an opportunity. Each lead converts on its own, so report which ones failed.

## Hand-offs
- Reports across CRMs -> /crm-insights
- Other confirmed changes -> /crm-manage
- Connecting an org -> /windsor-connect
