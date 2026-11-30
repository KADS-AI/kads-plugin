---
name: get-started
description: Use when someone has just connected Kads, asks what Kads can do, or asks which ad accounts are available. Lists their ad accounts and explains how changes are prepared, reviewed and approved before anything reaches an ad network.
---

# Get started with Kads

Kads reads and changes advertising on the networks a person has connected in their Kads workspace: Meta, Google Ads, TikTok, LinkedIn, Pinterest, Snapchat, Reddit, X, Amazon Ads, Apple Ads, ChatGPT Ads and Outbrain.

## First steps

1. Call `account` to list the ad accounts this connection can reach. Every other tool takes the `accountId` it returns.
2. If no account comes back, the person needs to connect an ad network at https://app.kads.ai/integrations. Kads never asks for ad network passwords or tokens in a conversation.
3. Call `capabilities` with a network to see what that network supports before building anything for it. `guide` returns the Kads guide for one network as markdown.

## How changes work

No tool changes an ad network on its own, except `execute` and a rule the owner set to run automatically.

1. A tool whose title starts with "Prepare" saves the change in Kads and returns an operation with a review link. Nothing has been sent to the network yet.
2. Show the person exactly what will change: the account, the items, budgets and dates. `preview_operation` shows how Meta ads will look.
3. Call `execute` only after the person approves that exact operation in this conversation. Executing can start spending money.
4. If the result is unclear or a call fails, read `operation` before trying again. Never repeat a write to see whether it worked.

A connection that was authorised as read only can read and validate. It can't prepare or execute.

## Reading performance

- `tree` reads campaigns with their ad groups and ads, 25 campaigns per page.
- `insights` and `report` read performance for a date range. Totals a network did not report stay empty; don't fill them in.
- `post_accounts_accountId_breakdowns` splits performance by age, gender, country, placement, device and hour.
