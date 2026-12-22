# Can we measure document coverage for the five pilot companies?

Research checked on **2026-10-02**, on branch `pilot-test-2`.

## Answer

**Yes, we can measure coverage against a defined inventory of documents listed by primary sources. We cannot yet claim an exhaustive inventory of everything ever published for all five categories.** No single complete, accessible all-category archive was established in this research.

Annual reports are the easiest starting point. Historical concall transcripts are the hardest to establish completeness for. Results and shareholding patterns are major holes in our current discovery method, but the evidence does **not** support calling them generally unavailable.

These are five document categories, rather than five file formats. In particular, an official shareholding filing can be structured XBRL/HTML rather than a PDF. A PDF-only requirement would introduce a separate format-availability problem.

## What our existing numbers actually measure

The repository matrix has 267 rows: 259 URL candidates and eight missing-document placeholders. It records 228 successful downloads. Thus **228/259 = 88.0% is historical retrieval success against known URLs**, not collection completeness. Dividing by 267 is also misleading: a placeholder can represent many missing periods.

The following numbers were recomputed from this branch's matrix. Each cell is **recorded downloads / known URL candidates**. `—` means no URL candidates, not that no documents exist.

| Company | Annual reports | Results | Shareholding | Transcripts | Presentations |
|---|---:|---:|---:|---:|---:|
| Esconet | 3/3 | 2/2 | — | 2/2 | 6/6 |
| E2E | 9/9 | 1/1 | — | 13/13 | 33/33 |
| C2C | 2/2 | 1/1 | — | 2/2 | 2/2 |
| APAR | 14/15 | — | — | 51/54 | 44/50 |
| Hero MotoCorp | 15/15 | — | — | 18/37 | 10/12 |
| **Total** | **43/44** | **4/4** | **—** | **86/108** | **95/103** |

**Verification limit:** this checkout contains no downloaded pilot PDFs. These are historical matrix statuses, not files revalidated on disk today. The matrix itself identifies one Esconet results entry as a press release whose financial-statement attachment was not isolated. Therefore even successful file retrieval is not necessarily a valid document of the claimed category. Period, issuer and content verification must precede a completeness score.

## Which categories are difficult?

This is a research assessment for this pilot, not a measured ranking across all listed companies.

| Category | Inventory difficulty | Retrieval/content difficulty | Assessment |
|---|---|---|---|
| Annual reports | Relatively low: fiscal-year lists make gaps visible | Older ZIP packaging, broken links, revisions and prelisting scope | Best first category for a defensible coverage score |
| Quarterly/half-yearly results | Medium: dedicated archives exist, but results also occur inside board outcomes and mixed filing feeds | Separate full statements from press releases; handle standalone/consolidated and annual/Q4 bundles | Current low coverage mainly reflects incomplete discovery |
| Shareholding patterns | Low–medium where issuer archives are explicit; harder where exchange search is required | Official structured filings and PDF versions need distinct handling | Current zero coverage is demonstrably a discovery gap |
| Concall transcripts | High for historical completeness: publication/event history must be established | Notices, audio, AGM transcripts and actual earnings-call transcripts are different objects; old links fail | Hardest category overall, especially older history |
| Investor presentations | Medium–high: irregular events, revisions and repeated decks | Deduplicate reused decks and separate notices from actual presentations | Count published decks/events; never assume one per quarter |

The last two categories need an event inventory. A missing quarter alone does not demonstrate that a transcript or presentation is missing.

## What primary-source inventories we actually found

Counts below describe **visible labelled candidates on the stated pages**, after removing repeated page sections. They are not guarantees that every link works or every document has the right contents. A year selector or an unloaded table does not establish a count of zero.

### E2E Networks: strongest first reconciliation target

