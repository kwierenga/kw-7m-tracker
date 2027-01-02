# kw-7m-tracker

Daily property-listings tracker for the Upton Estate Golf & Country Club area in Jamaica plus several other north-coast spots. Scrapes 7 sources, dedups, filters by 7-mile radius + budget, publishes a digest to GitHub Pages.

**Live page:** https://kwierenga.github.io/kw-7m-tracker/

## Why this exists

Jamaican real-estate sites rarely take down sold listings, so old postings clutter results. The whole point of this tracker is **detecting fresh listings** — properties that weren't in the previous run AND (where the site exposes a listed-on date) were published within the last 7 days. Dedup is a digest-cleanliness feature, not the main signal.

## Search parameters

Configured in [`src/regions.py`](src/regions.py):

- **Regions tracked:**
  - Upton Estate Golf & Country Club (Ocho Rios area, the canonical center)
  - Duncans (Trelawny)
  - Discovery Bay
  - Runaway Bay / Cardiff Hall
  - Mammee Bay
  - Port Antonio (Portland)
  - Negril
  - Moneague
  - Treasure Beach (St Elizabeth)
- **Radius:** 7 miles per region
- **Budget:** homes ≤ $800K USD, land ≤ $350K USD (per region)
- **Boost keywords** per region — see `boost_keywords` in `REGIONS`

A listing matches if it falls inside any region's geo radius (or is keyword-boosted into it when geocoding is poor) AND its price is under that region's cap.

## Architecture

```
GitHub Actions cron (daily 13:00 UTC = 8 AM Jamaica)
   │
   ├─► curl_cffi scrapers (chrome131 TLS fingerprint) ──► RawListing[]
   │
   ├─► Normalize: geocode, JMD→USD via daily FX, dedup, region-match, keyword boost
   │
   ├─► SQLite (data/listings.db, committed when listings change — git is the history)
   │
   ├─► Diff: classify each listing as new-since-last-run / still-active / dropped-off
   │   (a listing only counts as 'dropped' when ALL of its sources scraped successfully —
   │    avoids phantom drops on transient scraper failures)
   │
   ├─► Render docs/index.html + docs/archive/<date>.html → GitHub Pages
   │
   └─► Commit only when there is at least one new or dropped listing.
       Silent days produce no commit and no GitHub email.
```

## Sources scraped

