---
name: store-sales
description: Orders, revenue and average order value over time across connected stores, with the best-selling products
---

# /store-sales

1. Call `get_connectors` and list the connected stores and marketplaces (Shopify, Amazon Seller Central, WooCommerce, BigCommerce). Report on the one the user named, or on all of them.
2. For each, read field ids with `get_fields` and call `get_data` for the last 30 days (or the range given): date, orders, revenue, units.
3. Show one table per store by day or week: orders, revenue, average order value (revenue / orders). End with totals per currency.
4. List the ten best-selling products per store by revenue, with units.
5. State the currency and whether revenue is gross or net of refunds. Never add revenue across currencies.

This command is read-only.
