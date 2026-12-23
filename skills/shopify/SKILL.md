---
name: shopify
description: Analyze and update a Shopify store through Windsor.ai. Use when the user asks about Shopify orders, sales, revenue, average order value, refunds, products, variants, inventory, customers or discounts, or wants to update a product (title, description, price, status, tags), set stock at a location, mark an order fulfilled with a tracking number, create, end or delete a discount, create a manual collection or add and remove its products, or add or remove tags on orders, customers, products or draft orders. Do not use for other stores (WooCommerce, BigCommerce, Amazon).
---

# Shopify via Windsor.ai

Shopify data and write actions are on the `shopify` connector.

## Reading
- Call `get_connectors` for the connected store, then `get_fields` for field ids. Never guess field ids.
- Orders and products are separate tables in `get_fields`. Product ids, variant ids, inventory item ids and location ids come from the Products table; order ids from the Orders table.
- Revenue is in the store currency. Say whether figures are gross or net of refunds and discounts.

## Write actions
Call `list_actions` for `shopify` and build params from the returned schema. It offers:
- `update_product`: change the given fields of a product or variant (title, description, price, compare-at price, status, tags). `tags` replaces all tags of the product. Status is ACTIVE, DRAFT, ARCHIVED or UNLISTED. Prices need `variant_id`.
- `update_inventory`: set the available stock of a variant at one location. Shopify refuses the change if the stock changed after the action read it, for example by a sale. The result holds the previous value, so a change can be reverted by setting that value again.
- `fulfill_order`: mark all unfulfilled items of an order as fulfilled with a tracking number; `notify_customer` decides whether Shopify emails the customer. It refuses an order whose open items are at more than one location.
- `create_discount`: a percentage or fixed-amount discount, `kind` code or automatic, applying to all products, chosen collections or chosen products (up to 250 ids)
- `deactivate_discount`: end a discount now and keep its history
- `delete_discount`: delete a discount with its codes and history; cannot be undone
- `create_collection`: create a manual collection (unpublished), optionally with up to 250 products; smart collections are not supported
- `add_products_to_collection`, `remove_products_from_collection`: up to 250 products per call, manual collections only
- `add_tags`, `remove_tags`: add or remove 1 to 50 tags on up to 100 orders, customers, products or draft orders, keeping their other tags

Never offer an action that `list_actions` does not return.

## Rules
- Resolve each product, variant or order with a `get_data` read first, so a change points at ids, not names.
- Show the record, its id, the old and new values, and wait for an explicit yes before `execute_action`.
- Say before fulfilling an order whether the customer will get Shopify's shipping email.
- Stock is an absolute value. For a relative change (add 2, remove 5), read the current stock, compute the new value and confirm both. If Shopify refuses the change because the stock changed in the meantime, read the stock again, recompute the new value from the new stock (stock 9 after a sale, plus 2, is 11, not the 12 approved before) and confirm the new value before you repeat the call. If a call gets no answer, read the stock before repeating it.
- A new discount is usable at once (or from `starts_at`); `kind` automatic applies to every eligible cart, and without `ends_at` it never ends. Say both in the confirmation.
- Offer `deactivate_discount` before `delete_discount`, and say that a delete cannot be undone.
- Every Shopify write needs a write scope (for example write_products, write_inventory, write_discounts) that only a store connected with its own Shopify app can grant. On a missing permission, say the store must be connected through its own Shopify app.

## Hand-offs
- Reports across stores -> /ecommerce-insights
- Other confirmed changes -> /ecommerce-manage
- Connecting a store -> /windsor-connect
