---
name: compare-store-periods
description: This period against the previous one for every connected store - orders, revenue, average order value and units, with what moved most
---

# /compare-store-periods

1. Call `get_connectors` and list the connected stores and marketplaces.
2. For each, call `get_data` twice: the last 30 days and the 30 days before (or the periods the user gives), with `account_id`, `account_name`, the currency field (Shopify `order_currency`, WooCommerce `orders__currency`, BigCommerce `orders__currency_code`, Amazon Seller Central `sales_and_traffic_report_by_date__salesbyasin_orderedproductsales_currencycode`), orders, revenue and units.
   For the products whose revenue changed most, also read product sales for both periods in a separate call. Use the line item fields: Shopify `line_item__product_id`, `line_item__title`, `line_item__quantity` and `line_item__net_sales`; WooCommerce `orders__line_items__product_id`, `orders__line_items__name`, `orders__line_items__quantity` and `orders__line_items__total`; BigCommerce `order_products__product_id`, `order_products__name`, `order_products__quantity` and `order_products__total_inc_tax`; Amazon Seller Central `sales_and_traffic_report_by_date__childasin`, `sales_and_traffic_report_by_date__salesbyasin_unitsordered` and `sales_and_traffic_report_by_date__salesbyasin_orderedproductsales_amount`. Add `account_id`, `account_name` and the currency field to this read too. Confirm each id with `get_fields`.
3. Show one table: store | currency | orders | change % | revenue | change % | average order value | change %.
4. Add two or three sentences on what moved most, and the five products per store whose revenue changed most. Never add revenue across currencies.

This command is read-only.
