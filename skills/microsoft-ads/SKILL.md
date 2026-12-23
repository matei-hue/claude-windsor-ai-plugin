---
name: microsoft-ads
description: Analyze and manage Microsoft Advertising (Bing Ads) through Windsor.ai. Use when the user asks about their Microsoft Ads performance, such as pulling campaign, ad group, keyword, or ad metrics (spend, impressions, clicks, CTR, CPC, conversions, CPA, ROAS), comparing date ranges, or finding top or underperforming campaigns or ad groups, or when they want to pause or enable a campaign, ad group or ad, create a Search campaign, change a campaign's daily budget or bid strategy, add, pause, rebid or remove keywords, set an ad group's max CPC bid, add or remove negative keywords, create an ad group or responsive search ad, or build, target or exclude a customer list audience. Do not use for other ad platforms (Google Ads, Meta/Facebook Ads, TikTok Ads, LinkedIn Ads, Amazon Ads, ChatGPT Ads), organic Bing or web search rankings, or website analytics.
---

# Microsoft Ads (Bing) via Windsor.ai

Windsor.ai exposes Microsoft Advertising (Bing Ads) data (read) and
campaign, ad group, ad, keyword, negative keyword, bid and audience actions
(write) through MCP
tools. The connector id is `bing`. Pass `bing` as the connector on every tool call; the Windsor.ai server
serves all connectors, so it is never implied.

Golden rules:

- **Never guess field, account, action, or option names.** They come from
  `get_fields`, `get_connectors`, `list_actions`, and `get_options`. Call those
  first; do not invent identifiers.
- **Reads are safe; writes change live campaigns, ad groups, ads and budgets.**
  Only call `execute_action` after the user has confirmed the specific change.
- Report numbers the user asked for, concisely. Don't dump raw rows unless asked.

## 1. Ground yourself first

Call `get_connectors` to see which Microsoft Ads accounts are connected (each
has an id and, usually, a name). If none are connected, help the user connect
one: call `get_connector_authorization_url` (or `get_connector_connect_info`
for the auth type and steps) and give them the setup link. Do not describe
manual dashboard navigation.

If the user names an account, match it to a connected account id. If several
are connected and the request is ambiguous, ask which account.

## 2. Reading Microsoft Ads data

1. Call `get_fields` for `bing` to get valid field ids (e.g. campaign,
   ad_group_name, keyword, ad, date, spend, impressions, clicks, CTR, CPC,
   conversions, CPA, ROAS; use the exact ids returned, not these examples).
2. If the analysis needs segmentation or attribution controls, call
   `get_options` to see the connector's options and valid values.
3. Call `get_data` with:
   - `fields`: the ids you actually need (keep the set small).
   - `accounts`: the target account id(s); omit for all connected accounts.
   - A date range: either `date_from`/`date_to` (`"2026-07-01"`), or
     `date_preset`: `last_7d`, `last_30d`, `last_Xd`/`last_Xw`/`last_Xm`,
     `this_month`, `this_year`, `last_year`. Append `T` to include today
     (e.g. `last_7dT`, `this_monthT`).
   - `options`: only if `get_options` showed relevant ones.
   - `filters`: optional conditions, e.g. `[["spend", "gt", 100]]`; combine with
     `"and"`/`"or"` and nest as needed.

Common requests → recipe:

- **Overview / trend:** fields `date` + the metrics, over a preset range.
- **By campaign or ad group:** fields `campaign`/`ad_group_name` + metrics;
  sort/aggregate in your answer.
- **Best / worst campaign or ad group:** pull the entity + the metric, then
  rank; return only what was asked (e.g. just the name) if the user
  constrained the output format.
- **Efficiency:** CPA = spend ÷ conversions; ROAS = conversion value ÷ spend.
  Compute from returned fields; note if conversions are zero.

Watch out: Microsoft Ads money fields are in the account currency (state it if
known). If a field the user wants isn't in `get_fields`, say so rather than
substituting a different metric.

## 3. Managing campaigns and ad groups (write actions)

Microsoft Ads exposes its write actions via `list_actions` /
`execute_action`. Always call `list_actions` first for the exact ids and JSON
schemas, and treat the summary below as guidance, not gospel. They cover:

