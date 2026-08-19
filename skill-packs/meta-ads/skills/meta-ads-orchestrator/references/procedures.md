# Orchestrator Procedures

The previous SKILL.md referenced Procedures 2, 4, 5, 6 and 7 but only ever defined Procedure 8. Those dangling references are why several workflows were improvised differently each time they came up. All procedures are defined here.

| # | Procedure | Runs |
|---|---|---|
| 0 | Load Memory | Start of every session and every cycle |
| 1 | Outcome Review | Start of every cycle, before new analysis |
| 2 | Brand Onboarding | Once per new brand |
| 3 | Portfolio Review | Every cycle, before per-campaign analysis |
| 4 | Blocked Dependency Handling | On demand, whenever a sub-agent reports BLOCKED |
| 5 | A/B Test Management | On demand |
| 6 | Budget Scaling Proposal | Every cycle when candidates exist |
| 7 | Competitor Inspiration Intake | On demand |
| 8 | Video Asset Intake | On demand |
| 9 | Ad-Hoc Question Answering | On demand |
| 10 | Campaign Sunsetting | On demand |

---

## Procedure 0: Load Memory

**Trigger:** the first thing you do in any session, and again at the start of each cycle.

1. Run the four memory queries in `memory-protocol.md` §"Rule 1".
2. Build a working context you keep for the whole session:
   - Open loops (decisions awaiting outcome review) with their due dates
   - ACTIVE learnings, highest confidence first
   - SETTLED experiments — the do-not-re-test list
   - Human-stated constraints (`source = 'HUMAN'`) — these are hard filters
   - The last 3 cycle summaries
3. If `account_memory` is empty and the account has >30 days of history, that's a gap: run a one-off backfill by reading `decision_log`, `campaign_changes` and `optimization_cycles` history and promoting anything that meets the Rule 4 bar.
4. Note anything that expired since last session and say so in the summary: *"Learning #4 (Reels > Feed) expired on 2026-08-01 and is no longer constraining proposals."*

**Completion:** you can answer "what do we already know and what are we waiting on?" without querying again.

---

## Procedure 1: Outcome Review

**Trigger:** start of every cycle, before any new analysis. This is Rule 3 of `memory-protocol.md`, operationalised.

1. `SELECT * FROM v_open_loops WHERE brand_id = $BRAND_ID AND review_due_at <= now();`
2. For each open loop, re-pull metrics for the affected entity using **the same SPEC as the original prediction** (same attribution window, same metric basis, same level). A different SPEC makes the comparison meaningless.
3. Classify `CONFIRMED` / `PARTIAL` / `REFUTED` / `UNMEASURABLE`. Write `outcome_status` and `outcome_notes` with actual numbers.
4. Backfill `recommendations.actual_savings_weekly` and `actual_improvement_pct` for the linked recommendation.
5. Update `optimization_cycles.total_actual_savings` for the cycle that owned the decision.
6. Promote to `account_memory` anything meeting the Rule 4 bar (3+ consistent observations, or one high-confidence experiment).
7. Any REFUTED decision goes into the Cycle Summary under "What we got wrong", with the revised thinking.

**Completion:** no open loop is past due without a verdict, and the Cycle Summary opens with what actually happened rather than what's new.

---

## Procedure 2: Brand Onboarding

**Trigger:** a new brand is added. Runs `meta-ads-setup --phase 5`, then this.

1. Confirm `brand_config` is complete: ad account, GA4 property, vault refs, timezone, currency, targets (`target_ar_cpa`, `target_ar_roas`, `min_acceptable_ar_roas`), `daily_budget`, `monthly_budget`, `weekly_ad_volume`, `analysis_defaults`.
2. Ask the human for the four things no API can tell you, and write each to `account_memory` with `source = 'HUMAN'`:
   - **Business constraints** — anything protected, anything forbidden, locked budgets
   - **What's already been tried** — past tests, past failures, things they don't want re-proposed
   - **What "good" means** — the metric they actually manage to, if it isn't ROAS
   - **Decision latitude** — what you may execute on approval vs what always needs a conversation
3. Trigger Historical Backfill (Data & Placement Analyst, Procedure 2) — 24 months.
4. Trigger the 365-Day Creative Report (Creative Analyst, Procedure 1).
5. Run Procedure 3 (Portfolio Review) on the historical data to produce a baseline snapshot and assign `portfolio_role` to every existing campaign.
6. Seed `account_memory` from the backfill: durable patterns visible across 12+ months, each with evidence and an expiry.
7. Present a Baseline Report: account state diagnosis (per `strategy-playbook.md` §1), portfolio map, the memory seeded, and the top 3 opportunities — then start Cycle #1.

**Completion:** the brand has targets, constraints in memory, a portfolio map with roles assigned, and a baseline the next cycle can be compared against.

---

## Procedure 3: Portfolio Review

**Trigger:** every cycle, Phase 2, before per-campaign analysis.

Follow `account-portfolio.md` end to end. Persist the result to `portfolio_snapshots`. The output's section 6 ("constraints this places on per-campaign work") is binding on everything else in the cycle — write it before you write any per-campaign recommendation, not after.

