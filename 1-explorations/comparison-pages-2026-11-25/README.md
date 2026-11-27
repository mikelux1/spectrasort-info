# Comparison pages — Slidebox + Swipewipe alternatives

Two finished marketing pages, not yet deployed to the live site. Final copy, edited 25–26 Nov 2026.

- `slidebox-alternative/index.html` → `/slidebox-alternative/`
- `swipewipe-alternative/index.html` → `/swipewipe-alternative/`

## Preview them

The pages load the live site's stylesheet and images with root-relative paths (`/assets/…`), so
opening the file directly renders unstyled. Serve the repo root instead:

```bash
cd /Users/mike/dev3/spectrasort-info
python3 -m http.server 8765 --bind 127.0.0.1
```

Then open:

- http://127.0.0.1:8765/1-explorations/comparison-pages-2026-11-25/slidebox-alternative/
- http://127.0.0.1:8765/1-explorations/comparison-pages-2026-11-25/swipewipe-alternative/

The internal links (footer, related pages) point at the live site's paths and will not resolve from
the preview; that is expected.

## Layout consistency with the other comparison pages

Rewritten on 26 Nov to use the two live "vs" pages (`/spectrasort-vs-google-photos/`,
`/ai-photo-organizer-vs-apple-photos/`) as the template — in structure **and** in how the headline
reads.

- **Headline:** `SpectraSort vs Slidebox.` / `SpectraSort vs Swipewipe.` The old "A Slidebox
  alternative for the harder part." was a riddle; the vs form says exactly what the page is. The
  search-facing `<title>` keeps the words "Slidebox Alternative" / "Swipewipe Alternative", because
  those are the queries the pages are built to answer.
- **Intro:** the single-column `What Slidebox is built for` / `What Swipewipe is built for` prose
  block, matching the vs pages, instead of the two-column split.
- **Relationship section:** a prose `Two different starting points` with two `h3` subheads
  (`When Slidebox alone is enough`, `Using both`) — the same shape as the vs pages' `They share one
  library, so use both` / `When Apple Photos alone is enough`.
- **Table:** the same `Side by side` heading, with no extra intro paragraph; the "Checked 31 October
  2026" line stays below the table, where it describes the competitor facts.
- **Hero:** the three trust chips and the pricing block before the FAQ, both already added earlier
  the same day; hero label `Updated 25 November 2026`, the site convention.

## Why two pages, not one

They answer two different searches: **"slidebox alternative"** and **"swipewipe alternative"**.
One combined page would have to rank for both phrases with one title and one H1, and it would split
its relevance between two competitors whose strengths are opposite — Slidebox is swipe-first
cleanup, Swipewipe is a daily habit app. Each page can also name its competitor's real features
without the other's name diluting the title, description and FAQ. A combined "photo cleanup
alternatives" hub can be a third page later that links to both; it should not replace them.

## Entry links

When deployed, both pages are reachable from:

1. **Footer → Compare column on every page of the site** — the two links are already in the footer
   markup of these drafts; the deploy pass must add the same two links to every other page's
   footer.
2. **`sitemap.xml`** — add both URLs.
3. **`llms.txt`** — add both lines.
4. **Each other** — the "Keep reading" block at the bottom of each page links to the other.
5. **Organic search** — the primary entry; the footer is for discovery and crawling.

They are not linked from the app or the App Store listing.

## Deploy checklist

1. Copy `slidebox-alternative/` and `swipewipe-alternative/` to the repo root.
2. Add both URLs to `sitemap.xml`.
3. Add `<a href="/slidebox-alternative/">Slidebox alternative</a>` and the Swipewipe line to the
   footer Compare column of every page.
4. Add both to `llms.txt`.
5. Push to `main` (deploys the live site).

`assets/site.js` already maps `/slidebox-alternative/` → `web_slidebox_alt` and
`/swipewipe-alternative/` → `web_swipewipe_alt`, so the App Store click attribution works with no
further change.
