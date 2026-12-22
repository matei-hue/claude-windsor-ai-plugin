---
name: amazon-ads
description: Analyze and manage Amazon Ads (Sponsored Products, Sponsored Brands, Sponsored Display) through Windsor.ai. Use when the user asks about their Amazon Ads performance (spend, clicks, impressions, sales, purchases, ACoS, ROAS by campaign, ad group, keyword, target, search term, placement or advertised product), or when they want to pause or enable a Sponsored Products campaign, change its daily budget, change keyword or product target bids, add keywords or negative keywords, pause or archive keywords and targets, or set placement bid adjustments (Top of Search, Product Pages, Rest of Search). Do not use for Amazon Seller Central or Vendor Central orders and listings, or for other ad platforms.
---

# Amazon Ads via Windsor.ai

Windsor.ai exposes Amazon Ads data (read) and Sponsored Products
campaign, keyword, bid and placement actions (write) through MCP tools. The connector id is
`amazon_ads`. Pass `amazon_ads` as the connector on every tool call.

Golden rules:

- **Never guess field, account, action, or option names.** They come from
  `get_fields`, `get_connectors`, `list_actions`, and `get_options`. Call those
  first; do not invent identifiers.
- **Reads are safe; writes change live ad spend.** Only call `execute_action`
  after the user has confirmed the specific change.
- Report numbers the user asked for, concisely. Don't dump raw rows unless asked.

## 1. Check what is connected

Call `get_connectors` to see which Amazon Ads accounts (advertising profiles)
are connected. If none are connected, call `get_connector_authorization_url`
(or `get_connector_connect_info`) and give the user the setup link.

One Amazon login can hold several profiles, one per marketplace. If the user
names a marketplace or brand, match it to an account id; if the request is
ambiguous, ask which one.

## 2. Reading performance data

Amazon Ads fields are grouped by report, and each field id starts with its
report prefix. Examples (always confirm with `get_fields`):

- `sponsored_products_campaign__*`: campaign, campaign status, daily budget,
  cost, clicks, impressions, ACoS, ROAS, attributed sales and conversions at
  1, 7, 14 and 30 days
- `sponsored_products_search_term__*`: search term, keyword text, match type,
  campaign and ad group, cost, clicks, purchases and sales at 1, 7, 14 and 30 days
- `sponsored_products_targeting__*`, `sponsored_products_placement__*`,
  `sponsored_products_advertised_product__*`
- Sponsored Brands and Sponsored Display have their own report families
  (for example `sponsored_brands_search_term__*`,
  `sponsored_display_campaign__*`); their set differs from Sponsored
  Products, so check `get_fields`
- shared fields without a prefix: `date`, `account_name`, `account_id`,
  `marketplace`, `ad_type`

Recipe:

1. Call `get_fields` for `amazon_ads` and pick the report prefix that matches
   the question (campaign, search term, targeting, placement, product).
2. Call `get_data` with fields from that one prefix plus shared fields such as
   `date` or `account_name`. Keep each call to one report so the rows stay
   comparable; run a second call for a second report.
3. Use the date range the user gave, or a preset such as `last_30d`, and say
   which one you used.

Metric notes:

- **Attribution windows:** Sponsored Products sales, purchases and units come in 1, 7, 14 and 30
  day versions (Sponsored Brands and Sponsored Display fields carry fewer
  windows; read the field descriptions). Pick one window, name it in the answer, and use the same one
  across campaigns.
- **ACoS** = ad spend / ad-attributed sales. **ROAS** = ad-attributed sales /
  ad spend. The Sponsored Products `__acos` and `__roas` fields use 14-day
  sales (for Sponsored Brands and Sponsored Display, check the field
  description). For any other window, compute them from cost and the matching sales
  field (for example `sponsored_products_campaign__attributedsales7d`), and say which window you used.
- Money fields are in the profile's currency. Profiles in different
  marketplaces can use different currencies: never add them together.
- Ad-attributed sales are not total store sales. For TACoS (ad spend / total
  sales), total sales come from Amazon Seller Central (`amazon_sp`), which this
  plugin's server does not serve. Say so, and point the user to the main
  Windsor.ai connector, which reads both.

