---
name: compare-store-periods
description: This period against the previous one for every connected store - orders, revenue, average order value and units, with what moved most
---

# /compare-store-periods

1. Call `get_connectors` and list the connected stores and marketplaces.
2. For each, call `get_data` twice: the last 30 days and the 30 days before (or the periods the user gives), with orders, revenue and units.
3. Show one table: store | currency | orders | change % | revenue | change % | average order value | change %.
4. Add two or three sentences on what moved most, and the five products whose revenue changed most.

This command is read-only.
