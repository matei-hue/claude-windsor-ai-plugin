---
name: low-stock
description: Products running low on stock, with days of stock left at the current sales rate
---

# /low-stock

1. Call `get_connectors` and pick the store (Shopify, WooCommerce, BigCommerce or Amazon Seller Central). Ask if several are connected.
2. Read current stock per product or variant, and units sold over the last 30 days.
3. Days of stock left = stock / (units sold in 30 days / 30). If a product sold no units in the period, do not divide: give it no days-left value and mark it "no sales in the period". List products with fewer than 14 days left (or the threshold the user gives), sorted by days left, and products already out of stock that sold in the period.
4. Show product, variant, location where the store has one, stock, units sold, days left.

This command is read-only. If the user wants to update stock, hand off to the ecommerce-manage skill.