- **Status:** `pause_campaign` / `enable_campaign` (identify the campaign by
  exactly one of `campaign_id` or `campaign_name`), and `pause_ad_group` /
  `enable_ad_group` (identify the ad group by exactly one of `ad_group_id` or
  `ad_group_name`, plus the parent campaign by exactly one of `campaign_id` or
  `campaign_name`, required because ad group names are unique only within a
  campaign).
- **Budget:** `set_campaign_budget` sets a campaign's **daily** budget in the
  account currency **major unit** (e.g. `50.00` means 50.00 USD on a USD
  account, not cents, not micros). Microsoft Ads only supports daily budgets
  at the campaign level; there is no lifetime or ad-group-level budget action.
  If the campaign uses a shared budget, the action is **rejected** unless
  `apply_to_shared_budget` is set to `true`, because the change would also
  apply to every other campaign sharing that budget.

- **Ads:** `pause_ad` / `enable_ad` (need `ad_group_id` and `ad_id`). An ad
  serves only when its ad group and campaign are active too.
- **Negative keywords:** `push_negative_keywords` /
  `remove_negative_keywords` at `level` `campaign` (with `campaign_id`) or
  `ad_group` (with `ad_group_id` and its `campaign_id`). Match type is EXACT or
  PHRASE (default PHRASE); Microsoft Ads has no broad match negatives.
  Rejected keywords, such as duplicates, are skipped and listed. Removal does
  not touch shared negative keyword lists.
- **Campaigns:** `create_campaign` creates a Search campaign with its own
  daily budget (`name`, `budget_amount` in the major unit, `languages` such as
  `["English"]` or `["All"]`). It is created **paused** unless `status` is
  `enabled`. `bidding_strategy` defaults to `enhanced_cpc`; the others are
  `maximize_clicks`, `maximize_conversions`, `target_cpa` (with `target_cpa`),
  `target_roas` (with `target_roas` as a ratio, 4.0 = 400%) and
  `maximize_conversion_value`, and all but `enhanced_cpc` and
  `maximize_clicks` need an active conversion goal. It sets no locations, and
  Microsoft serves a campaign without locations everywhere: keep it paused,
  say so, and have the user add locations in Microsoft Advertising before it is
  enabled. `set_campaign_bidding_strategy` switches a campaign's strategy or
  changes its target; on a portfolio strategy it detaches the campaign, and a
  switch removes an existing Max CPC ceiling. Both can return a spend preview:
  show it and call again with its `confirmation_token` only after the user
  approves it.
- **Create:** `create_ad_group` in an existing Search campaign (by
  `campaign_id` or `campaign_name`), with an optional default `cpc_bid` in the
  major unit, and `language` (for example `English`) when the campaign sets no
  languages; and `create_responsive_search_ad` in an ad group: 3 to 15
  headlines (30 characters each), 2 to 4 descriptions (90 characters each),
  optional pins (`Headline1`-`3`, `Description1`-`2`), `final_url`, optional
  `path1`/`path2` (15 characters, no slash) and `final_url_suffix` for UTM
  tags. Both are created **paused** unless `status` is `enabled`; keep the
  default and enable them only when the user asks.

- **Keywords:** `push_keywords` adds keywords to an ad group (needs
  `campaign_id`, `ad_group_id` and `keywords`). Each keyword has `text`, a
  `match_type` of BROAD, PHRASE or EXACT (default BROAD) and an optional `bid`
  in the major unit; without a bid it uses the ad group bid. Keywords are added
  **paused** unless `status` is `enabled` (for the whole push, or per keyword).
  `update_keywords` changes the `status` and/or `bid` of keywords by
  `keyword_id` (the `get_data` field `keyword_id`, or the result of
  `push_keywords`); text and match type cannot be changed, so remove and add
  again. `remove_keywords` deletes keywords by id and cannot be undone: a
  keyword added again with `push_keywords` gets a new id and no history, so
  prefer pausing.
- **Bids:** `set_max_cpc` sets an ad group's default max CPC bid (by id or name,
  plus the parent campaign) in the major unit. Keyword and ad group bids apply
  only under the ManualCpc or EnhancedCpc bid strategy; Microsoft ignores them
  under automated bidding, so check the campaign's strategy and say so.
