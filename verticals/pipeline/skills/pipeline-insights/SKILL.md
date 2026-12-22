---
name: pipeline-insights
description: Connect ad spend to CRM pipeline through Windsor.ai - which campaigns and channels in Meta Ads, Google Ads, TikTok Ads, LinkedIn Ads and Microsoft Ads produced leads, opportunities and won deals in GoHighLevel, HubSpot, Salesforce, Pipedrive, Zoho CRM or ActiveCampaign, with GA4 sessions in between. Use for cost per lead, cost per opportunity and cost per won deal by campaign, closed-won revenue against ad spend per channel, full funnel reports from impressions to won deals, win rate by source, and weekly marketing and sales summaries. Do not use to change anything; use crm-manage or the ad platform's skill for that.
---

# Pipeline insights

Join ad spend, GA4 and CRM data to show what marketing produced in the pipeline. This plugin connects the ad platforms Meta Ads (`facebook`), Google Ads (`google_ads`), TikTok Ads (`tiktok`), LinkedIn Ads (`linkedin`) and Microsoft Ads (`bing`), Google Analytics 4 (`googleanalytics4`), and the CRMs GoHighLevel (`gohighlevel`), HubSpot (`hubspot`), Salesforce (`salesforce`), Pipedrive (`pipedrive`), Zoho CRM (`zoho`) and ActiveCampaign (`activecampaign`).

## Resolve scope and time
- Call `get_connectors` first. If the CRM or an ad platform the question needs is not connected, hand off to /pipeline-get-started.
- Read field ids from `get_fields` for each connector. Never guess connector slugs, account ids or field ids.
- Use the date range the user gave. Otherwise use the last 90 days for spend-to-revenue questions and the last 30 days for cost per lead, and say which you used.

## How to match ads to deals
Windsor.ai moves data; it does not model attribution. Match records yourself and say how:
1. Read ad spend per campaign (campaign name and id, spend, clicks, impressions) from each ad connector.
2. Read CRM contacts, leads and deals with their source fields: original or lead source, and UTM source, medium and campaign where the CRM stores them. Read deal stage, amount, created and close dates.
3. Match deals to campaigns by the UTM campaign or source value against the campaign name or id. Normalise only by lowercasing and trimming, and say so. Count a record as ad-sourced only when its UTM medium is paid (for example `cpc`, `ppc`, `paid_social`) or the CRM source marks it as paid; a record with an organic or empty medium stays unmatched, even when its UTM source names an ad platform.
4. Report the match rate at each step, for example "640 of 1,040 deals have a UTM campaign; 512 of those map to a campaign". Keep unmatched deals as their own row; never spread them across channels.
5. ActiveCampaign deals carry no source, UTM or campaign values, so they cannot be matched to campaigns. Say so when ActiveCampaign is the CRM.

## Metrics
- Cost per lead = spend / leads; cost per opportunity = spend / deals created; cost per won deal = spend / deals won; ROAS = won revenue / spend. Use only the leads, deals and revenue matched to the ads, never the CRM totals, which include organic outcomes. Compute from summed totals, and say when a denominator is zero.
- Use the CRM's closed-won amount as revenue, in the period of the close date. Do not add platform-reported conversions to CRM outcomes; their attribution windows differ.
- Keep currencies separate. Ad accounts and the CRM may use different currencies; never add across them. Compute ROAS and the cost ratios only when the ad spend and the CRM amounts are in the same currency. Otherwise show spend and revenue side by side in their own currencies and leave the ratio out, saying why.
- For a full funnel, read impressions and clicks from the ad platforms, sessions and key events from GA4 by source and campaign, and leads, deals and won deals from the CRM. Show the rate between each step.

## For a larger join
For more than one CRM, many campaigns, or questions that need record-level matching across several sources, delegate to the blended-revenue-analyst agent.

## Answer with evidence
Lead with the answer, then a table (channel or campaign | spend | leads | deals | won deals | won revenue | cost per lead | cost per won deal | ROAS) with an "Unmatched" row, the match rates, and the caveats that change the conclusion. Suggest up to three fixes that would raise the match rate, for example capturing UTMs in hidden form fields or passing gclid into the CRM.

## Hand-offs
- CRM-only reports -> /crm-insights
- CRM record changes -> /crm-manage
- Ad changes (pause, budgets) -> the ad platform's skill: /google-ads, /facebook-ads, /tiktok-ads, /linkedin-ads, /microsoft-ads
- Connecting an account -> /pipeline-get-started
