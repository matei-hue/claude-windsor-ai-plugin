---
name: store-sales
description: Orders, revenue and average order value over time across connected stores, with the best-selling products
---

# /store-sales

1. Call `get_connectors` and list the connected stores and marketplaces (Shopify, Amazon Seller Central, WooCommerce, BigCommerce). Report on the one the user named, or on all of them.
2. For each, read field ids with `get_fields` and call `get_data` for the last 30 days (or the range given): date, account id and name (`account_id`, `account_name`), currency, orders, revenue and units. The currency field is Shopify `order_currency`, WooCommerce `orders__currency`, BigCommerce `orders__currency_code` and Amazon Seller Central `sales_and_traffic_report_by_date__salesbyasin_orderedproductsales_currencycode`.
   Product sales come from order line items, a separate read from the daily totals: Shopify `line_item__product_id`, `line_item__title`, `line_item__quantity` and `line_item__net_sales`; WooCommerce `orders__line_items__product_id`, `orders__line_items__name`, `orders__line_items__quantity` and `orders__line_items__total`; BigCommerce `order_products__product_id`, `order_products__name`, `order_products__quantity` and `order_products__total_inc_tax`; Amazon Seller Central `sales_and_traffic_report_by_date__childasin`, `sales_and_traffic_report_by_date__salesbyasin_unitsordered` and `sales_and_traffic_report_by_date__salesbyasin_orderedproductsales_amount`. Add `account_id`, `account_name` and the currency field to this read too, and rank products within each store and currency. Confirm each id with `get_fields`.
3. Show one table per store by day or week: orders, revenue, average order value (revenue / orders). End with totals per currency.
4. List the ten best-selling products per store by revenue, with units.
5. State the currency and whether revenue is gross or net of refunds. Never add revenue across currencies.

This command is read-only.
