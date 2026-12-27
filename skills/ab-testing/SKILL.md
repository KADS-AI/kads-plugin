---
name: ab-testing
description: Use when someone wants to A/B test or split test ads, audiences, creatives or campaigns, compare two versions fairly, check how a running test is doing, or end a test and keep the winner. Sets up the network's own test where it has one and reads the result with its confidence.
---

# A/B testing

## Two kinds of test

- **Native**: the network splits the audience itself. Meta, Google Ads, TikTok and LinkedIn run these.
- **Comparison**: KADS compares two to seven existing items from their reported results. It isn't a controlled split, and the result is labelled that way. Use it where the network has no test of its own.

`get_experiments_features` says which the account's network supports, at which levels, with how many items, and its limits.

## Set up

1. Agree the question: one difference between the versions, and one `keyMetric` to judge by: CPA, ROAS, CTR, CVR, CPC or CPM.
2. `account` and `tree` to find the items to test. If a version doesn't exist yet, build it first by following the launch-campaign skill.
3. `get_experiments` to make sure the items aren't already in a test.
4. `post_experiments` with the name, the hypothesis in a sentence, `method` native or comparison, the `level`, the metric, the start and end, and the arms. A native test comes back as an operation to review and `execute`. A comparison is only recorded.

Give a test enough time and budget to reach a result. Ask how long the person can run it, and say when the planned run looks too short to tell the versions apart.

## Read the result

`get_experiments_experimentId` gives the read-out: the network's own status and verdict for a native test, and the KADS significance test on the reported results.

- Name a winner only when the result is significant. Otherwise say it is undecided and what would settle it.
- Report the numbers for each arm, not just the verdict.

## End it

`post_experiments_experimentId_end` prepares ending a native test for review. On Google Ads, `action` promote moves the treatment into the control campaign. A comparison just closes. After a test ends, offer the follow-up change, such as pausing the loser, and prepare it only when asked.
