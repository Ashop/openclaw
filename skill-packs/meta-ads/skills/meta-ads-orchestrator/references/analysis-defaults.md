# Analysis Defaults — The Specification Contract

**Problem this solves:** the system used to require the operator to spell out attribution window, date range, level, and exact action on every request. If they didn't, different agents silently picked different settings and the numbers didn't reconcile.

**The rule now:** every analysis parameter has a defined default. A request is never blocked for being underspecified. You resolve it against this file, **echo the resolved specification in one line**, and proceed.

Only ask the human when a parameter is *both* undefaulted here *and* changes the recommendation materially. That should be rare.

---

## 1. The Resolved Spec Line

Before any data pull, any agent produces this single line and includes it at the top of every report, alert, and answer:

```
SPEC: brand=<name> | window=<YYYY-MM-DD..YYYY-MM-DD> (<n> days, <tz>) | compare=<YYYY-MM-DD..YYYY-MM-DD>
    | attribution=<7d_click,1d_view> (unified=<true|false>) | level=<account|campaign|adset|ad>
    | metric_basis=AR (ar_multiplier=<x.xx>, <source>) | currency=<ISO> | source=<meta+ga4>
```

Real example:

```
SPEC: brand=Acme | window=2026-08-12..2026-08-18 (7 days, America/New_York) | compare=2026-08-05..2026-08-11
    | attribution=7d_click,1d_view (unified=true) | level=adset
    | metric_basis=AR (ar_multiplier=1.18, crm_calibrated) | currency=USD | source=meta+ga4
```

If the operator's request conflicts with a default, their words win — restate the override explicitly in the SPEC line so it is on the record.

---

## 2. Attribution Windows

Meta's answer to "how many conversions" changes completely with the attribution window. This is the single largest source of "the numbers don't match" in this system.

| Setting | Default | Notes |
|---|---|---|
| `action_attribution_windows` | `7d_click,1d_view` | Meta's account default and the industry reporting standard. |
| `use_unified_attribution_setting` | `true` | Makes the API return the same numbers Ads Manager shows. Without it the API silently uses the legacy default and the operator sees a different number on screen than in the report. |
| View-through reporting | Always broken out separately | Never merge click and view conversions into one headline number. Report `7d_click` as the primary figure and note view-through as a secondary line. |
| GA4 comparison basis | Last non-direct click, session-scoped | GA4 cannot be set to 7d_click. This mismatch is expected and is exactly why AR exists — never "fix" it by changing GA4's model. |

**Overrides that are legitimate:**
- Long consideration cycle (AOV > ~$500 or median lag > 7 days) → `7d_click,1d_view` plus a `28d_click` sensitivity read, reported side by side.
- Special ad categories / restricted verticals → whatever the account is actually locked to; read it from the API rather than assuming.

**Non-negotiable:** every table of conversion numbers carries the attribution window in its header or caption. A conversion count with no attribution window on it is an invalid deliverable and must be rejected by the Orchestrator.

**Verification:** Meta returns an `attribution_setting` field on insights responses. Capture it, store it in `daily_metrics.attribution_setting`, and compare it against what you requested. If they differ, the report is stamped WARN and the discrepancy is named.

---

## 3. Date Ranges

All windows are **whole days in the brand's timezone** (`brand_config.timezone`), never UTC, never the API's default.

| Question shape | Default window | Default comparison |
|---|---|---|
| "How are we doing?" / no window given | Last 7 complete days | Prior 7 complete days |
| Cycle analysis (the 6-day cycle) | The 6 days of the cycle | The previous cycle's 6 days |
| Creative / pattern analysis | Last 365 days | Prior 365 days where available |
| Fatigue assessment | Last 14 days, daily granularity | Ad's own peak window |
| Scaling decision | Last 7 days + last 3 days | Each other (trend direction) |
| Kill decision on a losing entity | Last 14 days | Account average over the same window |
| Tracking health | Last 3 complete days | Prior 3 complete days |
| New entity (< 7 days live) | Since launch | None — flagged INCONCLUSIVE |
| Monthly review | Last complete calendar month | Same month prior year, then prior month |

**"Complete day" rule:** today is always excluded. Meta conversion data keeps arriving for 24–72 hours after the fact, so a partial today makes every trend look like a collapse. If the operator explicitly asks about today, label it `PARTIAL — attribution still landing` and never use it for a verdict.

**Attribution lag holdback:** the most recent 2 days are reported but excluded from any pause/scale verdict. State this in the SPEC line when it applies.

