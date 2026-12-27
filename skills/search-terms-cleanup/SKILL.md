---
name: search-terms-cleanup
description: Use when someone asks about search terms, negative keywords, irrelevant searches or keyword ideas on Google Ads, Amazon Ads, Apple Ads or another network with search ads. Finds searches that waste spend and searches worth adding, and prepares them as keywords or negative keywords for review.
---

# Search terms cleanup

## Read

1. `account` to pick the account. Search terms come from networks that report them, such as Google Ads, Amazon Ads and Apple Ads.
2. `post_accounts_accountId_search_terms` with a `range`. Use the last 30 days unless told otherwise. `level` is campaign or ad group. Each term comes with the keyword it matched, its metrics and the keyword actions it allows.
3. If the answer is pending it carries a `reportId`. Send the same request again with `resume` set to it.

## Sort

- **Waste**: terms with spend and no conversions, or plainly unrelated to what is sold. Candidates for negative keywords.
- **Winners**: terms that convert well and aren't keywords yet. Candidates to add as keywords.
- **Watch**: too little data to judge. Leave them.

Show the lists with spend, clicks and conversions for each term. Ask which to act on. Never add a batch unasked.

## Prepare

Call `post_accounts_accountId_search_terms_keywords` once per term:

- `term`, the `adGroupId` it belongs to, and `match`: exact, phrase or broad.
- For a negative keyword set `negative` to true, and `scope` to ad group or campaign. A campaign-wide negative blocks the term in every ad group of that campaign.
- A new keyword can take a `bid` where the network uses one.

Only offer an action the term allows. Each call prepares an operation for review, and `execute` runs it after the person approves it.

## Rules

- Prefer exact or phrase match for negatives. A broad negative can block searches that convert; say so before preparing one.
- Check that a negative doesn't cover a term on the winners list.
- Brand terms and competitor names are the person's call. Ask.
