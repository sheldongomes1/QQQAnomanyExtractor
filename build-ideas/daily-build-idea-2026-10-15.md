# Daily build idea — 2026-10-15 run log

Anchor inventory source: ~/workspace/user/github/sheldon-ai-work.md (12 repos; KB last scanned 2026-10-12)

Repo grounding (read-only shallow clone of qqq-anomaly-lab to /tmp/repo-scan, verified today):
- `scripts/ingest_to_bigquery.py:115-116,168-184` — upserts filing bundles into BigQuery as flat `filings` table (default dataset `qqq_anomaly`), one row per filing; dataset auto-created in US multi-region.
- `scripts/recompute_features.py` + `src/tenk_anomaly/sec_ingest.py::build_engineered_anomaly_features` (line 895) — per-ticker engineered feature histories (feature_name × period_end → value) recomputed from the EDGAR company-facts API.
- Verified gap: NO forecasting anywhere in the repo (grep: no forecast/timeseries/ARIMA/prophet in any .py). AND: `tests/test_detector.py:3` imports `IsolationForestDetector` from `tenk_anomaly`, but the class does not exist anywhere in `src/` — the README's "Baseline anomaly detector using Isolation Forest" is gone; the test is stale/broken. The data layer currently produces feature histories but flags nothing on them in-repo (detection happens downstream in scoring-pipeline via MCD Mahalanobis + Beneish).
- Oct 6's pitch for this repo was a durable *ingestion* agent (ADK + Memory Bank checkpoint/resume) — different subsystem (ingest) and different twist; unfiled. Today's pitch targets the *detection* layer with a different feature and twist.

Last-7d Google scan (web search + change-monitor seen.md through Oct 15 00:03):
- FRESH (3 days old, unused in any prior pitch): Google Cloud blog Oct 12 — "BigQuery TimesFM 3.0 with multivariate time-series forecasting": preview of TimesFM 3.0 (330M-param, #1 on GIFT-Eval / FEV-Bench / TIME) in BigQuery; drop-in upgrade for `AI.FORECAST` and `AI.DETECT_ANOMALIES` via `model => 'TimesFM 3.0'`. Sept rollout finished supporting commercial/production use via BigQuery ML. Implementable today in SQL — no training, no model management.
- Nothing else new since Oct 15 00:03 except Gemini AI Plus losing Pro-model access Nov 13 (tier/pricing change — not a buildable feature).
- Evaluator-independence fight (AI Evaluator Forum letter, 200+ signatories incl. Hinton/Russell, Oct 13 page update; Anthropic/OpenAI publication-rights negotiation Oct 14) remains a news story, not a buildable capability — kept as runner-up only.

Prior pitches not repeated (Oct 2–14): scoring-pipeline divergence ×2 (Oct 2, Oct 12), pm-confessional stateful sessions (Oct 3) + golden search eval/Argon judge (Oct 14), qqq-eval-suite Managed Agent judge (Oct 5) + model-identity receipts (Oct 13), qqq-anomaly-lab durable ingestion agent (Oct 6), redink-ui eval-receipt drawer (Oct 7), ProductMangementOS antigravity triage (Oct 8), skill-gate Skill port + hook (Oct 9), portfolio-brief-gate Skill + ADK graph (Oct 10), coherence-gate Memory Bank precedent (Oct 11).

Candidates ranked (implementable today / Google-stack / frontier learning / hiring-manager signal / repo-specific):
1. qqq-anomaly-lab — TimesFM 3.0 `AI.DETECT_ANOMALIES` zero-shot anomaly detection over the per-ticker quarterly feature histories, agentized as an ADK agent on Agent Engine with BigQuery tools + a BigQuery agent-trace sink. CHOSEN: 3-day-old feature never used in any pitch; verified bare spot (no detector code at all, stale test); CFA-finance edge meets Google's newest forecasting stack; twist is frontier and concrete in-repo.
2. portfolio-brief-gate — evaluator-independence gate (deterministic family-separation check on the four-criterion judge gate + Gemini 4 Argon tiebreaker). Timely, but the "feature" is a news story and the twist reuses Oct 14's Argon. Runner-up.
3. skill-gate — independence criterion in verify-receipt. Same news-story weakness as #2; hooks pattern reused. Discarded.
4. coherence-gate — OAuth agentic-client migration for its MCP booking-record tool. Already judged maintenance plumbing below the learning bar on Oct 13. Discarded.
5. pm-confessional — gemini-3.5-flash-lite migration (3.1-flash-lite sunset May 7, 2027). Maintenance; thin twist. Discarded.

Delivered: qqq-anomaly-lab TimesFM 3.0 anomaly-detection agent idea (shape per task body). GitHub issue NOT created (explicit-yes rule). "psis" still unconfirmed; anchor was RedInk so not re-asked.
