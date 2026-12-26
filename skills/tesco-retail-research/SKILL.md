---
name: tesco-retail-research
description: Build or refresh the "Tesco's Research" Zegazone collection: a sourced competitor watch on Tesco and the UK grocery market (Sainsbury's, Asda, Aldi, Lidl, Morrisons, M&S, Ocado, Waitrose, Co-op, Iceland), plus mergers and acquisitions and changes in laws and regulation. Use when asked to run the Tesco research weekly, monthly or ad hoc, or to repeat it for another retailer or period. Requires the Zegazone connector, a web search tool and plain HTTPS requests; a Composio YouTube connection is optional. No X account or API key is needed.
---

# Tesco retail research

## 0. Prerequisites
Check these before starting. Stop and tell the user if a required one is missing.

**Required**
- **Zegazone connector** (MCP), signed in as the collection's owner, with permission to create collections, add, move and update items, set covers and thumbnails, and write skill files. Everything is stored there.
- **A web search tool.** All seven sweeps and the X post discovery depend on it. It must support limiting a search to one domain.
- **Plain HTTPS requests** (curl or similar) from the agent's machine: GET to `publish.x.com` for X posts, and PUT to the upload address Zegazone returns for images.
- **Network access** to `publish.x.com` and `publish.twitter.com`, and to Zegazone's upload host (Cloudflare R2, `*.r2.cloudflarestorage.com`). In a restricted cloud environment, add the two X hosts to the allowlist.
- **An image renderer** that outputs square PNGs, for example a headless browser (Playwright with Chromium) or Python with Pillow.

**Optional**
- **Composio connector with a connected YouTube account**: gives YouTube search by date and view count (`YOUTUBE_SEARCH_YOU_TUBE`). Without it, use web search for YouTube (section 5).
- **Sub-agents**: the sweeps and the filing run in parallel with them. Without them, run each in turn; it takes longer.
- **A page-fetch tool**: lets you read articles in full. Without it, summaries rest on search results; say so.
- **Git repository access**: only if the Markdown files should also be committed.
- **A scheduler** (scheduled task or cron): only for unattended weekly or monthly runs.

**Not needed**: an X or Twitter account, API key or connector. No Reddit, Gmail, Drive or other connector is used.

## 1. Choose the run
- **weekly**: window = last 7 days. **monthly**: last 30 days. **ad hoc**: the dates or topic the user gives (default 30 days).
- State the window as exact dates in every document.
- First run: create the layout in section 2. Every later run: archive the current report first (section 2a), then build a fresh one.

## 2. Layout (keep exactly)
Top collection **Tesco's Research** (private) holding:
- Note **Summary: Tesco and competitors, <start> to <end>**.
- Sub-collections, one per retailer group, holding only sources: **Tesco**, **Sainsbury's**, **Asda**, **Aldi**, **Lidl**, **Morrisons**, **M&S and Ocado**, **Waitrose, Co-op and Iceland**, **Market-wide**.
- **Mergers and Acquisitions**: note "Summary: Mergers and acquisitions" plus sources.
- **Laws and Regulation**: note "Summary: Laws and regulation" plus sources.
- **Skills**: this skill and a note explaining it.

- **Archive**: one dated sub-collection per earlier run.

Find existing collections with `collections_tree` before creating anything. Never create a duplicate.

## 2a. Archive the current report (every repeat run, before gathering)
1. Create **Archive** inside Tesco's Research if it is missing.
2. Inside Archive create a sub-collection named **<start> to <end> (archived <today>)**, using the window of the report being archived, read from its main summary title.
3. Move into it, unchanged: the main summary note (`items_move`) and the eleven content sub-collections (`collections_move`): the nine retailer groups, Mergers and Acquisitions, and Laws and Regulation. Say each title back before moving. Never move **Skills** or **Archive**, and never delete anything.
4. Recreate the eleven empty sub-collections with the same names. Copy each cover from its archived twin (`collections_set_cover`, `source: copy`, `from_collection`) and give the dated archive folder a square cover.
5. Check the top level now holds only the new empty sub-collections, Skills and Archive, then continue. If any move fails, stop and report; do not gather into a half-archived layout.

## 3. Gather: seven parallel sweeps
Run each as its own sub-agent (or in turn). Each does 30 to 60 web searches and returns a JSON array of `{url, title, outlet, date, retailer or topic, background, summary}`. Rules for every sweep: only items actually seen in a search result, real URL, one or two factual sentences with figures, date as YYYY-MM-DD (or YYYY-MM and say the day is unknown). Never invent.

1. **Tesco**: results, share, pricing and Clubcard, stores, technology, crime, legal, recalls, Ireland and central Europe, broker notes, buyback.
2. **Sainsbury's and Asda**.
3. **Aldi and Lidl**.
4. **Morrisons, M&S, Ocado, Waitrose, Co-op, Iceland**.
5. **Market-wide**: Worldpanel and NIQ share and inflation, BRC monitors, ONS retail sales and CPI, Which? price tables, price wars, footfall, shoplifting, IGD, year-ahead predictions, trading-update dates.
6. **Mergers and acquisitions**: mergers, disposals, takeover talk, stake changes, joint ventures, private-equity owners, CMA merger reviews, for all the retailers above plus Amazon, Booker, Nisa, Costcutter, Spar, Bestway and key suppliers. Include still-live earlier deals as `background: true`. Report each claim as Confirmed, Reported or Opinion.
7. **Laws and regulation**: Budget and business rates, wages and employment rights, deposit return and packaging fees, HFSS rules, CMA (fuel, loyalty and unit pricing, consumer powers), Groceries Code, retail crime, tobacco, vapes and alcohol, food law and UK–EU trade, courts and planning cases, data and cyber, Scotland, Wales, NI and Ireland. Label each In force, Legislated (with date), Proposed or Court. Include legislated changes not yet in effect as `background: true`.

Sources that work: thegrocer.co.uk, grocerygazette.co.uk, retailgazette.co.uk, retail-week.com, kamcity.com, retailtimes.co.uk, cityam.com, proactiveinvestors.com, sharecast.com, talkingretail.com, conveniencestore.co.uk, igd.com, which.co.uk, brc.org.uk, worldpanelbynumerator.com, nielseniq.com, gov.uk, company press centres, fwi.co.uk, farminguk.com, fruitnet.com, law-firm briefings. Site-restricted searches of BBC, Guardian, Reuters, FT, Telegraph, Independent and Sky are often refused: use syndicated copies and say so.

## 4. X (Twitter): the workaround
No login or API key. Keyword search of X is not possible this way, so find posts first, then read them.
1. **Find posts**: web search restricted to the domain `x.com` (for example "Tesco Clubcard", "Aldi new store", each retailer name with a topic). Collect `https://x.com/<handle>/status/<id>` URLs.
2. **Read a post**: GET `https://publish.x.com/oembed?omit_script=1&url=<post url>`. The `html` field holds the text and `author_name` the author. Long posts are cut with "…". (`publish.twitter.com` redirects to this host.)
3. **Date a post** from its id: milliseconds since 1970 = `(id >> 22) + 1288834974657`. Drop posts outside the window.
4. **Account feeds**, where `x.com` is reachable: fetch `https://x.com/<handle>` with a browser User-Agent to get the latest five post ids, then `https://cdn.syndication.twimg.com/tweet-result?id=<id>&token=x`; fall back to step 2. Cloud sessions usually cannot reach `x.com` and get 403 from the syndication host, so rely on steps 1 to 3 there.
5. Network allowlist needed: `publish.x.com`, `publish.twitter.com`.
6. Tag claims from unknown accounts `unverified`. Say in the summary that X was sampled, not searched in full.

## 5. YouTube
If Composio with YouTube is connected, search there by date and view count; otherwise web search for videos on each retailer in the window. Keep title, channel and date. Treat commentary channels as sentiment, not fact.

## 6. File the sources
- De-duplicate by URL (ignore `www.` and trailing `/`) across sweeps. Do not de-duplicate against the Archive: each report stands alone. Prefer the retailer sub-collection over Market-wide.
- One item per source: `items_add`, kind `link`, into the matching sub-collection, with `name` = headline, `description` = "<outlet>, <date>. <summary>", `tags` = retailer or topic, plus `x`, `youtube`, `background` or `unverified` where they apply. X links get a snapshot automatically.
- Split filing across parallel workers, about 20 calls per message. Report counts and failures.

## 7. Write the summaries
Three Markdown documents, each saved as a file and as a note:
- **Main summary**: market scoreboard (share, sales growth, inflation), Tesco, each competitor, themes, YouTube, what is coming, gaps and caveats, X section, new findings.
- **Mergers and acquisitions**: short version, then per retailer, what it means for Tesco, not found.
- **Laws and regulation**: table of dates to watch, then per topic, who is most affected, not found.

Rules: plain short sentences; every figure traceable to a filed source; mark anything you calculated yourself; flag conflicts between sources instead of choosing silently; end with what was not found or not verified. On a repeat run the three notes are new; add a short "Changes since the last report" section to each by comparing with the archived note of the same name.

## 8. Images
Every collection cover and note thumbnail must be **square** (1200×1200 covers, 1024×1024 thumbnails). Render (HTML or SVG to PNG), check width equals height, then upload: `collections_set_cover` or `items_set_thumbnail` with `source: upload`, PUT the file to the returned URL, call again with `upload_id`. No retailer logos.

## 9. Finish
Tell the user: the window, items added per sub-collection, failures, the main findings in a few lines, and the limits (sources that could not be opened, X sampled only, undated items).
