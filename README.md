# Kads

Kads connects Claude to your advertising accounts on Meta, Google Ads, TikTok, LinkedIn, Pinterest, Snapchat, Reddit, X, Amazon Ads, Apple Ads, ChatGPT Ads and Outbrain.

## What it does

- Reads your campaigns, ad groups, ads and their results, with breakdowns by audience, placement and device.
- Builds a campaign from a description, checks it against the network's rules and shows you how the ads will look.
- Prepares edits, pauses, budget changes, audiences, automated rules and A/B tests.

Every change is saved in Kads as an operation for you to review. Nothing is sent to an ad network until you approve that operation, and a new campaign is created paused.

## Install

In the Claude app, find Kads in the plugin directory and choose Install.

In Claude Code, run one command:

```
/plugin install kads --marketplace KADS-AI/kads-plugin
```

## How to use it

1. Connect Kads: in the Claude app, open the plugin's Connectors tab and choose Connect. In Claude Code, run `/mcp`, pick Kads and choose Authenticate.
2. Sign in to your Kads account. Choose the workspace, and whether Claude may prepare changes or only read.
3. Ask, for example: "How did my Meta campaigns do last week?" or "Build a LinkedIn lead generation campaign for our webinar with a 50 dollar daily budget."

You need a Kads account with at least one ad network connected at https://app.kads.ai/integrations.

## Skills

- `get-started`: lists your ad accounts and explains how review and approval work.
- `launch-campaign`: builds, validates, previews and launches a campaign.
- `review-performance`: reads results and proposes changes.

## Data

The plugin sends your requests to the Kads server at `https://app.kads.ai/api/mcp` and nowhere else. Kads reads and changes your ad accounts through each network's official API, using the access you gave Kads when you connected the network. Claude never receives your ad network passwords or tokens. You can remove Claude's access at any time at https://app.kads.ai/mcp.

Privacy policy: https://kads.ai/privacy. Terms: https://kads.ai/terms. Help: contact@kads.ai.
