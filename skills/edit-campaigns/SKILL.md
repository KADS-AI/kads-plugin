---
name: edit-campaigns
description: Use when someone wants to change something that is already running, such as a budget, bid, bid strategy, schedule, audience, placement, ad text, headline, link or name, or wants to pause or turn on a campaign, ad set, ad group or ad. Reads what can change, prepares the edit and executes it after approval.
---

# Edit campaigns, ad groups and ads

## Find the item

1. `account` for the account, then `tree` to find the campaign, ad group or ad. Use `campaignId` to read one campaign in full. Confirm the item by name when more than one could be meant.

## See what can change

2. Call the settings tool for its level. It returns each field with its current value, whether it is locked and why, and what an edit accepts.
   - Campaign: `get_accounts_accountId_campaigns_entityId_settings`
   - Ad group or ad set: `get_accounts_accountId_ad_groups_entityId_settings`
   - Ad: `get_accounts_accountId_ads_entityId_settings`
   - Shared budget on Google Ads or Outbrain: `get_accounts_accountId_budgets_entityId_settings`

If a field is locked, tell the person the network's reason. Don't try to work around a lock.

## Prepare the edit

3. Call the edit tool for the same level with only what changes, under `fields`, `targeting` or `bidding`.
   - Campaign: budget, schedule, bid strategy, spend cap, frequency cap, conversion goals and name.
   - Ad group: budget, schedule and dayparting, bid, optimisation, and the audience: locations, age, gender, languages, interests, keywords, audiences, devices and placements.
   - Ad: text, headline, description, link, call to action and tracking.
   - Shared budget: amount, dates and pacing.
4. To pause or turn something on, use `set_status`.
5. `post_accounts_accountId_targeting_search` finds the exact location, interest or audience to add. `post_accounts_accountId_estimates` shows what an audience change does to reach and suggested bids, where the network gives them.

## Approve and run

6. Show the change as before and after: the item, the field, the old value and the new one, in the account's currency.
7. Call `execute` only after the person approves that exact operation. Turning something on or raising a budget starts or increases spend; say so.
8. If the result is unclear, read `operation` before trying again. Pass the same `idempotencyKey` when you retry.

## Rules

- Never guess an amount. Ask, and repeat the currency and whether the budget is daily or lifetime.
- A big budget change can restart a network's learning phase. Mention it.
- One operation per change the person asked for. Don't bundle extra edits.
