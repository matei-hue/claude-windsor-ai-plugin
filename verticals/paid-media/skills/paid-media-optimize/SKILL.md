---
name: paid-media-optimize
description: "Find and fix wasted ad spend across Meta Ads, Google Ads, TikTok Ads, Amazon Ads, LinkedIn Ads, Microsoft Ads and ChatGPT Ads through Windsor.ai: spend with no conversions, campaigns, ad sets and ad groups far above the account's cost per conversion, non-converting search terms, and budgets on items worth pausing. Use when the user asks where money is wasted, how to cut spend, or to optimize campaigns. Proposes changes and applies them only after explicit approval."
---

# Optimize ad spend

Find spend that is not paying off, show the evidence, and apply the fixes the user approves.

## 1. Scope
- Call `get_connectors` and list the connected ad accounts. Ask which accounts to include if there are several; default to all. With many accounts, keep the read here: pass all accounts of a connector in each `get_data` call and split by account only if the result is truncated. Do not delegate to portfolio-analyst, whose review drills into campaigns only for flagged accounts, so it would miss zero-conversion items.
- Use the last 30 days unless the user gives a range. State the currency per account and never sum across currencies.

## 2. Find waste, per platform
For each ad connector, read field ids from `get_fields` first, then call `get_data` with the account id, name and currency fields, campaign (and ad set or ad group) name and id, spend, clicks, impressions, and the platform's own conversion field from the field map in the paid-media-insights skill, split by goal as that skill says (Google Ads by `conversion_action_name`, LinkedIn Ads by `conversion_name`, Microsoft Ads by `goal`), or labelled "all conversion goals (mixed)" when it cannot be split: Microsoft Ads `conversions_qualified` (its `conversions` is deprecated and reads zero), LinkedIn Ads by campaign objective (`campaign_objective_type`): `oneclickleads` for lead generation campaigns, `externalwebsiteconversions` for website conversion campaigns, TikTok Ads `conversions` with `campaign_optimization_goal`, comparing cost per conversion only between campaigns with the same goal, Amazon Ads the Sponsored Products conversions of one attribution window. For Meta Ads pick the action field for the result that matters (for example `actions_purchase`) and name it. For ChatGPT Ads (`openai_ads`), `conversions` follows the `attribution_window` option, and its default, `legacy`, leaves out view-through conversions. Set it (for example `options={"attribution_window": "30d_click_1d_view"}`, which matches OpenAI Ads Manager) and name the window before you treat zero conversions as waste. On Google Ads, LinkedIn Ads and Microsoft Ads this takes two reads, one for spend, clicks and impressions and one for conversions with the goal fields, matched on account and campaign as the goal split in the paid-media-insights skill says. A campaign with several goals has several goal rows, so take spend, clicks and impressions, and their totals, from the performance read only (one row per campaign) and never sum them after matching. Use one goal's conversions against a campaign's spend only where the campaign optimizes for or reports that one goal; otherwise use the campaign total, labelled "all conversion goals (mixed)". Keep each item with its account, so every proposed change names the account it applies to.
- **Tracking check first:** if every item on an account, or on a whole platform, shows zero conversions while spend continued, suspect broken tracking (a removed pixel, a changed conversion action or a disconnected lead form) and report that instead of proposing cuts. Compare with the previous period to see when conversions stopped.
- **Zero-conversion spend:** items with spend above zero and no conversions, sorted by spend.
- **Expensive conversions:** items whose cost per conversion (spend / conversions) is more than twice the account average for the same result type; show both numbers.
- **Search terms (Google Ads):** hand off to `/search-terms` for the negative keyword flow.
- **Amazon Ads:** use the Sponsored Products search term report to list terms with cost and no purchases in the chosen attribution window, and propose them as negative keywords (`add_negative_keywords`, campaign or ad group level). Keywords and targets with spend and no purchases can be paused (`set_keyword_state`) or get a lower bid (`set_keyword_bid`, `set_target_bid`).
- **Microsoft Ads:** read search terms from the `search_query` field (confirm it with `get_fields`) and propose negatives through `push_negative_keywords` (EXACT or PHRASE only).
- Ignore items with too little data to judge (for example under 1,000 impressions) and say so.

## 3. Propose
Present one table per account: item, spend, conversions, cost per conversion, suggested action (pause, lower budget or bid by an absolute amount, or add negatives), and the expected saving. Never propose touching brand campaigns or items the user marked as intentional.

## 4. Apply only what is approved
- Wait for an explicit yes to the exact list. Partial approval is fine.
- Call `list_actions` for each connector and build params from the returned schema (`pause_campaign`, `pause_adset`, `set_campaign_budget` and similar; the live set is what `list_actions` returns). Units differ: Google Ads uses micros, Meta Ads the currency's minor unit (whole units for currencies without cents), and TikTok, LinkedIn, Microsoft, Amazon and ChatGPT Ads the major unit (TikTok budget changes take whole numbers only); show the user's amount and the value sent. Check the schema for required params such as `budget_type`.
- Call `execute_action` once per approved change. Any action can come back as a preview with a `confirmation_token` instead of running. The `affects_spend` flag in `list_actions` shows which ones can, such as budgets, bids, targets, bidding strategies, enabling items and keyword changes. Whenever a result carries a `confirmation_token`, nothing has changed yet: show the preview, wait for an explicit yes to it, then call `execute_action` again with the same connector, action, account and params plus the token (valid for 10 minutes and one call). Report a change as done only from the call that ran it (the second call when a preview came back): what changed, before and after, and anything the platform rejected.
- If write actions are not enabled for the account, send the user to https://onboard.windsor.ai/app/settings/account and retry after they confirm.

## Hand-offs
- Reporting only -> /paid-media-insights
- Other changes (new campaigns, bids, targeting) -> /paid-media-manage
- A health review across many clients or brands (not a list of fixes) -> portfolio-analyst agent
