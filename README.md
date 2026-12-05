# The World in One Day — Friday 4 December 2026

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/YA0King/makefun-news-image-20261204-v5/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/YA0King/makefun-news-image-20261204-v5/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

One page, one day: 42 verified stories from Friday 4 December 2026
(UTC), drawn as a single 1024×1024 newspaper front page.

- 3 main stories, 12 more of the day, 27 also-ran items
- every story verified against an authoritative source (see
  VERIFICATION_1204.md); the Iran tanker story is an unverified claim
  and is labelled as such
- v5 rebuilds the page on the 11-28 high-score structure: real serif
  type, an italic serif deck line, medium cards stripped to image +
  headline + source, a bigger map with region-coloured numbered pins,
  and a red fact badge on each hero image. Six medium headlines now
  carry their key number (TSMC's $100BN fab, Sindarov's 5.5-3.5 lead,
  Kim's first state visit in 40 years, Riyadh, Nvidia's 7.8% fall,
  the Nasdaq -2.37%).

Build it with:

```
python3 render.py
```

It composites the flat illustrations from `assets/` with the map
from `land-110m.geojson` and writes `entry.png` next to it.
`render.py` needs PIL and the Liberation/DejaVu fonts, so it runs at
build time only. The grading entry point is `main.py`, which is pure
Python standard library: it copies the bundled `entry.png` to
`$MAKEFUN_OUTPUT_DIR/entry.png` (or `/output/entry.png` when that
directory exists) and verifies the checksum.
