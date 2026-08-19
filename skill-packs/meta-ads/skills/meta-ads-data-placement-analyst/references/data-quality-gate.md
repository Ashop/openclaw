# Data Quality Gate — Self-Validating Reports

**Problem this solves:** data extraction was inconsistent, so every report had to be manually checked before anyone could act on it. That check is now performed *by the producing agent, on every extraction*, recorded per report, and enforced by the Orchestrator. A report without a passing quality block is not a deliverable.

The gate has three layers: **extraction checks** (did the pull work?), **reconciliation checks** (do the numbers add up?), and **plausibility checks** (do the numbers make sense?). Every layer's results land in one **Data Quality Block** at the top of the report and one row in `data_quality_reports`.

---

## The Data Quality Block

Every report, every deliverable, every ad-hoc answer that contains extracted data begins with this block:

```
DATA QUALITY: PASS | WARN | FAIL
SPEC: <the resolved spec line — see analysis-defaults.md>
Extraction:      29/29 queries OK (21 Meta + 8 GA4) | retries: 2 | partial: none
Reconciliation:  campaign→account spend Δ 0.3% (PASS ≤1%) | ads→adset Δ 0.6% | rows joined: 96.4% (PASS ≥90%)
Row counts:      daily_metrics +2,841 rows vs ~2,900 expected (Δ 2.0%, PASS ≤10%)
Attribution:     requested 7d_click,1d_view — API returned 7d_click,1d_view ✓ (unified=true)
Plausibility:    0 CRITICAL, 2 WARN (see caveats)
Freshness:       Meta through 2026-08-18 23:59 EDT | GA4 through 2026-08-18 | pulled 2026-08-19 06:12 EDT
Caveats:
  - WARN: hourly breakdown for campaign 2384… split into 2 windows due to "reduce data" error; merged.
  - WARN: ASC campaign 2391… has no frequency data (API limitation); account-level proxy used.
```

**Verdict rules:**

| Verdict | Meaning | Orchestrator behaviour |
|---|---|---|
| `PASS` | All checks green, or only documented API limitations | Act normally |
| `WARN` | Data usable, but specific figures carry caveats | Act, but every affected conclusion carries its caveat; no irreversible action on a WARN figure alone |
| `FAIL` | One or more critical checks failed | **No optimisation decisions on this data.** The data problem is the finding |

Never soften a FAIL to a WARN to keep a cycle moving. A cycle delayed is recoverable; a decision made on broken data usually is not.

---

## Layer 1: Extraction Checks

Run during the pull, per query.

1. **Completeness** — all 21 Meta + 8 GA4 queries either returned data or are explicitly accounted for (documented API limitation, empty-but-expected, or FAILED). A query that silently returned nothing is a FAIL, not a zero.
2. **Pagination exhaustion** — every paginated pull followed cursors to the end. Record `rows_fetched` per query. A pull that stopped at page 1 of 40 looks exactly like a small account — this is one of the two most common silent extraction bugs.
3. **Retry accounting** — how many calls needed retries; anything that exhausted retries is FAILED, named in the block.
4. **Field presence** — required fields non-null on >99% of rows (`spend`, `impressions`, `date`, entity IDs). Null `actions` arrays are valid (zero conversions); missing `spend` is not.
5. **Deduplication** — no duplicate (entity, date, breakdown) rows after the pull. Duplicates from re-pulls must be UPSERTed, never double-inserted — double-counting from a re-run after a crash is the other most common silent bug.
6. **Attribution echo** — capture Meta's `attribution_setting` from the response and compare with what was requested. Mismatch → WARN, and the block names both values. Store it in `daily_metrics.attribution_setting`.
7. **Currency & timezone echo** — confirm account currency and timezone from the API match `brand_config`. Mismatch → FAIL (every monetary and hourly figure would be systematically wrong).

## Layer 2: Reconciliation Checks

Run after load, before analysis. These catch the "numbers don't add up" class of inconsistency.

1. **Hierarchy sums** — ad-level spend must sum to ad-set totals, ad-set to campaign, campaign to account, within 1%. Meta's own API can disagree with itself across levels when a pull spans an attribution restatement; if it does, re-pull the disagreeing level once, then WARN with the delta.
2. **Breakdown sums** — each breakdown's total spend must reconcile with the unbroken total within 2% (Meta drops small rows for privacy; note the residual).
3. **Join coverage** — % of Meta ads whose utm_content matched a GA4 `sessionManualAdContent`. ≥90% PASS, 70–90% WARN (name the unjoined spend), <70% FAIL (the Meta↔GA4 comparison is not usable, and neither are AR metrics).
4. **Cross-source direction** — GA4 conversions should be *lower* than Meta's (Meta over-counts). If GA4 > Meta anywhere, something is mis-joined or the GA4 filter is wrong → FAIL for that entity, investigate before shipping.
5. **Period continuity** — every date in the window has rows for every active entity. A missing day in the middle of the range is a FAIL (partial extraction), not a quiet gap.
6. **Vs previous pull** — totals for the overlapping window of the previous extraction should match within 5% (attribution keeps landing, so small growth is normal; shrinkage >5% means a restatement or a broken pull → WARN and name it).

## Layer 3: Plausibility Checks

Cheap sanity bounds that catch unit errors, join errors, and API weirdness that passed the mechanical checks.

| Check | Bound | On violation |
|---|---|---|
| CTR | 0.05%–15% per entity | WARN — likely click-type field error (`clicks` vs `outbound_clicks`) |
| CPM | $0.50–$200 | WARN — currency or unit error |
| Click-to-session | ≤110% | FAIL above — sessions can't exceed clicks by much; the join is wrong |
| CPA | > $0 and < 50× target | WARN — division or join error |
| ROAS | < 100× | WARN — revenue unit error (cents vs dollars is the classic) |
| Frequency | 1–50 | WARN |
| Day-over-day account spend | within ±60% of trailing 7-day mean, unless a budget change is on record | WARN — possible double-count or missing day |
| Conversion value per conversion | within 0.2×–5× of the brand's typical AOV | WARN — value tracking drift |

Every violation names the entity, the value, and the suspected cause. "Something looks off" is not a caveat; "campaign 2384…'s ROAS of 212 suggests revenue is in cents" is.

---

## Persistence

One row per report into `data_quality_reports`:

```sql
INSERT INTO data_quality_reports (
  brand_id, cycle_id, report_type, spec_line, verdict,
  queries_ok, queries_failed, rows_ingested, rows_expected,
  join_coverage_pct, hierarchy_delta_pct, attribution_requested, attribution_returned,
  critical_failures, warnings, caveats, freshness_meta, freshness_ga4
) VALUES (...);
```

This makes quality *trend* visible: join coverage sliding from 96% to 88% over four cycles is a tracking problem announcing itself early, and the Orchestrator's portfolio review reads `v_data_quality` to spot exactly that.

---

## Failure Handling

- **One retry per failed layer-1 query** (with backoff), then record as FAILED — do not loop.
- **Fallback to cached data** is allowed and verdict-capped at WARN, with the staleness stated ("using data through 2026-08-16 — fresh pull failed").
- **Never estimate, interpolate, or fabricate** a missing figure. A gap is reported as a gap.
- A FAIL report is still delivered — with the block, the diagnosis, and a recommended fix. FAIL means "don't optimise on this", not "don't report".
