---
name: wasted-spend
description: Find ad spend that is not converting across all connected ad platforms and fix it after you approve
---

# /wasted-spend

Run the windsor-optimize workflow across every connected ad account for the last 30 days (or the range the user gives): list zero-conversion spend and conversions costing more than twice the account average, propose pauses, budget cuts or negative keywords with the expected saving, and apply only the changes the user explicitly approves, one `execute_action` per change. Any action can come back as a preview with a `confirmation_token` instead of running (the `affects_spend` flag in `list_actions` shows which ones can). Then nothing has changed yet: show the preview, wait for an explicit yes to it, and call `execute_action` again with the same connector, action, account and params plus the token (valid for 10 minutes and one call). Report the change as done only from the result of that second call. For Google Ads search terms, follow `/search-terms`.
