# Memory Protocol — What the System Remembers and How

**Problem this solves:** the system forgot what it had already tested, what was decided, and why. Every cycle started from a blank page, so it re-proposed rejected ideas, re-tested settled questions, and could not tell the operator whether last cycle's change actually worked.

Memory is not the chat transcript. Memory is four tables in Supabase, written by procedure and read before any decision. A session ending must lose nothing that matters.

---

## The Four Memory Stores

| Store | Table | Answers | Written by |
|---|---|---|---|
| **Decision log** | `decision_log` | "What did we decide, when, why, on what evidence — and what happened?" | Orchestrator, at every decision point |
| **Experiment ledger** | `experiments` | "What have we tested? What was the result? Is this question settled?" | Orchestrator + Creative Analyst |
| **Durable learnings** | `account_memory` | "What do we now believe about this account?" | Any agent, promoted from repeated evidence |
| **Entity history** | `entity_notes` | "What is the story of this campaign / ad set / ad / audience?" | Any agent touching an entity |

`recommendations`, `campaign_changes`, `optimization_cycles`, and `ab_tests` already existed and are still the operational record. The four stores above are the *interpretive* record — the "why" and the "so what" that those tables never held.

---

## Rule 1: Load Memory Before You Think

Every agent's execution flow now begins with **Step 0: Load Memory**, before reading any metric. No exceptions.

The Orchestrator loads the full set:

```sql
-- Open loops: decisions made whose outcome has not been reviewed yet
SELECT * FROM v_open_loops WHERE brand_id = $BRAND_ID;

-- What we believe about this account, most confident first
SELECT scope, claim, confidence, evidence_summary, last_confirmed_at, expires_at
FROM account_memory
WHERE brand_id = $BRAND_ID AND status = 'ACTIVE'
ORDER BY confidence DESC, last_confirmed_at DESC;

-- Everything already tested — never re-test a SETTLED question
SELECT hypothesis, variable_tested, result, conclusion, settled, concluded_at
FROM experiments
WHERE brand_id = $BRAND_ID
ORDER BY concluded_at DESC NULLS FIRST;

-- Recent decisions and their stated reasoning
SELECT decided_at, decision_type, summary, rationale, outcome_status, outcome_notes
FROM decision_log
WHERE brand_id = $BRAND_ID
ORDER BY decided_at DESC
LIMIT 40;

-- Things the human explicitly told us
SELECT claim, evidence_summary FROM account_memory
WHERE brand_id = $BRAND_ID AND source = 'HUMAN' AND status = 'ACTIVE';
```

Sub-agents load the slice relevant to their job (see each SKILL.md), at minimum: `account_memory` for their scope, plus `entity_notes` for every entity they are about to pass judgement on.

**Consequence, and this is the point:** a proposal that contradicts an ACTIVE learning or repeats a SETTLED experiment is not allowed to reach the human as a fresh idea. It either gets dropped, or it gets presented as an explicit challenge: *"We concluded X in cycle 7. I want to re-open it because Y changed."*

---

## Rule 2: Write the Decision, Not Just the Action

`campaign_changes` records that a budget moved. `decision_log` records **why**, what was expected, and what would prove it wrong.

Write a `decision_log` row at each of these moments:

- Orchestrator proposes an action in a Cycle Summary → `status = 'PROPOSED'`
- Human approves, modifies, or rejects → `status = 'APPROVED' | 'MODIFIED' | 'REJECTED'`, with their words in `human_input`
- Action executes → `executed_at`, link to `campaign_changes`
- Outcome reviewed (next cycle) → `outcome_status`, `outcome_notes`, `learning_id` if it produced a durable learning

Required fields on every entry — a decision missing any of these is incomplete:

| Field | Why it matters |
|---|---|
| `rationale` | The evidence, in one paragraph, with the numbers in it |
| `expected_effect` | What we predicted, quantified ("AR CPA on this ad set from $52 to ~$38 within 7 days") |
| `confidence` | HIGH / MEDIUM / LOW at time of deciding |
| `kill_criteria` | What we'll see if this was wrong, and by when |
| `alternatives_considered` | What we chose *against*, so we don't relitigate it next cycle |
| `human_input` | Their exact modification or objection, verbatim |

**Rejections are the most valuable rows in this table.** When the human says no, capture why. A rejected proposal that gets re-proposed identically three cycles later is the failure mode this whole file exists to prevent.

---

## Rule 3: Close Every Loop

New standing procedure, run at the **start of every cycle**, before new analysis:

### Outcome Review

1. Pull every `decision_log` row with `outcome_status = 'PENDING'` whose `review_due_at` has passed.
2. For each, pull the actual metrics for the affected entity over the window since `executed_at`, using the same SPEC as the original prediction (same attribution, same basis — otherwise the comparison is meaningless).
3. Compare actual vs `expected_effect`. Classify:
   - `CONFIRMED` — happened roughly as predicted (within ~25%)
   - `PARTIAL` — right direction, wrong magnitude
   - `REFUTED` — did not happen, or went the other way
   - `UNMEASURABLE` — too little data, or something else changed at the same time and confounded it
