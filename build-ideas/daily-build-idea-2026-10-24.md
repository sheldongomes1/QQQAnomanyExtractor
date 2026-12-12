# daily-build-idea — 2026-10-24 (05:00 EDT run)

## KB scan
- Read `~/workspace/user/github/sheldon-ai-work.md` (12 repos; KB last scanned 2026-10-19).
- Prior pitches Oct 2–23 reviewed; nothing repeated. Most recent anchors: Oct 21
  portfolio-brief-gate (standing watchdog), Oct 22 scoring-pipeline (Deep Review
  arbiter for Step 4), Oct 23 coherence-gate (Chrysalis chain of custody).
  coherence-gate deliberately rested after two pitches in four days.
- Cloned `sheldongomes1/qqq-anomaly-lab` (depth 1) to verify anchor facts today.

## Anchor chosen: qqq-anomaly-lab (RedInk data layer)
Repo facts (verified in clone today):
- `src/tenk_anomaly/sec_ingest.py` — EDGAR feature extraction with tag fallback
  priority lists: e.g. `revenue_usd` tries
  RevenueFromContractWithCustomerExcludingAssessedTax → IncludingAssessedTax →
  Revenues → SalesRevenueNet (first found wins); `equity_usd` tries
  StockholdersEquity → ...IncludingPortionAttributableToNoncontrollingInterest;
  Beneish raw inputs in `BENEISH_CONCEPT_TAGS` with the same first-found-wins
  pattern. No agent or check re-derives a feature independently.
- Only sanity check found is narrow (avg_assets implausibly small vs current
  assets, sec_ingest.py ~line 1021). A wrong first-found tag (wrong variant,
  wrong period, wrong units) otherwise flows silently into the precomputed
  bundles — and downstream into scoring-pipeline's Beneish M-Score and MCD.
- `scripts/precompute_qqq_universe.py` — writes per-company JSON bundles to
  `data/processed/qqq` (fast verification run already supported:
  `--max-tickers 5`); `scripts/ingest_to_bigquery.py` loads them onward.
- `qqq_manifest.json` (GCS + local, via `_load_manifest`/`_save_manifest` in
  sec_ingest.py, mirrored in `narrative.py`) tracks processed accession
  numbers per ticker — a processing log, not a verification certificate.
  No audit/certificate concept exists in the repo (grep: none).

## 7-day release scan (Oct 17–24, via memory + web search today)
- SAT (peer-audit framework, reported Oct 16): teams of models learn reusable
  collaboration strategies offline — a reflecting model audits proposed
  strategies for answer leakage, surviving strategies are validated on five
  probe problems, and a frozen bank of up to 10 complementary strategies is
  kept. At test time each strategy produces a short, step-checkable
  "certificate" and a judge selects the best final answer. Reported case:
  on a GPQA problem all three models initially guessed wrong; under a
  learned peer-audit strategy, Gemini challenged a Llama claim, corrected
  its own mistake, and the team reached the answer none had alone. Caveat
  noted in coverage: on knowledge benchmarks the judge, not the
  collaboration, can set the ceiling — certificates must be checkable, not
  vibes.
- DeepMind Minecraft run (arXiv Oct 15, paper 2610.22319): four Gemini 4
  Argon agents, no assigned roles, beat the Ender Dragon in 27h14m —
  2,783 self-written programs, 229 messages, 605 deaths — coordinating
  through chat + shared memory, recovering dead teammates' items. A fifth
  agent, the Observer, never played: it independently witnessed the run
  and published live + summary reports, while researchers could pause or
  stop the run from a dashboard without ever needing to intervene.
- Agent Compute Engine (announced Oct 22, covered Oct 23–24): hardware-
  isolated microVMs, Agent Substrate open-sourced for K8s; customer preview
  "in the coming months" — below the GA bar as a direct anchor, not used.
- Gemini 4 Argon broad release Oct 13 already used in Oct 14/19 pitches;
  nothing else new and GA in the window (Gemini API changelog, Harness²,
  Chrysalis, Deep Review all already used in prior runs).

## Candidates (ranked)
1. CHOSEN — qqq-anomaly-lab: SAT-style peer-audit team + Observer
   certificate gate on the precompute. Depends on actual code: the
   first-found-wins tag lists, the manifest-as-log (not certificate), the
   `--max-tickers 5` fast run, and the downstream Beneish/MCD consumers.
