---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-26 | company | home, about, customers, news, podcast pages (it, en) | curl -sL raw HTML: server-rendered Next.js, full text and the agent rosters in the payload, no scraper credit | Exa fetch cut the home short mid-FAQ |
| 2026-11-26 | company | LinkedIn company and founder profiles, press | Exa fetch (LinkedIn company page), Exa search (profiles, press, rankings) | none |
| 2026-11-26 | competitors | competitor and suite homes, sitemaps, an FAQ held as JSON-LD | Exa fetch for homes, curl for sitemaps, raw HTML and JSON-LD | SAP sourcing page and a Tacto post, CRAWL_NOT_FOUND |
| 2026-11-26 | competitors | funding, reviews, pricing, buyer job ads | Exa search | none |
| 2026-11-26 | audience | compri.ai stories and the teamtailor careers site | curl -sL raw HTML, no scraper credit | none |
| 2026-11-26 | audience | Tacto customer stories, Italian buyer job ads, regulations, registry data | Exa search, Exa fetch | tacto.ai/us/industry/machinery CRAWL_NOT_FOUND |
| 2026-11-26 | audience-deep | Reddit threads | Firecrawl search with includeDomains reddit.com returns excerpts only | Firecrawl scrape refused reddit.com, 2 of 2 |
| 2026-11-26 | audience-deep | surveys, buyer job ads, G2 reviews | Exa search, Firecrawl search with includeDomains g2.com | Coupa and Jaggaer reviews returned 0 |
| 2026-11-26 | narrative | compri.ai pages, ADACI award pages | curl -sL raw HTML | none |
| 2026-11-26 | narrative | trade press, rankings, reviews | Exa search and fetch | G2 product page 403 to curl |
| 2026-11-26 | narrative | Meta and LinkedIn ad libraries | Chrome, in a new tab; Meta by the domain in quotes with keyword_exact_phrase, since the name is an Italian verb | Playwright held by another chat |
| 2026-11-26 | voice | compri.ai home, About, blog, podcast, stylesheet, logo SVGs | curl -sL raw HTML, CSS and files; colour tokens read from :root | none |
| 2026-11-26 | voice | LinkedIn founder and company posts, Substack | Exa search, a sample and not a census | YouTube text not returned |
| 2026-11-26 | voice | home branding | Firecrawl branding, 1 call; three of its colours sit in inline styles, not in the stylesheet | none |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