4. Write `outcome_notes` with the actual numbers.
5. Backfill `recommendations.actual_savings_weekly` / `actual_improvement_pct` from the same comparison. *(These columns existed from day one and were never filled. Now they are.)*
6. If a decision is `REFUTED`, that is a finding — it goes in the Cycle Summary under "What we got wrong", with what we now think instead.
7. Three consistent outcomes on the same question → promote to `account_memory` (Rule 4).

**The Cycle Summary must open with the Outcome Review, not with new findings.** "Last cycle we did X because Y; here's what actually happened" comes before "here's what we want to do next". This is what turns the system from an executor into something that learns.

---

## Rule 4: Promote Repeated Evidence to Durable Learning

`account_memory` holds beliefs, not observations. A row goes in when the same signal appears across **3+ independent observations** or one high-confidence experiment.

```sql
INSERT INTO account_memory (brand_id, scope, claim, confidence, evidence_summary, source, expires_at)
VALUES (
  $BRAND_ID,
  'CREATIVE',
  'UGC-style vertical video outperforms studio product shots on Reels by ~2.1x AR ROAS for this brand.',
  'HIGH',
  'Cycles 4, 6, 9: 11 UGC ads avg AR ROAS 3.4 (n=412 conv) vs 9 studio ads avg 1.6 (n=287 conv). Held across 3 audiences.',
  'ANALYSIS',
  now() + interval '180 days'
);
```

**Scopes:** `ACCOUNT`, `AUDIENCE`, `CREATIVE`, `PLACEMENT`, `TIMING`, `LANDING_PAGE`, `BUDGET`, `TRACKING`, `CONSTRAINT`.

**Every learning expires.** Meta's auction, the audience, and the market all drift; a belief from 14 months ago is a liability. Defaults: creative learnings 180 days, audience 120 days, placement 180 days, tracking 90 days, human-stated constraints never (they expire when the human says so). On expiry the row goes `status = 'STALE'` — it is still readable as history, but it no longer blocks a proposal or counts as evidence.

**Contradiction handling:** new evidence against an ACTIVE learning does not silently overwrite it. Set `status = 'CHALLENGED'`, record the contradicting evidence, and surface it to the human in the Cycle Summary: *"We've believed X since cycle 4. This cycle's data disagrees. Recommend a confirmation test."* Beliefs should be hard to change but not impossible.

**Human-stated constraints are memory too.** "We never run on Audience Network." "Don't touch the brand campaign." "Q4 budget is locked." These go in with `source = 'HUMAN'`, confidence HIGH, no expiry. Asking about them twice is the exact behaviour the operator is complaining about.

---

## Rule 5: Entity Stories

`entity_notes` is an append-only narrative per campaign / ad set / ad / audience. Before any agent renders a verdict on an entity, it reads that entity's notes.

Write a note when: an entity is created (why it exists, what it was meant to prove), materially changed (what and why), paused or killed (post-mortem in 2–3 sentences), or does something surprising.

This is what lets the system answer "why does this ad set exist?" six cycles later — and stops it from rebuilding, next quarter, the exact ad set it killed last quarter.

---

## Rule 6: Never Re-Test a Settled Question

Before the Creative Analyst or Orchestrator proposes any test:

```sql
SELECT hypothesis, result, conclusion, concluded_at
FROM experiments
WHERE brand_id = $BRAND_ID AND settled = true
  AND variable_tested = $proposed_variable;
```

If a settled experiment covers it, the proposal is dropped — unless one of these is true, in which case it may be re-opened with the reason recorded on the new experiment row:

- The conclusion is older than its `revisit_after` date (default 180 days)
- A material input changed (new landing page, new offer, new product, seasonality shift, Meta ad-format change)
- The original conclusion was `INCONCLUSIVE` and we now have enough volume to settle it

Re-opening is fine. Re-opening *without knowing you're re-opening* is the bug.

---

## What Goes in the Cycle Summary

Memory makes the Cycle Summary a continuous document rather than a standalone report. Fixed order:

1. **Outcome Review** — last cycle's decisions vs what happened (Rule 3)
2. **What we learned** — new or changed `account_memory` entries
3. **What we got wrong** — REFUTED decisions and the revised thinking
4. **Current state** — account health (this is where the old summary used to start)
5. **What we recommend** — each item cross-referenced to the memory supporting it
6. **What we need from you** — decisions and approvals

Every recommendation in section 5 carries a memory reference: *"consistent with learning #14"*, *"contradicts learning #9 — see challenge below"*, or *"no prior evidence — this is a genuine first test"*. The operator can then see, at a glance, whether the system is repeating itself or actually moving forward.
