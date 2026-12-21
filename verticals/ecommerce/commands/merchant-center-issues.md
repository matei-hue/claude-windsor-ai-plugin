---
name: merchant-center-issues
description: Google Merchant Center products with errors or disapprovals, grouped by issue, with the fix for each
---

# /merchant-center-issues

1. Call `get_connectors` and pick the Google Merchant Center account. Ask if several are connected.
2. Follow the google-merchant-center skill. Read the account summary (`product_status_issue_code`, `product_status_issue_description`, `product_status_issue_severity`, `product_status_issue_product_count` by `product_status_reporting_context` and `product_status_country`), then the item-level issues (`product_id`, `product_title`, `product_issue_code`, `product_issue_severity`, `product_issue_attribute`, `product_issue_disapproved_countries`, `product_issue_detail`, `product_issue_documentation_link`).
3. Group the issues by code and severity, with the number of products affected and the reporting contexts (for example Shopping ads or free listings) and countries from the summary. List up to ten example products per issue from the item-level read.
4. For each issue, give the fix from `product_issue_detail` and `product_issue_documentation_link`, and say which fixes `update_product` can make from here.

This command is read-only. Offer the ecommerce-manage skill once for fixes the user wants to apply.
