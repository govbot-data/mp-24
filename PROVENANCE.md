# Provenance: Northern Mariana Islands 24th Legislature (2025-2026)

The live data repo for one session, still being updated. This file records where the data came from, so that a
reader can trace any bill, action or date back to the scrape that produced it.

    country:us/state:mp/sessions/24/

| | |
|---|---|
| Bills (2027-01-01) | 368: HB 115 · SB 70 · HLB 67 · HR 32 · HJR 22 · SR 21 · SC 12 · HC 7 · SJR 6 · SLI 6 · SLB 5 · HCR 4 · HLI 1 |
| Bills with roll-call votes | 0 (the Legislature's site publishes none) |
| Bill scraper | OpenStates' Northern Mariana Islands scraper with one fix: it adds each bill's House and Senate committee reports, with links to their PDFs, to the bill's `documents`. Not sent to OpenStates yet (we send a fix after it has run well here for 3 days). Since 2027-01-01 from image `ghcr.io/govbot-openstates-scrapers/openstates-scrapers@sha256:d7cdc79bd32f…` (tag `mp-committee-reports-b05f6e178`): OpenStates' image of [`eb7fcdccb`](https://github.com/openstates/openstates-scrapers/commit/eb7fcdccb) with `scrapers/mp/bills.py` from [`b05f6e178`](https://github.com/tamara-builds/openstates-scrapers/commit/b05f6e1781020ac2513f45f1195ddca762b43d21). The fix was written on OpenStates' [`1945e4427`](https://github.com/openstates/openstates-scrapers/commit/1945e4427f2e85d610bc7dc9e74adac886e61002); nothing under `scrapers/mp/` changed between the two |
| Raw scrapes | [`govbot-openstates-scrapers/mp-24-scraper`](https://github.com/govbot-openstates-scrapers/mp-24-scraper) |

## Where the data came from, in order

1. **Before 2026-12-12:** OpenStates' scraper (`openstates/scrapers:latest`), formatted daily into the repo now kept
   as [`govbot-history/mp-legislation-pre-fresh-2026-12-12`](https://github.com/govbot-history/mp-legislation-pre-fresh-2026-12-12).
2. **Fresh repo, 2026-12-12** ([`dfbd1bd5`](https://github.com/govbot-data/mp-24/commit/dfbd1bd5)): this repo was
   recreated from that one at `c1dfd0dc` with its data unchanged; the originals (PDFs and their text) moved to
   `refs/govbot/files`. The full history, originals included, stays in the old repo.
3. **2026-12-12 to 2026-12-31:** OpenStates' scraper, daily, on GitHub's runner.
4. **From 2027-01-01:** the same scraper with the committee-reports fix (table above), still on GitHub's runner.
   The first fixed scrape was started by hand on 2027-01-01, right after the go-live.
   Tested first on 2026-12-31 against the live data: the same 368 bills scraped; the only change is `documents` on
   85 bills (106 committee reports: 64 House, 42 Senate).

## Things to know (2027-01-01)

- **`first_seen` is the day a bill or action reached this repo**, not the day it was filed or happened. The
  action's own date is in `action.occurred_at`.
- **Committee reports:** since 2027-01-01, a bill's standing committee reports are in `documents` (for example
  "House Committee Report SCR 24-4 (HS1)", "Senate Committee Report 24-18"), each with a link to its PDF on
  cnmileg.net. Govbot holds only the link: nothing in a report is read, so `substance.jsonl` gives each one as a
  `committee_report` line marked "link only". Before the fix, OpenStates' scraper collected no reports at all.
- **Bills without committee reports** (283 of 368 on 2026-12-31) may still say "stopped" for committee reports in
  `substance.jsonl` until they're rebuilt. Their `metadata.json` is right.
- **No roll-call votes:** the Legislature's site publishes none, so no bill has a `vote_event_logs.jsonl`.
- **Bill text is PDF only** (the introduced bill and the public law). A substitute's text sits only inside its
  committee report or transmittal letter. One bill's document has no text layer to read (SR24-07; listed in
  `.extraction_unavailable.json`).
- **Every bill has a `substance.jsonl`** (368 on 2026-12-31).
- **The 24th Legislature's term ends in January 2027.** This repo keeps being updated while its bills still
  change (final actions, public laws). The 25th Legislature will be a session of its own, with its own repo, as
  every session is here.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
