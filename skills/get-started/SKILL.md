---
name: get-started
description: Use when someone has just connected KADS, asks what KADS can do, or asks which ad accounts are available. Lists their ad accounts, explains how changes are prepared, reviewed and approved before anything reaches an ad network, and what they can ask for next.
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

`discovery_search_brands` finds a brand in KADS Discovery, and `discovery_search_ads` shows its public ads in the conversation with their pictures and videos. Discovery needs a connection that covers the whole workspace and a plan that includes it. Competitor spend, budgets and results are private; Discovery doesn't hold them.

## What to offer next

Tell the person what they can ask for:

- A health check across their accounts, or a weekly report.
- Where spend is being wasted, and a search terms cleanup.
- A new campaign, or edits to budgets, bids, audiences and ads that are running.
- Audiences and customer lists, automated rules, and A/B tests.
- Competitor ads: research a brand, take one competitor apart, or get creative ideas from what others run.
