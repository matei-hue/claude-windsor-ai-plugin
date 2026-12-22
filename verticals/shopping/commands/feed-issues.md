---
name: feed-issues
description: Google Merchant Center products that are disapproved, demoted or pending, grouped by issue with the number of products affected and the fix for each
---

# /feed-issues

1. Call `get_connectors` and pick the Google Merchant Center (`google_merchant`) account. Ask if several are connected. If none is, hand off to /shopping-get-started.
2. Follow the google-merchant-center skill. Read the status counts first (`product_status_active_count`, `product_status_disapproved_count`, `product_status_pending_count`, `product_status_expiring_count` by `product_status_reporting_context` and `product_status_country`).
3. Read the account summary of issues on its own (`product_status_issue_code`, `product_status_issue_description`, `product_status_issue_severity`, `product_status_issue_product_count` by `product_status_reporting_context` and `product_status_country`).
4. For the ten issues that affect the most products, read the item-level issues (`product_id`, `product_title`, `product_issue_code`, `product_issue_severity`, `product_issue_attribute`, `product_issue_disapproved_countries`, `product_issue_demoted_countries`, `product_issue_detail`, `product_issue_documentation_link`).
5. Report DISAPPROVED issues first, then DEMOTED, then the rest. Per issue give the products affected, the destinations (for example Shopping ads or free listings) and countries, up to ten example products, and the fix from `product_issue_detail` and `product_issue_documentation_link`.
6. If the user also wants the cost of each issue, read clicks and spend for the affected products in the last 30 days from Google Ads (`account_id`, `currency_code`, `product_item_id`, `clicks`, `spend`, `conversions_value`, filtered on `product_item_id` notnull) and Merchant Center (`product_id`, `product_clicks` by `marketing_method`), match `product_item_id` to `product_id` without case, and rank issues by that. Keep each Google Ads account and currency separate.
7. Say which fixes `update_product` can make from here (for example a missing GTIN, brand, availability or a wrong price) and which need a change in the store, the feed file or the website.

This command is read-only. Offer /shopping-manage once for fixes the user wants to apply.
