# Calendar Grid

GitHub's contribution calendar is always a fixed **53 weeks × 7 days** grid. ContribKit builds that grid deterministically so rendering is stable regardless of which days GitHub actually returned. The logic lives in `domain/services/calendar-grid.ts`.

```
53 weeks
┌───────────────────────────────────────────── ... ─┐
│ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢   Sun
│ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢ ▢   Mon
│ ...                                                (7 rows)
└───────────────────────────────────────────── ... ─┘
```

`SVG_GRID_CELL_COUNT = SVG_WEEKS (53) × SVG_DAYS_PER_WEEK (7) = 371` cells.

---

## Aligning to week boundaries

A year doesn't start on a Sunday, so the grid starts on the **Sunday on or before** January 1st of the target year:

```
start = (year-01-01) shifted back by getWeekday(year-01-01) days
```

From `start`, it walks forward exactly `SVG_GRID_CELL_COUNT` days, producing one `ContributionDay` per cell. Date math (`addDays`, `getWeekday`) is pure ISO-string arithmetic in `domain/services/dates.ts`.

---

## Filling cells

Parsed days are first turned into a lookup map keyed by ISO date:

```
buildGridFromApi({ days, year })
  → map: date → { level, count }
  → buildCalendarGrid({ map, year })
```

For each of the 371 positions:

- look up the date in the map,
- if present, use its `level` (run through `clampLevel`) and `count`,
- if absent, emit `{ level: 0, count: null }`.

This guarantees a complete, gap-free grid even when GitHub omits leading/trailing days outside the year.

---

## Why deterministic matters

Because the grid is derived purely from the date and the parsed map, the same input always yields the same output. That keeps SVG rendering reproducible and cacheable, and makes the grid trivially unit-testable. (Placeholder/skeleton grids in the UI use a seeded PRNG for the same reason — see **[Deterministic Randomness](Mulberry32)**.)

---

## See also

- **[HTML Parsing](HTML-Parsing)** — produces the days fed into the grid
- **[SVG Rendering](SVG-Rendering)** — chunks the grid back into weeks to draw it
