---
name: local-report
description: "Location report for the last 30 days: Google Business Profile views on Search and Maps, calls, direction requests, website clicks, top search keywords, new reviews and unanswered reviews per location, with the business's Instagram, TikTok, Facebook Page and YouTube results"
---

# /local-report

1. Call `get_connectors`. If no `google_my_business` location is connected, hand off to /local-business-get-started. If the user named a location, report on that one; otherwise report on each connected location. Use the agreed location-to-social-account mapping, or ask once.
2. For each location, read the Google Business Profile actions for the range the user gave (default: the last 30 days) and for the same number of days before it, as /local-business-insights describes. Leave the last three days out of the comparison or mark them as provisional.
3. Read the search keywords of the last complete month and show the top 10 by users, split into searches for the business name and other searches. Report a thresholded keyword as "fewer than N".
4. Read the reviews created in the range: count, average star rating, how many have no reply and the median reply time. Show the all-time rating and review count next to them, labelled as all-time.
5. Show one table per location: views (Search and Maps), calls, direction requests, website clicks, each with the change against the previous period, then actions per 1,000 views. With several locations, add one comparison table with a row per location.
6. For the social accounts of each location, run the same reads as /social-report for the connected Instagram, TikTok, Facebook Page and YouTube accounts and add their totals and three best posts under the location.
7. End with at most three findings, each with its number, for example a location whose calls fell while views stayed level, or a run of low ratings on one topic. Offer one follow-up: reply to the unanswered reviews (/review-replies) or publish a local post (/publish-post).
