---
name: merchant-center-issues
description: Google Merchant Center products with errors or disapprovals, grouped by issue, with the fix for each
---

# /merchant-center-issues

1. Call `get_connectors` and pick the Google Merchant Center account. Ask if several are connected.
2. Read field ids with `get_fields`, then read the issues in two calls (one table per call):
   - Totals per issue: `product_status_issue_code`, `product_status_issue_description`, `product_status_issue_severity`, `product_status_issue_product_count`, `product_status_reporting_context` and `product_status_country`.
   - Affected products: `product_id`, `product_title`, `product_issue_code`, `product_issue_description`, `product_issue_detail`, `product_issue_severity`, `product_issue_attribute`, `product_issue_disapproved_countries`, `product_issue_demoted_countries` and `product_issue_documentation_link`. Each row is one issue of one product.
   Add `account_id` and `account_name` to both reads when several accounts are connected.
3. Group the issues by code and severity, with the number of products affected, the countries, and whether they disapprove or demote products in Shopping ads (SHOPPING_ADS), free listings (FREE_LISTINGS) or both. List up to ten example products per issue from the second read.
4. For each issue, give the fix from `product_issue_detail`, the attribute it names and `product_issue_documentation_link`, and say which fixes `update_product` can make from here.

This command is read-only. Offer the ecommerce-manage skill once for fixes the user wants to apply.
