---
name: chatgpt-ads
description: Analyze and manage ChatGPT Ads (OpenAI Ads) through Windsor.ai. Use when the user asks about their ads in ChatGPT, such as spend, impressions, clicks, CTR, CPC, CPM, conversions, CPA, attributed sales and ROAS by campaign, ad group or ad or over time, or spend, clicks and CPC by country, device or platform, or when they want to create a ChatGPT Ads campaign, ad group or chat card ad, pause or enable a campaign or ad group, or change a campaign's spend limit. Do not use for other ad platforms (Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads, Microsoft Ads, Amazon Ads) or for traffic that ChatGPT sends to a website without ads.
---

# ChatGPT Ads via Windsor.ai

Windsor.ai exposes ChatGPT Ads data (read) and campaign, ad group and ad
creation, status and budget actions (write) through MCP tools. The connector id is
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
     `year_month`. `country`, `device` and `platform` work only with
     spend, impressions, clicks, CTR, CPC and CPM: request conversion and
     sales fields (conversions, CPA, CVR, attributed sales, ROAS) without
     those three breakdowns.
2. Call `get_data` with the fields you need, the account id(s) in `accounts`,
   and a date range: `date_from`/`date_to`, or a `date_preset` such as
   `last_7d`, `last_30d`, `this_month`. Do not use presets ending in `T`
   or a `date_to` of today or later: OpenAI rejects ranges that end today, so
   end the range no later than yesterday.

Metric notes:

- Money fields are in the account currency. Sales come with
  `order_created_attributed_sales_currency`; state it, and never add amounts
  across currencies.
- `conversions`, `cpa`, `post_click_cvr` and the `order_created_*` fields
  follow the `attribution_window` option (see `get_options`). The default,
  `legacy`, counts click-through conversions only, so totals can be lower than
  in OpenAI Ads Manager. To match Ads Manager, pass
  `options={"attribution_window": "30d_click_1d_view"}` to `get_data`, and say
  which window the numbers use. `order_created_roas` is attributed order sales divided by
  spend; when you compare it with ROAS from another platform, say that each
  platform attributes conversions its own way.
- Rates such as `ctr`, `cpc` and `cpa` cannot be summed across rows. For a
  total, sum `spend`, `clicks`, `impressions` and `conversions` and compute
  the rate from the sums.
- For weekly totals use `year_week_iso`; plain `week` merges years.
- Ads waiting for or failing review show it in `ad_review_status`; mention it
  when an ad has no impressions.

## 3. Managing campaigns, ad groups and ads (write actions)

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
- **Create:** build a campaign top down, and keep the campaign and ad group
  paused until the user asks to start them.
  - `create_campaign` (needs `name` and `budget_amount`): `budget_amount` is in
    the **major unit**, at least 1.00, and OpenAI can require a higher daily
    minimum for the account (for example 25.00 USD). `budget_type` is `daily`
    (default) or `lifetime`; `bidding_type` is `clicks` (default) or
    `impressions`; `countries` takes ISO codes such as `["US"]`, and without it
    the campaign can deliver in every available location.
  - `create_ad_group` (needs `campaign_id` and `name`): without `max_bid`,
    OpenAI bids automatically (clicks campaigns only). `max_bid` is a fixed bid
    per click, or per impression in an impressions campaign, in the major unit;
    on eligible accounts OpenAI can save it as a Target CPC instead, and the result names the saved
    strategy. Optional `context_hints` describe when the ads are useful.
  - `create_ad` (needs `ad_group_id`, `name`, `title` of 3 to 50 characters,
    `body` of up to 100, `target_url` and `image_url`): a chat card ad. The
    image is a public JPEG, PNG or WebP URL of at least 640 x 640 pixels. Every
    new ad goes to OpenAI review before it can serve.
  - Campaigns and ad groups are created **paused** unless `status` is
    `active`; start them later with `enable_campaign` and `enable_ad_group`.
    **Ads are different:** Windsor.ai cannot activate a paused ad later, so an
    ad that should serve must be created with `status` `active`. It still
    serves only once its ad group and campaign are active. Tell the user this
    before creating the ad.

There are no actions to edit existing campaigns, ad groups or ads (other than
status and the campaign spend limit), to pause or delete an ad, or to change
ad group bids or targeting after creation. If the user asks for one, say so and
offer the read that supports the decision instead.

Any action can come back as a preview with a `confirmation_token` instead of
running. The `affects_spend` flag in `list_actions` shows which ones can, such
as budget changes, creates, and enabling a campaign or ad group. When a result
carries a `confirmation_token`, nothing has changed yet. Show the preview and
wait for an explicit yes to it. Then call `execute_action` again with the same
connector, action, account and params plus the token. The token is valid for
10 minutes and one call. Report the change as done only from the result of
that second call.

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
