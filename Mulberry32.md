# Deterministic Randomness (Mulberry32)

Some UI surfaces need a contribution grid that *looks* plausible before real data has loaded — skeleton/placeholder grids, the mini-grid, and the error page's decorative calendar. Rather than `Math.random()` (which would flicker on every render and can't be tested), ContribKit uses a **seeded** PRNG: Mulberry32. It lives in `web/src/ui/utils/mulberry.ts`.

---

## Why seeded

- **Deterministic** — the same seed always yields the same sequence, so a placeholder grid is stable across re-renders and identical between SSR and hydration (no layout flicker, no mismatch).
- **Testable** — a fixed seed gives a fixed output, so the PRNG and anything built on it can be unit-tested.
- **Tiny & fast** — Mulberry32 is a single-`uint32`-state generator, ideal for non-cryptographic visual use.

> Mulberry32 is **not** cryptographically secure. It is only used for visual placeholder data, never for anything security-sensitive.

---

## The algorithm

```ts
export const mulberry32 = (seed: number): (() => number) => {
  let state = seed;
  return () => {
    state += 0x6d2b79f5;            // Weyl increment
    let hash = state;
    hash = Math.imul(hash ^ (hash >>> 15), hash | 1);
    hash ^= hash + Math.imul(hash ^ (hash >>> 7), hash | 61);
    return ((hash ^ (hash >>> 14)) >>> 0) / 0x1_00_00_00_00;
  };
};
```

It advances an internal state by a fixed odd increment, runs it through two `Math.imul` mixing steps, and normalizes the final `uint32` to a float in `[0, 1)`.

---

## Where it's used

| Caller | Purpose |
|--------|---------|
| `ui/components/grid/calendar.ts` | seeded placeholder levels for the loading grid |
| `ui/components/grid/mini-grid.ts` | the small decorative grid |
| `ui/components/error/ContributionCode.astro` | the calendar art on error pages |

Each caller picks a seed, calls `mulberry32(seed)`, then draws from the returned function to assign placeholder levels.

---

## See also

- **[Calendar Grid](Calendar-Grid)** — the real, data-driven grid this stands in for
- **[SVG Rendering](SVG-Rendering)** — how levels become colored cells