- [Financial information](https://www.e2enetworks.com/investors/financial-information): **nine annual-report entries**, FY2017–18 through FY2025–26; **26 results entries**, FY2017–18 through June 2026. Of those results, 25 cover September 2018 onward; the March 2018 entry should be separately scoped as pre-IPO history. Older balance-sheet/director/auditor components were excluded from the results count. Earlier results are half-yearly, later ones quarterly: do not apply today's tier retrospectively.
- [Shareholding pattern](https://www.e2enetworks.com/investors/shareholding-pattern): **25 distinct linked entries**, September 2018–June 2026. One label says `30-10-2024`; preserve it as an unresolved label rather than silently converting it into September. Historical catalog coverage against these listed candidates is **0/25**.
- [Investor presentations](https://www.e2enetworks.com/investors/investor-presentations): **36 uniquely labelled presentation rows and 12 explicitly labelled transcript rows**. Other rows include recordings, notices and results. These are candidate counts, not content-deduplicated totals. The matrix's 13 transcripts cannot be divided by this page's 12: the two sets need reconciliation.

Direct pilot check today: the shareholding index returned HTTP 200 and contained 25 unique PDF URLs. Its [June 2026 sample](https://e2e-mainsite-ui.objectstore.e2enetworks.net/Financial_Compliance/Shareholding_Pattern/SHP_30062026_Redacted.pdf) returned **200, application/pdf, 391,584 bytes**, with a `%PDF-1.6` header. This verifies file retrieval; full document-content verification was not performed. The sample is temporary research evidence, not an addition to the repository corpus or its download count.

### Esconet: more available than the original catalog suggests

- [Annual reports](https://www.esc.co.in/annual-reports): **eight entries**, FY2018–19–FY2025–26. The matrix records the three FY2023–24 onward years. Do not report 3/8 as postlisting coverage: the additional older years are a different scope. Matching those three periods is promising, but does not replace file validation.
- [Annual financials](https://www.esc.co.in/annual-financial): **three year-end entries**, March 2024, 2025 and 2026. This is not a complete half-yearly-results inventory.
- [Shareholders documents](https://esc.co.in/shareholders-documents): **eight shareholding entries**, March 2024–December 2025. Historical catalog coverage against these candidates is **0/8**. Later periods remain unresolved by this page view.
- [Analyst schedule](https://www.esc.co.in/schedule-of-analysts): the retrieved view lists two presentations and a meeting notice. It is insufficient to establish the complete presentation or transcript archive; its indexed view is also older than today's research date.

### APAR: sources exist, but visible defaults undercount history

The [investor page](https://apar.com/investor-relations/) exposes **five annual-report links**, FY2021–22–FY2025–26, and **20 presentation links**. Its financial calendar has results and transcript rows behind year/view selectors; their unloaded dashes are not evidence of absence. The [shareholding archive](https://apar.com/investors/shareholding-pattern/) also requires a fiscal-year selection. Results, transcripts and shareholding totals remain **unknown** from these views.

The catalog already records 14 annual-report and 44 presentation downloads. This illustrates why a smaller current page listing is not the historical denominator and why we must match sets before calculating percentages.

### C2C: partial event inventory; other totals unresolved

The [investor page](https://c2c-as.com/investor/) exposes **two transcript entries** (November 2025 and July 2026) and **one presentation entry**, alongside notices and audio. It links annual reports and event disclosures, but those destinations timed out in this research. Results/shareholding inventories were not established. Search hits for shareholding inside an IPO prospectus do not substitute for periodic filed patterns.

Its document interface also displays terms restricting use and redistribution; source access and intended reuse need separate review before scaling. No download agreement was submitted during this inspection.

The local matrix already includes FY2024–25 and FY2025–26 annual reports. The previous guidance saying C2C has only FY2025–26 history is inconsistent with the catalog.

### Hero MotoCorp: archive navigation found; full counts unresolved

The [report hub](https://www.heromotocorp.com/en-in/company/investors/annual-report.html?key1=quarterly-results) offers annual reports, quarterly results, presentations and call transcripts, with year options extending back to 2003–04. This establishes navigation, not populated document counts for each year/category.

The [filings page](https://www.heromotocorp.com/en-in/company/investors/investor-relations/filings-and-reports.html) exposes two shareholding download links labelled June 2026. They could be different versions/formats; do not count them as two reporting periods without inspection. All five historical totals remain **unknown**. The prior downloader's company-site 403 failures remain historical evidence, not a newly repeated test today.

## Can NSE provide the denominator?

NSE has category-specific inventory interfaces:

| Category | Official route | What was established |
|---|---|---|
| Annual reports | [Annual-report search](https://www.nseindia.com/companies-listing/corporate-filings-annual-reports) | Company and year-based archive interface, including equity/SME distinctions |
| Results | [Financial-results search](https://www.nseindia.com/companies-listing/corporate-filings-financial-results) | Company/period filters and filing information; reconcile reporting basis and formats |
| Shareholding | [Shareholding search](https://www.nseindia.com/companies-listing/corporate-filings-shareholding-pattern) | Company/date filters, CSV export control, submission/revision fields and XBRL links |
| Transcripts and presentations | Exchange announcement searches plus the issuer's event/archive pages | Requires classification and reconciliation; a complete pilot-company exchange inventory was not obtained |

**The existence of these controls does not prove that we successfully exported all historical filings.** No NSE API calls or bot-protection bypasses were used. A blank rendered search result without an executed, verified company/date query is not evidence of no filings. Search-engine results are useful leads but not an exhaustive denominator.

For the pilot, a human inspection/export through normal supported interfaces is the next route to test. Where that fails, record the inventory as unresolved or request a supported export. For scale, evaluate an authorized data provider/feed against a sample: obtain explicit historical coverage, attachment, revision and SME support commitments instead of assuming a subscription guarantees completeness.

## How to calculate the ratio correctly

Maintain three separate quantities for each company/category and fixed time window:

1. **Expected periods:** a checklist for annual reports, results and shareholding, based on listing history, historical reporting obligations and publication deadlines. An expected period is not proof that a document was filed.
2. **Observed inventory:** unique relevant filings listed by the inspected primary sources, with source/date/filter evidence and unresolved archive windows recorded.
3. **Validated acquisitions:** observed filings whose downloaded contents match the issuer, period and category.

Then publish:

- **Inventory acquisition coverage = validated acquisitions matched to the observed inventory / observed inventory.** This measures the available-document ratio requested, bounded by the sources checked.
- **Period coverage = eligible reporting periods with valid documents / expected eligible periods.** Useful for detecting unexplained holes in recurring filings.
- **Retrieval success = successful file fetches / attempted URLs.** Useful for identifying access problems; it says nothing about undiscovered documents.

Use `unknown` for unresolved denominators. If an established inventory is empty, report `no listed documents; ratio N/A`, not 0% or 100%. For transcripts/presentations, record `no publication established` separately from `listed but inaccessible`.

Before calculating: fix the start fiscal year and as-of date; separate prelisting extras; exclude not-yet-due filings (September 2026 has only just ended); reconcile historical tier changes; distinguish standalone/consolidated; group mirror URLs; retain revision relationships; and handle documents containing multiple categories. Count either periods or unique documents consistently. For revisions, a practical primary score uses the latest valid filing per period, while preserving older versions as separate archival records.

## Recommended next step and scaling implications

**Do a bounded inventory reconciliation before expanding the downloader.** Start with E2E, where all five categories have useful issuer lists, then Esconet. For each of the 25 company/category cells, record source windows inspected, candidate count, validated unique count, matched historical downloads, retrieval failures and unresolved periods. Follow with the interactive APAR/Hero archives and C2C's unresolved pages, cross-checking exchange records where accessible.

The acceptance criterion is a defensible denominator or an explicit reason it remains unknown for every cell—not a forced percentage. This research establishes feasibility and discovery routes; it does **not** complete that exhaustive 25-cell audit.

At 3,000–4,000 companies, the expensive work will be source maintenance, classification and historical reconciliation as much as downloading. A single aggregator or company landing page can omit history. Use stable issuer identifiers, source snapshots and retrieval dates, revision/deduplication rules, and separate coverage from HTTP-success reporting. Resolve authorized bulk access and reuse before increasing volume, consistent with the repository's existing low-volume rule.

Only Markdown documentation was changed for this research. The matrix, code and historical download statuses were left intact.
