---
name: woocommerce
description: Analyze and update a WooCommerce store through Windsor.ai. Use when the user asks about WooCommerce orders, revenue, products, stock or coupons, or wants to update a product, change an order status, add an order note or create a coupon. Do not use for other stores (Shopify, BigCommerce, Amazon).
---

# WooCommerce via Windsor.ai

WooCommerce data and write actions are on the `woocommerce` connector.

## Reading
- Call `get_connectors` for the connected store, then `get_fields` for field ids. Never guess field ids.
- Revenue is in the store currency. Say whether figures are gross or net of refunds.

## Write actions
Call `list_actions` for `woocommerce` and build params from the returned schema. Today it offers:
- `update_product`: change the given fields of a product
- `update_order_status`: move an order to another status (for example processing, completed, cancelled)
- `add_order_note`: add a note to an order, private or visible to the customer
- `create_coupon`: create a coupon code

## Rules
- Resolve each product or order with a `get_data` read first, so a change points at an id.
- Show the record, its id and the exact change, and wait for an explicit yes before `execute_action`.
- Say whether a status change or a customer note sends the customer an email from the store.

## Hand-offs
- Reports across stores -> /ecommerce-insights
- Other confirmed changes -> /ecommerce-manage
- Connecting a store -> /windsor-connect
