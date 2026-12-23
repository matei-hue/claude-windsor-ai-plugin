---
name: local-business-insights
description: "Report on local businesses and multi-location brands through Windsor.ai: Google Business Profile views on Search and Maps, calls, direction requests, website clicks, bookings and food orders per location; the search keywords that find each location; review volume, star ratings, unanswered reviews and reply time; and the Instagram, TikTok, Facebook Page and YouTube results of the same business. Use for \"how are my locations doing\", \"which branch gets the most calls\", \"what do people search to find us\", \"how many reviews have no reply\", \"did our rating drop\" or a weekly or monthly location report. Read-only."
---

# Local business insights

Read Google Business Profile and social data through Windsor.ai and turn it into a report per location. This skill only reads. Review replies follow /review-replies, posts follow /social-media-publish and listing changes follow /google-business-profile.

## Resolve scope and time
- Call `get_connectors`. Each `google_my_business` account id is one location. Use the location-to-social-account mapping agreed in /local-business-get-started; otherwise ask, or report Google Business Profile per location and social per account.
- Call `get_fields` for each connector before reading and use the exact ids it returns.
- Use the user's range. If none, use the last 30 days against the previous 30 and say so. Google Business Profile performance data for the last few days can still change; leave the last three days out of trend comparisons or mark them as provisional.

## Google Business Profile: actions per location
- Read `date`, `impressions`, `impressions_mobile_maps`, `impressions_mobile_search`, `impressions_desktop_maps`, `impressions_desktop_search`, `call_clicks`, `direction_requests`, `website_clicks`, `business_bookings`, `business_food_orders`, and `business_food_menu_clicks` with the location's account id. Do not use `conversations`: Google shut down Business Profile chat and the field is deprecated.
- `impressions` is the sum of the four Maps and Search splits. `clicks` is `call_clicks` plus `website_clicks`; direction requests are separate. Report calls, direction requests and website clicks one by one, because each means a different next step for the customer.
- Compare locations on actions per 1,000 views as well as totals, so a large branch does not hide a weak one. Name the metric.
- Bookings, food orders and menu clicks exist only for locations that use those features; leave zero-only columns out of the report.

## Search keywords
- Read `search_keyword` with `search_keyword_value` and `search_keyword_threshold`, by month (`year_month`). Google reports keywords per month, so use whole months.
- `search_keyword_value` is the number of unique users who searched the keyword in that month. When a row carries `search_keyword_threshold`, Google counted fewer users than the threshold and the value is 0 or empty; report it as "fewer than N", never as N or 0.
- Split keywords into the business name (branded) and everything else (what customers search when they do not know the business yet). The second group shows which services and areas the location is found for.

## Reviews and rating
- Read `review_id`, `review_star_rating`, `review_comment`, `review_create_time`, `review_reply_comment` and `review_reply_update_time`. Review rows cover reviews created (or updated, depending on the connector's Reviews date filter, see `get_options`) in the range; widen it for older reviews. Google returns no reviews for a location that is not verified, so empty reviews on such a location mean the reviews are not readable, not that there are none.
- New reviews and their average rating come from the rows in the range (`review_count`, `review_average_rating`). The all-time rating and count are `review_average_rating_total` and `review_total_count`. Never present the range average as the location's rating on Google.
- Unanswered reviews have an empty `review_reply_comment`. Reply time is `review_reply_update_time` minus `review_create_time`; it is the time of the latest reply, so an edited reply looks slower than it was. Report the median, not the mean.
- Group low ratings (1 and 2 stars) by the complaint the reviewers repeat, described in plain words. Quote at most a few words per review and leave out reviewer names.

## Social accounts of the business
- For Instagram, TikTok, Facebook Pages, YouTube, LinkedIn Pages and Threads, follow /social-media-insights and the platform skills (/instagram, /tiktok-organic, /facebook-organic, /youtube, /linkedin-pages, /threads) for fields and limits.
- Put social results next to the location's actions by week when the user asks what drove calls or visits. A week with more posts and more calls shows the two moved together; it does not show that the posts caused the calls. Say so.

## Accuracy guardrails
- Never add reach, views or unique counts across platforms; each platform counts them differently.
- Never sum the average rating across locations. A brand-wide rating is the review-count-weighted average of the locations' all-time ratings. Google does not show it.
- If a location or account fails (expired connection, missing permission, no data), name it under "Not read" with the reason and continue.

## Answer with evidence
Lead with the answer, then the location, the date range and the numbers behind it, with one table per question. Keep raw JSON out of the answer unless the user asks for it.

## Out of scope on this server
Search Console queries and clicks, Google Analytics 4, ad spend (TikTok Ads, Google Ads, Meta Ads), call tracking and review sites other than Google are not available on this server; point the user to the main Windsor.ai plugin or connector.
