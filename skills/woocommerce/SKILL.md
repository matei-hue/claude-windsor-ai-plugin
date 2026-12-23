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
- `update_product`: change the given fields of a product (name, descriptions, regular and sale price, stock, status). It does not change the variations of a variable product, which hold their own prices and stock. A `regular_price` at or below the current sale price clears the sale price and ends the sale. `stock_quantity` takes effect only when `manage_stock` is true.
- `update_order_status`: move an order to another status (for example processing, completed, cancelled). WooCommerce sends its usual email for the new status. `refunded` records a full refund in WooCommerce but returns no money through the payment gateway, and a later status change keeps that refund; to undo it, delete the refund in the store admin. Any other status is reverted by setting the previous status again.
- `add_order_note`: add a note to an order, private or visible to the customer. A customer note is emailed to the customer. Each call adds a new note; notes are deleted in the store admin.
- `create_coupon`: create a coupon code. Customers can use it at checkout as soon as it exists; change or delete it in the store admin.

## Rules
- Resolve each product or order with a `get_data` read first, so a change points at an id.
- Show the record, its id and the exact change, and wait for an explicit yes before `execute_action`.
- Say whether a status change or a customer note sends the customer an email from the store.
- Before setting `refunded`, say that the customer gets no money back through the payment gateway (issue that refund in the gateway or the store admin) and that undoing it means deleting the refund in the store admin.

## Hand-offs
- Reports across stores -> /ecommerce-insights
- Other confirmed changes -> /ecommerce-manage
- Connecting a store -> /windsor-connect
