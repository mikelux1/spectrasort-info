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

Checked against the two live "vs" pages (`/spectrasort-vs-google-photos/`,
`/ai-photo-organizer-vs-apple-photos/`) on 26 Nov. Two real differences were fixed, one was kept:

- **Added the hero trust chips** — the three pills every other comparison page carries
  (`100% on-device`, `Free 5 actions a week`, `$19.99 once — unlimited actions`). Their absence was
  the most visible inconsistency.
- **Added the pricing section** — the centred `Pricing / Five free actions a week. Pay once for
  unlimited.` block with its own CTA, placed before the FAQ as on the vs pages. The new pages had
  pricing only in the table and one FAQ answer.
- **Kept the two-column intro.** The vs pages open with a single "What X is built for" prose block;
  these pages open with "What Slidebox does well" / "Where SpectraSort differs". The two-column
  block is used across the site's guide pages, and for an "alternative" search it answers the
  reader's actual question — what does the other app do, what does this one do — in one screen.
  Rewriting it to single-column would make the copy longer for no gain.
- **Hero date label now matches the site convention**: `Updated 25 November 2026`; the
  "Checked 31 October 2026" line stays under the table, where it describes the competitor facts.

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
