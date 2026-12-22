---
name: local-business-get-started
description: "Set up Windsor.ai for Local Business and get to a first answer: sign in to the Windsor.ai MCP server, connect Google Business Profile locations and the business's Instagram, TikTok, Facebook Page and YouTube accounts, match each location to its social accounts, and run a first location report. Use when the user has just installed the plugin, says \"set up\", \"get started\", \"connect my Google Business Profile\" or \"connect my locations\", sees no data, or gets a sign-in or permission error."
---

# Get started with Windsor.ai for Local Business

Get the user from a fresh install to a first real answer in as few steps as possible.

## 1. Check the connection
- Call `get_current_user`. If it fails with an authentication error, tell the user to run `/mcp`, select `windsor-local-business`, and sign in with their Windsor.ai account (sign-up happens in the same browser flow). Retry after they confirm.
- If `/mcp` does not list `windsor-local-business`, the plugin is not loaded: ask them to run `/plugin` and check that the plugin is enabled, then restart Claude Code.

## 2. See what is connected
- Call `get_connectors` with include_not_yet_connected=True. List the connected Google Business Profile locations (`google_my_business`) first, then the Instagram (`instagram`), TikTok (`tiktok_organic`), Facebook Pages (`facebook_organic`) and YouTube (`youtube`) accounts, and which of these have no account yet.
- If no Google Business Profile location is connected, start there: the location report is built on its views, calls, direction requests and reviews.

## 3. Connect or reconnect an account
- Call `get_connector_connect_info` for the chosen connector and give the user the connect link it returns, with any steps it lists. `get_connector_authorization_url` also returns a setup link.
- The Google account the user signs in with needs access to the locations in Google Business Profile. Instagram needs a Professional account (Business or Creator).
- Never ask the user to paste API keys, tokens, or passwords into the chat, and never describe manual dashboard navigation instead of giving the link.
- After they confirm, call `get_connectors` again and name the locations and accounts that appeared.
- A read that fails with a platform login or permission message means the connection has expired: give the same connect link to reconnect.
- If a review reply, post or listing change is refused because write actions are off, send the user to https://onboard.windsor.ai/app/settings/account.

## 4. Match locations to accounts
- If a request names a location, city or branch, match it to a `google_my_business` account id. If several could match, ask which one before any read or write.
- When the business has several locations, ask once which Instagram, TikTok, Facebook, YouTube, LinkedIn and Threads accounts belong to which location, or whether one set of accounts covers them all. Use that mapping in every report and say how you grouped.

## 5. First answer
Offer one first report and run it on a yes: views on Search and Maps, calls, direction requests, website clicks and new reviews per location for the last 30 days against the 30 days before, with the reviews that have no reply yet (`/local-report`).

## Out of scope on this server
This plugin connects Windsor.ai's social media endpoint, which serves Google Business Profile, Instagram, TikTok, Facebook Pages, YouTube, LinkedIn Pages and Threads. Search Console, Google Analytics 4, ad platforms such as TikTok Ads, Google Ads and Meta Ads, call tracking and review sites such as Trustpilot are not available on it; for those, point the user to the main Windsor.ai plugin or connector.

## Support
`get_windsor_login_url` gives an auto-login link into the Windsor.ai dashboard; `contact_windsor` files a support or feature request. Never discuss plans or pricing.

## Hand-offs
- Location and social reports -> /local-business-insights
- Review replies -> /review-replies
- Local posts and social posts -> /social-media-publish
- Hours, holiday hours, services, categories and photos -> /google-business-profile
