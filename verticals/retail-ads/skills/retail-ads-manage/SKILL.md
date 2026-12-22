---
name: retail-ads-manage
description: "Make confirmed changes on retail media accounts through Windsor.ai: on Amazon Ads Sponsored Products, pause or enable campaigns, set daily budgets, keyword and product target bids and placement bid adjustments, add keywords, add or remove negative keywords, and enable, pause or archive keywords and targets; on Amazon DSP, create a campaign (inactive), rename it, and switch it on or off; on Amazon Seller Central, update an existing listing's title, bullet points, description, images or price. Use when the user wants to pause, enable, set, raise, lower, add, remove or update something on these accounts. Always read first, confirm the exact change, then execute. Do not use for reporting only."
---

# Manage retail ad accounts

Make confirmed changes through Windsor.ai on the sources this plugin covers. Pass the connector slug explicitly on every call. When this plugin was built, `list_actions` returned:

- **Amazon Ads (`amazon_ads`), Sponsored Products only:** `enable_campaign`, `pause_campaign`, `set_campaign_budget`, `set_keyword_bid`, `set_target_bid`, `add_keywords`, `add_negative_keywords`, `remove_negative_keywords`, `set_keyword_state`, `set_placement_bid_adjustments`. The amazon-ads skill describes each one.
- **Amazon DSP (`amazon_dsp`):** `create_campaign`, `update_campaign`. See the amazon-dsp skill.
- **Amazon Seller Central (`amazon_sp`):** `update_listing`. See the amazon-seller-central skill.
- **Walmart Connect (`walmart_ads`), Criteo (`criteo`), Amazon Vendor Central (`amazon_vendor`) and Walmart Marketplace (`walmart`):** no actions. Say so, and offer the report that supports the decision and the dashboard link from `get_windsor_login_url`.

The set changes over time. Call `list_actions` for the connector before every change and use only the ids and schemas it returns.

## Non-negotiable contract
- Pause, enable, stop, resume, set, raise, lower, add, remove, archive, create, rename and update are write requests for this skill.
- Every write follows read, propose, confirm, execute. Never call `execute_action` without an explicit yes to the specific change.
- Do not improvise a write with a different tool or connector. If `list_actions` has no matching action, say so.
- One change per confirmation. For a batch (for example 30 negative keywords or 50 bids), list every item and get one explicit approval for that exact list.

## Workflow
1. Call `get_connectors`, find the account for the slug, and ask if several accounts match.
2. Resolve the target to its id with a `get_data` read (for Amazon Sponsored Products keywords and targets, the `sponsored_products_targeting__*` report, which also has the current `__bid` and `__ad_keyword_status`).
3. Call `list_actions` for the connector and build the params from the returned JSON schema.
4. Show the concrete change with the value before and after, for example "Lower the bid on 'running shoes' (exact, id 123...) on the US profile from 1.20 to 0.90 USD?", and ask for confirmation.
5. After an explicit yes, call `execute_action` once.
6. If the result is a preview with a `confirmation_token`, show the preview to the user and ask again. Only after they approve it, call `execute_action` again with the same params and that token.
7. Report the result, including every item the platform rejected or skipped with its message.

## Rules that prevent wrong writes
- Budgets and bids are absolute values in the currency's major unit (`0.75` is 0.75, not cents). To raise by 20 percent, read the current value, compute each new amount and list them.
- Any action can come back as a preview with a `confirmation_token` instead of running; `affects_spend` in `list_actions` marks the ones that can, for example on Amazon Ads `enable_campaign`, `set_campaign_budget`, `set_keyword_bid`, `set_target_bid`, `add_keywords`, `remove_negative_keywords`, `set_keyword_state` and `set_placement_bid_adjustments`, and on Amazon DSP `update_campaign`. Never treat the preview as the change.
- New Amazon keywords from `add_keywords` start enabled and spend at once. Say this in the confirmation.
- Archiving an Amazon keyword or target with `set_keyword_state` cannot be undone. Use `paused` unless the user asks to archive, and say this in the confirmation.
- Removing a negative keyword lets the term match again and can raise spend.
- A new Amazon DSP campaign is created inactive. It delivers only after ad groups with creatives are added in Amazon DSP (no action here creates them) and the campaign is switched on with `update_campaign`.
- An Amazon listing update is accepted for processing, not live at once. Amazon can still reject it later.
- If `execute_action` reports that write actions are not enabled, send the user to https://onboard.windsor.ai/app/settings/account and retry after they confirm. If it reports a missing permission, hand off to /retail-ads-get-started to reconnect the account.

## Hand-offs
- Reports, ACoS, TACoS, rankings -> /retail-ads-insights
- Connecting or reconnecting an account -> /retail-ads-get-started

## Answer with evidence
State what changed, on which account and item, and the value before and after. Never claim a change succeeded without the `execute_action` result.