## 3. Managing campaigns, keywords and bids (write actions)

Call `list_actions` for `amazon_ads` first for the exact ids and schemas. The
current set covers **Sponsored Products only**:

- **Campaign status:** `pause_campaign` / `enable_campaign` (needs
  `campaign_id`), each reversible via its counterpart.
- **Campaign budget:** `set_campaign_budget` (needs `campaign_id` and
  `budget`): the **daily** budget. Sponsored Products has no lifetime budget.
- **Bids:** `set_keyword_bid` (list of `keyword_id` + `bid`) for keywords and
  `set_target_bid` (list of `target_id` + `bid`) for product targets (ASIN,
  category and auto-targeting clauses). Both take up to 1,000 items.
- **Keywords:** `add_keywords` adds positive keywords to an ad group, each with
  `keyword_text`, `match_type` (BROAD, PHRASE or EXACT, default BROAD) and a
  `bid`. New keywords start **enabled**, so they spend at once.
- **Keyword and target state:** `set_keyword_state` with `entity` `keyword` or
  `target` and a list of `id` + `state` (`enabled`, `paused`, `archived`).
  **Archiving cannot be undone in Amazon**; use `paused` unless the user asks
  to archive, and say this in the confirmation.
- **Negative keywords:** `add_negative_keywords` / `remove_negative_keywords`
  at `level` `campaign` (with `campaign_id`) or `ad_group` (with `ad_group_id`
  and its `campaign_id`), match type EXACT, PHRASE or BROAD (default PHRASE).
  Removing a negative lets the term match again and can raise spend.
- **Placements:** `set_placement_bid_adjustments` sets Top of Search, Product
  Pages and Rest of Search adjustments for a campaign, each a whole percentage
  from 0 to 900 (`50` = bid 50% higher there, `0` removes it). A placement left
  out keeps its current value.

Ids come from the Sponsored Products targeting report:
`sponsored_products_targeting__keyword_id` holds both keyword and target ids,
and `sponsored_products_targeting__keyword_type` says which one a row is. The
same report has `__ad_group_id`, `__campaign_id`, `__bid`, `__keyword`,
`__match_type` and `__ad_keyword_status`. Use it to find the id and the current
bid before any change.

There are no write actions for Sponsored Brands or Sponsored Display, and none
that create campaigns or ad groups. If the user asks for one, say so and offer
the read that supports the decision instead.

Amounts and results:

- Budgets and bids are in the profile's currency **major unit** (`0.75` means
  0.75, not cents). They are absolute values: to "raise bids by 20%", read the
  current `__bid`, compute each new bid, and list them.
- Amazon applies the valid items in a list and rejects the others; report each
  rejected item with Amazon's message. Bid, state and placement results show the
  value before and after, so sending the old value again undoes the change.
- Any action can come back as a preview with a `confirmation_token` instead
  of running. The `affects_spend` flag in `list_actions` shows which ones can:
  budgets, bids, placements, enabling a campaign, adding keywords, and others
  such as `set_keyword_state` and `remove_negative_keywords`. When a result
  carries a `confirmation_token`, nothing has changed yet. Show the preview
  and wait for an explicit yes to it. Then call `execute_action` again with
  the same connector, action, account and params plus the token. The token is
  valid for 10 minutes and one call. Report the change as done only from the
  result of that second call.

Write workflow, every time:

1. Resolve the campaign, ad group, keyword or target to its id with a
   `get_data` read on the matching Sponsored Products report.
2. Build the exact params from the `list_actions` schema.
3. Show the concrete change and ask for confirmation, for example "Lower the
   bid on 'running shoes' (exact, id 123...) in 'Brand - Exact' on the US
   profile from 1.20 to 0.90 USD?" or "Add 'free shipping' as a phrase negative
   to campaign 'Generic - Auto'?"
4. Only after an explicit yes, call `execute_action` and report the result,
   including any rejected items.

## 4. Reference the user's data, don't fabricate

If a tool returns an error (unknown field, connector or account), call the
relevant discovery tool and retry with correct ids. Never fill gaps with
made-up numbers or campaign names.