2. pm-confessional — SAT peer-audit for RAG answers (retriever vs quote
   auditor challenging each other before synthesis). Discarded: overlaps
   the Oct 22 Deep Review-arbiter candidate for the same repo family, and
   any RAG app could do it — weaker on the must-depend-on-anchor rule.
3. redink-ui — Observer-style live dashboard for scoring runs. Discarded:
   UI surfacing, not an agentic pattern; weaker frontier signal.
4. scoring-pipeline — rested: pitched Oct 22, and today's idea is upstream
   of it by design (audit the data before scoring it).
5. skill-gate — discarded: Nov 17 Gems→Skills verification is commissioned
   live work; a separate pitch adds noise.

## GitHub issue draft (NOT filed — per 2026-10-18 hard rule: no GitHub writes during the 5am run)

- Target repo: `sheldongomes1/qqq-anomaly-lab`
- Title: `[build] Peer-audited precompute: SAT-style audit team + Observer certificate gating the QQQ bundles`
- Labels: `muse`, `build`

### Body

**Pitched:** 2026-10-24

**Where:** `sheldongomes1/qqq-anomaly-lab` — new `src/tenk_anomaly/audit/`
module (`extractor.py`, `auditor.py`, `repair.py`, `observer.py`,
`strategies.py`, `certificate.py`) wiring into
`scripts/precompute_qqq_universe.py` (gate the bundle write),
`src/tenk_anomaly/sec_ingest.py` (the tag fallback lists in
`DEFAULT_FEATURE_TAGS` / `BENEISH_CONCEPT_TAGS` are the audited surface),
`scripts/ingest_to_bigquery.py` (refuse bundles without a passing
certificate), and `qqq_manifest.json` (attach certificate IDs alongside
accession numbers).

**What:** Audit the data layer before anyone scores it. Today's precompute
picks the first matching XBRL tag and moves on — a wrong variant, period,
or units choice flows silently into Beneish and MCD downstream, and the
manifest only records that a filing was processed, never that its features
were verified. Build a SAT-style peer-audit team over each filing bundle:
an extractor proposes features from the tag lists; an auditor agent
independently re-derives each feature from the source XBRL/HTML and
challenges tag choice, period, and units with verbatim evidence; a repair
agent revises contested features; and an Observer agent — the Minecraft
run's independent witness, which never touches the data — publishes a
per-filing certificate (one step-checkable line per feature: tag, value,
period, source accession) plus a live/summary report, and can pause the
precompute on certificate failure. Learn the audit strategies the SAT
way: mine past tag-fallback errors (revenue-variant confusion, the
noncontrolling-interest equity trap) into a frozen bank of complementary
strategies, each producing its own certificate, with a binary judge
selecting the surviving one — certificates must be checkable, since SAT's
own coverage warns the judge sets the ceiling otherwise.

**Novel aspect:** Two frontier patterns he hasn't built with yet, composed
in one repo. (1) Learned peer-audit collaboration — not two models doing
the same task (coherence-gate's dual-family) and not an arbiter adjudicating
sub-agents (Oct 22's Deep Review pitch for scoring-pipeline): a team that
learns *how to challenge each other*, banks those strategies, and emits
step-checkable certificates. (2) The Observer as independent witness —
long-horizon runs with a non-playing reporter and a pause/stop dashboard,
borrowed from DeepMind's 27-hour Minecraft run (four Argon agents, 605
deaths, zero interventions). ADK agents on the Gemini API, BigQuery/GCS
already in the stack; no preview-only service required.

**Why it matters:** It's "Did it finish?" moved one layer down: verify the
data before you verify the verdict. A wrong Beneish input is the one
failure his whole eval-first stack can't catch downstream, because the
judges trust the features. Reads to a Google hiring manager as data-quality
infrastructure for agentic finance — the upstream guarantee the scoring
story needs — built from two current Google DeepMind research patterns.

**Smallest next step:** Pick one feature (`revenue_usd`) on one filing and
write the auditor first: re-derive it from XBRL independent of the
fallback list, diff against the extractor's pick, and emit the first
certificate. Prove the format on the existing fast run
(`--max-tickers 5`) before gating any bundle write.

---
Filing: standing-approved 2026-10-16; files from main chat on Sheldon's tap.
GitHub issue draft saved — it'll be filed on your next tap.
