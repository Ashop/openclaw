# Account Portfolio Review — Thinking Across Campaigns

**Problem this solves:** the system evaluated each campaign in isolation. It could tell you campaign A had a 3.2 ROAS and campaign B had a 1.8, but not whether B was feeding A, whether they were bidding against each other, whether the account had a hole in the funnel, or where the next dollar should go across the whole account rather than within one campaign.

A campaign's number is meaningless without the account around it. This review runs **every cycle, before per-campaign analysis**, and its conclusions constrain everything the per-campaign work is allowed to recommend.

---

## 1. Portfolio Map

Build one table covering every active campaign. This is the single artefact that makes account-level thinking possible.

| Campaign | Role | Funnel stage | Audience temp | Spend (7d) | % of account | AR ROAS | Marginal ROAS | Status | Depends on |
|---|---|---|---|---|---|---|---|---|---|

**Role** — what this campaign is *for*. Assign exactly one:

| Role | Purpose | Judge it on |
|---|---|---|
| `ACQUISITION` | New customers from cold audiences | AR CPA vs target, new-customer share |
| `RETARGETING` | Convert warm traffic | AR ROAS, but discount for demand it would have captured anyway |
| `RETENTION` | Existing customers, repeat purchase | AR ROAS on repeat orders |
| `PROSPECTING_TEST` | Buying information about new segments | Learning rate, not ROAS |
| `CREATIVE_TEST` | Buying information about new creative | Signal quality, not ROAS |
| `BRAND` | Awareness / reach, operator-mandated | Reach and frequency vs plan, not ROAS |
| `SEASONAL` | Time-boxed promotion | ROAS within its window only |

**This is the core of the fix.** Judging a `PROSPECTING_TEST` campaign by ROAS and killing it is exactly the mistake isolated per-campaign analysis produces, over and over. A test campaign that "loses money" and returns a clear answer succeeded. Store the role in `campaigns.portfolio_role` and require it on every campaign — no unassigned roles.

**Marginal ROAS** is the return on the *last* increment of spend, not the average:

```
marginal_ROAS ≈ (AR revenue at current daily budget − AR revenue at prior daily budget)
                / (current daily budget − prior daily budget)
```

Use the campaign's own budget-change history where available; otherwise approximate from the highest-spend third of days vs the lowest-spend third, holding creative constant. **Budget decisions are made on marginal ROAS. Kill decisions are made on average ROAS.** Conflating the two is why accounts get scaled into the ground.

---

## 2. Funnel Coverage Check

Does this account actually cover the funnel, or has it grown into whatever campaigns happened to get built?

| Stage | Expected share of spend | Check |
|---|---|---|
| Cold / prospecting | 60–75% | Enough new-audience reach to feed the rest |
| Warm / retargeting | 15–30% | Every warm pool actually addressed; no dead pools |
| Hot / retention | 5–15% | Existing customers excluded from cold, addressed separately |
| Test | 5–15% | Non-zero. An account with no test spend has stopped learning |

These are diagnostic ranges, not targets, and **never** budget recommendations — the human sets all amounts. Flag:

- **Gaps** — a warm pool with meaningful traffic and no campaign addressing it. That's demand being paid for twice: once to create it, once to re-acquire it cold.
- **Over-concentration** — >50% of spend in a single ad set is a single point of failure. When it fatigues, the account falls over.
- **Zero test spend** — the account can only decay from here; every learning it has is aging out.
- **Retargeting cannibalising acquisition** — retargeting ROAS looks spectacular because it's harvesting demand acquisition already paid for. If retargeting spend is growing while acquisition volume is flat, the account is eating its seed corn.

---

## 3. Cross-Campaign Interactions

Four interactions, checked every cycle. All four are invisible to per-campaign analysis by construction.

### 3a. Auction competition (cannibalisation)
From `cannibalization_scores`. Any pair >40 is an account-level problem: the two campaigns are inflating each other's CPMs and splitting the same conversions. Resolve at the portfolio level (which survives, what it absorbs), never by tuning each campaign separately.

### 3b. Attribution overlap
Users touched by multiple campaigns before converting. GA4 last-click hands the credit to one campaign; the others look worse than they are. Quantify: what share of conversions had multi-campaign exposure? If it's above ~20%, single-campaign ROAS figures are systematically misleading and every verdict in the cycle needs that caveat attached.

