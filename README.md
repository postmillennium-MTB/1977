# Grateful Dead 1977 — Setlist Atlas

A single-file, zero-dependency HTML tool documenting every show the Grateful Dead played in 1977 — full setlists, a venue/song search, song-frequency stats, and a handful of hand-rolled SVG charts.

**Live page:** https://postmillennium-mtb.github.io/1977/ — deliberately not linked from postmillenniumrenaissance.com.

**File:** `index.html` — open it directly in a browser, or embed it via iframe like the other PMR tools. No build step, no external libraries, no fonts loaded from a CDN.

---

## What's inside

| Tab | What it does |
|---|---|
| **Shows** | All 60 shows, chronological, grouped into 5 tour legs. Tap a date to expand the full setlist, which also links out to a date-filtered archive.org search for that night's recordings (or straight to a confirmed one). Also has a Random Show button, and an "On this day in 1977" banner that appears when today's date matches a show. |
| **Search** | Toggle between searching venues/cities/states and searching songs. Song mode highlights the match and shows how many of the 60 shows it appeared at. |
| **Stats** | Headline numbers (most-played song, unique songs, longest/shortest setlist, etc.), a song search box, a full sortable ranking table of every song played, and a Rarest Setlists table (shows with the most songs played at 3 shows or fewer that year). |
| **Graphics** | Eight charts: a US map tracing the tour route in chronological order, color-coded by tour leg; most-played songs (bar); shows by state (bar); shows by state (pie, top 5 + "Other"); set 1/set 2/encore split (pie); shows by region (pie); setlist length across the year (scatter); and songs per set across the year (scatter, toggled between Set One / Set Two / Encore). |
| **Quiz** | Multiple-choice trivia. Song counts, head-to-head song comparisons, venue counts and the shows-outside-the-USA question are generated live from the `SHOWS` data, so they can't drift out of sync. The history questions and the "never played in 1977" trick answers are hand-written lists, so check those facts by hand when editing them. |

Every show has its own shareable link: add its date to the URL, e.g. `#1977-05-08`.

---

## Data & sourcing

Every show's setlist was compiled from a Jerry Stratton–lineage database (the same research lineage that became DeadBase, mirrored at `cs.cmu.edu/~mleone/gdead/` and `cs.cmu.edu/~gdead/`), then cross-checked wherever possible against:

- archive.org show pages and box-set descriptions
- dead.net's official show archive
- Grateful Dead box-set liner notes (Dick's Picks, Dave's Picks, and standalone archival releases)
- Wikipedia entries for specific releases and shows

Most shows were confirmed against **two or more independent sources**. Where sources disagreed or a set break wasn't explicitly labeled, that show carries a `flag` field, and a note is shown right in the expanded setlist rather than being silently guessed.

### One correction worth knowing
*Sunshine Daydream*, the famous outdoor show at Veneta, Oregon, is often misfiled into 1977 — it's actually **August 27, 1972**. It's deliberately excluded from this dataset.

### Tracking confirmed recordings
Most shows link out to a generic, date-filtered archive.org search (`archive.org/details/GratefulDead?and[]=date:"1977-MM-DD"`) since most dates have several tapes floating around. Where a specific recording has been confirmed instead, its exact archive.org identifier is stored in that show's `archiveId` field, and the app links straight to it rather than a search. This is tracked live rather than hardcoded here: the Stats tab's "Confirmed recordings" tile and a small tape-reel badge next to the venue name in the Shows tab both read `archiveId` directly off the `SHOWS` data, so the count and the badges stay accurate as more identifiers get confirmed.

### Known limits of the data
- **Segue arrows are incomplete.** Many shows have none marked, so a missing ">" does not mean the band stopped between songs.
- **Songs are counted once per show.** A song the band left and came back to the same night counts once in the rankings, charts and quiz. The Stats table shows the raw total beside it where the two differ ("Playing in the Band": 17 shows, 32 times). Setlist lengths and the set 1 / set 2 / encore split do include reprises.

### Shows with an inferred set break or encore (2)
- **Nov 1, 1977** (Detroit) — set break placed at a documented tuning pause, not an explicit "Set 1 / Set 2" label.
- **Dec 30, 1977** (Winterland) — the Set 2 / encore boundary is inferred from typical show shape.

Oct 28, 1977 (Kansas City) was previously in this list — its "Casey Jones" encore is now confirmed via a specific archive.org recording. Nov 6, 1977 (Binghamton) was too — its "Johnny B. Goode" encore is on the official release, Dave's Picks Vol. 25.

### Shows with no encore documented (6)
Apr 22 (Philadelphia), Apr 26 (Passaic), May 4 (Palladium), May 19 (Atlanta), Oct 1 (Portland), Oct 11 (Norman). These may genuinely have ended without an encore rather than being missing data.

---

## Officially released shows

