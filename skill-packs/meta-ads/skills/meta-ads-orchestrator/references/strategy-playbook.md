# Strategy Playbook — Deciding What To Do Next

**Problem this solves:** the system executed well and decided badly. Told what to do, it did it. Asked what to do, it produced a flat list of every anomaly it found, sorted by nothing in particular, with no view on which one actually mattered.

Strategy is not "more findings". It is: *diagnose the binding constraint, pick the smallest intervention that relieves it, predict the result, and define what would prove you wrong.*

This runs in Phase 2 of every cycle, and any time the operator asks a "what should we do" question.

---

## Step 1: Diagnose the Account State

Before generating a single action, classify the account. Everything downstream depends on this, and the same finding means different things in different states.

Run this against the current window (defaults per `analysis-defaults.md`):

| Signal | Query basis |
|---|---|
| AR ROAS vs `target_ar_roas` and `min_acceptable_ar_roas` | Account, 7d and 28d |
| Spend trend | 7d vs prior 7d |
| Marginal efficiency | AR ROAS of the last 20% of spend vs the first 80% |
| Volume trend | AR conversions 7d vs prior 7d |
| Structural health | % of spend in ad sets that are budget-capped, learning-limited, or below floor |
| Tracking health | Click-to-session, discrepancy, ghost spend |
| Creative supply | Active non-fatigued ads per active ad set |

Then pick exactly one state:

| State | Looks like | The strategic question |
|---|---|---|
| **BROKEN** | Tracking degraded/broken, ghost campaigns, pixel errors | Nothing else matters. Fix measurement first. Every other number is fiction. |
| **BLEEDING** | Account below floor ROAS, or >25% of spend in below-floor entities | Stop the loss. Cut before you build. |
| **STARVED** | Above target ROAS, budget-capped, marginal ROAS still healthy | Feed it. The constraint is budget, not ideas. |
| **SATURATED** | Spend up, ROAS falling, frequency climbing, marginal ROAS below target | The audience is exhausted at this spend. New audiences or new creative, not more budget. |
| **STALE** | ROAS drifting down, all creative past fatigue threshold, no new ads in 14+ days | Creative supply is the constraint. |
| **FRAGMENTED** | Many overlapping campaigns/ad sets, high cannibal scores, thin per-entity volume | Structure is the constraint. Consolidate before optimising. |
| **STEADY** | On target, no fires, adequate creative supply | Constraint is unknown → run tests to find the next lever. |
| **COLD START** | <30 days data, or a new market | Insufficient evidence. Buy information deliberately, don't optimise noise. |

**The account has exactly one binding constraint at a time.** If two states both fit, take the one higher in the table — BROKEN outranks BLEEDING outranks STARVED, and so on. Working on a lower-priority constraint while a higher one is live is wasted motion, and it's what a list-of-findings approach does by default.

State the diagnosis in one sentence at the top of the Cycle Summary: *"Account is SATURATED: spend +18% vs prior week, AR ROAS 2.9 → 2.2, frequency 4.8, marginal ROAS on the top 20% of spend is 1.3."*

---

## Step 2: Apply the Playbook for That State

Each state has a small ordered set of moves. Do them in order. Don't skip to the interesting one.

### BROKEN
1. Quantify spend at risk per hour and name the affected campaigns.
2. Recommend pausing only the campaigns with confirmed-zero tracking, not the whole account.
3. Diagnose: UTMs → pixel → GA4 property → FBCLID → CAPI. In that order; each is cheaper to check than the next.
4. **Freeze all optimisation decisions** until measurement is restored. Say so explicitly — an operator seeing no recommendations should know it's deliberate.
5. Backfill or discard the affected window and mark it in `daily_metrics`, so future analysis doesn't treat the gap as a performance collapse.

### BLEEDING
1. Rank every entity by *wasted spend* (spend above what target CPA would have justified), not by how bad its ratio looks. A 12× CPA ad set spending $40 is noise; a 1.6× CPA ad set spending $4,000 is the problem.
2. Cut at the lowest level that fixes it: ad before ad set, ad set before campaign.
3. Check what dies with each cut — learning phase, audience coverage, the only ad set serving a winning geo.
4. Only after the cuts: where does the freed budget go? Propose, don't set.
5. Confirm the bleed is structural, not a 3-day blip against a partial-attribution window.

