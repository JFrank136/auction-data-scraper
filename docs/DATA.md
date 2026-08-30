# DATA.md — BidFTA scraper: site integration & fragile assumptions

This isn't a database-backed project, but it drives BidFTA's live site through
undocumented URL params and screen-scraped HTML, and a couple of local config
quirks are easy to break by "cleaning up" without realizing why they're there.
This file exists so a future session doesn't have to rediscover any of this by
hitting the same errors again.

## BidFTA search URL (`scraper.py: build_search_url`)

BidFTA's `/archive` search page takes a single `searchSettings` query param: a
base64-encoded JSON blob (not a REST-style query string). Fields observed:

```json
{
  "searchTerm": "Cat",
  "locations": [...],       // from config.CINCINNATI_LOCATIONS
  "conditions": [...],      // from config.FILTERS['condition']
  "sort": "DATE_ASC",
  "newerThan": "2026-08-03T04:00:00.000Z",
  "olderThan": "2026-08-10T04:00:00.000Z",
  "ended": false
}
```

- `newerThan`/`olderThan` filter by auction **end time**, not start time.
  `olderThan` is exclusive.
- `ended: false` means "hasn't closed yet" — but BidFTA soft-closes auctions
  (bidding extends past the nominal end time if bids keep coming in), so an
  auction with an end time inside the window can still show up outside it if
  it got extended, and vice versa. Don't assume the auction counts returned
  will cleanly match "auctions whose listed end date falls in this range."
- The date strings hardcode a `T04:00:00.000Z` suffix, i.e. they assume
  Cincinnati is UTC-4 (EDT). During EST (roughly Nov–Mar) this is off by an
  hour — midnight Eastern is actually 05:00 UTC then, not 04:00. Currently
  unfixed; low-impact (shifts the window by an hour, not a day) but worth
  knowing if auctions near the very edge of the week seem to be
  included/excluded incorrectly in winter.

## Week-window calculation (`scraper.py: get_week_date_range`)

As of Aug 2026, this computes the **upcoming** Monday–Sunday week relative to
whenever the script runs (intended to run Sundays via `run_weekly.bat`):
`next_monday = this_week's_monday + 7 days`, window is
`[next_monday, next_monday + 7 days)`. This was previously broken (regressed
in a July 2026 commit) to compute the week that's *already ending* on the run
day instead of the upcoming one — if this logic gets touched again, sanity
check by simulating `now = <a Sunday>` and confirming the printed "Week
range" log line shows dates *after* today, not before.

## Row extraction (`scraper.py: extract_auction_from_row`)

The results table's column layout (0-indexed `<td>` cells), confirmed by
trial and error against the live site — rows with fewer than 7 cells are
skipped as malformed:

| Index | Field |
|---|---|
| 0 | Photo (`<img>` src) |
| 1 | Description (title + link) |
| 3 | Condition |
| 4 | Location |
| 5 | Ends At |
| 6 | Price |

(Column 2 — Amazon link — is skipped, not extracted.)

Title/URL extraction uses a 4-strategy fallback chain because the link isn't
always a plain `<a href>` in column 1:
1. Direct `<a>` tag in the description cell.
2. Any element with `onclick`/`data-href`/`data-url`/a "clickable" class.
3. Any `<a>` anywhere in the row, preferring one whose href contains
   `itemDetails` or `auction`.
4. Cell text only, no URL, as a last resort.

The table itself is located via a selector fallback list (`table tbody tr`,
`tbody tr`, `table tr`, `[role="table"] [role="row"]`, `.table-row`, `tr`) —
the first selector that returns more than one row (i.e. more than just a
header) wins. If BidFTA changes their markup, this is the first place to
check.

## `config.py: CINCINNATI_LOCATIONS` duplicate entries

The list intentionally repeats several location names with and without a
trailing period (e.g. `"Cincinnati - Colerain Ave"` and
`"Cincinnati - Colerain Ave."`). This isn't a copy-paste mistake — BidFTA
renders the same physical location with inconsistent punctuation depending
on context, and the location filter (`meets_criteria`) does substring
matching against this list. Removing what looks like a "duplicate" will
silently drop matches for whichever punctuation variant BidFTA happens to
use that week.

## `~/.wdm/drivers/chromedriver` cache

`webdriver-manager` downloads a new ChromeDriver build to this cache
whenever the installed Chrome version changes, and never cleans up old
ones — as of Aug 2026 there were 7+ versions cached (147.x–151.x).

As of Aug 30 2026 this cache is no longer just disk bloat — it's a
functional fallback. `scraper.py: _get_driver_path()` retries
`ChromeDriverManager().install()`'s online version-check a few times, and
if the network is still down (e.g. Task Scheduler fired right after a
Modern Standby wake, before Wi-Fi reconnected — see README's
troubleshooting section) it falls back to the newest `chromedriver.exe`
found anywhere under this cache via `_get_cached_driver_path()`. Don't
manually delete this cache to "clean up disk bloat" without knowing that
emptying it removes the offline fallback along with the old versions —
keeping at least the most recent one or two builds is worth the disk
space.
