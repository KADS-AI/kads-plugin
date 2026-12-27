---
name: competitor-teardown
description: Use when someone wants one competitor taken apart, such as what it is running now, which formats and offers it leans on, which ads it has kept running longest, what is new, and what to learn from it. Builds the picture from the brand's public ads in KADS Discovery.
---

# Take one competitor apart

A teardown answers five questions about one brand from its public ads. It reads only what KADS Discovery observed, so it describes what the brand shows, never what it spends or earns.

## Gather

1. `discovery_search_brands` to find the brand and its ID. Confirm the match with the person when the name is ambiguous.
2. `discovery_search_ads` with `brandId` and `status` active for what is running now. Take 20 and continue with `cursor` until you have a fair sample or the ads run out.
3. The same search with `format` set to video, then image, then carousel, to see the mix.
4. The same search with `from` set to 30 days ago for what is new.
5. `discovery_get_ad` on the three to five ads that matter most: the longest running and the newest. Look at the returned image when describing the creative.

## Report

Answer in this order, each with the ads that support it:

1. **What is running now.** How many active ads were found, and in which formats.
2. **What it keeps running.** The active ads with the earliest first-seen date. A long run is the best public sign that an ad works for the brand, and it is still only a sign.
3. **How it sells.** The recurring hooks, offers, proof and calls to action in the copy and creative. Quote the lines.
4. **Where it sends people.** The landing pages and what they have in common.
5. **What changed lately.** New angles or formats in the last 30 days.

Close with two or three things worth testing in the person's own ads, each tied to something observed.

## Rules

- Count only what was returned. Say how many ads the picture rests on and the dates they cover.
- Don't state spend, reach or results for the competitor. Discovery doesn't hold them.
- The ad tools already show the ads in the conversation. Point to them; don't describe every one.
- If the brand isn't in Discovery, offer `discovery_request_brand` with its website and stop there.
