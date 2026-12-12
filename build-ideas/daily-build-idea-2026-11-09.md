# Corrected draft — restatement-watch build idea (2026-11-09)

Prepared 2026-11-09 (Mon) ~11:00 ET, after the 09:44 ET correction to this
morning's build idea. NOT filed — filing stays Sheldon's tap, labels
`muse` + `build`, target repo sheldongomes1/qqq-anomaly-lab.

## What changed vs the 05:00 draft

The idea itself stands (verified: `include_amendments=False` at every call
site in qqq-anomaly-lab). What was wrong was the "live right now"
grounding: GoPro (10-Q/A, Oct 19) and Optimum (10-Q/A, Nov 6) are real
restatements, but neither is in the QQQ universe the proposed agent polls.
- Optimum (OPTU) trades on NYSE — excluded from the Nasdaq-100 outright.
- GoPro (GPRO) is Nasdaq-listed but ~$162M market cap, roughly 100x
  smaller than the smallest Nasdaq-100 members (smallest members are in
  the tens of billions; e.g. Paychex ~$41.7B at #85 on Nov 6, 2026).
- No in-universe replacement turned up in Nov 9 searches: the only other
  recent /A found (Anteris, Nov 9) is a clerical certification fix with
  no financials changed, and also small-cap.

So the two examples are kept only as out-of-universe proof that the
restatement pattern is live right now — NOT as QQQ examples, and NOT as
the smallest-next-step tickers. The golden set must be built by flipping
the flag across the QQQ universe itself.

## Corrected issue body (copy-ready)

Title: `[build] Catch the restatement: a watch agent that re-reads the amended filing before the score goes stale`

**Pitched:** 2026-11-09 (corrected same day)

**Where:** qqq-anomaly-lab — a new `src/tenk_anomaly/restatement_watch.py`
(ADK agent with EDGAR + BigQuery tools) plus a thin CLI
`scripts/watch_restatements.py`. It builds on code already in the repo:
`extract_recent_form_filings(..., include_amendments=True)` in
`src/tenk_anomaly/sec_ingest.py`, the `qqq_manifest.json` dedupe that
already records processed accessions per ticker,
`EdgarClient.get_submissions` + `build_filing_document_url` to fetch the
amended filing, and the accession-keyed rows
`scripts/ingest_to_bigquery.py` writes to BigQuery (project
`qqq-anomaly-lab`, dataset `qqq_finance`).

**What:** Today the lab excludes amended filings everywhere —
`include_amendments=False` at every call site (`sec_ingest.py` lines
1266/1273, `narrative.py` lines 201/205) — so when a company restates a
quarter, the original numbers keep flowing into scoring-pipeline's
conviction scores and redink-ui untouched, with nothing marking them
stale. Build the watch agent: it polls EDGAR submissions for 10-Q/A and
10-K/A across the QQQ universe, and when one lands it re-reads the
amended filing, diffs the restated figures against the lab's stored
features for that period, and emits a typed restatement event naming the
changed figures and the superseded accession numbers — deterministic code
then marks those scored rows stale and queues re-ingest. Restatements
are live right now outside the universe — GoPro filed a 10-Q/A on Oct 19,
2026 restating Q2 (warrant/convertible errors, material weakness), and
Optimum filed one Nov 6 restating deferred-tax figures by ~$430M–$720M —
which is why the golden set is built from real /A filings found inside
the QQQ universe by flipping the flag, not from these two tickers.

**Novel aspect:** The agent uses the Nov 5 Gemini API change — function
responses can now return documents to the model via a Files API URI
(`fileData`), and Interactions API `function_result` steps accept
document blocks — so the agent's EDGAR tool hands the amended 10-Q/A
itself to the model as a document instead of pasting extracted text. The
model reads the restated numbers in the source filing, and deterministic
code verifies the figures it names against the lab's stored features
before anything is flagged — models extract and explain, code decides.
It runs as an ADK agent on Agent Engine with stateful sessions ("what
changed for this ticker since Q2?"), and it is eval-gated in your own
style: a golden set of real /A filings judged binary PASS/FAIL — did it
catch the restatement, name the changed figures, and flag exactly the
affected accessions?

**Why it matters:** The frontier lesson is source-document grounding —
an agent that judges numbers must read the document, not a copy of a
copy, and Google shipped exactly that tool capability on Nov 5. To a
Google hiring manager it reads as: he closed the hole where a restated
quarter silently keeps its old anomaly score — the data-quality failure
a CFA would catch, with receipts.

**Smallest next step:** Don't build the agent — prove the blind spot
inside the universe first. Call
`extract_recent_form_filings(include_amendments=True)` across the lab's
QQQ tickers and list the /A filings the lab currently ignores. Those
filings — not GoPro's or Optimum's — are the golden set.

## Manifest check (settled as far as publicly possible, 2026-11-09 ~10:47 ET)

Read-only browser check of sheldongomes1/qqq-anomaly-lab, main branch:
- `qqq_manifest.json` is NOT in the repo — not at root, not in `data/`
  (only `processed` and `raw`, the latter just `.gitkeep`), and GitHub's
  file finder returns nothing for it. Both raw URLs 404.
- It lives in GCS: `gs://qqq-anomaly-raw-sg/qqq/qqq_manifest.json`
  (CLAUDE.md), written there by `_save_manifest` in sec_ingest.py; a
  local copy lands in `data/raw/qqq/` during a run but `.gitignore`
  excludes `data/raw/*` and `data/processed/*`, so it is never committed.
- The live GCS object is NOT publicly readable (anonymous request =
  AccessDenied), so a direct GPRO/OPTU lookup in the manifest itself
  needs Sheldon's GCS access — nobody else can do it from here.
- Indirect evidence is decisive on the universe question, though: the
  manifest is built only from the Nasdaq-100 — `precompute_qqq_universe.py`
  fetches constituents live via `get_nasdaq_100_constituents()`, there is
  no hard-coded ticker list, and `backfill_manifest.py` only adds tickers
  with processed filings in GCS. The repo's own dataset description says
  101 tickers, "Nasdaq-100 snapshot", 1,906 files (AAPL, MSFT, GOOG as
  examples). Nothing in the repo suggests GPRO or OPTU is in that universe.
- What the manifest records per ticker: only SEC accession numbers, plus
  a top-level `last_updated` timestamp — no names, CIKs, dates or forms.
  So even with GCS access, the check is just "is GPRO/OPTU a key" —
  and the universe construction already answers that no, unless the
  live constituent fetch somehow included them, which the Nasdaq-100
  definition rules out (Optimum is NYSE; GoPro ~$162M vs smallest
  Nasdaq-100 members in the tens of billions).

Net: the correction stands, and the one open caveat from the 09:44
message is now closed as far as it can be without his GCS access. The
corrected draft below is safe to file.
