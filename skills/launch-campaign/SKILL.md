---
name: launch-campaign
description: Use when someone wants to create, build or launch an advertising campaign, ad set, ad group or ad on any network through KADS. Covers reading account defaults, building and validating a campaign spec, previewing the ads, getting approval, executing and activating.
---

# Launch a campaign with KADS

Work in this order. Each step names the tool to call.

1. **Pick the account.** `account` lists the ad accounts. Ask which one when there are several on the right network.
2. **Read the account's defaults.** `get_accounts_accountId_defaults` returns what the person already decided for this account, such as the Page, pixel and attribution settings. Leave those settings out of the spec and KADS fills them in.
3. **Learn what the network allows.** `get_networks_network_features` lists objectives, campaign types, placements and limits. `post_accounts_accountId_targeting_search` finds locations, interests and audiences. `post_accounts_accountId_estimates` returns audience size and suggested bids.
4. **Add the creative.** `get_media` lists the media library. `post_media` adds a file from a public HTTPS link. For a local file, call `post_media_uploads`, PUT the file to the link it returns, then call `post_media_uploads_libraryId_complete`.
5. **Validate.** `post_accounts_accountId_campaign_specs_validate` checks the spec against the network's rules and returns the steps KADS would take. Fix every error before going on.
6. **Prepare.** `post_accounts_accountId_campaign_specs` saves the campaign as an operation for review. Nothing is sent to the network yet. Pass the same `idempotencyKey` if you retry.
7. **Show the person what they are approving.** State the account, objective, budget, schedule, audience and each ad. For Meta, `preview_operation` returns a preview link per placement.
8. **Execute after approval.** Call `execute` with `confirmed: true` only once the person approves that exact operation. If the receipt says `status: prepared` with `nextAction: execute`, call `execute` again on the same operation, after `retryAfterMs` when it is given.
9. **Activate separately.** A new campaign is created paused. `post_activate` prepares turning it on; that is its own operation and needs its own approval, because it starts spend.

## When a step is refused

If the network refuses a step, the operation ends as failed and names the step. `resume_operation` prepares a new operation that keeps what was already created and starts from the refused step. Explain the network's reason to the person before preparing it.

## Rules

- Never guess a budget, an audience or a landing page. Ask.
- Never put passwords, tokens or card details in a payload.
- Say plainly which currency and which budget period (daily or lifetime) a number is in.
