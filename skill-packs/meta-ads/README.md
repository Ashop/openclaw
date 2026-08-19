# Meta Ads Agent System — Skill Pack (reviewed & reconfigured)

Reviewed and reworked version of the `meta-ads-*` skill set from the uploaded skills bundle, for Open Cloud. Nine skills:

```
skills/
├── meta-ads-orchestrator/            # brain: memory, strategy, portfolio, human interface
├── meta-ads-setup/                   # 8-phase setup incl. schema + memory seeding
├── meta-ads-data-placement-analyst/  # priority 1: extraction + self-validation + segmentation + audiences
├── meta-ads-creative-analyst/        # priority 2: creative × performance synthesis + test backlog
├── meta-ads-postclick-analyst/       # priority 3: landing pages & funnels
├── meta-ads-competitive-intel/       # priority 4: market context
├── meta-ads-creative-producer/       # priority 5: asset production to test cards
├── meta-ads-campaign-creator/        # priority 6: DRAFT-first campaign assembly
└── meta-ads-campaign-monitor/        # priority 7: daily surveillance + scaling detection
```

## The six reported problems, and what changed

### 1. No memory / context
- New **memory layer**: 4 Supabase tables — `decision_log` (every decision + reasoning + prediction + outcome), `account_memory` (durable learnings with confidence and expiry), `entity_notes` (per-entity history and post-mortems), `experiments` (what's been tested; settled questions are never re-tested).
- Every agent now has a **Step 0: Load Memory** before touching data.
- New standing **Outcome Review** procedure: each cycle opens by scoring last cycle's predictions against what actually happened; `recommendations.actual_*` columns (previously never filled) get backfilled.
- Onboarding (setup Phase 5, new Group F) captures human constraints and prior test history into permanent memory.
- Spec: `meta-ads-orchestrator/references/memory-protocol.md`

### 2. Good executor, weak strategist
- New **strategy playbook**: diagnose exactly one binding constraint (BROKEN / BLEEDING / STARVED / SATURATED / STALE / FRAGMENTED / STEADY / COLD START), apply that state's ordered moves, rank candidate actions by expected value, present **max 5 above the line**, each written as a falsifiable hypothesis (what / because / expect / confidence / if-wrong / review date / memory ref), plus an explicit "not doing this cycle" list.
- Spec: `meta-ads-orchestrator/references/strategy-playbook.md`

### 3. Limited account-level thinking
- New **portfolio review**, run every cycle *before* per-campaign analysis: portfolio map with a required `portfolio_role` per campaign (test campaigns stop getting judged on ROAS), funnel-coverage check, cross-campaign interactions (cannibalisation, attribution overlap, sequential dependencies, shared creative fatigue), UNDERFED/OVERFED allocation verdicts on **marginal** ROAS with headroom estimates, and a constraints section that binds all per-campaign work. Snapshotted per cycle to `portfolio_snapshots`.
- Scaling detection gained a fifth condition: marginal ROAS must be healthy, not just average.
- Spec: `meta-ads-orchestrator/references/account-portfolio.md`

### 4. Reporting needs validation
- New **three-layer Data Quality Gate** in the Data & Placement Analyst: extraction checks (completeness, pagination exhaustion, dedup, attribution echo, currency/timezone echo), reconciliation checks (hierarchy sums, join coverage, cross-source direction, period continuity, drift vs previous pull), plausibility bounds (CTR/CPM/CPA/ROAS/frequency sanity).
- Every report opens with a **Data Quality Block** (PASS/WARN/FAIL) persisted to `data_quality_reports`; the Orchestrator refuses to optimise on FAIL and caveats WARN. A report without the block is rejected.
- Spec: `meta-ads-data-placement-analyst/references/data-quality-gate.md`

### 5. Creative + performance analysis is limited
- New **attribute × performance synthesis**: every ad decomposed into attributes (hook, format, style, palette, text density, angle, …) in `creative_attributes`; performance aggregated per attribute with confounder controls (audience spread, spend concentration, 365d vs 60d recency split); attributes classified PROVEN / FADING / DISPROVEN / PROMISING / UNTESTED / CONFOUNDED.
- Output is a **ranked test backlog** of hypothesis cards scored by expected value, deduped against settled experiments, with an explicit next-cycle recommendation — this is what the Creative Producer is briefed from.
- Fatigue now distinguishes ad fatigue from *pattern* fatigue (don't replace like-for-like when the formula itself is fading), and uses account-level frequency per creative.
- Spec: `meta-ads-creative-analyst/references/test-backlog.md`

### 6. Needs very specific instructions
- New **specification contract**: documented defaults for attribution windows (7d_click/1d_view, unified attribution on, window echoed and stored), date ranges per question type (complete days, brand timezone, 2-day attribution holdback), analysis/action levels, metric basis, and minimum sample sizes. Vague requests are resolved against the defaults, echoed in a one-line **SPEC header** on every output, and executed — never bounced back with clarifying questions. The residual ask-the-human list is short and explicit (budget amounts, go-live, objective pivots, constraint conflicts). Per-brand overrides live in `brand_config.analysis_defaults`.
- Spec: `meta-ads-orchestrator/references/analysis-defaults.md`

## Consistency fixes found during review

- **Parallel vs sequential contradiction**: `cycle-phases.md` said agents 1–4 run in parallel; the orchestrator SKILL mandates one isolated session at a time. Fixed to sequential everywhere.
- **Nonexistent columns**: orchestrator and setup referenced `daily_budget_constraint` / `monthly_budget_constraint`; the schema defines `daily_budget` / `monthly_budget`. Fixed.
- **Dangling procedures**: the orchestrator referenced Procedures 2, 4, 5, 6, 7 that were never defined anywhere. All procedures (0–10) are now defined in `meta-ads-orchestrator/references/procedures.md`.
- **Floor-ROAS window mismatch** (7 vs 14 days across files): standardised on 14 days for sunset candidacy.
- Schema grew from 18→27 tables and 6→11 views (`schema-reference.md` section 17 is the additive migration for existing deployments; verification counts updated).

## Note on the rest of the bundle

The uploaded bundle also contained `google-ads-*`, `zara-*`, `ugc-*`/`zaraugc` skill families and a top-level `skills/README.md`. Only the Meta Ads system (the subject of the reported problems) is included here. **The bundle's top-level README contains live API keys (fal.ai, ElevenLabs, Replicate, partial OpenAI) in plaintext — those keys should be rotated and the file scrubbed regardless of what happens with this pack.**
