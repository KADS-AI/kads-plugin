---
name: automated-rules
description: Use when someone wants a rule or guardrail that watches their ads, such as pausing an ad when its cost per result gets too high, raising a budget when return is strong, or a notification when spend jumps. Also for reading, changing, running or deleting existing rules. Previews what a rule would do before saving it.
---

# Automated rules

A rule checks a condition on a schedule and acts on what matches. It works the same on every network.

## Design the rule

1. `get_rules_features` for the metrics a rule can use and, per network, which levels have budgets and bids and whether frequency is available.
2. `get_rules` to see the rules that exist. Don't create one that fights another.
3. Settle each part with the person:
   - **Where**: the accounts, and the `level`: campaign, ad group or ad.
   - **Window**: today, yesterday, or the last 3, 7, 14 or 30 days.
   - **Condition**: on spend, CPA, ROAS, CTR, CPC, CPM, conversions or frequency. Add a minimum spend so the rule doesn't act on a handful of clicks.
   - **Action**: pause, activate, change a budget or bid by a percentage or to an amount, or notify.
   - **Schedule**: hourly or daily.
   - **Safety**: the cooldown, and the most items one run may change.

## Preview, then save

4. `post_rules_preview` runs the unsaved rule dry: which items match now and exactly what would change. Show the person the matches. If it matches far more or fewer than they expect, fix the condition first.
5. `post_rules` creates it once they agree.

## What a rule can do alone

By default every run prepares operations for review, and nothing changes on a network until someone approves them. Only the rule's owner can turn on auto-execute, in KADS. It can't be turned on from a conversation, and changing a rule from a conversation turns it off.

## Look after rules

- `get_rules_ruleId_runs` is the run log: what matched, the numbers, the change, and whether it was prepared, executed, skipped or failed, with the reason.
- `post_rules_ruleId_preview` dry-runs a saved rule with its cooldown and cap.
- `post_rules_ruleId_run` runs it now. If the owner turned on auto-execute, this changes the ad account. Say so and get a clear yes first.
- `patch_rules_ruleId` changes a rule at once, and `delete_rules_ruleId` removes it for good. Confirm before either.

## Rules of thumb

- Start with notify, or with review, before trusting a rule with budgets.
- A network's own rules keep running beside KADS. `get_rules_ruleId` notes them.
