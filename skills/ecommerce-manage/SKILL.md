---
name: ecommerce-manage
description: Make confirmed changes on Shopify, Amazon Seller Central, WooCommerce, Klaviyo and Google Merchant Center through Windsor.ai - update Shopify products and inventory, fulfill orders, create, end and delete discounts, manage manual collections and add or remove tags; update Amazon listings, including price, business price, quantity discounts and images; update WooCommerce products and order status, add order notes and create coupons; create Klaviyo flows and change a flow's status; add, update and delete Google Merchant Center products and create API data sources. BigCommerce is read-only. Use when the user wants to update, create, fulfill, publish or delete something in a store or feed. Always read first, confirm the exact change, then execute. Do not use for reporting only.
---

# Manage e-commerce

Make confirmed changes on connected stores and feeds through Windsor.ai. Write actions exist on Shopify (`shopify`), Amazon Seller Central (`amazon_sp`), WooCommerce (`woocommerce`), Klaviyo (`klaviyo`) and Google Merchant Center (`google_merchant`). BigCommerce (`bigcommerce`) is read-only. The exact set is whatever `list_actions` returns for the connector; never assume an action exists. The shopify, amazon-seller-central, woocommerce, klaviyo and google-merchant-center skills list each platform's actions.

## Non-negotiable contract
- Every write follows read, propose, confirm, execute. Never call `execute_action` without an explicit yes to the specific change.
- Do not improvise a write with a different tool. If `list_actions` has no matching action, say so and offer the dashboard link from `get_windsor_login_url`.
- One change per confirmation. For a batch, list every item and get one explicit approval for the exact list.

## Workflow
1. Call `get_connectors` to find the store or feed; ask if several match.
2. Resolve the target with a `get_data` read (name plus id fields) so the change points at an id, not a name. If several items match, for example the same title or SKU in two stores or two listings, list them and ask which one.
   When the user names the target by performance ("pause the worst product", "discount the slowest sellers"), first read the metric for every candidate in the same store and period, rank them, show the ranking, and let the user confirm which items it names. If the metric is not given, ask which one defines worst or best.
3. Call `list_actions` for the connector and build the params from the returned JSON schema.
4. Show the store or account, the item, its id, the old and new values, and ask for confirmation.
5. After an explicit yes, call `execute_action` once and report the result.

## Rules that prevent wrong writes
- Prices and stock are absolute values. To raise a price by 10 percent, read the current price, compute the new amount and set that.
- Say when a change reaches customers: a fulfilled Shopify order can send a shipping email, a WooCommerce status change or customer note can email the customer, and a Klaviyo flow set to live starts sending.
- Shopify `delete_discount` removes the discount with its codes and history and cannot be undone; offer `deactivate_discount`, which ends it and keeps the history.
- A Shopify discount from `create_discount` is usable by customers as soon as it starts; `kind` automatic applies to every eligible cart, and without `ends_at` it never ends.
- Shopify `fulfill_order` refuses an order whose open items are at more than one location, because one tracking number cannot cover separate shipments.
- A WooCommerce coupon from `create_coupon` works at checkout as soon as it exists, and can be changed or deleted only in the store admin.
- WooCommerce order status refunded records a full refund but returns no money through the payment gateway, and a later status change does not undo it (delete the refund in the store admin).
- Amazon `update_listing` can change the price, business price and quantity discounts; `bullet_points` replaces the whole list; success means Amazon accepted the update for processing, not that it is live.
- Deleting a Google Merchant Center product from a primary API data source removes the whole product from Shopping ads and free listings; from a supplemental source it removes only that source's values and the product stays live. Name the product, its id, the data source and whether it is primary or supplemental in the confirmation, and state that exact outcome. After the call, report the outcome for that source type, never "product deleted" for a supplemental source.
- Price, stock and status changes on Shopify and WooCommerce are live in the store at once; Shopify DRAFT or ARCHIVED and WooCommerce draft or private hide the product from shoppers.
- If `execute_action` reports that write actions are not enabled for the account, send the user to https://onboard.windsor.ai/app/settings/account to turn them on, then retry after they confirm.
- If it reports a missing permission, hand off to /windsor-connect to reconnect the account. For Shopify, every write needs a write scope that only a store connected with its own Shopify app can grant, so the store must be connected through its own Shopify app.

## Hand-offs
- Reporting, rankings, comparisons, trends -> /ecommerce-insights
- Connecting or reconnecting an account -> /windsor-connect

## Answer with evidence
State what changed, in which store and item, and the value before and after. Never claim a change succeeded without the `execute_action` result.
