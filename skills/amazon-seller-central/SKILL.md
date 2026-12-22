---
name: amazon-seller-central
description: Analyze Amazon Seller Central sales and update listings through Windsor.ai. Use when the user asks about Amazon sales, orders, units, revenue, sessions or conversion by ASIN or SKU, inventory, or listing quality, or wants to update the title, description, bullet points, price, Amazon Business price, quantity discounts or images of an existing listing. Do not use for Amazon Ads spend and campaigns (those are on the `amazon_ads` connector; use /windsor-insights) or other stores.
---

# Amazon Seller Central via Windsor.ai

Amazon Seller Central data is on the `amazon_sp` connector.

## Reading
- Call `get_connectors` for the connected seller account and marketplaces, then `get_fields` for field ids. Never guess field ids.
- Sales and traffic reports, orders and inventory are separate groups of fields; keep one report per call.
- Money fields are in the marketplace currency. Keep marketplaces with different currencies separate.

## Write action
Call `list_actions` for `amazon_sp` and build params from the returned schema. Today it offers:
- `update_listing`: update editable attributes of an existing listing, identified by seller SKU. Provide only the fields to change:
  - `title`, `description`, and `bullet_points`, which replaces the entire list (send every bullet to keep; it cannot be empty)
  - `price` (standard offer price) and `business_price` (Amazon Business only, the standard price stays), both in the marketplace currency
  - `quantity_discounts`: up to 5 business tiers by `lower_bound`, with `quantity_discount_type` fixed (unit price) or percent (off the business price); an empty list removes them. Business prices and quantity discounts need a seller enrolled in Amazon Business. Quantity discounts apply to the business price, so on a listing without one set `business_price` first.
  - `main_image_url` and `other_image_urls` (up to 8, in gallery order): public http(s) links to the image file; use a new link to change an image

It cannot create listings or manage Amazon Ads.

## Rules
- Read the current listing first and show the old and new text side by side before asking for a yes.
- Amazon processes a listing change asynchronously: success means Amazon accepted the update, not that it is live. It can still reject it later, for example an image it cannot download. Report what `execute_action` returned and suggest checking the listing in Seller Central.
- For a price change, show the old and new price with the currency.

## Hand-offs
- Reports across stores -> /ecommerce-insights
- Connecting an account -> /windsor-connect
