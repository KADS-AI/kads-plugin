---
name: competitor-ad-research
description: Use when someone asks what ads a competitor or any other brand is running, wants to see a brand's ad images or videos, wants to search public ads by a keyword, or asks to add a brand to KADS Discovery. Finds the brand, shows its ads in the conversation and requests brands that are missing.
---

# Research competitor ads with KADS Discovery

KADS Discovery is an index of public ads: what a brand ran, what it said and showed, and when it was seen. It never holds another advertiser's spend, budgets or results.

## Find the brand, then its ads

1. `discovery_search_brands` with the brand's name or website as `query`. Add `country` when the name is common. If several brands match, ask which one. Keep the brand ID.
2. `discovery_search_ads` with that `brandId`. It returns the newest ads first, 12 unless you set `limit`, up to 20. Ask for only as many as the person wants to see.
3. Narrow when asked: `status` for active or inactive, `format` for image, video, carousel or dynamic, `from` and `to` for when an ad started. Use `query` in place of a brand to search headlines and body copy across advertisers.
4. `discovery_get_ad` with an `adId` for one ad in full: every image and video held, the complete copy, placements, call to action and landing page.
5. For more results, call again with the same filters and the `cursor` from the last answer.

## What the person sees

Both ad tools show the ads in the conversation, with pictures and with playable videos where Discovery holds the file. So:

- Say what matters about the ads: the angles, offers, formats and how long they have run. Don't list every ad again.
- Never say the creatives can't be shown.
- A video ad without a stored file shows a still, or points to the ad on its network. Say that plainly.
- Share the KADS link and the last-seen date of the ads you talk about.

## When a brand is missing

If `discovery_search_brands` finds nothing for the name and nothing for the website, offer to ask KADS to add it. After the person agrees, call `discovery_request_brand` with the website as `domain`, plus `name` and `country` when known. It answers with a receipt and a status, or with the brand when Discovery already holds it. A receipt isn't a promise of ads; asking again for the same website returns its current status. Plans limit how many requests can be made. Never put personal data in `note`.

## Say plainly

- Discovery needs a connection that covers the whole workspace and a plan that includes it. If a tool is refused for either reason, say which.
- Coverage is what the index has observed. No results means nothing was recorded, not that the brand runs no ads.
- Competitor spend, budgets and results are private. Don't estimate them.
