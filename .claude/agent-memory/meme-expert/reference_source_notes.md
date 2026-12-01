---
name: source-notes
description: Which trend sources worked or failed during research, and how to reach them (KYM pages, Bluesky API status, time lookup, independence rules)
metadata:
  type: reference
---

Source behavior observed on 2026-10-13. Re-test failures before relying on them.

- **Bluesky public API returned HTTP 403** on `public.api.bsky.app/xrpc/app.bsky.feed.searchPosts`. Try once per session. If it fails, note "no Bluesky data" in briefs.
- **KYM front page** (`knowyourmeme.com/`) lists the newest entries and editorials with relative times. It's the fastest way to find this week's memes. `knowyourmeme.com/memes/trending` returns 404.
- **KYM Weekly Meme Roundup** editorials cover about five fresh memes each. Search for "The Weekly Meme Roundup".
- **KYM Meme of the Month** poll and "See the winner" pages give a monthly ranked list with vote shares.
- KYM editorial URLs redirect (301) to `trending.knowyourmeme.com/editorials/guides/...`. This is the same publisher, so follow the redirect.
- **Independence.** KYM entries, editorials, and polls count as one publisher. meme.com pages restate KYM, so they don't count as independent either. NBC local-station sites (nbcwashington, nbcbayarea, and so on) syndicate one NBC News story, so cite one of them.
- Generic "trending memes <month>" searches return stale SEO listicles. Prefer KYM editorials, then search news for each meme by name.
- **Yahoo** (yahoo.com/entertainment, sg.news.yahoo.com) republishes KYM explainers under the same title and byline. Not independent. mendoi-apps.com cites KYM too. popcreep.com didn't cite KYM (2026-10-17).
- **TikTok oEmbed works** for videos: `https://www.tiktok.com/oembed?url=<video URL>` returns caption and author. Photo posts return 400. Plain TikTok pages return nothing. Date a post from its ID: `id >> 32` is Unix seconds. X IDs: `(id >> 22) + 1288834974657` is Unix ms.
- **Fresh memes aren't in the search index.** WebSearch "standard" mode missed memes 1–2 weeks old. "extended" mode found them.
- **last30days wrapper** (fixed 2026-10-18): run `research '<topic>' trends/plans/<slug>.json`. Without a plan, it exits 2. Plan JSON fields: intent, freshness_mode "strict_recent", cluster_mode, and subqueries (label, search_query, ranking_query, sources, weight). The engine kept only 2 of 3 subqueries. It returns Reddit and YouTube only. Meme-name queries for TikTok/X memes found nothing on Reddit or YouTube, and broad queries surfaced generic threads. Use it to find leads and check Reddit traction, not to confirm stages. KYM roundups stay the main source for new memes.
- **Blocked on 2026-10-18:** WebSearch `allowed_domains: reddit.com` (400), X oEmbed `publish.x.com` (402), YouTube watch pages (Google captcha), Empire, meme.fandom.com (402), Just Jared, Thunderdungeon, Cybernews (403). Fresh memes often have only KYM coverage, so confidence ends up low.
- **2026-10-26 changes.** Bash denied `last30days.mjs diagnose`, so the wrapper was unavailable that run. Try it once per run. TikTok oEmbed now returns only `embed_product_id` and the player, with no caption or author, so it confirms only that a video exists. Date the video from its ID.
- **2026-10-26 later run.** Bash denied the wrapper again. TikTok `/discover/` pages return only the title to WebFetch. Bluesky still 403. brainrothub.com/wiki pages describe brainrot/TikTok memes with dates and don't cite KYM, so they can count as a weak independent source.
- **Clock check.** Don't estimate `last_verified`. Fetch timeapi.io right before writing. One run wrote a timestamp minutes ahead of real time.
- **2026-11-02 run.** Bash denied the wrapper `diagnose` a third time. Bluesky still 403. X `x.com/i/trending/<id>` pages return 402, but their titles appear in WebSearch and count as an X-side source dated by ID. KYM `photos/<id>` pages give the direct `i.kym-cdn.com/photos/images/original/...` URL; X-screenshot photos usually need only a top crop for the avatar. trendhaus.ai logs TikTok trends with a "first seen" date and no KYM citation (weak aggregator).
- **KYM cover images often show private people** (TikTok trend collages). Expect to delete the still and point to a caption-only frame instead.
- **Add a query param** (for example `&v=2`) to timeapi.io to get past the WebFetch cache.
- **Trademark searches (2026-11-02).** tmsearch.uspto.gov returns an empty JS shell to WebFetch. Trademarkia works: `trademarkia.com/search/trademarks?q=%22<PHRASE>%22` (quote it for exact match; unquoted is fuzzy). It's a third-party US mirror, so say so. Justia trademarks 403. EUIPO eSearch reset the connection and TMview returned blank, so EUIPO stays `unknown`.
- **2026-12-01 run.** The wrapper ran (diagnose and research both allowed), but it returned nothing: Reddit 403 "Blocked", YouTube yt-dlp hit a sign-in wall, and TikTok discovery was empty with no ScrapeCreators key. Bluesky still 403. **virlo.ai/trends/<slug>** gives a dated status ("it's peaking"), weekly creator counts, and growth. It's a useful recent aggregator source; slugs don't always exist (huss-huss-huss 404). Web search summaries can misstate these pages, so fetch the page. Fan explainers with their own data: genzdecoded.com (doesn't just restate KYM), alphabetaminds.com (cites KYM, adds counts).
- **Trademark searches, 2026-12-01.** Trademarkia still works. Run a control search (`%22JUST%20DO%20IT%22` returns Nike marks) to prove a zero result is real. Its `&page=N` param paginates. EUIPO eSearch (ECONNRESET) and TMview (empty) failed again. Expect EU results to stay `unknown`.
- **Official trademark registers, 2026-12-01 04:00Z (all failed, don't retry them all each run).** USPTO tmsearch returns a JS shell; `/api-v1-0-0/tmsearch` 404 (POST-only); TSDR is number-only. EUIPO eSearch ECONNRESET; `api.euipo.europa.eu` needs OAuth (401). TMview page empty, `/tmview/api/search/results` "Request Rejected". WIPO Brand DB is an altcha CAPTCHA shell, `api.branddb.wipo.int` 403. Only Trademarkia works; report official registers as not reached.
- **KYM front page plus the monthly "Cast Your Vote" poll** gave the full month's candidate list in two fetches. Check related KYM entries (e.g. Meximutt) for coded or ethnic-caricature origins before rating risk.
- **Current UTC time.** WebFetch caches timeapi.io for 15 minutes, so a second call returns the old time. `worldtimeapi.org` reset the connection. `https://timeapi.io/api/Time/current/zone?timeZone=UTC` worked.
