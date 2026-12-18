---
name: local-seo-pro
description: "End-to-end local SEO: find the business, audit its Google Business Profile, scan Maps rankings on a grid, compare local competitors, check the website's local signals (NAP, schema, location pages, speed), then deliver a prioritized 30-day fix plan with ready-to-paste copy. Use for 'local SEO', 'Google Maps ranking', 'GBP audit', 'local pack', 'near me' work."
---

# Local SEO Pro

Upgrade of the OpenSEO `local-seo` skill. Same core (profile + competitors + rank grid), plus website signals, citations, a keyword plan, ready-to-paste copy, and a dated action plan.

## Tools: use whichever is connected

Pick one data path per run and say which one you used. Load tool schemas with ToolSearch before calling.

| Need | Ubersuggest connector | OpenSEO MCP (if connected) |
|---|---|---|
| Find business, get id/coordinate | `local_seo_find_business`, `location_suggest` | `search_local_businesses` |
| Rank grid | `local_seo_scan`, `local_seo_scan_status`, `local_seo_scans`, `local_seo_scan_point` | `get_local_rank_grid` |
| Competitor grids | `local_seo_scan_competitors` | `get_local_serp_results` |
| Profile / reviews / Q&A / posts | from scan results | `get_business_profile`, `get_business_reviews`, `get_google_business_questions`, `get_business_updates` |
| Keyword volume | `keyword_metrics`, `keyword_suggestions`, `google_suggestions` | keyword tools |
| Website checks | `site_audit`, `pagespeed_audit`, `page_overview` | `run_site_audit` |
| Search Console / GA4 | campaignmind `search_console_*`, `analytics_*` | n/a |

If neither data path is connected, stop and tell the user which connector to enable. Never invent rankings, review counts or volumes.

## Step 0: Intake (one message, then proceed)

Collect: business name, website, city/service area, 1-3 main services, whether it has a storefront or is service-area only, and 1-3 competitors if known. Infer what you can from the site; ask only for what is missing.

## Step 1: Locate and baseline

1. Find the listing; record name, category, address, coordinate, rating, review count, claimed status, hours, website link.
2. Confirm the coordinate is the real storefront before any paid grid. A grid on the wrong center is worse than none.
3. Multi-location: snapshot table for all; deep-dive at most 3 (ask which).

## Step 2: Keyword plan

1. Build 10-20 candidate searches: `[service] + [city]`, `[service] near me`, `emergency/same-day [service]`, neighbourhood variants, and the question forms customers type.
2. Pull volume and difficulty. Keep local-intent terms; drop the brand name.
3. Output a table: keyword, volume, intent (call / visit / research), target page, priority. Choose 1-3 for the grid.

## Step 3: Maps visibility

1. State cost first, then run a 3x3 grid per chosen keyword. 5x5 only for a wide service area.
2. Read missing ranks against that point's result count; sparse SERP is not invisibility.
3. Report: average position, top-3 share of points, where it drops off (direction and distance), who wins there.
4. Scan the top two competitors the same way when the user wants the head-to-head.

## Step 4: GBP audit (score each 0-2, total /20)

1. Primary category matches the money keyword
2. Secondary categories (add every honest one)
3. Claimed and verified
4. Name is the real business name, no keyword stuffing
5. Hours complete, holiday hours set
6. Services/products filled in with descriptions
7. Photos: count, recency, exterior + interior + team + work
8. Reviews: count and rating vs top competitor, last 90 days velocity
9. Owner replies to reviews (aim for all, within 48h)
10. Posts and Q&A: seeded and recent
Website link deep-links to the location page, not a homepage.

## Step 5: Website local signals

Run `site_audit` / `pagespeed_audit` on the homepage and the main location or service page, then check:

- NAP (name, address, phone) identical to the GBP, in the footer and the contact page, as text not image
- One page per location and per core service, each with a unique title, H1 with service + city, and local proof (photos, reviews, project examples)
- `LocalBusiness` JSON-LD (use the closest subtype), with `geo`, `openingHoursSpecification`, `sameAs`, `areaServed`; validate it
- Embedded map, click-to-call link, mobile speed (LCP under 2.5s)
- Internal links from service pages to location pages and back
- If Search Console is connected: queries with the city name, impressions vs clicks, pages that rank 4-15 for local terms (quick wins)

## Step 6: Citations and links

List the core directories to check for NAP consistency (Google, Apple Maps, Bing Places, Yelp, Facebook, plus the top 5 industry/region directories). Flag mismatches and duplicates. Suggest 5 local link sources: chambers, suppliers, sponsorships, local press, partner sites.

## Step 7: Ready-to-paste copy

Produce, using the business's real facts only:
- GBP description (under 750 chars, plain language, what they do + where + one proof point)
- 3 GBP posts (offer, proof, how-to)
- 5 Q&A pairs to seed
- Review request message (SMS + email), compliant: ask every customer, never gate or incentivize
- 3 review-reply templates (positive, neutral, negative)
- Title + meta + H1 for the top 3 location/service pages

## Step 8: Deliver

Format the report as:

1. **Verdict**: one paragraph, where it stands vs the best competitor, and the single fix first.
2. **Scorecard**: GBP /20, website, citations, grid average.
3. **Top 3 moves**: Facts (their number beside the competitor's), Do this (exact setting and value), Why.
4. **Head to head** table.
5. **Maps coverage**: grid as a table of positions (N up), plus the four stats: average position, distribution, per-keyword average, who wins #1 most.
6. **Keyword plan** table.
7. **30-day plan**: Week 1 profile and category fixes; Week 2 website and schema; Week 3 reviews and citations; Week 4 posts, links and re-scan. Each item has an owner and a done-when.
8. **Copy pack** from Step 7.
9. **How this was made**: tools used, what returned nothing, what is estimated.

If a report skill or artifact is available and the user will share it, publish it as a page; otherwise give the report in chat.

## Re-scan loop

Offer a re-scan at day 30 with the same keywords, center and spacing, and show the change per point and in average position.

## Guardrails

- Cost before any grid or multi-keyword scan.
- Match businesses by `cid` / `place_id`, not name.
- No fake reviews, review gating, incentivized reviews, or keyword-stuffed business names.
- Do not infer local-pack strength from national organic metrics.
- Service-area businesses: hide the address in GBP, set service areas, and do not build thin doorway city pages.
- Label estimates as estimates; cite the tool for every number.
