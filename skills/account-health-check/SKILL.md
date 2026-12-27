---
name: account-health-check
description: Use when someone asks how their ads are doing today, whether anything needs attention, or for a morning check or status update across their ad accounts. Checks every connected account for delivery problems, spend swings, rising costs and changes still waiting for approval.
---

# Account health check

A quick pass over every account this connection can reach. It only reads; it prepares nothing.

## Check

1. `account` lists the accounts. Check each one, or the ones the person names.
2. `insights` for the last 7 days and again for the 7 days before. Note the spend, results, cost per result and currency of each.
3. `tree` with `status` active. Look for items the network isn't delivering: disapproved, pending review, in process, or switched on under a paused parent. An item's `status` is what the network reports; `configuredStatus` is its on or off setting.
4. `operations` for changes that were prepared and still wait for approval, and for any that failed.
5. `get_rules` when the person uses automated rules, then `get_rules_ruleId_runs` for a rule that should have acted.

Each read says how fresh its data is. If an account's copy is behind, say when it was last read and call `sync` to ask for a refresh. Don't wait on it.

## Report

Lead with what needs attention, most urgent first:

- Ads or campaigns that are on but not delivering, with the network's reason.
- Spend that moved sharply against the week before, up or down.
- Cost per result or return on ad spend that got clearly worse.
- Prepared changes waiting for approval, and failed ones.

Then one line per account that is fine. Say so plainly when nothing needs attention.

## Rules

- Report what the network reported. A total that comes back empty wasn't reported; don't fill it in.
- Don't add results across networks into one number. Each counts conversions its own way.
- Offer a fix for each problem, and prepare it only when asked.
