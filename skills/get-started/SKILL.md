---
name: get-started
description: Use when someone has just connected KADS, asks what KADS can do, asks which ad accounts are available, or wants to see a competitor's ads. Lists their ad accounts, explains how changes are prepared, reviewed and approved before anything reaches an ad network, and how to research competitor ads in KADS Discovery.
---

# Get started with KADS

KADS reads and changes advertising on the networks a person has connected in their KADS workspace: Meta, Google Ads, TikTok, LinkedIn, Pinterest, Snapchat, Reddit, X, Amazon Ads, Apple Ads, ChatGPT Ads and Outbrain.

## First steps

1. Call `account` to list the accounts this connection can reach. Use its `accountId` for account operations.
2. If no account comes back, the person needs to connect an ad network on the Integrations page in KADS settings. KADS never asks for ad network passwords or tokens in a conversation.
3. Call `capabilities` with a network to see what that network supports before building anything for it. `guide` returns the KADS guide for one network as markdown.

## How changes work

No tool changes an ad network on its own, except `execute` and a rule the owner set to run automatically.

1. A tool whose title starts with "Prepare" saves the change in KADS and returns an operation with a review link. Nothing has been sent to the network yet.
2. Show the person exactly what will change: the account, the items, budgets and dates. `preview_operation` shows how Meta ads will look.
3. Call `execute` only after the person approves that exact operation in this conversation. Executing can start spending money.
4. If the result is unclear or a call fails, read `operation` before trying again. Never repeat a write to see whether it worked.

A connection that was authorised as read only can read and validate. It can't prepare or execute.

## Reading performance

- `tree` reads campaigns with their ad groups and ads, 25 campaigns per page.
- `insights` and `report` read performance for a date range. Totals a network did not report stay empty; don't fill them in.
- `post_accounts_accountId_breakdowns` splits performance by age, gender, country, placement, device and hour.

## Researching competitor ads

Use `discovery_search_brands` to find the advertiser by name or domain, then `discovery_search_ads` with its brand ID. Use `discovery_get_ad` for the full indexed copy and observations. Both ad tools show the ads to the person in the conversation with their pictures and videos, so say what matters about them instead of listing every ad again, and never say the creatives cannot be shown. Share the returned KADS links and last-seen dates. When a brand is not in Discovery, offer to ask for it and call `discovery_request_brand` with its website; a pending request is not a promise of ads. Discovery needs a workspace-wide connection and an eligible plan. Competitor spend, budgets and results are private account metrics.