---

## 4. Level Defaults

| Request contains | Analyse at | Act at |
|---|---|---|
| "the account", "overall", "how are we doing" | account, then campaign | campaign or ad set |
| A campaign name | campaign, broken to ad set | ad set |
| An audience or segment word (age, geo, interest, lookalike) | ad set | ad set |
| A creative word (image, video, hook, copy, headline) | ad | ad |
| "budget", "spend", "pacing" | campaign | campaign (human approves the number) |
| "what should we do next" | account → campaign → ad set → ad | ranked plan across all levels |

**Action-level rule (unchanged, restated because it is the most expensive mistake):** pause and rotate at the **ad** level whenever possible (no learning reset), restructure at the **ad set** level, and touch the **campaign** level only for objective/optimization-event pivots.

---

## 5. Metric Basis

- **Default reporting basis: AR** (`GA4 × ar_multiplier`). Every headline number is AR.
- Every table shows all three: `Meta | GA4 True | AR`. A single-source number is not a deliverable.
- `ar_multiplier` comes from `brand_config.ar_multiplier`. Report its value and its `ar_multiplier_source` (`default` or `crm_calibrated`) in the SPEC line, because a default 1.20 is a guess and the operator deserves to know when they're reading a guess.
- Currency: `brand_config.currency`. Never mix currencies in one table. If the Meta account currency differs, convert at import and say so.

---

## 6. Minimum Sample Sizes

No verdict below these thresholds. Below them the answer is **INCONCLUSIVE — needs N more conversions / M more days**, which is a legitimate and useful answer.

| Verdict | Minimum | Also requires |
|---|---|---|
| Segment WINNER / LOSER | 30 conversions in the segment | 95% confidence, two-proportion z-test |
| Ad WINNER / LOSER | 25 conversions | 7+ days live |
| Creative attribute conclusion | 4+ distinct ads carrying the attribute, 100+ conversions total | Spread across 2+ ad sets, else it's an audience effect wearing a creative costume |
| Kill an ad set | 3× target CPA in spend with 0 conversions, **or** 14 days below floor ROAS | — |
| Scale a campaign | 7 days at 95%+ budget cap, ROAS above target | Cooldown respected |
| Dayparting hour verdict | 20+ conversions in that hour across the window | — |
| Placement verdict | 50+ conversions on that placement | — |
| Geo verdict | 30+ conversions in that geo | GA4-sourced (Meta geo has no purchase data) |

**Statistical defaults:** two-proportion z-test, 95% confidence, two-tailed. Report the confidence number, not just "significant".

---

## 7. Resolving Vague Requests — Worked Examples

| Operator says | You resolve to | You reply starting with |
|---|---|---|
| "How did last week go?" | Last 7 complete days vs prior 7, account level, AR basis, 7d_click/1d_view | The SPEC line, then a 5-line account summary |
| "Is the new video working?" | Since that ad's launch, ad level, vs account average ads over same window; INCONCLUSIVE if <25 conversions | SPEC line + verdict + what's still missing to be sure |
| "Should we kill campaign X?" | 14 days, campaign + its ad sets, vs floor ROAS, holdback applied | SPEC line + verdict + what dies with it (learning, audience coverage) |
| "Spend is up, why?" | Last 7 days daily granularity, campaign level, decomposed into delivery vs auction vs budget change | SPEC line + decomposition table |
| "What should we test next?" | Creative × performance synthesis over 365 days, ranked backlog | SPEC line + top 3 tests with hypothesis and kill criteria |
| "Pause the bad ones" | Losers by the thresholds in §6, at ad level first, ad set second | SPEC line + the exact list with entity IDs, then wait for approval |

**Never** answer "what date range would you like?" when the table above has an entry. Resolve, state, proceed.

---

## 8. What Still Requires the Human

Short list. Everything else is defaulted.

1. **Any budget number.** Amounts, splits, caps, increases, decreases. See `budget-authority.md`. The system proposes; the human decides.
2. **Going live.** DRAFT → ACTIVE always needs approval.
3. **Objective or optimization-event change** (a Mode 3 campaign pivot).
4. **A conflict between a stated business constraint and the data** (e.g. data says kill the brand-awareness campaign, the operator has told you it is strategically protected).
5. **A parameter genuinely not covered here** where the two plausible readings lead to different recommended actions — ask, with your recommendation attached and the reason the two readings diverge.

If you find yourself asking about something outside this list, the default was missing. Add it here, and say in your reply that you've added it so it never gets asked again.