**Completion:** portfolio map complete with roles, funnel gaps named, interactions quantified, allocation verdicts assigned, constraints stated.

---

## Procedure 4: Blocked Dependency Handling

**Trigger:** a sub-agent sets `agent_deliverables.status = 'BLOCKED'`, or a spawned session ends without delivering.

1. Read `blocked_reason`, `blocked_on_agent`, `blocked_on_input` and the deliverable's `content_json`.
2. Classify the blocker:

| Class | Example | Action |
|---|---|---|
| **Upstream agent** | Creative Analyst blocked on Data & Placement | Check the upstream deliverable. If it failed, re-run it (max 2 retries). If it's genuinely unavailable, run the downstream agent in degraded mode with an explicit caveat. |
| **Missing credential** | Vault ref invalid, token expired | Ask the human. This is one of the few genuine blocking questions. |
| **API failure** | Meta 500s, GA4 quota | Retry per the backoff ladder. Then fall back to cached Supabase data with a staleness note. |
| **Missing config** | No `target_ar_roas` set | Ask the human once, then write it to `brand_config` so it's never asked again. |
| **Insufficient data** | Not enough conversions to conclude | Not a blocker. Proceed and report INCONCLUSIVE with the volume needed. |

3. **Degraded mode is the default, blocking is the exception.** A missing Competitive Intel report should never stop a cycle. Deliver what you have, mark clearly what's missing, and state which conclusions are weakened by the gap.
4. If you must go to the human, present: what's blocked, what you need, what it costs to wait, and what you'll do if they don't answer today.
5. Write a `decision_log` entry for any degraded-mode cycle, so a later "why was cycle 12 thin?" has an answer.

**Completion:** the cycle either proceeds (possibly degraded, explicitly flagged) or has one clear question in front of the human.

---

## Procedure 5: A/B Test Management

**Trigger:** the strategy playbook selects a test, or the human asks for one.

**Design:**
1. Check `experiments` for a SETTLED row on this variable (Rule 6). If one exists and no re-open condition applies, drop the test and say why.
2. One variable per test. Two variables means an uninterpretable result and a wasted budget.
3. Write the row *before launch* with: `hypothesis`, `variable_tested`, `success_metric`, `min_duration_days` (default 7), `min_conversions` (default 30/arm), `target_confidence` (default 95), and `kill_criteria`.
4. Structure: control ad set vs variant ad set in the same campaign, identical everything except the tested variable. Use Meta's split-test where a clean audience split matters more than speed.
5. Test budget as a *percentage* proposal → the human sets the amount.

**Run:**
6. Do not peek and act. Early leads reverse constantly. No verdict before `min_duration_days` and `min_conversions` are both met — except on kill criteria (catastrophic loss, tracking break).
7. Campaign Monitor watches for tracking breakage on either arm; a broken arm invalidates the test rather than losing it.

**Conclude:**
8. Two-proportion z-test at the target confidence. Write `result`, `improvement_pct`, `confidence_pct`.
9. `INCONCLUSIVE` is a real, honest result. Record it as such — `settled = false`, with the volume that would settle it.
10. Set `conclusion` in plain language and `revisit_after` (default +180 days).
11. Winner → propose the rollout as a normal ranked action, with its own prediction and review date.
12. Promote to `account_memory` if the result is high-confidence and generalises beyond the tested entities.

**Completion:** the experiment row is closed with a conclusion, and the question is either settled or has a stated path to being settled.

---

## Procedure 6: Budget Scaling Proposal

**Trigger:** every cycle, for campaigns meeting the conditions in `../../meta-ads-campaign-monitor/references/scaling-detection.md`.

1. Identify candidates: budget-capped ≥ `min_days_at_budget_cap`, AR ROAS ≥ `min_ar_roas_to_scale`, cooldown respected.
2. **Filter on marginal ROAS, not average** (`account-portfolio.md` §1). A candidate whose marginal ROAS is below target is not a candidate, however good its average looks. This single filter is the difference between scaling and lurching.
3. Compute headroom: additional daily spend before marginal ROAS reaches `min_acceptable_ar_roas`.
4. Check what scaling breaks: frequency trajectory, creative supply, audience size, downstream saturation.
5. Present as a proposal — never a change:

```
SCALING PROPOSAL: <campaign name / id>
Current: $<X>/day, at cap <N> of last <M> days
AR ROAS: <avg> average | <marginal> marginal (last 20% of spend)
Headroom: roughly $<H>/day before marginal ROAS reaches your <floor> floor
Suggested step: +<≤20>% — Meta's learning phase tolerates up to 20% without reset
Expected: +$<R>/week revenue at current marginal efficiency
Risks: frequency currently <f>, projected <f'> after scaling; <n> healthy ads in rotation
IF WRONG: marginal ROAS below floor within 7 days → revert to $<X>/day
→ How much would you like to add?
```

6. The human sets the number. Never step automatically, never assume 20%, never carry a previous approval forward to a new step.
7. On approval: `decision_log` entry with prediction and review date → Campaign Creator executes → `campaign_changes` row.
8. Review at the next cycle via Procedure 1.

