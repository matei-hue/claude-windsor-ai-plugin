---
name: crm-manage
description: Make confirmed changes in HubSpot, Salesforce, Pipedrive and GoHighLevel through Windsor.ai - create and update HubSpot contacts and deals, create companies, tasks and notes, upsert contacts, associate records and manage list membership; create, update and delete Salesforce records, update or upsert them in bulk, add campaign members and convert leads; create and update Pipedrive people, create deals and activities, move deals between stages, add notes and labels; create and update GoHighLevel contacts, add or remove tags, add a contact to a workflow or remove it, add or delete contact notes and create draft invoices. Zoho CRM and ActiveCampaign are read-only. Use when the user wants to create, update, move, tag, convert or delete something in a CRM. Always read first, confirm the exact change, then execute. Do not use for reporting only.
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
- Tags in a GoHighLevel `update_contact` replace all of the contact's tags. To keep the other tags, use `add_tag` or `remove_tag`, or send the full list. Show the tags before and after in the confirmation.
- GoHighLevel workflows can email or text the contact. `add_to_workflow` runs the workflow's steps for the contact, and adding or removing a tag can start a workflow too. Say this in the confirmation and ask the user for the workflow id, since Windsor.ai cannot list workflows.
- GoHighLevel `create_contact` matches on email and phone within the location, so it can update an existing contact instead of creating one. Check for the contact first and say which one it may update.
- A GoHighLevel `create_invoice` makes a draft. It is not sent to the contact; the user sends it from GoHighLevel. Never create one with placeholder amounts; show the full draft with line items, currency, issue and due dates and the contact first.
- A GoHighLevel note delete cannot be undone. Show the note text before deleting it.
- A Salesforce delete moves the record to the Recycle Bin for 15 days. It can be restored there in the Salesforce UI, not through Windsor.ai. Name the object type, the record and its id in the confirmation.
- A Salesforce `convert_lead` cannot be undone in Salesforce or through Windsor.ai. For each lead, show the id and name, the converted status, the account and contact it merges into or creates, and whether it creates an opportunity.
- HubSpot `create_company` does not refuse a second company with the same domain. Check that the company does not exist first.
- If `execute_action` reports that write actions are not enabled for the account, send the user to https://onboard.windsor.ai/app/settings/account to turn them on, then retry after they confirm.
- If it reports a missing permission, hand off to /windsor-connect to reconnect the account.

## Hand-offs
- Reporting, rankings, comparisons, trends -> /crm-insights
- Connecting or reconnecting an account -> /windsor-connect

## Answer with evidence
State what changed, in which CRM and record, and the value before and after. Never claim a change succeeded without the `execute_action` result.
