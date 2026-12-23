---
name: pipedrive
description: Analyze and update Pipedrive through Windsor.ai. Use when the user asks about Pipedrive deals, pipelines, stages, deal value, won and lost deals, people, organizations, activities or owners, or wants to create a person, deal or activity, update a person, move a deal to another stage, add a note, or add or remove a label. Do not use for other CRMs (HubSpot, Salesforce, GoHighLevel) or ad platform data.
---

# Pipedrive via Windsor.ai

Pipedrive data and write actions are on the `pipedrive` connector.

## Reading
- Call `get_connectors` for the connected company, then `get_fields` for field ids. Never guess field ids.
- For pipeline questions read deals with title, pipeline, stage, value, currency, status, owner and expected close date. Keep currencies separate.

## Write actions
Call `list_actions` for `pipedrive` and build params from the returned schema. Today it offers:
- `create_person`, `update_person`
- `create_deal`, `move_deal_stage`
- `create_activity`, `add_note`
- `add_label`, `remove_label`
- `list_pipelines`, `list_stages`, `list_users`: read the pipeline, stage and user ids a change needs

## Rules
- Resolve each record with a `get_data` read, and stage or user ids with the list actions, so a change points at ids, not names.
- Show the record, its id and the exact change, and wait for an explicit yes before `execute_action`.
- There is no delete action.

## Hand-offs
- Reports across CRMs -> /crm-insights
- Other confirmed changes -> /crm-manage
- Connecting an account -> /windsor-connect
