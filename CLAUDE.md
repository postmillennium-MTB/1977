# Grateful Dead 1977 — Setlist Atlas

One self-contained `index.html` (markup, CSS, data, JS), served by GitHub Pages at
https://postmillennium-mtb.github.io/1977/. See README.md for features, sources and data status.

## Standing decisions
- **Unlisted on purpose.** The PMR website does not link here. Don't add a homepage card,
  wrapper page or sitemap entry unless Jon asks.
- **One file, no dependencies.** No build step, libraries, CDN links or web fonts. It must run
  by double-clicking it.
- **Its own look.** It does not use the PMR trail palette.
- Jon doesn't code. Explain changes and tradeoffs in plain language.

## Data rules
- **Never guess.** Verify every setlist, date and release claim against a source. If a set break
  or encore is uncertain, add a `flag`. A gap is better than an invention.
- Follow the HOW TO ADD A SHOW comment above `SHOWS`, and reuse existing song spellings exactly.
- `officialRelease` means the show itself was released. If only selections appear on a
  compilation, say so in `notes` and leave the field out.
- `archiveId` is only for an exact, confirmed archive.org identifier.
- The history questions and trick answers in the Quiz section are hand-written. Check them too.

## When you change something
- A show's encore, flag or release also appears in README.md's lists. Update both.
- "60 shows", "26 states" and "remaining 21" are typed by hand in the HTML.
- Songs are counted by show (`songCounts`), not by raw plays (`songPlayTotals`). Say "shows" in
  labels, and show the raw total only where reprises make it differ.
- A new color scheme needs a CSS block and a button in the header. Its `--chart-1` to `--chart-5`
  must be checked for colorblind separation and contrast, not just copied from the accents.
- For colored words use `--rose-ink`/`--teal-ink` (on paper) or `--rose-light` (on the dark
  background), never plain `--rose`/`--teal`. Text needs 4.5:1 contrast in all five schemes.
- Buttons are at least 40px tall, and right/wrong or status never relies on color alone.
- Before committing, open the page at phone and desktop width, click all five tabs, and check
  for console errors.

## Known open items
- Segue arrows are incomplete, and need show-by-show sourcing.
- Encores for Apr 22, Oct 1 and Oct 11 are listed as undocumented, not confirmed absent.
