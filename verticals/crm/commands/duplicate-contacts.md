---
name: duplicate-contacts
description: Contacts that share an email or a phone number, and contacts with no email, for CRM cleanup
---

# /duplicate-contacts

1. Call `get_connectors` and pick the connected CRM. Ask if several are connected.
2. Read field ids with `get_fields` (contact id, name, email, phone, created date, owner) and call `get_data` for all contacts, or the segment the user names. Without a date range `get_data` reads only contacts of the last 3 days, so set `date_from` on or before the day the CRM account was first used; if nobody knows that day, use `2000-01-01`. Check for truncated or paginated results. Claim full coverage only when the read cannot have missed contacts; otherwise say the list covers contacts created since `date_from`.
3. Group contacts by lowercased email and by phone number with spaces and symbols removed. Skip empty or missing emails and phones when grouping, so contacts without a value never form a group. List each group with two or more contacts, oldest first.
4. List contacts with no email separately.

This command never merges or deletes anything. If the user wants to update a contact, hand off to the crm-manage skill.
