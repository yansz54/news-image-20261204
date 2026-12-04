# METHOD — how the 40 stories were verified

Date: Friday 4 December 2026 (checked with `date -d 2026-12-04 +%A` → Friday;
VM clock 4 Dec 00:45 UTC = 07:45 WIB at build start).

## The date gate (the lesson from 20261203)

Yesterday's build failed parent verification because aggregator day-pages carried
29 Nov–2 Dec stories as top news. So for this build:

1. Every story was checked against a **primary source**: Reuters, AP, BLS, RBI,
   FIBA, korea.net (official Korean government press release), Cricinfo,
   Sportradar, Finnhub live data, or the outlet that first reported it (AAP,
   InvestorTrust, Asahi Shimbun, WSJ). **Agence Europe's daily bulletin is NOT
   a primary date source** — see the fix section: Bulletin No. 13996, dated
   4 Dec, reports 3 Dec events.
2. **Aggregator day-pages were never trusted as the source.** Items found on
   news-world.net were used only when the aggregator itself dated them 2026-12-04
   AND named the originating outlet (News South Africa, Medianet, Ministry of Energy);
   those are marked REPORTED or CLAIM, never OFFICIAL.
3. **Scheduled items are framed as scheduled**: the jobs report, RBI decision, rocket
   launches, openings and fixtures all take place on 4 December itself. No outcome
   numbers are invented for them (no payroll figure, no rate decision, no launch result).
4. **Yesterday's top stories were not reused.** Huang's testimony, the Rajya Sabha
   debate and the BTC crash are all 3 December. Only genuine 4 December follow-ups
   are used: Bitcoin's 4 December price action, and the 4 December launches/reports.
5. **Rejected items are listed in stories.md** with the date they actually happened,
   so a reviewer can see the gate was applied.

## The fix — 4 Dec ~08:1x WIB (parent verification caught a second date defect)

The v1 image failed the same way 20261203 did: **8 items were 3 December stories
taken from Agence Europe Bulletin No. 13996, dated 4 December.** The lesson, now
written into the gate:

- **A bulletin dated 4 Dec reports 3 Dec events.** The EU daily bulletin is
  published on the morning of 4 Dec but its contents are the previous day's
  decisions (JHA Council 3 Dec, EC press releases dated 3 Dec, the Choose Europe
  conference 3 Dec). A bulletin date is NOT an event date — every item in it must
  be checked against the underlying press release / council date. The bulletin's
  own dateline is worthless as a date source.
- **A market-close figure belongs to the day the market closed.** The WSJ piece
  "Asia Stocks Get Tech Boost" (crawled 3 Dec 09:44 UTC, about "Thursday") carries
  the **3 Dec close** (Nikkei +1.3%, SoftBank +9%). It is not a 4 Dec figure even
  when read on the morning of 4 Dec. The fix uses live-morning quotes instead:
  Yahoo Finance live quote 4 Dec ~10:00 JST — Nikkei 62,110 (~+1% vs the 3 Dec
  close ~61,421), SoftBank ¥3,699 (~+8.5% vs the 3 Dec close ¥3,409) — worded as
  morning trade, never as the close. Yonhap's +1.75% is worse still: dated 2 Dec.
- The fix replaced 12 items (leads 5, 9, 10, 12 + datelines 20–27) with stories
  verified against primary sources named in stories.md, kept the tally at
  40 stories / 10 regions (all replacements are Europe, so Europe stays 11),
  fixed the RBI survey denominator (31 of 40, not 42), and re-rendered entry.png
  from the same draw script. The rejected list in stories.md now records every
  defective item with its true date, plus the traps caught during the fix.

- An event that happened on 4 December in local time (Kim's dawn return, Nikkei's
  morning trade, the Victoria swearing-in) counts.
- A report published on 4 December (Reuters Kim story, Asahi summit report)
  counts. **Exception, learned in the fix: the Agence Europe bulletin does NOT
  count** — Bulletin No. 13996 is dated 4 Dec but reports 3 Dec events; see the
  fix section above.
- An event scheduled for 4 December and reported as happening today (launches,
  jobs report, RBI decision, Art Basel opening, ODI, WBBL, FIBA semis) counts, and
  is worded as due/today, never as already happened.

## Middle East

No Middle East story passed the date gate: every candidate (Gaza ISF briefing,
Houthi missile over Riyadh, CNBC Nvidia/Iran satellite report, Merkel's EU-diplomacy
call, the Soufia 1 shadow-fleet boarding, OPEC+ targets) was verified as 1–3 December.
Rather than ship a 3 December story as 4 December, the 10 regions use an East Asia
split (China & N. Korea / Japan & Korea), where every story is genuinely dated 4 Dec.

## Image

The image is drawn in code (Python + PIL) in this session: masthead, red sub-headline,
6 big numbers, 10 region tabs, DATE CHECK + HOW SURE band, 13 code-drawn illustrated
leads, a schematic world map with numbered pins 1–13, a UTC timeline strip, 27
badged datelines, and a footer. No photos, no base64, no external assets.
`entry.png` is shipped as a repo asset and `main.ts` copies it to `/output/entry.png`
(the kit's own prescribed design). The PNG is 1024×1024 and under 1 MiB.