| Source | Status | Notes |
|---|---|---|
| realtor.com international Jamaica | ✅ active | ~25 cards/page, server-rendered |
| caribbeanrealestatemls.com | ⏸ disabled | Read-only MCP catalogue (the site's `llms.txt` asks agents to use it rather than scrape) — exact price, coordinates, status. Since 2026-10-21 it returns 401 without an account key; sign-up code emails never arrived, so it was taken out of `ALL_SCRAPERS` on 2026-11-14. To re-enable: store the key as the `CARIBBEAN_MLS_ACCESS_KEY` secret, re-add it to `ALL_SCRAPERS`, and give it a `BACKFILL_SOURCES` window |
| cbjamaica.com (Coldwell Banker JA) | ✅ active | Featured + recent properties |
| millennium properties | ✅ active | `/property-search?page=N` paginated |
| golden gates realty JA | ⛔ blocked | Same template as Millennium. Its AWS WAF 403s hosting-provider IPs (GitHub Actions) since 2026-07-14; a home IP with `curl_cffi` got through on 2026-11-13, a plain Python client did not. Pure `MLS-` mirror, so remax_elite now carries its inventory. Still tried daily; the digest shows an outage notice while it fails |
| century21jm.com | ⛔ blocked | Same block as golden gates since 2026-07-14. While blocked it moved to the shared vendor template (`div.property_listing_items`, `/property-search?rent_sale=sale&page=N&limit=100&range=L`); the parser needs rewriting if it is ever run from a residential IP |
| xposure InteractiveLink | ✅ active | Manual ingest from `data/xposure_urls.txt` |
| getkeez.com | ✅ active | Public JSON API at `/api/properties` — exact lat/lon, walked per parish (AN/MR/TR/PO/WE/EL) |
| remax-elite.com.jm | ✅ active | Walks each region centre with the site's own proximity search (`?lattitude=&longitude=`, ~10 km), cheapest first, until the budget cap; results carry the region as a hint. The old flat walk saw the ~500 most expensive listings only, hence no in-region hit 2026-07-01 → 2026-11-13. Nearly all IDs are `MLS-…`, the same feed the blocked sites mirror |
| Sagicor Properties (sagicorproperties.com) | ⛔ blocked | Same template as Golden Gates; same block since 2026-07-14. Its `/property-search?…&parish=` URL now 404s, so the scraper needs re-discovery as well as a residential IP |
| Sotheby's Jamaica | ❌ dropped | AWS WAF JS challenge — needs Playwright |
| properstar.com/jamaica | ❌ dropped | Cloudflare-tier anti-bot; not worth it |
| RE/MAX Jamaica | ❌ dropped | The .com domain is recruitment brochure, not listings |
| jamaica-homes.com | ❌ dropped | Substack newsletter, not a listings site |
| Facebook Marketplace | ⏳ deferred | Login-walled; could add manual paste-in like xposure |

## Quick start

```powershell
# Clone & install
git clone https://github.com/kwierenga/kw-7m-tracker.git
cd kw-7m-tracker
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# Run smoke tests
.\.venv\Scripts\python.exe -m unittest discover -s tests

# Dry run (no docs/ update)
.\.venv\Scripts\python.exe -m src.main --dry-run

# Real run (writes docs/, updates DB)
.\.venv\Scripts\python.exe -m src.main
```

The GitHub Actions workflow does the same thing every day at 13:00 UTC and commits the result — but only on days where there is at least one new or dropped listing, so you don't get a stream of empty-day emails.

## Layout

```
src/
  regions.py        Multi-region config (Upton + 8 other spots)
  models.py         RawListing + NormalizedListing
  dates.py          Jamaica dd/mm/yyyy-aware date parser
  geo.py            Haversine + parish/town centroids
  fx.py             Daily JMD/USD via open.er-api.com (cached per-day)
  store.py          SQLite + upsert + first-seen / last-seen tracking + run_log
  normalize.py      Geocode + price + type-infer + region-match + rental filter
  dedup.py          Merge close-by + close-priced listings across sources
  diff.py           Classify new-since-last-run / active / dropped-off
  digest.py         Jinja HTML render + write_static_site to docs/
  photos.py         First-image extraction helper for scrapers
  scrapers/
    realtor_com_intl.py
    cb_jamaica.py
    caribbean_mls.py
    millennium.py
    golden_gates.py
    century21_jm.py
    xposure_manual.py
  main.py           Orchestrator

scripts/
  inspect_sites.py  Probe sites & save HTML to data/inspect/ (one-off)

tests/
  test_parsers.py   Smoke tests for each scraper against captured fixtures
  fixtures/         Saved HTML (Mapbox tokens redacted)

data/
  listings.db            SQLite (committed when listings change)
  fx_cache.json          Daily FX rates (committed)
  last_digest.html       Local preview (committed)
  last_run_status.json   Most recent run summary, consumed by the workflow to
                         decide whether to commit (committed)
  inspect/               Raw scraped HTML for parser dev (gitignored)
  xposure_urls.txt       Manual-ingest URLs for xposure listings

docs/
  index.html        Latest digest (served via GitHub Pages)
  archive/          Dated snapshots of past daily runs

.github/workflows/
  daily.yml         Daily cron + manual trigger; commit-only-when-changed
```

## Important conventions

### Date parsing — Jamaica is dd/mm/yyyy

Jamaica uses dd/mm/yyyy, NOT US mm/dd/yyyy. All ambiguous numeric date parsing goes through [`src/dates.py:parse_jamaica_date`](src/dates.py). Internally everything moves as ISO 8601 (yyyy-mm-dd) which is unambiguous. Don't add ad-hoc date parsing elsewhere.

### Anti-bot

All scrapers use `curl_cffi` with `impersonate="chrome131"` to defeat TLS-fingerprint anti-bot (Cloudflare, etc). Each scraper warms up by hitting `BASE/` once before the deeper URL — without warmup, sites occasionally return 0 cards on subsequent runs.

Sites behind **AWS WAF JavaScript challenges** (Sotheby's, Sagicor) cannot be cracked with curl_cffi — they require executing the challenge JavaScript. Adding Playwright would unlock them; deferred for now.

### Rentals are filtered out

Klaas is buying, not renting. Rentals are dropped at two layers:
1. Per-scraper, where the source HTML clearly distinguishes (millennium / golden_gates / century21_jm)
2. In `src/normalize.py:_looks_like_rental()` as a safety net (matches "for rent", "/month", etc.)

### Multi-source dedup display

When dedup merges listings from multiple sources, the digest shows the **most reputable** source's URL prominently and others as a smaller "also at" line. Source ranking is in `SOURCE_RANK` in [`src/digest.py`](src/digest.py).

### "Dropped off" never fires for a flaky source

`store.listings_dropped_in_run` only flags a listing as dropped if **all of its sources successfully scraped this run**. If any source the listing depends on failed or didn't run, the listing is held in 'still active' rather than reported as dropped. Otherwise a single transient cb_jamaica 503 would fire dozens of false drop alerts every day.

Two further guards in `src/main.py`: a source that returns fewer than half its previous run's cards (`PARTIAL_SCRAPE_RATIO`) is treated as a truncated walk and excluded from drop detection for that run, its listings kept; and at most `MAX_DROP_PROBES` candidate URLs are probed per run, the rest staying 'still active'. On 2026-11-14 remax pages took 20-30 s each, a region's walk timed out, and the 70 listings it missed were each probed before being (correctly) held — a 31-minute run.

### Per-source counts in every digest

The footer of every digest lists how many cards each scraper returned this run, with failed sources marked `FAILED` in red. Day-over-day comparisons in `data/last_run_status.json` (and the `run_log` table inside `listings.db`) make scraper rot visible quickly.

A scraper that returns **zero** listings is recorded as `FAILED` too (except `xposure`, which is manual ingest — see `MAY_RETURN_EMPTY` in [`src/scrapers/__init__.py`](src/scrapers/__init__.py)). An empty result from a real listings site means a layout change or a block; a silent 0 would hide it and let the source count as active for drop detection.

A failed source's listings can't be shown (they weren't re-confirmed this run), so every failing source also gets a notice under the summary: when its current failure streak began and how many listings it's hiding (`store.source_outages`).

### A newly added or fixed source must not flood 'new'

A scraper that starts covering a region for the first time delivers hundreds of listings that have been on the market for months. `BACKFILL_SOURCES` in [`src/scrapers/__init__.py`](src/scrapers/__init__.py) names such a source and the last run date of its backfill window; rows first seen only through it are inserted with `first_seen_iso` = tracker epoch (`store.upsert_listings`), so `diff.classify` treats them like the launch cohort (age unknown → active) instead of 'new'. Remove the entry once the window has passed.

### Region hints from a source's own location search

Cards on most sites only name a district and parish, and a parish centroid is a poor stand-in for "within 7 miles" (every "…, St. Ann" card lands wherever that centroid sits — Mammee Bay). When a scraper runs the site's own proximity search around a region centre, it records the region in `RawListing.region_hints`; `normalize_one` then uses the hints for region membership (`location_confidence='proximity'`) instead of the centroid. Exact coordinates in the card still win.

### Price changes compare the seller's asking price

Price drops, and the "recent price change keeps an old listing active" rule, compare the source's own asking amount rather than our USD conversion, and ignore moves under 2% (`MIN_PRICE_CHANGE_PCT` in [`src/store.py`](src/store.py)). Comparing converted USD turned daily exchange-rate movement into 100+ phantom drops. The daily FX fetch also holds back any single-day jump over 5% until the next day's fetch confirms it ([`src/fx.py`](src/fx.py)).

### Card photos go through a resizer

The sources hand out their original photos (keez serves the same 3-4 MB file for every "size"; remax_elite's CDN has no smaller variant), and the digest shows them in a 140 px box, so a day's new cards pulled ~60 MB and the thumbnails sat grey for a long time. [`src/digest.py`](src/digest.py) routes each photo through the public `images.weserv.nl` resizer (`THUMB_PROXY`, ~20 KB per thumbnail). A CDN that answers 403 to the proxy goes in `THUMB_DIRECT_HOSTS` and keeps its original URL (remax_elite's does), and every `<img>` falls back to the original via `data-orig` if the proxied request fails, so the resizer being down degrades to today's heavy page rather than to missing photos.

### Every persisted client-side filter must stay switchable off

The page keeps its view filters in `localStorage`. The "only price drops" toggle is only rendered on a day that has a drop, so a persisted only-drops preference would hide every listing on the next drop-free day with nothing visible to turn it off (this happened on 2027-01-01: the page looked like it had stopped loading homes). The script resets that preference when the toggle is absent, and warns next to the filter checkboxes when "Only interested" is on with nothing starred. Any new filter needs the same treatment: render its control whenever it can be active, or reset it when the control is missing.

### Mapbox token gotcha for fixtures

When committing saved HTML as test fixtures, GitHub push protection blocks the push because Jamaican real-estate sites embed **Mapbox public tokens** in their HTML for map widgets. Strip them before committing fixtures with a regex like `(?:pk|sk)\.[A-Za-z0-9_.\-]{40,}` → `REDACTED_TOKEN`.

## Adding a new scraper

1. Save target HTML with `scripts/inspect_sites.py` (or write an ad-hoc probe).
2. Inspect to find listing-card CSS selectors.
3. Create `src/scrapers/<name>.py` modeled on existing ones — must export `scrape() -> list[RawListing]`.
4. Add to `ALL_SCRAPERS` in `src/scrapers/__init__.py`.
5. Add `SOURCE_RANK` entry in `src/digest.py`.
6. Drop a saved fixture (Mapbox-redacted) at `tests/fixtures/<name>.html`.
7. Add a smoke test in `tests/test_parsers.py`.

## Outstanding work

- Detail-page fetching for accurate beds/baths/sqft (listed-on done; beds/baths/sqft is the next accuracy win)
- Manual paste-in ingest for Facebook Marketplace listings (same pattern as xposure_urls.txt)