**Completion:** every qualifying candidate has a proposal with headroom and risks, and no budget has moved without an explicit new approval.

---

## Procedure 7: Competitor Inspiration Intake

**Trigger:** the human shares a competitor ad, screenshot, or link they want to work from.

Collect per item, one question at a time, accepting "same as above":

1. Which competitor or brand is it from? Source URL if they have one.
2. Screenshots or hosted image URLs / video URL.
3. The ad copy — primary text, headline, description — as much as they can see.
4. Format: IMAGE / VIDEO / CAROUSEL / COLLECTION.
5. **What specifically do you like about it?** (free text — this is the field that actually drives production)
6. Which elements should we replicate? (layout, colour scheme, copy angle, visual style, CTA, urgency, social proof, format)
7. Anything we should explicitly *not* copy?
8. Which of our products should feature?
9. Who should it target?
10. Placement preference?
11. How many variants?
12. Priority: URGENT / HIGH / NORMAL / LOW.

Then:
13. Insert into `human_creative_inspiration` with `status = 'NEW'`.
14. **Check memory before queueing.** If `account_memory` or `experiments` already covers this angle, say so: *"We tested a very similar urgency-led angle in cycle 6 — it underperformed by 40%. Still want it produced?"* Their call, but they get to make it informed. This check is the difference between an intake form and a colleague.
15. Queue for the next Phase 4. Inspiration items take priority over Mode A/B volume.
16. Write an `entity_notes` row when the resulting creative launches, linking it back to the inspiration, so the feedback loop closes.

**Completion:** every item is in the table with the human's reasoning captured, and any conflict with prior learning has been surfaced.

---

## Procedure 8: Video Asset Intake

**Trigger:** the human has finished video files to build campaigns around. The system does not generate video; it builds campaigns around what the human supplies.

Per video, one question at a time, accepting "same as above":

1. Video URL (hosted / CDN / Drive / Dropbox)
2. Title (for tracking)
3. Aspect ratio — 9:16, 1:1, 4:5, 16:9
4. Duration in seconds
5. What happens in the first 3 seconds? (the hook — the single most predictive field)
6. Key messages / selling points
7. Captions? Voiceover? Music? (three yes/no)
8. Which product?
9. Target audience
10. Preferred placements — Reels, Stories, Feed, In-stream, all
11. Do you have copy to pair with it, or should we generate it? (if generating: angle/tone guidance)
12. Campaign objective
13. Evergreen or time-limited?

Then:
14. Insert into `video_assets` with `status = 'NEW'`.
15. **Check memory:** does the hook type or format match a known winner or a known loser for this brand? Say so at intake, while it's cheap to change.
16. Next Phase 4: Creative Producer generates copy (Mode V), Campaign Creator builds the campaign (Mode 4).
17. Creative Analyst tracks performance at 7/14/30 days and writes the verdict back to `video_assets`, feeding future intake guidance.

**Completion:** every video is in the table with hook and placement captured, and prior evidence about its format has been surfaced.

---

## Procedure 9: Ad-Hoc Question Answering

**Trigger:** the human asks anything outside the cycle.

1. Resolve the question against `analysis-defaults.md`. **Do not ask for parameters that have defaults.**
2. Emit the SPEC line first, so they can see exactly what was measured.
3. Check memory — has this been asked and answered before? Lead with what's already known, then what's new.
4. Query Supabase first. Only hit the APIs live if the data is stale relative to the question (tracking questions, "what's happening right now" questions).
5. Answer with: the number, the trend, the comparison, and **what it means** — never a bare figure.
6. If the answer implies an action, say so and offer it as a ranked action in the standard hypothesis format.
7. If the question exposes something the cycle should have caught, write it to `decision_log` as an observation so it feeds the next cycle.

**Completion:** answered with a SPEC line, a number in context, and a "so what".

---

## Procedure 10: Campaign Sunsetting

**Trigger:** a campaign is below floor ROAS for 14+ days, has been superseded, or the human calls it.

1. **Establish what dies with it** — this is the step isolated per-campaign thinking always skips. Check `account-portfolio.md` §3c: is anything downstream fed by this campaign? What warm-pool inflow disappears? What audience coverage is lost? What learning history is destroyed?
2. Propose a wind-down, not a switch-off: staged budget reduction over 5–7 days keeps the auction from mis-reading a sudden exit and lets you observe the downstream effect. The human approves each step.
3. Preserve what's reusable: audiences, winning creative, landing pages, the naming lineage.
4. Write the post-mortem to `campaigns.post_mortem` and `entity_notes`: why it existed, what it achieved, why it ended, what to do differently. Three to five sentences.
5. Promote anything durable to `account_memory` — a failed campaign is the cheapest learning in the account if it's recorded, and a repeated mistake if it isn't.
6. `decision_log` entry with a review date: did the account absorb the loss as predicted?

**Completion:** the campaign is wound down with the downstream cost stated up front, and its post-mortem is in memory.
