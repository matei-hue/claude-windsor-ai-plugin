---
name: amazon-seller-central
description: Analyze Amazon Seller Central sales and update listings through Windsor.ai. Use when the user asks about Amazon sales, orders, units, revenue, sessions or conversion by ASIN or SKU, inventory, or listing quality, or wants to update the title, description, bullet points or other attributes of an existing listing. Do not use for Amazon Ads spend and campaigns (those are on the `amazon_ads` connector; use /windsor-insights) or other stores.
---

# Amazon Seller Central via Windsor.ai

Amazon Seller Central data is on the `amazon_sp` connector.

## Reading
- Call `get_connectors` for the connected seller account and marketplaces, then `get_fields` for field ids. Never guess field ids.
- Sales and traffic reports, orders and inventory are separate groups of fields; keep one report per call.
- Money fields are in the marketplace currency. Keep marketplaces with different currencies separate.

## Write action
Call `list_actions` for `amazon_sp` and build params from the returned schema. Today it offers:
- `update_listing`: update editable attributes of an existing listing, identified by seller SKU. Provide only the fields to change. `bullet_points` replaces the entire list of bullet points.

It cannot create listings, change prices outside the listing attributes it accepts, or manage Amazon Ads.

## Rules
- Read the current listing first and show the old and new text side by side before asking for a yes.
- Amazon can take a while to apply a listing change and may reject it; report what `execute_action` returned.

## Hand-offs
- Reports across stores -> /ecommerce-insights
- Connecting an account -> /windsor-connect
