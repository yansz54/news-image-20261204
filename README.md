# Friday 4 December 2026 — The World in One Day

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/yansz54/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/yansz54/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

**Friday 4 December 2026: 40 stories, 10 regions, 13 illustrated leads, map, timeline, date check — Trump breaks ground on TSMC's $265B chip campus, Kim returns home, Bitcoin steadies.**

One broadsheet image summing up Friday 4 December 2026: **40 dated stories across
10 regions** — 13 full illustrated leads (code-drawn illustration + headline + summary +
source line) and 27 datelines. Every story is badged **OFFICIAL / REPORTED / CLAIM**,
with a **HOW SURE** legend and a **DATE CHECK** box on the page. A world map carries
numbered pins 1–13 tied to the leads, and a UTC timeline strip marks the day's timed
events (Nikkei open, Bitcoin quote, RBI decision, CHORUS and NROL-132 launches,
US + Canada jobs).

Top stories: Trump breaks ground on TSMC's $265B Arizona chip campus; Kim Jong Un
returns home after his first state visit to China in 44 years; Bitcoin steadies near
$52,700 after Thursday's 14% crash; India's central bank decides on rates; the World Economic Forum board is expected to elect Christine Lagarde as its chair;
the US November jobs report is due.

Pictures are drawn in code, not photos. Every story was verified against a primary
source (Reuters, AP, BLS, RBI, Agence Europe, FIBA, korea.net, Finnhub) — see
[`stories.md`](stories.md) for the full 40 with a source per story, and
[`METHOD.md`](METHOD.md) for how the date gate was applied. Nothing here is from
3 December or earlier: yesterday's top stories (Huang's testimony, the Rajya Sabha
debate, the BTC crash) were deliberately left out; only genuine 4 December events
and follow-ups are used.

## Run it

Requires Node 22 (standard library only, no network at runtime):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `entry.png` (1024×1024, under 1 MiB) to `out/entry.png`. In the grader
it writes to `/output/entry.png`. The program is deterministic: same bytes every run.
