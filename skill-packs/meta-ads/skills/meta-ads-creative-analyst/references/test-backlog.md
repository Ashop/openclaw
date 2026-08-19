# Creative × Performance Synthesis and the Test Backlog

**Problem this solves:** the system analysed creatives (what's in the image) and performance (what the numbers did) as two separate reports and never joined them into "therefore, test this next". The output of this file's process is a **ranked test backlog** — the single deliverable that answers "what creative should we test next, and why".

---

## Part 1: The Attribute × Performance Join

The unit of creative learning is not the ad — ads die. It is the **attribute**: hook type, format, colour palette, text density, angle, subject, and so on. Attributes persist across ads, which is what makes them learnable.

### Step 1: Decompose every ad into attributes

For every ad (vision analysis for statics, video metrics + description for videos), record into `creative_attributes` — one row per (ad, attribute_type):

| attribute_type | Example values |
|---|---|
| `format` | static, vertical_video, horizontal_video, carousel, collection |
| `visual_style` | ugc, studio, lifestyle, product_only, meme, screenshot, before_after |
| `hook_type` (video) | problem_statement, testimonial_open, demo_open, question, visual_shock, unboxing |
| `hook_text` (static) | the first line the eye lands on |
| `subject` | person_face, person_using_product, product_solo, text_only, animal, hands |
| `palette` | warm, cool, neutral, high_contrast, monochrome, brand_colors |
| `text_density` | none, light (<10%), medium (10–20%), heavy (>20%) |
| `copy_angle` | urgency, social_proof, price, problem_solution, curiosity, authority, humor |
| `cta_type` | shop_now, learn_more, get_offer, sign_up |
| `social_proof` | review_quote, star_rating, user_count, press_logo, none |
| `offer_presence` | discount_pct, discount_amt, free_shipping, bundle, none |
| `length_bucket` (video) | <10s, 10–20s, 20–35s, >35s |
| `sound` (video) | voiceover, music_only, silent_captions |

### Step 2: Aggregate performance per attribute

For each attribute value, over the SPEC window (default 365 days):

```
per attribute value:
  n_ads, n_adsets_spanned, total_spend, total AR conversions,
  AR CPA, AR ROAS, avg CTR, avg thumbstop (videos),
  avg days-to-fatigue, best ad / worst ad carrying it
```

**Confounder controls — without these the whole synthesis is fiction:**

1. **Audience confound.** An attribute is only creditable if it appears across **2+ ad sets**. One ad set's audience being good makes every attribute in it look good. Attributes confined to one ad set are marked `CONFOUNDED — audience`.
2. **Spend weighting.** An attribute carried by one $40k ad and four $50 ads is that one ad's story. Report the spend distribution; if >70% of an attribute's spend is one ad, mark `CONFOUNDED — single ad`.
3. **Recency split.** Compute each attribute over 365d *and* over the last 60d. An attribute that won last year and is flat this quarter is a **fading pattern**, and fading patterns are precisely what naive 365-day analysis keeps recommending.
4. **Interaction check** (top attributes only). Some attributes only work together (UGC × problem-hook may beat both marginals). Check pairwise combos among the top 6 attributes where n allows.

Minimum sample per verdict: 4+ ads carrying the attribute, 100+ AR conversions combined (per `analysis-defaults.md` §6). Below that: `INSUFFICIENT DATA`, which is itself a candidate test.

### Step 3: Classify each attribute

| Class | Rule |
|---|---|
| `PROVEN` | Meets sample minimums, ≥30% better AR CPA than account creative average, holds in the last-60d split, spans 2+ ad sets |
| `FADING` | Was PROVEN on 365d, no longer clears the bar on 60d |
| `DISPROVEN` | Meets sample minimums, ≥30% *worse* than average — goes on the never-produce list |
| `PROMISING` | Directionally positive, below sample minimums — a test candidate |
| `UNTESTED` | Absent or nearly absent from the account's history — a test candidate |
| `CONFOUNDED` | Signal exists but can't be attributed (audience or single-ad confound) — a *design-a-clean-test* candidate |

The PROVEN list feeds the Replication Blueprint. The DISPROVEN list feeds the never-produce list. **Everything else feeds the backlog.**

---

## Part 2: Building the Test Backlog

A backlog item is a falsifiable creative hypothesis, not a vague idea.

### Where candidates come from

1. **PROMISING attributes** — enough signal to be interesting, not enough to be settled.
2. **UNTESTED attributes** — gaps in the account's coverage of the attribute space. If the account has never run a testimonial-open video, that's a card.
3. **CONFOUNDED attributes** — design the clean test that de-confounds them (same audience, attribute isolated).
4. **Fatigue replacement needs** — every fatigued winner needs a successor; the card is "same PROVEN attributes, fresh execution".
5. **Competitive Intel** — formats/angles working in-market that the account hasn't tried (marked as external evidence, weaker prior).
6. **Human inspiration** — items from `human_creative_inspiration`, which carry priority but still get a card so results are captured.
7. **FADING patterns** — "is X actually dead or was it seasonal?" refresh tests.
8. **Andromeda diversity gaps** — clusters >25% over-represented generate diversification cards.

### The card format

```
TEST CARD #<n>
HYPOTHESIS:  UGC-style problem-statement hooks will beat our current studio demo hooks
             on cold audiences by ≥25% AR CPA.
EVIDENCE:    PROMISING — 3 UGC ads, AR CPA $24 vs $38 account avg, but only 61 conversions
             and 2 of 3 ran in one ad set (partially confounded).
             account_memory #7 (UGC > studio, HIGH confidence) supports.
DESIGN:      3 UGC problem-hook variants vs current control, same ad set type, cold LAL 1%.
             One variable: hook style. Everything else per control.
SUCCESS:     ≥25% AR CPA improvement at 95% confidence, min 30 conv/arm, min 7 days.
KILL:        Any arm at 2× target CPA after $300 spend.
COST:        3 variants ≈ [production cost]; test budget = human decision.
EV SCORE:    <see below>
STATUS:      PROPOSED | BRIEFED | IN_FLIGHT | CONCLUDED
```

### Ranking — Expected Value per card

```
EV = potential_weekly_impact × probability_of_win × learning_value ÷ cost_to_test
```

- `potential_weekly_impact` — spend that would benefit if it wins (an attribute applicable to 80% of spend outranks a niche one).
- `probability_of_win` — from evidence class: PROMISING with memory support 0.5; UNTESTED with market evidence 0.3; pure exploration 0.2.
- `learning_value` — does the result generalise? A hook-type verdict transfers to every future video (high); a one-off seasonal variant doesn't (low).
- `cost_to_test` — production effort + minimum spend to reach the success-criterion sample.

Deduplicate against `experiments`: a card matching a SETTLED experiment is dropped unless a re-open condition applies (`memory-protocol.md` Rule 6), and the drop is noted so the idea doesn't resurface as new.

### Delivery

The backlog ships inside the 365-Day Creative Report and per-cycle updates, **ranked, top 10, with the next-cycle recommendation explicit**:

> "This cycle's production capacity is 5 (weekly_ad_volume). Recommend: cards #1, #2, #4 (skipping #3 — needs the new landing page first), plus 2 fatigue-replacement variants for ad sets 238… and 241…."

The Orchestrator briefs the Creative Producer from these cards. When results land, the card's experiment row is concluded and the attribute classification updates — which is the loop: **decompose → aggregate → classify → test → learn → decompose again.**

---

## Part 3: Fatigue Is Attribute-Aware

When a winner fatigues, the naive move is "make more like it" — but its *attributes* may be fatiguing account-wide, not just the ad. Before writing a replacement directive, check the attribute's last-60d trend:

- Attribute still PROVEN → replace with **same attributes, fresh execution** (new footage, new copywriting, same formula).
- Attribute FADING → replacement comes from the backlog's next-best card instead, and say so: *"not replacing like-for-like; the problem-hook pattern itself is fading (60d AR CPA +41% vs 365d)."*

This distinction — ad fatigue vs pattern fatigue — is the difference between refreshing a winning formula and flogging a dead one.