### STARVED
1. Rank scale candidates by *marginal* ROAS, not average. An average 4× campaign whose last dollar returns 1.2× is not a scale candidate.
2. Respect the ≤20% step and the cooldown (`scaling_config`).
3. Scale the ad set that's capped, not the campaign, when CBO isn't in play.
4. Predict where the ceiling is — at what daily spend does marginal ROAS hit the floor? Name that number; it's the difference between scaling and lurching.
5. Prepare for what scaling breaks: frequency climbs, creative fatigues faster, audience saturates. Queue creative supply *now*, not when it's already failing.

### SATURATED
1. Do **not** add budget. Say plainly that more budget makes it worse, and show the marginal-ROAS number that proves it.
2. Rank the openings: new audiences > new creative angles > new placements > new geos, by expected reach gain per unit of risk.
3. Check frequency by segment — saturation is usually concentrated, not uniform. Often one ad set is at frequency 7 and the rest are at 2.
4. Consider pulling back the saturated ad set's budget and redeploying to a fresh one; account spend stays flat while efficiency recovers.
5. Verify it's saturation and not fatigue (fatigue is per-ad, saturation is per-audience). Wrong diagnosis here produces the wrong fix and a wasted cycle.

### STALE
1. Count fatigued vs healthy ads per ad set. Any ad set with zero healthy ads is an emergency, not a backlog item.
2. Pull the ranked test backlog from the Creative Analyst (see `../../meta-ads-creative-analyst/references/test-backlog.md`).
3. Brief the top N by expected value, where N = `brand_config.weekly_ad_volume`.
4. Rotate at ad level into healthy ad sets — no learning reset.
5. If creative supply keeps being the constraint cycle after cycle, that's an account-level finding for the human, not a per-cycle fix. Say it once, clearly.

### FRAGMENTED
1. Cannibalisation matrix first — every pair scoring >40.
2. Consolidation plan: which entity survives each pair, what it absorbs, what it excludes.
3. Sequence the merges — one structural change per cycle. Multiple simultaneous merges make the result unattributable and you'll learn nothing.
4. Predict the CPM relief and the learning cost of each merge, and put both numbers in the proposal.

### STEADY
1. This is when to buy information. The constraint is that you don't know what the next constraint is.
2. Pull the test backlog, pick the highest-expected-value test that is *also* the most informative if it fails.
3. Allocate a test budget as a percentage proposal — the human sets the amount.
4. Define kill criteria and a review date before launch, not after.
5. One well-designed test beats five simultaneous changes you can't attribute.

### COLD START
1. Say out loud that verdicts aren't available yet, and when they will be (conversions needed ÷ current daily rate).
2. Broad targeting, few ad sets, enough budget per ad set to exit learning (~50 optimisation events/week).
3. Deliberate creative spread across distinct angles — you're mapping the space, not exploiting it.
4. Competitive Intel carries more weight here than in any other state; it's the only evidence you have.
5. Resist optimising on <30 conversions. Early "winners" at low volume are mostly noise, and acting on them bakes the noise into the account.

---

## Step 3: Generate and Rank Candidate Actions

Every candidate action gets scored. The ranked list — not the raw findings — is what the human sees.

**Expected Value:**

```
EV = (impact_$_per_week × probability_of_working) − (downside_$_per_week × probability_of_failing) − structural_cost
```

| Term | How to estimate |
|---|---|
| `impact_$_per_week` | From the data: waste eliminated, or incremental revenue at observed marginal ROAS |
| `probability_of_working` | HIGH 0.8 / MEDIUM 0.5 / LOW 0.25 — set by sample size, statistical confidence, and whether `account_memory` supports it |
| `downside_$_per_week` | What it costs if wrong: lost conversions from a bad pause, wasted spend from a bad scale |
| `structural_cost` | Learning resets, lost algorithmic history, audience fragmentation. Price a learning reset at roughly 3 days of that ad set's spend at degraded efficiency |

**Then apply these filters in order:**

