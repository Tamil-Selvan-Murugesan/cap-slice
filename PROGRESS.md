# PROGRESS.md

Living status for `cap-slice`. Update at the end of every session. Stable rules and facts are in [`AGENTS.md`](AGENTS.md).

**Last updated:** 2026-10-02

## Current status

**Phase:** inventory/completeness research. The matrix records 228 successful downloads from 259 URL candidates, plus eight missing-document placeholders. This is historical retrieval success, not evidence that all findable documents were downloaded. This checkout has no pilot PDFs to revalidate locally. No discovery/crawler build decision has been made.

## Latest findings — 2026-10-02

- Added [document inventory feasibility research](docs/document-inventory-feasibility.md), covering all five categories and companies, official source routes, observed candidate counts, difficulty and the proposed coverage calculation.
- E2E's issuer pages list 25 shareholding entries, nine annual reports and 26 results entries (including a pre-IPO year-end entry). Esconet lists eight shareholding entries. The catalog has zero shareholding downloads: these are discovery gaps, not evidence of unavailability.
- Directly fetched E2E's June 2026 shareholding sample: HTTP 200, application/pdf, 391,584 bytes, PDF signature confirmed. Kept only in temporary storage; no matrix/download-status changes. Full content validation remains outstanding.
- Annual reports are the easiest inventory starting point; historical transcripts have the greatest completeness uncertainty. APAR/Hero interactive archives and C2C unresolved pages prevent exhaustive historical totals at present.
- Next: reconcile E2E's five issuer inventories against actual files, then Esconet; establish a denominator or an explicit unresolved status for every company/category. Separate known-URL retrieval success, observed-inventory acquisition coverage and expected-period coverage.
- Decision: retain research-only, low-volume scope. Visible archive candidate counts must not be represented as exhaustive historical inventories or validated downloads.

## Done

- **2026-09-21** — Tested direct NSE access: homepage loads, `/api/*` blocked by Akamai even with cookies/headers. BSE main site and company IR pages also 403.
- **2026-09-21** — Found the open archive layer (`nsearchives.nseindia.com`, `archives.nseindia.com`, `bseindia.com/xml-data/corpfiling`); confirmed direct PDF fetch across all 5 companies.
- **2026-09-21** — Built `data/document_availability_matrix.csv`: 267 documents (APAR 121, Hero 66, E2E 58, Esconet 14, C2C 8). 17 URLs verified `200`, 224 `untested`, 18 `blocked`, 8 `not found`.
- **2026-09-21** — Wrote `docs/document-sourcing-report.md` (sources, workarounds, ToS/subscription, scaling issues, open questions).
- **2026-09-23** — Added `AGENTS.md` and this file for hand-offs.
- **2026-09-23** — Wrote `src/cap_slice/downloader.py` (`uv run cap-slice-download`) and created `data/<SYMBOL>/<doc_type>s/` folders. Full run: **228 downloaded** (761 MB), **31 failed** — 18 × 403 (Hero company site), 11 × 404, 2 × HTML page instead of PDF. Matrix `fetch_status` updated from real fetches; added `download_status` column (yes 228 / no 39). Per-attempt log in `data/download_manifest.csv`.
- **2026-09-23** — Found that NSE serves annual reports up to FY2022-23 as ZIPs (recorded in `AGENTS.md`). Downloader now unpacks them; the 7 existing ZIPs were converted, so every downloaded document is now a PDF.

## Open gaps

| Gap | Affects | Status |
|---|---|---|
| Shareholding inventory absent from catalog | All 5 companies | Partially resolved 2026-10-02: E2E and Esconet issuer lists found; E2E PDF sample fetched. Complete inventories/acquisition remain open |
| Periodic-results PDF not isolated | APAR, Hero MotoCorp (and E2E partially) | Open |
| ~~224 of 267 URLs not individually verified~~ | Matrix | Closed 2026-09-23 — every URL now fetched by the downloader |
| Hero MotoCorp pre-2022 concalls on company site | 18 rows | `blocked` (403) — confirmed again by downloader |
| 13 matrix URLs were wrong (11 × 404, 2 × HTML page) | APAR: AR FY2022-23; presentations Feb 2023 (d), Aug 2022 (b), Aug 2021, Nov 2018 (a)/(b), Jan 2018; concalls Feb 2018, Mar 2017, Jun 2016. Hero: concall Jul 2023; presentations Sep 2018, Aug 2018 | Open — need re-discovery of the correct URLs |

## Open questions (for discussion)

1. Keep Screener.in as the discovery dependency, or build a primary-source discovery path (e.g. browser automation against NSE/BSE filing search)?
2. Reconcile primary-source shareholding archives and decide how to retain official structured filings alongside PDFs; derived percentages are not the only available route.
3. At what volume does NSE Data & Analytics' paid route make more sense than the workaround? (3–4k companies × 10 years ≈ 150k–250k docs.)
4. How to discover periodic results for large mainboard companies, given pattern-matching didn't isolate them?

## Next steps

1. Complete the bounded inventory reconciliation described in the latest findings before claiming collection completeness.
2. Re-discover the 13 wrong URLs (see Open gaps) and validate candidate contents, not just HTTP success.
3. ~~Commit the downloader, matrix update, and docs~~ — done 2026-09-23 (`dee24b8`).

## Decision log

| Date | Decision | Why |
|---|---|---|
| 2026-09-21 | Personal research, low volume only | NSE ToS prohibits automated scraping; bulk/commercial needs the paid route |
| 2026-09-21 | No crawler yet — build an availability matrix first | Understand sources and failure modes before investing in infrastructure |
| 2026-09-21 | Don't use Screener as the source of record — record the underlying NSE/BSE archive URL | Goal is to understand primary sources, not depend on an aggregator |
| 2026-09-21 | Periodic results follow the listing tier: quarterly for mainboard, half-yearly for SME | That's what each tier actually files |
| 2026-09-23 | Build a downloader for matrix URLs only (no discovery) | User wants the pilot documents on disk; stays within low-volume, sequential, throttled rules |
| 2026-09-23 | Folders keyed by NSE symbol: `data/<SYMBOL>/<doc_type>s/`; downloads gitignored | Symbol is unique and stable; 761 MB of binaries don't belong in git |
| 2026-09-23 | Unpack single-PDF ZIPs, keep only the PDF | One consistent format for later parsing; the ZIP adds nothing |
| 2026-09-23 | Split stable guidance (`AGENTS.md`) from living status (`PROGRESS.md`) | Keeps rules readable; progress can grow without burying them |
