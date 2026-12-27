# KADS

KADS is the agentic ad manager that connects your paid ad accounts to Claude. Normally those accounts live in separate dashboards like Meta Ads Manager, Google Ads and TikTok Ads Manager, each with its own interface, metrics and rules. Claude alone cannot see any of them. With KADS connected, Claude can read all of them and prepare changes in a chat.

It works across 12 ad networks: Meta, Google Ads, TikTok, LinkedIn, Pinterest, Snapchat, Reddit, X, Amazon Ads, Apple Ads, ChatGPT Ads and Outbrain.

## What Claude can do with it

- **Reporting.** Performance reports, ROAS, cost per result, search terms, and breakdowns by audience, placement and device.
- **Building.** Draft a full campaign from a plain description, check it against the network's rules, estimate audience size and bids, and preview the ads before launch.
- **Managing.** Edit campaigns, ad groups, ads and shared budgets, pause or activate them, add keywords and negative keywords, create audiences, update customer lists, run A/B tests and set automated rules.
- **Researching competitors.** Search the ads other brands are running in KADS Discovery and see their images and videos in the chat. If a brand isn't there yet, Claude can ask KADS to add it.

Every change Claude makes is prepared as a draft operation for you to review. New campaigns are created paused, and nothing reaches an ad network until you approve it.

## Add it to Claude

Find KADS in Claude's plugin directory and add it.

## How to use it

1. Connect KADS: in the Claude app, open the plugin's Connectors tab and choose Connect. In Claude Code, open the MCP menu, pick kads and choose Authenticate.
2. Sign in to your KADS account. Choose the workspace, and whether Claude may prepare changes or only read.
3. Ask in a chat. For example:
   - "How did my Meta campaigns do over the last 7 days, and which ad sets are over my target cost per result?"
   - "Build a LinkedIn lead generation campaign for our webinar, 50 dollars a day, targeting marketing directors in the UK."
   - "Which search terms spent money without converting? Add the worst five as negative keywords."
   - "Find the ads our biggest competitor is running on Meta and show me the creatives."

You need a KADS account with at least one ad network connected, on the Integrations page in KADS settings. Competitor research needs a plan with KADS Discovery.

## Skills

- `get-started`: lists your ad accounts and explains how review and approval work.
- `launch-campaign`: builds, validates, previews and launches a campaign.
- `edit-campaigns`: changes budgets, bids, audiences and ads that are already running.
- `review-performance`: reads results and proposes changes.
- `account-health-check`: checks every account for anything that needs attention.
- `weekly-report`: writes a report with the change from the period before.
- `find-wasted-spend`: finds spend that buys nothing and proposes what to cut.
- `search-terms-cleanup`: turns search terms into keywords and negative keywords.
- `audience-builder`: creates audiences, customer lists and lookalikes.
- `automated-rules`: sets up rules that watch spend, CPA and ROAS.
- `ab-testing`: sets up A/B tests and reads their results.
- `competitor-ad-research`: finds a brand's public ads and shows them in the chat.
- `competitor-teardown`: takes one competitor's advertising apart.
- `creative-ideas`: turns your results and competitors' ads into briefs.

## Data

The plugin sends your requests to the KADS server and nowhere else. KADS reads and changes your ad accounts through each network's official API, using the access you gave KADS when you connected the network. Claude never receives your ad network passwords or tokens. You can remove Claude's access at any time on the MCP page in KADS settings.

The privacy policy, terms and help pages are linked from the plugin's listing.
