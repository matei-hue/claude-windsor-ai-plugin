---
name: video-get-started
description: Set up Windsor.ai for YouTube & Video and get to a first answer - sign in to the Windsor.ai video MCP server, connect a YouTube channel or follow public YouTube channels, resolve which channel a request means, and run a first channel report. Use when the user has just installed the plugin, says "set up", "get started" or "connect my YouTube channel", sees no data, or hits a sign-in error.
---

# Get started with Windsor.ai for YouTube & Video

Get the user from a fresh install to a first real answer in as few steps as possible.

## 1. Check the connection
- Call `list_connected_accounts`. If it fails with an authentication error, tell the user to run `/mcp`, select `windsor-video`, and sign in with their Windsor.ai account (sign-up happens in the same browser flow). Retry after they confirm.
- If `/mcp` does not list `windsor-video`, the plugin is not loaded: ask them to run `/plugin` and check that the plugin is enabled, then restart Claude Code.

## 2. See what is connected
`list_connected_accounts` returns the accounts of five sources: the user's own YouTube channels (`youtube`), public YouTube channels they follow (`youtube_public`), and Instagram (`instagram`), TikTok (`tiktok_organic`) and Facebook Pages (`facebook_organic`). Name what is connected. The reports on this server read YouTube only; Instagram, TikTok and Facebook accounts can be listed and connected here, and their reports are in the Windsor.ai for Social Media plugin.

## 3. Connect a channel
- Call `get_connect_url` with the source (`youtube` for the user's own channel, `youtube_public` to follow a public channel such as a competitor) and give the user the link it returns together with any `notes` it returns, such as which Windsor.ai or Google (Brand) account to sign in with.
- Never ask the user to paste API keys, tokens, or passwords into the chat.
- After they confirm, call `list_connected_accounts` again and name the channel that appeared.

## 4. Resolve the channel
If a request names a channel, match it to an `account_id` from `list_connected_accounts`. For `youtube` that id is not the YouTube channel id (UC...); use the one the tool returns. If several channels could match, ask which one.

## 5. First answer
Offer one first report and run it on a yes: views, watch time, subscribers gained and lost and the top 10 videos of the last 30 days (`/channel-report`).

## Hand-offs
- Any report -> /video-insights
