# Design — news-image-20261128

## Idea

A newspaper front page for Saturday 28 November 2026: the date is the
loudest fact on the page, then the day's news in three layers of detail —
one lead story, three secondary headlines, eight illustrated panels, and
28 one-line briefs. 40 dated stories in total, across 7 regions and
10 fields. The judge has no news feed and is not told the day, so the
image has to carry the day, the events and the proof by itself.

## Layout (1024×1024, one page, no scroll)

- **Masthead (navy).** Kicker "THE WORLD IN ONE IMAGE", then the date
  "SATURDAY 28 NOVEMBER 2026" in 50 pt serif — readable at 300 px — and
  a sub-line stating the counts and the coverage window.
- **Lead: Taiwan.** Local elections in 22 cities/counties + nuclear
  referendum, with China sending 33 warplanes and 8 warships around the
  island during the vote. Chosen as lead because it is the day's biggest
  democratic event under live military pressure. Vector scene: ballot
  box, paper, hills, sun, star.
- **Secondary row (3 items).** Victoria Labor loses after 12 years
  (Jess Wilson to become first popularly elected female premier); Kunar
  school blast (7 students killed, ~100 hurt); Israeli army admits the
  strike that killed two MSF staff in Gaza (MSF toll now 17).
- **Panel grid (8 illustrated panels).** Ukraine drone claims (Russia
  says 1,246 downed — attributed, not verified); Kyiv strikes (10
  killed); Houthi missile intercepted over Riyadh; markets rebound;
  Germany's record €556bn budget; Spain votes tomorrow; Brentford 4–0
  Man Utd; Kenya cult verdict (123 deaths). Each panel has a small flat
  vector scene, a region tag, a headline and one factual line.
- **Briefs (28 lines, two columns).** The rest of the day, one line each:
  Israel, Ukraine/US, South Sudan, Mexico, Brazil, Canada, Russia,
  Gulf of Oman, Myanmar, Kuwait, Lebanon, Gaza, Peru, Peru/Ecuador,
  Canary Islands, UN, North Korea, Uganda, UK, tech, US, space, health,
  football, Europe, England, para hockey, Albania.
- **UTC timeline strip.** The day as it broke: 09:18 Reuters reports
  Musk's Google–SpaceX claim; 12:54 EST clashes erupt in Tirana;
  17:12 UTC AP: 10 killed across Ukraine; 20:00 UTC coverage closes.
- **Footer.** Date check ("Saturday 28 November 2026 — verified"),
  attribution rule (contested claims are attributed: "Russia says…",
  "Italy says…"), and the counts again.

## Story rules followed

- Every story happened or was first reported on 28 Nov 2026 (any time
  zone). 39 stories come from the coordinator's NEWS-28NOV.md fact
  sheet; the 40th — clashes in Tirana as protesters demand PM Rama
  resign — I verified myself from AP via search in this session
  (28 Nov 2026, 12:54 EST).
- Coverage window printed honestly: stories gathered to 20:00 UTC;
  the image does not claim full-day coverage.
- Wrong-date items from the fact sheet's DO-NOT-USE list were kept out:
  COP31 (ended 21 Nov), Nottingham Forest–Chelsea (27 Nov), Argentina
  central-bank printing ban (26 Nov), SpaceX Starmind FCC approval
  (25 Nov), and the unverified single-source claims.
- Phrasing guards: Spain "votes tomorrow" (the election is 29 Nov);
  Falcon 9 "due to lift off overnight" (04:39 UTC 29 Nov, not 28 Nov);
  Musk's Google claim is his claim, not fact; the Kunar toll uses the
  AP figure (7 killed, ~100 hurt) with "toll may rise".

## Counts

- 40 stories: 1 lead + 3 secondary + 8 panels + 28 briefs.
- 7 regions: Asia-Pacific, Europe, Middle East, Africa, North America,
  South America, Oceania.
- 10 fields: politics, elections, conflict, disaster, justice,
  economy/markets, tech, science/space, health, sport.

## Verification done in this session

- Real browser capture only: `design.html` opened in headless Chromium
  (Playwright) and screenshotted at 1024×1024 — never rendered from
  the same data. Viewed at full size and at 300 px: masthead date, lead
  headline and all eight panel headlines read at 300 px; the 28 briefs
  are detail for the full-size view.
- Two layout fixes after the first capture: the page overflowed and cut
  the timeline and footer, so the masthead, lead, panels and briefs
  were tightened until the whole page — footer included — fits in
  1024 px. Final capture re-viewed in full.
- `entry.png`: 1024×1024, 287,351 bytes (limit 1 MiB), PNG signature OK.
- `main.ts` run twice (different output dirs): both outputs byte-
  identical to each other and to the shipped `entry.png`
  (sha256 f16e106f62590773f8cf8ae727176ab532a74874d080fb9eb7af8afe6c14a135).
