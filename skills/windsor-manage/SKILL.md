---
name: windsor-manage
description: Make confirmed changes on platforms connected to Windsor.ai - pause or enable campaigns, ad sets, ad groups, and ads and set budgets and bids on Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads, Microsoft Ads, and Amazon Ads; push negative keywords and manage Customer Match lists on Google Ads; cut wasted spend on underperforming campaigns; hide, unhide, reply to, or delete Instagram comments; edit Google Business Profile listings, hours, and posts and reply to reviews; create and update CRM records in HubSpot, Salesforce, Pipedrive and GoHighLevel, delete Salesforce records and GoHighLevel notes; update Shopify products and inventory, WooCommerce products and orders, Google Merchant Center products and Amazon Seller Central listings; set Klaviyo flow status; create Stripe subscriptions and record QuickBooks transactions. Use when the user wants to pause, enable, set, raise, lower, optimize, update, or delete something. Always read first, confirm the exact change, then execute. Do not use for reporting only.
---

# Manage connected platforms

Make confirmed changes on connected accounts through Windsor.ai. Write actions currently exist on Meta Ads (facebook), Google Ads (google_ads), TikTok Ads (tiktok), LinkedIn Ads (linkedin), Microsoft Ads (bing), Amazon Ads (amazon_ads), ChatGPT Ads (openai_ads), Instagram (instagram), Facebook Pages (facebook_organic), LinkedIn Pages (linkedin_organic), Threads (threads), Google Business Profile (google_my_business), Klaviyo (klaviyo), Amazon Seller Central (amazon_sp), Shopify (shopify), WooCommerce (woocommerce), Google Merchant Center (google_merchant), Salesforce (salesforce), HubSpot (hubspot), Pipedrive (pipedrive), GoHighLevel (gohighlevel), Stripe (stripe), QuickBooks (quickbooks), Pinterest Ads (pinterest), Snapchat Ads (snapchat), WordPress (wordpress). The crm-manage, ecommerce-manage and finance-manage skills cover the CRM, store and finance actions in detail. The exact set is whatever list_actions returns for the connector; it changes over time, so never assume an action exists.

## Non-negotiable contract
- Interpret pause, enable, stop, resume, set, raise, lower, update, and change as a write request for this skill.
- Every write follows read, propose, confirm, execute. Never call execute_action without an explicit yes to the specific change.
- Do not improvise a write with a different tool. If list_actions has no matching action, say so and offer the dashboard link from get_windsor_login_url.
- One change per confirmation. For a batch, list every item and get one explicit approval for the exact list.

## Workflow
1. Call get_connectors to find the connector slug and account; ask if several accounts match.
2. Resolve the target with a get_data read (name plus id fields) so the change points at an id, not a name.
3. Call list_actions for the connector and build the params from the returned JSON schema.
4. Show the concrete change, for example "Pause campaign 'Summer Sale' (id ...) on account ...?" or "Set daily budget for campaign X to 50.00 (50000000 micros)?", and ask for confirmation.
5. After an explicit yes, call execute_action and report the result, including anything the platform returned.
6. Any action can come back as a preview with a `confirmation_token` instead of running. The `affects_spend` flag in list_actions shows which ones can, such as budget, bid and target changes (cuts included), enabling or creating items, and targeting, schedule, audience or conversion settings. Whenever a result carries a `confirmation_token`, nothing has changed yet. Show the preview and wait for an explicit yes to it. Then call execute_action again with the same connector, action, account and params plus the token. The token is valid for 10 minutes and one call. Report the change as done only from the result of that second call.

## Rules that prevent wrong writes
- Deletes (an Instagram comment, a Google Ads Customer Match list, a QuickBooks transaction, a GoHighLevel note) cannot be undone, and a deleted Salesforce record stays in its Recycle Bin for 15 days; name the item and its id in the confirmation, and prefer hiding over deleting a comment unless the user asks to delete. HubSpot and Pipedrive have no delete action.
- Google Merchant Center `delete_product` depends on the data source: from a primary data source it removes the whole product, including its supplemental values, and only `insert_product` with all attributes adds it back; from a supplemental data source it removes only that source's values and the product stays. Name the data source, its type and the exact outcome in the confirmation, and report the outcome the same way.
- For GoHighLevel contacts, tags, workflows and notes, state the effects listed in the gohighlevel skill (for example, `update_contact` with `tags` replaces all tags, and `add_to_workflow` can send the contact emails or text messages).
- Budgets, bids, and targets are absolute values, not deltas. To raise a budget by 20 percent, read the current value, compute the new absolute amount, and set that.
- Google Ads money is in micros (50.00 = 50000000). Convert the user's amount and show both in the confirmation.
- If the user says "pause the worst one", first run the read and ranking (or hand it to /windsor-insights), then name the specific item and confirm before writing.
- If execute_action reports that write actions are not enabled for the account, send the user to https://onboard.windsor.ai/app/settings/account to turn them on, then retry after they confirm.
- If it reports a missing permission (for example Instagram comments on an account connected before comment access existed), hand off to /windsor-connect to reconnect the account.

## Hand-offs
- Reporting, rankings, comparisons, trends -> /windsor-insights
- Creating or publishing something new (confirmed) -> /windsor-create
- Connecting, reconnecting, adding an account, or asking what is connected -> /windsor-connect
- Recurring exports and syncs -> /windsor-export

## Answer with evidence
State what changed, on which account and item, and the value before and after. Never claim a change succeeded without the execute_action result.
