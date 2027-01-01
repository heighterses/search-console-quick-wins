# Organic CTR-by-position benchmarks

Use these as a rough expected-CTR curve for organic (non-paid) search
results, aggregated across many industries and query types. Treat them
as a sanity check for "is this page's click-through rate unusually low
for where it ranks," not as a precise target - actual CTR varies a lot
by query intent (navigational/branded queries run far higher than this
curve; broad informational queries often run lower), by whether the
result has a rich snippet, and by how crowded the SERP is with ads,
People Also Ask, or a featured snippet above it.

| Position | Typical CTR |
|---|---|
| 1 | ~28% |
| 2 | ~15% |
| 3 | ~11% |
| 4 | ~8% |
| 5 | ~7% |
| 6 | ~5% |
| 7 | ~4% |
| 8 | ~3.5% |
| 9 | ~3% |
| 10 | ~2.5% |
| 11–20 (page 2) | ~1–2% |
| 20+ | under 1%, often near 0% |

## How to use this for scoring

For a given page/query pair from Search Console, with its actual
`impressions`, `clicks`, and average `position`:

```
benchmark_ctr   = lookup(round(position))
actual_ctr      = clicks / impressions  (0 if impressions is 0, guard divide-by-zero)
opportunity     = max(0, benchmark_ctr - actual_ctr) * impressions
```

`opportunity` is a rough estimate of the extra clicks/month (or
whatever period the data covers) you'd expect to pick up if the page's
CTR matched the typical curve for its position. It is NOT a guarantee,
it's a prioritization heuristic to rank a long list of queries/pages
down to the handful actually worth fixing first. Always sanity-check
the top few by eye (does the query actually make sense for this page?
is the snippet/title genuinely a mismatch, or is the traffic just low
intent?) before treating the number as gospel.

A page can fail this check for two structurally different reasons.
Tell these apart before proposing a fix, since they need different
fixes:

- **Position is good (roughly 1–15) but CTR is still far below
  benchmark** → almost always a *snippet problem*: the title/meta
  description doesn't match what the searcher is looking for (missing
  a location, price, or the literal phrase they searched), or a
  competing result has a richer snippet (stars, FAQ, sitelinks) pulling
  clicks away. Fix: rewrite the title/meta, add matching on-page
  content.
- **Position is deep (30+) with real impressions** → a *ranking-depth
  problem*, not a snippet problem. Nobody scrolls that far regardless
  of how good the snippet is. Fixing the snippet alone won't help much;
  the page needs stronger, more directly-matching content and possibly
  more internal links pointing at it before CTR fixes will matter.

## Watch for small-sample noise, not just small opportunity size

A row with 0 actual clicks is only meaningful once the impression count
is large enough that 0 clicks would be surprising. At 10 impressions
and a 7% benchmark CTR, the "expected" click count is under 1 - getting
0 clicks there is ordinary variance, not evidence of a broken snippet.
As a rough guide, don't treat a 0%-CTR row as a real finding on its own
unless impressions are comfortably above the point where the benchmark
CTR would predict at least 2-3 expected clicks (roughly 30+ impressions
at a 7-8% benchmark, more at lower benchmark CTRs for deeper positions).
Below that, it's fine to mention the pattern in passing if several such
rows point the same direction, but don't rank it as a priority finding
or build a specific-cause theory (a missing rich snippet, a broken
badge, anything you haven't actually verified) around a handful of
single-digit-impression rows - say plainly that the sample is too thin
to draw a conclusion from, rather than presenting a guess as a
diagnosis.
