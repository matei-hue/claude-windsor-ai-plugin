---
name: merchant-center-issues
description: Google Merchant Center products with errors or disapprovals, grouped by issue, with the fix for each
---

# /merchant-center-issues

1. Call `get_connectors` and pick the Google Merchant Center account. Ask if several are connected.
2. Follow the google-merchant-center skill to read product status and item-level issues.
3. Group the issues by type, with the number of products affected and whether they block Shopping ads, free listings or both. List up to ten example products per issue.
4. For each issue, say how to fix it, and which fixes `update_product` can make from here.

This command is read-only. Offer the ecommerce-manage skill once for fixes the user wants to apply.
