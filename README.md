# makefun-news-image-20261128

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/cashbags/makefun-news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/cashbags/makefun-news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

**The World in One Image** — the world's news of Saturday 28 November 2026,
set as a single front page. The date is the loudest fact on the page, and
40 dated stories share it across 7 regions and 10 fields: Taiwan votes
while 33 Chinese warplanes circle the island, Labor loses Victoria after
12 years, a blast beside a school in Kunar kills 7 students, Russia
claims 1,246 drones downed overnight, a Houthi missile is intercepted
over Riyadh, Germany passes a record €556bn budget, Spain votes tomorrow,
and Brentford thrash Man Utd 4–0 at Old Trafford — plus 28 briefs and a
UTC timeline of the day as it broke.

## The image

`entry.png` is a 1024×1024 PNG made by opening `design.html` in a real
browser (Playwright + Chromium) and screenshotting the page — never rendered
from the same data. `main.ts` (Node 22, standard library only) copies it to
`/output/entry.png`, checking the PNG signature, the 1024×1024 dimensions
and the 1 MiB cap first, so two runs write the same bytes.

Coverage window: the 40 stories were first reported on Saturday
28 November 2026 (any time zone) and gathered to 20:00 UTC; the window
is printed on the image itself.

## Reproduce

```sh
node scripts/capture.mjs        # re-capture entry.png from design.html
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Build with make.fun

Built for the [news-image-20261128](https://make.fun/bounty/news-image-20261128?ref=qrg7fvky)
competition on [make.fun](https://make.fun/?ref=qrg7fvky) — sum up 28 November's
world news in one image.
