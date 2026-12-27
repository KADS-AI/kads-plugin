---
name: find-wasted-spend
description: Use when someone asks where they are wasting money, what to cut, why their costs are high, or how to lower their cost per result. Finds the campaigns, ads, audiences, placements and search terms that spend without results and proposes changes for review.
---

# Find wasted spend

Look for money that bought nothing, then propose the smallest change that stops it.

## Look in three places

1. **Campaigns, ad groups and ads.** `account`, then `insights` for the last 30 days and `tree` for the items behind it. Find the ones with real spend and no results, or a cost per result far above the account's.
2. **Audience, placement and time.** `post_accounts_accountId_breakdowns` by age, gender, country, placement, device or hour, at the level where the spend sits. A count the network's breakdown doesn't report is left out, not zero.
3. **Search terms**, on networks that report them. `post_accounts_accountId_search_terms` for searches that spent without converting.

## Judge fairly

- Give an item enough spend before calling it waste: at least a few times the account's cost per result. Say the threshold you used.
- New items are still learning. Check when they started before proposing to pause them.
- Ask what a result is worth when return on ad spend isn't reported.

## Propose

List each finding with its spend, its results and one change:

| Finding | Change | Call |
|---|---|---|
| An ad or ad group spends without results | Pause it | `set_status` |
| A search term spends without converting | Add it as a negative keyword | `post_accounts_accountId_search_terms_keywords` |
| A placement, age band, country or hour wastes spend | Take it out of the audience or schedule | the ad group's `..._settings` tool, then its `..._edit` tool |
| A campaign's budget outruns its results | Lower the budget | the campaign's `..._settings` tool, then its `..._edit` tool |

Add up what the changes would have saved over the period, and say it is an estimate.

Ask which changes the person wants. Each one is prepared for review, and `execute` runs only after they approve that operation.
