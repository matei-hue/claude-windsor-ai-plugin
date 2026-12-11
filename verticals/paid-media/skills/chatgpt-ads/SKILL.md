---
name: chatgpt-ads
description: Analyze and manage ChatGPT Ads (OpenAI Ads) through Windsor.ai. Use when the user asks about their ads in ChatGPT, such as spend, impressions, clicks, CTR, CPC, CPM, conversions, CPA, attributed sales and ROAS by campaign, ad group or ad, by country, device or platform, or over time, or when they want to pause or enable a ChatGPT Ads campaign or ad group or change a campaign's spend limit. Do not use for other ad platforms (Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads, Microsoft Ads, Amazon Ads) or for traffic that ChatGPT sends to a website without ads.
---

# ChatGPT Ads via Windsor.ai

Windsor.ai exposes live ChatGPT Ads data (read) and campaign and ad group
status and budget actions (write) through MCP tools. The connector id is
`openai_ads`. Pass `openai_ads` as the connector on every tool call; the
Windsor.ai server serves several ad platforms, so it is never implied.

Golden rules:

- **Never guess field, account, action, or option names.** They come from
  `get_fields`, `get_connectors`, `list_actions`, and `get_options`. Call those
  first; do not invent identifiers.
- **Reads are safe; writes change live ad delivery and spend.** Only call
  `execute_action` after the user has confirmed the specific change.
- Report the numbers the user asked for, concisely. Don't dump raw rows unless
  asked.

## 1. Check what is connected

Call `get_connectors` to see which ChatGPT Ads accounts are connected. If none
are connected, call `get_connector_authorization_url` (or
`get_connector_connect_info` for the auth type and steps) and give the user the
setup link.

If the user names an account, match it to a connected account id. If several
are connected and the request is ambiguous, ask which one.

## 2. Reading performance data

1. Call `get_fields` for `openai_ads`. Common ids (confirm them there):
   - names and ids: `campaign`, `campaign_id`, `ad_group`, `ad_group_id`, `ad`,
     `ad_id`, `ad_title`, `ad_copy`, `ad_link`
   - status and settings: `campaign_status`, `ad_group_status`, `ad_status`,
     `ad_review_status`, `campaign_budget_daily`, `campaign_budget_lifetime`,
     `campaign_start_time`, `campaign_end_time`
   - metrics: `spend`, `impressions`, `clicks`, `ctr`, `cpc`, `cpm`,
     `conversions`, `cpa`, `post_click_cvr`,
     `order_created_attributed_sales`, `order_created_roas`
   - breakdowns: `date`, `country`, `device`, `platform`, `year_week_iso`,
     `year_month`
2. Call `get_data` with the fields you need, the account id(s) in `accounts`,
   and a date range: `date_from`/`date_to`, or a `date_preset` such as
   `last_7d`, `last_30d`, `this_month`. Append `T` to include today
   (`last_7dT`).

Metric notes:

- Money fields are in the account currency. Sales come with
  `order_created_attributed_sales_currency`; state it, and never add amounts
  across currencies.
- `conversions` are click-through conversions for the account's configured
  conversion events. `order_created_roas` is attributed order sales divided by
  spend; when you compare it with ROAS from another platform, say that each
  platform attributes conversions its own way.
- Rates such as `ctr`, `cpc` and `cpa` cannot be summed across rows. For a
  total, sum `spend`, `clicks`, `impressions` and `conversions` and compute
  the rate from the sums.
- For weekly totals use `year_week_iso`; plain `week` merges years.
- Ads waiting for or failing review show it in `ad_review_status`; mention it
  when an ad has no impressions.

## 3. Managing campaigns and ad groups (write actions)

Call `list_actions` for `openai_ads` first for the exact ids and schemas. The
current set is:

- **Status:** `pause_campaign` / `enable_campaign` (needs `campaign_id`, which
  looks like `cmpn_...`) and `pause_ad_group` / `enable_ad_group` (needs
  `ad_group_id`, which looks like `adgrp_...`). Each is reversible via its
  counterpart.
- **Budget:** `set_campaign_budget` (needs `campaign_id` and `amount`) sets the
  campaign's spend limit in the account currency **major unit** (`50` means
  50.00, not micros), at least 1.00. The campaign keeps its budget type: a
  daily limit stays daily and a lifetime limit stays lifetime, so read
  `campaign_budget_daily` and `campaign_budget_lifetime` first and say which one
  you are changing.

There are no actions to create or edit campaigns, ad groups or ads, or to
change ad group budgets or targeting. If the user asks for one, say so and
offer the read that supports the decision instead.

Budget changes and changes that turn spend on (enabling a campaign or ad
group) can come back first as a preview with a `confirmation_token`. Show the
preview, and only after the user approves it call `execute_action` again with
that token.

Write workflow, every time:

1. Resolve the campaign or ad group to its id with a `get_data` read on
   `campaign` + `campaign_id` (or `ad_group` + `ad_group_id`).
2. Budgets are absolute values. To "raise by 20%", read the current limit,
   compute the new amount, and set that.
3. Show the concrete change and ask for confirmation, for example "Set the
   daily spend limit of 'Q1 Launch' (cmpn_...) from 80.00 to 100.00 USD?"
4. Only after an explicit yes, call `execute_action` and report the result.

## 4. Reference the user's data, don't fabricate

If a tool returns an error (unknown field, connector or account), call the
relevant discovery tool and retry with correct ids. Never fill gaps with
made-up numbers or campaign names.