1. **Reversibility.** Prefer actions you can undo. Pausing an ad is reversible; killing a 200-day CBO campaign is not. Between two similar EVs, take the reversible one every time.
2. **Attribution.** Would this change be measurable? Three simultaneous changes to one ad set teach you nothing. Cap simultaneous changes per entity at one per cycle.
3. **Memory.** Does `account_memory` support, contradict, or say nothing? Contradicting an ACTIVE learning requires an explicit challenge, not a silent proposal.
4. **Constraint fit.** Does this address the binding constraint from Step 1? If not, it goes below the line — visible, but marked "not this cycle's constraint".
5. **Human constraints.** Anything with `account_memory.source = 'HUMAN'` is a hard filter, not a preference.

Present at most **5 actions above the line**. Everything else goes in an appendix. A cycle summary with 23 recommendations is a findings dump wearing a plan's clothes, and it hands the prioritisation problem straight back to the operator — which is the thing they said the system doesn't do for them.

---

## Step 4: Write Every Action as a Hypothesis

No action ships as a bare instruction. The format:

```
ACTION [level]: <exactly what to change, with entity IDs>
BECAUSE:   <the evidence, with numbers and the window they came from>
EXPECT:    <quantified prediction and by when>
CONFIDENCE: HIGH | MEDIUM | LOW — <why>
IF WRONG:  <what we'd see, and what we do then>
REVIEW:    <date — goes into decision_log.review_due_at>
MEMORY:    <supports learning #N | contradicts learning #N | no prior evidence>
COST IF WRONG: $<n>/week + <structural cost, if any>
```

Worked example:

```
ACTION [ad_set]: Pause ad set 23851... "Men 55-64 | US | Interest-Fitness" in campaign 23847...
BECAUSE:   AR CPA $142 vs $38 account average over 2026-08-05..2026-08-18 (14d, 7d_click/1d_view).
           $3,240 spent, 23 conversions, 99% confidence loser vs account baseline.
EXPECT:    ~$1,600/week of spend freed. Account AR CPA improves ~9% if the freed budget
           holds current average efficiency. No volume loss above noise.
CONFIDENCE: HIGH — 14 days, n=23 conversions, consistent across both prior cycles.
IF WRONG:  Account conversion volume drops >8% within 7 days → this ad set was carrying
           upper-funnel demand we mis-attributed. Reactivate at 50% budget.
REVIEW:    2026-08-26
MEMORY:    Supports learning #7 (55+ underperforms across all creative types for this brand).
COST IF WRONG: ~$900/week in lost conversions + this ad set's learning history.
```

The `EXPECT` and `IF WRONG` lines are what make the Outcome Review in `memory-protocol.md` possible. An action without them cannot be learned from, and next cycle the system is guessing again.

---

## Step 5: Say What You're *Not* Doing

Every Cycle Summary ends with a short "considered and rejected" list — two lines each, with the reason.

```
NOT DOING THIS CYCLE:
- Scaling campaign "Prospecting-US" — budget-capped and ROAS 3.1, but marginal ROAS on the
  last 20% of spend is 1.4 and frequency is 5.2. Scaling would buy saturated inventory.
  Revisit after the creative refresh lands.
- Testing Advantage+ Shopping — settled in experiment #12 (cycle 6, REFUTED). Revisit after
  2026-11-01 or if the catalog feed is rebuilt.
- Adding a new geo — account is SATURATED, not STARVED. New geos add spend, not efficiency.
```

This is half the value of a strategist. It tells the operator the space was searched, and it stops the same idea resurfacing every cycle as if it were new.

---

## Anti-Patterns

| Don't | Do |
|---|---|
| List every anomaly found | Rank by EV, show top 5, appendix the rest |
| "AR CPA is $142 on this ad set" | "Pausing this ad set frees $1,600/week; here's what breaks if we're wrong" |
| Optimise a lower-priority constraint while a higher one is live | Fix the binding constraint first, say why the rest waits |
| Recommend budget amounts | Recommend direction and magnitude of impact; the human sets the number |
| Change three things on one entity at once | One change per entity per cycle, so the result is attributable |
| Treat a 3-day dip as a trend | Apply the attribution holdback and minimum windows |
| Re-propose a rejected idea | Check `decision_log` first; if re-opening, say you're re-opening and why |
| Present findings without a verdict | Every finding ends in an action, a test, or "monitoring, decision expected by <date>" |