Where a show in this dataset was released as part of an official Grateful Dead / Rhino archival series, that's noted in its `notes` field and summarized here. This list reflects only what's been verified and tagged so far — it isn't necessarily exhaustive of every 1977 show that's seen an official release.

| Date(s) | Venue | Release |
|---|---|---|
| Feb 26 | San Bernardino (tour opener) | Dave's Picks Vol. 29 |
| Apr 29 & 30 | The Palladium, NYC | Download Series Vol. 1 |
| May 3 & 4 | The Palladium, NYC | Dave's Picks Vol. 50 |
| May 5, 7, 8, 9 | New Haven / Boston / Cornell / Buffalo | *May 1977: Get Shown the Light* |
| May 11, 12, 13, 15, 17 | St. Paul / Chicago (2) / St. Louis / Tuscaloosa | *May 1977* box set |
| May 8 | Cornell (Barton Hall) | Not a release: added to the Library of Congress National Recording Registry, 2011 |
| May 19 & 21 | Atlanta / Lakeland | Dick's Picks Vol. 29 |
| May 22 | Hollywood, FL | Dick's Picks Vol. 3 |
| May 25 | Richmond (The Mosque) | Dave's Picks Vol. 1 |
| May 26 | Baltimore | Dave's Picks Vol. 41 |
| May 28 | Hartford | *To Terrapin: Hartford '77* |
| Jun 7–9 | Winterland | *Winterland June 1977: The Complete Recordings* |
| Sep 3 | Englishtown | Dick's Picks Vol. 15 |
| Oct 1–2 | Portland | Dave's Picks Vol. 45 |
| Oct 7, 11, 14, 16 | Albuquerque / Norman / Houston / Baton Rouge | Road Trips Vol. 1 No. 2 (selections only, not complete shows) |
| Oct 29 | De Kalb | Dave's Picks Vol. 33 |
| Nov 4 | Hamilton, NY (Colgate) | Dave's Picks Vol. 12 |
| Nov 5 | Rochester | Dick's Picks Vol. 34 |
| Nov 6 | Binghamton | Dave's Picks Vol. 25 |
| Dec 29 | Winterland | Dick's Picks Vol. 10 |

---

## How to add or correct a show

The `SHOWS` array and a `SHOW_TEMPLATE` object with full instructions live at the top of the `<script>` block, right above the data. In short:

1. Copy `SHOW_TEMPLATE`, fill in date / venue / city / state.
2. List songs in performance order. Use `{t:"Song Title", seg:true}` instead of a plain string for any song that segues into the next one (renders as "Song Title >").
3. **Reuse existing spelling** for repeated songs — search the file first (e.g. always "Playing in the Band", never "Playin' in the Band") or the Stats tab will count it as a separate song.
4. If you're not sure exactly where a set break or encore falls, add a `flag` string rather than guessing silently.
5. If the city isn't already in `CITY_COORDS` (just above the chart builders), add its `[lng, lat]` there too, keyed `"City|ST"` — otherwise that show just won't appear on the tour-route map (everything else about it still works fine).

Everything else — the Search tab, Stats tab, and all eight charts — is computed from the `SHOWS` array at load time, so adding a show automatically flows through everywhere except the one step above. Nothing else needs to be touched.

---

## Design notes

Since this is Grateful Dead content rather than mountain biking, it uses its own theme instead of the PMR trail palette: deep indigo background, marigold and dusty-rose poster-ink accents, a cream "paper" surface for expanded setlists, system-font serif/mono/sans pairing (no web fonts), and ticket-stub-style tabs with a CSS-only perforated edge as the one signature flourish. All charts are hand-rolled inline SVG — no charting library.

The header is a hero band using the PMR desert pattern (`moose-bolt-tile.webp` — a 640px, ~65KB derivative of the full-res `moose-bolt.png` asset, tiled as a CSS background with a dark scrim gradient fading into the page below it for text legibility).

Five color schemes are available from the buttons at the top, named after the band's keyboardists: **Godchaux** (the default — Keith Godchaux was actually on keys for this '77 tour, in the same deep-indigo/marigold palette as the rest of the site), **Mydland** (1979–1990, styled as a 70s/80s wood-paneled-den palette — espresso browns, harvest gold, rust, avocado green), **Welnick** (1990–1995, styled as early-90s neon — near-black background with hot-pink and electric-violet accents), **Pigpen** (the original frontman — smoky teal-charcoal with whiskey-amber and neon-sign red), and **Hornsby** (early-90s touring keyboardist — burgundy-plum with brass-gold and dusty rose). The charts follow the selected scheme, using a set of five series colors per scheme that were checked to stay distinguishable from each other, including for red-green colorblind readers.

## License

© 2026 Post Millennium Renaissance. All rights reserved. Patent documents and third-party images are not covered.

Code, data, studies and images by others stay with their owners, under their own licenses. See [LICENSE](LICENSE).