### 3c. Sequential dependency
Retargeting and retention campaigns are *downstream* of acquisition. Before cutting acquisition, model the effect on the warm-pool inflow and therefore on retargeting volume 7–30 days out. A campaign that looks unprofitable standalone may be the only thing keeping the profitable ones fed. Record dependencies in the `Depends on` column and never recommend cutting an upstream campaign without stating the downstream cost.

### 3d. Shared creative fatigue
The same creative running across multiple campaigns fatigues on *combined* frequency, not per-campaign frequency. Per-campaign frequency of 2.1 in four campaigns is a real frequency of ~8 for the overlapping audience. Compute account-level frequency per creative and use that for fatigue verdicts.

---

## 4. Budget Allocation View

Not amounts — the system never sets amounts — but the **shape** of the allocation and where it is wrong.

For each campaign compute:

| Column | Meaning |
|---|---|
| Current share | % of account spend |
| Marginal ROAS | Return on the last increment |
| Efficiency rank | Sorted by marginal ROAS |
| Headroom | Estimated additional daily spend before marginal ROAS hits `min_acceptable_ar_roas` |
| Verdict | `UNDERFED` / `RIGHT-SIZED` / `OVERFED` |

- **UNDERFED** — marginal ROAS well above target and budget-capped. Money is being left on the table.
- **OVERFED** — marginal ROAS below floor while average still looks fine. This is the expensive, invisible one: the campaign's headline number stays healthy while its last dollars burn.
- **Headroom** is the number that makes a scaling proposal credible. "Scale by 20%" is a guess. "This campaign has roughly $340/day of headroom before marginal ROAS reaches your 1.8 floor" is a decision the operator can actually make.

Then the reallocation proposal, always zero-sum first:

> "Account spend can stay flat. Moving ~$X/day from OVERFED campaign B to UNDERFED campaign A is projected to add ~$Y/week in revenue at no additional budget. Separately, if you want to add budget, campaign A has roughly $Z/day of headroom beyond that."

Zero-sum first, incremental second. It respects the budget constraint and separates "spend better" from "spend more" — two different decisions the operator should get to make independently.

---

## 5. Structural Verdict

Close the review with an account-level structural read — the thing per-campaign analysis structurally cannot produce:

- **Campaign count vs volume.** Enough conversions per ad set to exit learning (~50 optimisation events/week)? Too many campaigns spreading thin volume is the most common structural fault in a mature account.
- **Consolidation candidates.** Campaigns with the same objective, same optimisation event, overlapping audiences and sub-scale volume should be one campaign with several ad sets.
- **Split candidates.** A campaign carrying two genuinely different objectives or funnel stages should be two.
- **Orphans.** Campaigns with no clear role, no recent decision-log entry, and no owner reason in `entity_notes`. These accumulate silently and quietly consume budget.
- **Single points of failure.** Any single ad set above 30% of account spend, or any single creative above 30% of account impressions.

---

## 6. Output

The Portfolio Review produces one section of the Cycle Summary, in this order:

1. **Portfolio map** — the table from §1
2. **Funnel coverage** — gaps and over-concentration
3. **Interactions** — cannibalisation, attribution overlap, dependencies, shared fatigue
4. **Allocation** — UNDERFED / OVERFED, headroom, the zero-sum reallocation proposal
5. **Structural verdict** — consolidations, splits, orphans, single points of failure
6. **Constraints this places on per-campaign work** — the important part

Section 6 is what makes this binding rather than decorative. Example:

> **Constraints for this cycle:** Account is SATURATED. No scaling proposals for any campaign until the creative refresh lands. Campaign "Retargeting-Cart" is at 41% of account spend — no additions there. Campaign "Prospecting-Test-Q3" is role `PROSPECTING_TEST`; do not evaluate it on ROAS, it has 11 more days to return an answer.

Per-campaign analysis then works inside those constraints instead of contradicting them.

Persist the whole review to `portfolio_snapshots` each cycle, so drift is visible over time: role mix, funnel shares, concentration, and marginal-ROAS trajectory per campaign. Three cycles of snapshots will show a structural problem forming long before any single campaign looks bad.