- **Audiences:** `create_customer_list_audience` creates an empty customer list
  (`name`, optional `membership_duration_days` 1 to 390, or -1 for no
  expiration; Microsoft's default is 30). `upload_customer_list` adds, removes
  or replaces its emails (`operation` `add`, `remove` or `replace`, at most
  1,000 emails per call). `replace` swaps the whole audience for the emails of
  that one call, so never split a replace into batches. For a new list of
  more than 1,000 emails there is no one-call replace, and `add` keeps the old
  members. If the user has the complete old list, remove all of it in calls of
  at most 1,000, then add the new list the same way; otherwise create a new
  customer list audience, add the new emails in batches, attach it, and
  detach the old one (`detach_audience`). Raw emails are trimmed, lowercased and sent only as
  SHA-256 hashes. Microsoft matches emails only, takes up to 48 hours, and
  targets an audience only from 300 matched people. Uploading needs the
  Microsoft Customer Match terms accepted in Microsoft Advertising; Windsor.ai
  never accepts them for the advertiser. `attach_audience` targets an audience
  on a campaign or ad group (`bid_adjustment_percent` -90 to 900;
  `targeting_mode` `unchanged`, `targeting` or `observation`, which applies to
  every audience of that campaign or ad group), `exclude_audience` excludes one
  (for example existing customers from prospecting), and `detach_audience`
  removes both. Microsoft does not allow audience targets on a campaign and
  on its ad groups at the same time, so attach at one level only. Audience ids
  come from the `audience_id` field of the Audiences
  table. Performance Max campaigns take audiences only as exclusions.

There are no ad editing actions on Microsoft Ads: create a new ad and pause
the old one. A new ad group starts with no keywords: add them with `push_keywords` before
enabling it.

Campaign and ad group status, budget, `set_max_cpc` and `create_ad_group`
accept an id or a name (the action resolves `campaign_name` / `ad_group_name`
at execution time); ad, keyword, negative keyword, audience list and targeting, and ad creation
actions need numeric ids: read them with `get_data` first when the user names
the item instead of giving its id. If the target is ambiguous (e.g. "the
underperforming ad group"), read and rank first, then confirm the specific one.

Budget mechanics:

- Amounts are in the account currency **major unit**, not cents or micros.
- `set_campaign_budget` sets an **absolute** value, not a delta. To "raise by
  20%", read the current daily budget first (via `get_data`), compute the new
  absolute amount, and set that.
- Before setting a budget, be ready to check the shared-budget response: if
  `execute_action` reports sibling campaigns sharing the budget, tell the user
  which other campaigns would be affected and get their explicit go-ahead
  before retrying with `apply_to_shared_budget=true`.

Write workflow, every time:

1. Identify the target campaign (and ad group or ad, if applicable) by id or
   name. For negatives, check the search terms report first and leave out
   terms that match the account's own keywords or brand.
2. Build the exact params from the `list_actions` schema.
3. **Show the user the concrete change and ask them to confirm**, e.g.
   "Pause ad group 'Brand Terms' in campaign 'Q3 Sale'?" or "Set campaign
   'Q3 Sale' daily budget to $75.00?".
4. Only after an explicit yes, call `execute_action` and report the result,
   including any shared-budget side effects or skipped keywords it reports.

Any action can come back as a preview with a `confirmation_token` instead of
running. The `affects_spend` flag in `list_actions` shows which ones can:
budget and bid changes, audience targets, enabling or creating items, and
others such as `upload_customer_list` and `update_keywords`. When a result
carries a `confirmation_token`, nothing has changed yet. Show the preview and
wait for an explicit yes to it. Then call `execute_action` again with the same
connector, action, account and params plus the token. The token is valid for
10 minutes and one call. Report the change as done only from the result of
that second call.

If the user says "pause the worst-performing ad group", first do the read +
ranking, then name the specific ad group and confirm before pausing. Don't
act on the strength of the aggregate alone.

## 4. Reference the user's data, don't fabricate

If a tool returns an error (unknown field/connector/account), call the
relevant discovery tool (`get_fields`, `get_connectors`, `list_actions`) and
retry with correct ids. Never fill gaps with made-up numbers, campaign names,
or ad group names.
