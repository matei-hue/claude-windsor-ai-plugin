---
name: shopify
description: Analyze and update a Shopify store through Windsor.ai. Use when the user asks about Shopify orders, sales, revenue, average order value, refunds, products, variants, inventory, customers or discounts, or wants to update a product (title, description, price, status, tags), set stock at a location, or mark an order fulfilled with a tracking number. Do not use for other stores (WooCommerce, BigCommerce, Amazon).
---

# Shopify via Windsor.ai

Shopify data and write actions are on the `shopify` connector.

## Reading
- Call `get_connectors` for the connected store, then `get_fields` for field ids. Never guess field ids.
- Orders and products are separate tables in `get_fields`. Product ids, variant ids, inventory item ids and location ids come from the Products table; order ids from the Orders table.
- Revenue is in the store currency. Say whether figures are gross or net of refunds and discounts.

## Write actions
Call `list_actions` for `shopify` and build params from the returned schema. The core actions are:
- `update_product`: change the given fields of a product or variant (title, description, price, status, tags). `tags` replaces all tags of the product. Status is ACTIVE, DRAFT, ARCHIVED or UNLISTED.
- `update_inventory`: set the available stock of a variant at one location. Shopify refuses the change if the stock changed after the action read it, for example by a sale. The result holds the previous value, so a change can be reverted by setting that value again.
- `fulfill_order`: mark all unfulfilled items of an order as fulfilled with a tracking number; `notify_customer` decides whether Shopify emails the customer

Newer actions, such as adding or removing tags on orders, customers and products, managing manual collections, and creating or ending discounts, are available when `list_actions` returns them. Never offer an action that `list_actions` does not return.

## Rules
- Resolve each product, variant or order with a `get_data` read first, so a change points at ids, not names.
- Show the record, its id, the old and new values, and wait for an explicit yes before `execute_action`.
- Say before fulfilling an order whether the customer will get Shopify's shipping email.
- Stock is an absolute value. For a relative change (add 2, remove 5), read the current stock, compute the new value and confirm both. If Shopify refuses the change because the stock changed in the meantime, read the stock again, recompute the new value from the new stock (stock 9 after a sale, plus 2, is 11, not the 12 approved before) and confirm the new value before you repeat the call. If a call gets no answer, read the stock before repeating it.

## Hand-offs
- Reports across stores -> /ecommerce-insights
- Other confirmed changes -> /ecommerce-manage
- Connecting a store -> /windsor-connect
