---
name: wasted-product-spend
description: Products in Google Ads, Microsoft Ads and Meta Ads catalog ads that spend without converting, with fixes that run after you approve them
---

# /wasted-product-spend

1. Run the reads of `/product-performance` steps 1 and 2 for the last 30 days, or the range the user gives.
2. List the products with spend and zero purchase conversions, highest spend first, then the products whose cost per purchase is more than twice their account's average cost per purchase, with both numbers. Compare only the same result type: a product's figures labelled "all conversion goals (mixed)" are compared only with the account's mixed average, and say so.
3. Mark as "check first" instead: products with fewer clicks than the account needs on average for one conversion (its total clicks divided by its total conversions of the same result type as step 2: purchases, or all conversion goals for mixed figures), and products the user calls new or seasonal.
4. For the other products, check the feed in Merchant Center (`product_id`, `product_price`, `product_benchmark_price`, `product_availability`, `product_aggregated_status`): a price above the benchmark or a product that is out of stock explains the spend better than the ad.
5. Propose fixes as a numbered list with platform, account, product, id and the exact change, using only what the platform can do here:
   - Google Ads Standard Shopping: exclude the product or lower its bid in the product group (`subdivide_product_group` to exclude it, `update_product_group_bids` to lower its bid; bids need Manual CPC and are in micros).
   - Google Ads Performance Max: no product groups here. Propose pausing the product in ads in Merchant Center (`update_product` with `pause` ADS, which stops it in every Google ads campaign), or a lower budget or target ROAS for the campaign.
   - Microsoft Ads: no product-level actions here. Propose negative keywords, a lower budget or pausing the ad group.
   - Meta Ads: no product-level actions here. Propose a lower ad set budget or pausing the ad set, and say that the product set is changed in Meta Commerce Manager.
   - Feed problems from step 4: the attribute to change with `update_product`.
6. Nothing is changed until the user approves the exact list. Then make each change through /shopping-manage.
