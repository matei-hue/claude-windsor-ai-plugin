---
name: stripe
description: Analyze Stripe payments and subscriptions through Windsor.ai, and create customers and subscriptions. Use when the user asks about Stripe charges, revenue, refunds, disputes, fees, payouts, customers, subscriptions, MRR or churn, or wants to create a customer or start a recurring subscription for an existing customer. Do not use for PayPal, Braintree or Chargebee.
---

# Stripe via Windsor.ai

Stripe data and write actions are on the `stripe` connector.

## Reading
- Call `get_connectors` for the connected account, then `get_fields` for field ids. Never guess field ids.
- Charges, refunds, balance transactions, payouts, customers, invoices and subscriptions are separate groups of fields; keep one group per call.
- Amounts may be in the minor unit (cents) depending on the field; check the field description in `get_fields` and convert before showing. Keep currencies separate.
- Say whether revenue is gross or net of fees and refunds.

## Write actions
Call `list_actions` for `stripe` and build params from the returned schema. Today it offers:
- `create_customer`: create a customer from at least an email or a name; returns the customer id
- `create_subscription`: start a recurring subscription for an existing customer, billing a fixed amount each interval. The amount is in the currency's minor unit (5000 means 50.00).

## Rules
- Read first: check whether the customer already exists before creating one.
- A subscription charges the customer's payment method on each interval. Show the customer, amount, currency, interval and start, with the user's amount and the minor-unit value sent, and wait for an explicit yes.
- There is no cancel or refund action here; say so and offer the Stripe dashboard.

## Hand-offs
- Reports across finance sources -> /finance-insights
- Other confirmed changes -> /finance-manage
- Connecting an account -> /windsor-connect
