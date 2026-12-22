---
name: shopping-manage
description: "Make confirmed changes to product feeds and Shopping campaigns through Windsor.ai: update Google Merchant Center product attributes (title, description, price, sale price, availability, GTIN, brand, product type, custom labels), pause products in ads, add or delete products and create API data sources; include or exclude products and set bids in Google Ads Standard Shopping product groups; add or remove negative keywords, set budgets and target ROAS, and pause or enable campaigns and ad groups on Google Ads and Microsoft Ads; pause, enable and set budgets on Meta Ads campaigns and ad sets; update Shopify and WooCommerce products. Use when the user wants to fix, pause, exclude, set, raise, lower, add or delete something. Always read first, confirm the exact change, then execute. Do not use for reporting only."
---

# Manage feeds and Shopping campaigns

Make confirmed changes through Windsor.ai. Write actions exist on Google Merchant Center (`google_merchant`), Google Ads (`google_ads`), Meta Ads (`facebook`), Microsoft Ads (`bing`), Shopify (`shopify`) and WooCommerce (`woocommerce`). Google Analytics 4 has none, and Google Search Console has only read actions. The exact set is whatever `list_actions` returns for the connector; it changes over time, so never assume an action exists. The google-merchant-center, google-ads, facebook-ads, microsoft-ads, shopify and woocommerce skills describe each platform's actions and units.

## Non-negotiable contract
- Every write follows read, propose, confirm, execute. Never call `execute_action` without an explicit yes to the specific change.
- Do not improvise a write with a different tool. If `list_actions` has no matching action, say so and offer the dashboard link from `get_windsor_login_url`.
- One change per confirmation. For a batch, list every item and get one explicit approval for that exact list.

## Which fix goes where
- **A product is disapproved or has a wrong attribute** (title, description, link, image, price, sale price, availability, condition, brand, GTIN, MPN, Google product category, product type, custom label): `update_product` on `google_merchant`, following section 3 of the google-merchant-center skill to pick the API data source. If the product comes from a file feed or an app, the change needs a supplemental API data source; propose `create_data_source` as its own step when none exists. Values in a supplemental source override the feed until they are removed, so say that the next feed upload does not undo the change.
- **A product should stop showing in ads:** `update_product` with `pause` set to `ADS` (or `ALL` to also leave free listings). This pauses the product in every Google ads campaign that shows it, Shopping and Performance Max alike. `pause` set to `NONE` ends it.
- **A product should stop showing in one Standard Shopping ad group:** `subdivide_product_group` on `google_ads` to exclude it by item id, or `update_product_group_bids` to lower its bid (Manual CPC only, bids in micros). Splitting a unit group gives it a new criterion id and no history: say so. `remove_product_group` undoes a split. None of these work on Performance Max.
- **Products are added or removed:** `insert_product` or `delete_product` on an API data source. `delete_product` on a primary source removes the whole product.
- **Search terms waste Shopping spend:** `push_negative_keywords` on `google_ads` (campaign, ad group or shared list) or `bing`; `remove_negative_keywords` undoes it.
- **A campaign, ad group or ad set spends too much:** `set_campaign_budget`, `pause_campaign` or `pause_ad_group` on `google_ads` and `bing`; `set_target_roas` on `google_ads`; `set_campaign_budget`, `set_adset_budget`, `pause_campaign` or `pause_adset` on `facebook`.
- **The store has the wrong data:** `update_product` on `shopify` or `woocommerce`. A store change reaches Merchant Center only when the feed is next fetched from the store.

## Workflow
1. Call `get_connectors` to find the connector and account; ask if several accounts match.
2. Resolve the target with a `get_data` read so the change points at an id, not a name: for Merchant Center `product_id`, `product_content_language`, `product_feed_label`, `product_data_source` and the current value; for product groups `ad_group_id`, `criterion_id`, `ad_group_criterion_listing_group_type`, `ad_group_criterion_listing_group_parent_ad_group_criterion`, `ad_group_criterion_listing_group_case_value_product_item_id_value`, `ad_group_criterion_cpc_bid_micros` and `ad_group_criterion_negative`.
3. Call `list_actions` for the connector and build the params from the returned JSON schema.
4. Show the concrete change: the item, its id, the current value, the new value and, for Merchant Center, the data source it is written to. Ask for confirmation.
5. After an explicit yes, call `execute_action` once and report the result, including anything the platform returned.

## Rules that prevent wrong writes
- Budgets, bids and targets are absolute values, not deltas: read the current value, compute the new one, and set that.
- Units: Google Ads budgets and bids are in micros (50.00 = 50000000) and target ROAS is a ratio (4.0 = 400%); Meta Ads budgets are in the currency's minor unit (5000 = 50.00 USD), except currencies without cents such as JPY; Microsoft Ads uses the major unit. Show the user's amount and the value sent.
- `list_actions` marks the actions that can change spend (`affects_spend`), such as enabling a campaign or ad group, budgets, bids, target ROAS and product group changes. When `execute_action` returns a preview with a `confirmation_token` instead of running, show the preview, and only after the user approves it call `execute_action` again with that token.
- Never invent a GTIN, price or other product data. Use values the user gives or that the account returns.
- Merchant Center shows a product change after a few minutes; say so.
- If `execute_action` reports that write actions are not enabled for the account, send the user to https://onboard.windsor.ai/app/settings/account, then retry after they confirm. On a missing permission, hand off to /shopping-get-started to reconnect the account.

## Hand-offs
- Reports, rankings and feed checks -> /shopping-insights
- Connecting, reconnecting or adding an account -> /shopping-get-started

## Answer with evidence
State what changed, on which account and item, and the value before and after. Never claim a change succeeded without the `execute_action` result.
