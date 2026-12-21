---
name: crm-manage
description: Make confirmed changes in HubSpot, Salesforce, Pipedrive and GoHighLevel through Windsor.ai - create and update HubSpot contacts, companies, deals, tasks and notes, associate records and manage list membership; create, update and delete Salesforce records, update or upsert them in bulk, add campaign members and convert leads; create Pipedrive people, deals and activities, move deals between stages, add notes and labels; create and update GoHighLevel contacts, tags, workflows and notes and create draft invoices. Zoho CRM and ActiveCampaign are read-only. Use when the user wants to create, update, move, tag, convert or delete something in a CRM. Always read first, confirm the exact change, then execute. Do not use for reporting only.
---

# Manage CRM records

Make confirmed changes in connected CRMs through Windsor.ai. Write actions exist on HubSpot (`hubspot`), Salesforce (`salesforce`), Pipedrive (`pipedrive`) and GoHighLevel (`gohighlevel`). Zoho CRM (`zoho`) and ActiveCampaign (`activecampaign`) are read-only. The exact set is whatever `list_actions` returns for the connector; never assume an action exists. The hubspot, salesforce, pipedrive and gohighlevel skills list each CRM's actions.

## Non-negotiable contract
- Every write follows read, propose, confirm, execute. Never call `execute_action` without an explicit yes to the specific change.
- Do not improvise a write with a different tool. If `list_actions` has no matching action, say so and offer the dashboard link from `get_windsor_login_url`.
- One change per confirmation. For a batch, list every record and get one explicit approval for the exact list.

## Workflow
1. Call `get_connectors` to find the CRM and account; ask if several match.
2. Resolve the target with a `get_data` read (name plus id fields) so the change points at an id, not a name. If several records match, ask which one.
3. Call `list_actions` for the connector and build the params from the returned JSON schema.
4. Show the record, its id, the old and new values, and ask for confirmation.
5. After an explicit yes, call `execute_action` once and report the result, including anything the CRM returned.

## Rules that prevent wrong writes
- Updates overwrite the existing field values. Read the current value first and show it next to the new one.
- A Salesforce delete moves the record to the Recycle Bin for 15 days; name the record and its id in the confirmation. A GoHighLevel note delete cannot be undone.
- Never create an invoice with placeholder amounts; show the full draft with amount, currency and customer first.
- Adding a contact to a GoHighLevel workflow can send messages from that workflow; say so in the confirmation.
- If `execute_action` reports that write actions are not enabled for the account, send the user to https://onboard.windsor.ai/app/settings/account to turn them on, then retry after they confirm.
- If it reports a missing permission, hand off to /windsor-connect to reconnect the account.

## Hand-offs
- Reporting, rankings, comparisons, trends -> /crm-insights
- Connecting or reconnecting an account -> /windsor-connect

## Answer with evidence
State what changed, in which CRM and record, and the value before and after. Never claim a change succeeded without the `execute_action` result.
