---
name: review-performance
description: Use when someone asks how their ads are performing, wants an account audit, asks what to pause, scale or fix, or asks about search terms, audiences, automated rules or A/B tests in KADS. Covers reading results and proposing reviewed changes.
---

# Review performance with KADS

## Read first

1. `account` to choose the ad account, then `insights` for the date range the person asked about. If they gave none, use the last 30 days and say so.
2. `tree` for the campaigns, ad groups and ads behind the numbers. Use `campaignId` to read one campaign in full.
3. `post_accounts_accountId_breakdowns` to find where results differ: age, gender, country, placement, device or hour.
4. `post_accounts_accountId_search_terms` for the searches that triggered search ads.

Report what the network reported. Each network counts conversions with its own attribution window, shown in the result, so don't add conversions across networks as if they were the same measure. A total that comes back empty was not reported; say that and don't estimate it.

## Then propose

Give a short list of findings, each with the number that supports it and one recommended change. Ask which changes the person wants before preparing any.

| To do this | Call |
|---|---|
| Pause or turn on a campaign, ad group or ad | `set_status` |
| Change a budget, bid, schedule, name or ad text | the matching `..._settings` tool to see what can change, then the `..._edit` tool |
| Add a search term as a keyword or negative keyword | `post_accounts_accountId_search_terms_keywords` |
| Set up a rule that watches spend, CPA or ROAS | `post_rules_preview` to see what it would match, then `post_rules` |
| Test two versions against each other | `get_experiments_features`, then `post_experiments` |

Every one of these prepares a change for review. Show the person the prepared operation and call `execute` only after they approve it. A rule created from a conversation never runs changes on its own; the owner turns that on in KADS.
