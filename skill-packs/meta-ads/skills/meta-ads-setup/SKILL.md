---
name: meta-ads-setup
description: First-boot setup skill for the Meta Ads AI Agent System. Walks through 8 phases: self-check, Supabase schema deployment, credential collection, local environment verification, agent verification, multi-brand onboarding, agent testing, and system readiness verification. Run this ONCE to initialize the entire system. Re-run specific phases for new brands or troubleshooting.
---

# Meta Ads AI System — Setup Skill

```yaml
name: meta-ads-setup
description: >
  First-boot setup skill for the Meta Ads AI agent system.
  Runs once to configure the Orchestrator, verify the local
  environment, confirm all 7 sub-agents are installed locally,
  onboard the first brand, and test every agent end-to-end.
  The Orchestrator invokes this skill before any optimization
  cycle can begin.
trigger: First run, new brand onboarding, or system migration
runs_on: This machine (Orchestrator + all 7 sub-agents)
```

---

## How This Skill Works

You (the Orchestrator) run this skill exactly once per fresh deployment. It walks the human through every configuration step, validates everything, and tests each agent before declaring the system operational.

**You ask. The human answers. You configure. You test. Nothing is assumed.**

If the human doesn't have something ready (e.g., GA4 credentials not available yet), mark that phase as INCOMPLETE and move on. Return to incomplete phases later — the system tracks what's done and what's pending.

### Progress Tracking — EVERY Phase

At the START of every phase, write to `setup_log`:
```sql
INSERT INTO setup_log (phase, phase_name, status, started_at)
VALUES ($phase_number, $phase_name, 'IN_PROGRESS', NOW())
ON CONFLICT (phase) DO UPDATE SET status = 'IN_PROGRESS', started_at = NOW(), updated_at = NOW();
```

At the END of every phase (success):
```sql
UPDATE setup_log SET status = 'COMPLETE', completed_at = NOW(),
  details = $phase_results_json, updated_at = NOW()
WHERE phase = $phase_number;
```

If a phase fails:
```sql
UPDATE setup_log SET status = 'FAILED', error_message = $error_text, updated_at = NOW()
WHERE phase = $phase_number;
```

At Phase 7 completion, verify all phases:
```sql
SELECT system_status FROM v_setup_status;
-- Must return 'READY' (8 phases complete)
```

### Credential Carry-Forward Rule
Credentials collected in Phase 1 (Supabase) and Phase 2 (API keys) are stored in memory and carried forward into Phase 5 (Brand Onboarding) when inserting brand_config. You never ask for the same credential twice — collect once, use everywhere.

---

## Setup Phases Overview

| Phase | Name | What Happens | Can Skip? |
|-------|------|-------------|-----------|
| 0 | Self-Check | Verify Orchestrator environment is ready | No |
| 1 | Supabase | Connect to Supabase, apply schema, verify tables | No |
| 2 | Credentials | Collect and store all API keys/tokens | No |
| 3 | Local Environment | Verify this machine can reach Meta API + Supabase | No |
| 4 | Agent Verification | Confirm all 7 agent skills are installed locally | No |
| 5 | Brand Onboarding | Collect Brand Config, targets, competitors, landing pages | No |
| 6 | Agent Testing | Test each agent one by one in priority order | No |
| 7 | System Readiness | Final verification, create Cycle #0, hand off to Orchestrator | No |

---

## Phase 0: Self-Check (Orchestrator Environment)

**Purpose:** Verify this machine is ready to run the Orchestrator and all 7 sub-agents.

### Ask the Human — Nothing

This phase is automated. Run the following checks silently:

### Checks

```
CHECK 0.1 — Python version
  Run: python3 --version
  Pass: 3.10 or higher
  Fail: Tell human to install Python 3.10+

CHECK 0.2 — OpenClaw installed
  Run: openclaw --version
  Pass: Returns version number
  Fail: Tell human to install OpenClaw. Provide install link.

CHECK 0.3 — Internet connectivity
  Run: curl -s -o /dev/null -w "%{http_code}" https://api.supabase.com
  Pass: Returns 200 or 301
  Fail: Network issue — tell human to check internet connection

CHECK 0.4 — Disk space
  Run: df -h . | awk 'NR==2 {print $4}'
  Pass: >1GB available
  Fail: Warn human about low disk space
```

### Output

```
Phase 0: Self-Check
✅ Python 3.x.x
✅ OpenClaw vX.X.X
✅ Internet connectivity OK
✅ Disk space: X.XGB available
→ Phase 0 COMPLETE
```

If any check fails, stop and tell the human exactly what to fix.

---

## Phase 1: Supabase Setup

**Purpose:** Connect to the Supabase project and apply the database schema.

### Ask the Human

```
QUESTION 1.1: "What is your Supabase project URL?"
  Example: https://xyzproject.supabase.co
  Store as: SUPABASE_URL

QUESTION 1.2: "What is your Supabase service role key?"
  Note: This is the service_role key from Supabase → Settings → API → service_role (secret)
  Store as: SUPABASE_SERVICE_KEY
  ⚠️ NEVER log this key. Store in environment variable only.

QUESTION 1.3: "Have you already applied the database schema (meta-ads-supabase-schema.sql), or should I guide you through it?"
  Options:
    A) Already applied — just verify
    B) Not yet — guide me through it
```

### Actions

**If 1.3 = B (guide through schema):**
1. Tell the human: "Go to your Supabase Dashboard → SQL Editor → New Query"
2. Tell the human: "Paste the contents of `meta-ads-supabase-schema.sql` and click RUN"
3. Wait for human to confirm they've done it

**Verify schema (always, whether A or B):**
```sql
-- Run via Supabase API:
SELECT table_name FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;
```

**Expected tables (26 brand-scoped + setup_log):**
```
ab_tests, account_memory, ad_sets, ads, agent_deliverables, alerts,
audiences, brand_config, campaign_changes, campaigns,
cannibalization_scores, competitor_ads, competitors,
creative_attributes, creative_registry, daily_metrics,
data_quality_reports, decision_log, entity_notes, experiments,
landing_pages, optimization_cycles, portfolio_snapshots,
recommendations, tracking_health, human_creative_inspiration
```

**Expected views (11):**
```sql
SELECT viewname FROM pg_views WHERE schemaname = 'public';
-- Expected: v_latest_ad_metrics, v_campaign_health, v_creative_performance,
--           v_audience_performance, v_open_alerts, v_cycle_status,
--           v_open_loops, v_active_learnings, v_account_portfolio, v_data_quality
--           (plus v_setup_status once Phase 0 logging is applied)
```

**Verify RLS is enabled:**
```sql
SELECT tablename, rowsecurity FROM pg_tables
WHERE schemaname = 'public' AND rowsecurity = true;
-- All 26 brand-scoped tables should appear
```

**Verify the memory-layer columns:**
```sql
SELECT column_name FROM information_schema.columns
WHERE (table_name = 'campaigns' AND column_name = 'portfolio_role')
   OR (table_name = 'daily_metrics' AND column_name = 'attribution_setting')
   OR (table_name = 'brand_config' AND column_name = 'analysis_defaults');
-- All 3 rows should appear
```

**Existing deployment (upgrade path):** if the core tables already exist but the memory layer (`decision_log`, `account_memory`, `entity_notes`, `experiments`, `portfolio_snapshots`, `creative_attributes`, `data_quality_reports`) does not, apply only section 17 of `references/schema-reference.md` — it is additive and safe on live data.

### Output

```
Phase 1: Supabase Setup
✅ Connected to Supabase: https://xyzproject.supabase.co
✅ 26/26 tables found (incl. memory & strategy layer)
✅ 11/11 views found
✅ Memory-layer columns present (portfolio_role, attribution_setting, analysis_defaults)
✅ RLS enabled on all tables
→ Phase 1 COMPLETE
```

### Failure Handling
- Missing tables → tell human which ones are missing, ask them to re-run the schema SQL
- RLS not enabled → provide the specific ALTER TABLE commands
- Connection error → verify URL and service role key are correct

---

## Phase 2: Credentials Collection

**Purpose:** Collect system-wide API keys and prepare for per-brand credentials in Phase 5.

**Important:** This phase collects SYSTEM-WIDE credentials only:
- Supabase URL + service role key (required for all brands)
- Gemini API key (required for Creative Producer across all brands)

Meta access token and GA4 credentials are PER-BRAND and will be collected during Phase 5 (Brand Onboarding) for each brand you set up.

### Ask the Human — One at a Time

Present each credential request individually. Do not dump all questions at once.

```
QUESTION 2.1: "What is your Supabase project URL?"
  Example: https://xyzproject.supabase.co
  Store as: SUPABASE_URL
  Scope: System-wide (all brands use this same Supabase project)

QUESTION 2.2: "What is your Supabase service role key?"
  Note: This is the service_role key from Supabase → Settings → API → service_role (secret)
  Store as: SUPABASE_SERVICE_KEY
  Scope: System-wide (all brands use this same key)
  ⚠️ NEVER log this key. Store in environment variable only.

QUESTION 2.3: "What is your Gemini API key?"
  Where to find: Google AI Studio → API Keys
  Store as: GEMINI_API_KEY environment variable on this machine
  Scope: System-wide (Creative Producer uses this for all brands)
  Validate: Test with a simple API call
```

### Validation Tests

After collecting each credential, test it immediately:

```
TEST 2.1 — Supabase Connection
  Call: SELECT version() via Supabase API
  Pass: Returns version string
  Fail: URL invalid or service role key doesn't have read permissions

TEST 2.2 — Supabase Write Test
  Call: INSERT INTO brand_config (brand_name) VALUES ('__SETUP_TEST__');
       DELETE FROM brand_config WHERE brand_name = '__SETUP_TEST__';
  Pass: Insert and delete succeed
  Fail: Service role key doesn't have write permissions

TEST 2.3 — Gemini API
  Call: Generate a simple test image (1024x1024 white square with "TEST")
  Pass: Returns image data
  Fail: API key invalid or quota exceeded
```

### Output

```
Phase 2: Credentials (System-Wide)
✅ Supabase: Connected to https://xyzproject.supabase.co (read/write access confirmed)
✅ Gemini: API key valid, test generation successful
→ Phase 2 COMPLETE
→ Meta and GA4 credentials will be collected per-brand in Phase 5
```

---

## Phase 3: Local Environment

**Purpose:** Verify this machine (which runs BOTH the Orchestrator and all 7 sub-agents) can reach the Meta API and Supabase. There is no Machine B and no SSH — everything runs here.

### Ask the Human — Nothing

This phase is automated. Run the following checks silently on this machine.

### Connection Verification Tests

```
TEST 3.1 — Python version
  Run: python3 --version
  Pass: 3.10 or higher
  Fail: Tell human to install Python 3.10+

TEST 3.2 — OpenClaw installed
  Run: openclaw --version
  Pass: Returns version number
  Fail: Tell human to install OpenClaw

TEST 3.3 — Internet connectivity to Meta API
  Run: curl -s -o /dev/null -w '%{http_code}' https://graph.facebook.com
  Pass: Returns 200 or 302
  Fail: Can't reach Meta API — check firewall/DNS

TEST 3.4 — Supabase connectivity
  Run: curl -s -o /dev/null -w '%{http_code}' {SUPABASE_URL}/rest/v1/
  Pass: Returns 200
  Fail: Can't reach Supabase — check firewall/DNS

TEST 3.5 — Disk space
  Run: df -h . | awk 'NR==2 {print $4}'
  Pass: >2GB available
  Fail: Warn about low disk space (creative assets need room)
```

### Output

```
Phase 3: Local Environment
✅ Python 3.x.x
✅ OpenClaw vX.X.X
✅ Meta API: reachable
✅ Supabase: reachable
✅ Disk space: X.XGB available
→ Phase 3 COMPLETE
```

---

## Phase 4: Agent Verification

**Purpose:** Confirm all 7 sub-agent skills are installed locally on this machine and that required environment variables + dependencies are present. All agents run here as isolated local sub-agent sessions — no copying to a remote host.

### Ask the Human — Nothing

This phase is automated. All 7 agent skills are already installed under `~/.openclaw/skills/`. Verify they are recognized and their dependencies exist.

### Verification Steps

```
VERIFY 4.1 — All 7 agent skills are installed
  Run: openclaw list
  Pass: Output includes all 7:
    meta-ads-data-placement-analyst
    meta-ads-creative-analyst
    meta-ads-postclick-analyst
    meta-ads-competitive-intel
    meta-ads-creative-producer
    meta-ads-campaign-creator
    meta-ads-campaign-monitor
  Fail: A missing skill means the install is incomplete — reinstall the skill under ~/.openclaw/skills/

VERIFY 4.2 — Supabase env vars present
  Run: printenv SUPABASE_URL SUPABASE_SERVICE_KEY
  Pass: Both are set (or present in the credentials files the agents read)
  Fail: Add them to the environment / credentials file

VERIFY 4.3 — Creative Producer dependencies (Gemini)
  Run: printenv GEMINI_API_KEY
  Run: python3 -c "import google.generativeai; print('OK')"
  Run: python3 -c "import PIL; print('OK')"
  Pass: GEMINI_API_KEY set, both imports print OK
  Fail: Set GEMINI_API_KEY and run: pip install Pillow google-generativeai
```

### Environment Variables Summary (this machine)

This machine should have:
```bash
export SUPABASE_URL="https://xyzproject.supabase.co"
export SUPABASE_SERVICE_KEY="eyJ..."
export GEMINI_API_KEY="AI..."
# Meta API token and GA4 credentials are in Supabase Vault
# Agents read them from Vault at runtime
```

### Output

```
Phase 4: Agent Verification
✅ All 7 agent skills installed and recognized by OpenClaw
✅ Supabase env vars present
✅ Creative Producer deps verified (Gemini + Pillow)
→ Phase 4 COMPLETE
```

---

## Phase 5: Brand Onboarding

**Purpose:** Onboard one or more brands with brand-specific configuration and credentials.

**Multi-Brand Support:** This phase can be run once for a single brand, or multiple times to onboard additional brands. Each brand has its own Meta credentials, GA4 credentials, and configuration.

### How Many Brands?

```
QUESTION 5.0: "How many brands do you want to set up today?"
  Options: 1, 2, 3, or more
  Response: Integer (e.g., "1" for single brand, "3" for three brands)
  Scope: Determines loop count for questions below
```

For EACH brand, ask all questions in logical groups below.

### Group A: Brand Identity & Credentials

```
QUESTION 5A.1: "What is your brand name?"
  Store: brand_config.brand_name

QUESTION 5A.2: "Describe your product in one sentence."
  Store: brand_config.product_description
  Purpose: Helps Creative Producer write ad copy and build image prompts

QUESTION 5A.3: "What is your website URL?"
  Store: brand_config.website_url

QUESTION 5A.4: "What is your Meta ad account ID?"
  Format: act_XXXXXXXXX
  Validate: Must start with "act_"
  Store: Temporary (will store in brand_config as meta_ad_account_id, and token in Vault)
  Scope: This brand only

QUESTION 5A.5: "What is your Meta API access token?"
  Where to find: Meta Business Suite → Settings → Users → System Users → Generate Token
  Permissions needed: ads_management, ads_read, business_management, read_insights
  ⚠️ NEVER display this token back after storing
  Process:
    1. Store token in Supabase Vault
    2. Retrieve vault_reference_id
    3. Store vault_reference_id in brand_config.meta_access_token_vault_ref
  Scope: This brand only

QUESTION 5A.6: "What is your GA4 property ID?"
  Format: Numeric (e.g., 123456789)
  Where to find: Google Analytics → Admin → Property Settings → Property ID
  Store: Temporary (will store in brand_config.ga4_property_id)
  Scope: This brand only

QUESTION 5A.7: "Do you have a GA4 service account JSON key file?"
  Options:
    A) Yes, here's the file/path
    B) Not yet — help me create one
  If B: Walk the human through:
    1. Go to Google Cloud Console → IAM → Service Accounts
    2. Create service account with "Viewer" role
    3. Generate JSON key
    4. Add the service account email to GA4 property as "Viewer"
  Process:
    1. Store credentials in Supabase Vault
    2. Retrieve vault_reference_id
    3. Store vault_reference_id in brand_config.ga4_credentials_vault_ref
  Scope: This brand only

QUESTION 5A.8: "Are there any special ad categories that apply to this brand?"
  Options:
    A) None — standard business
    B) Credit (financial products)
    C) Housing (real estate)
    D) Employment (job ads)
    E) Social issues / politics
  Store: brand_config.special_ad_category
  Note: This affects targeting restrictions — Campaign Creator must enforce these
  Scope: This brand only

QUESTION 5A.9: "What are your brand colors? (Provide hex codes)"
  Ask for:
    - Primary color (hex)
    - Secondary color (hex)
    - Accent color (hex)
    - Background color (hex, used for ad backgrounds)
    - Badge/overlay color (hex, used for price tags, discount badges)
  Store: brand_config.color_palette (JSON)

QUESTION 5A.10: "Describe your logo so the AI can identify it in images."
  Example: "Blue shield icon with white 'X' in center, company name in Helvetica Bold below"
  Store: brand_config.locked_elements.logo_description

QUESTION 5A.11: "Describe your product imagery (what should always appear in ads)."
  Example: "White product box with blue label, shown at 45-degree angle"
  Store: brand_config.locked_elements.product_description

QUESTION 5A.12: "Any compliance text that must appear on every ad?"
  Example: "FDA disclaimer: These statements have not been evaluated by the FDA..."
  Options: A) Yes (provide text)  B) No compliance text needed
  Store: brand_config.locked_elements.compliance_text
```

### Group B: Performance Targets & Market Vertical

```
QUESTION 5B.1: "What is your target CPA (Cost Per Acquisition)?"
  Note: This is the AR (Assumed Real) CPA — the price you want to pay per conversion.
  Format: Dollar amount (e.g., $25.00)
  Store: brand_config.target_ar_cpa

QUESTION 5B.2: "What is your target ROAS (Return on Ad Spend)?"
  Note: This is the AR ROAS — the revenue you expect per dollar spent.
  Format: Multiplier (e.g., 3.0 means $3 revenue per $1 spent)
  Store: brand_config.target_ar_roas

QUESTION 5B.2a: "What is the MINIMUM acceptable AR ROAS for this brand?"
  Explain: "This is the FLOOR — campaigns performing below this threshold for 7+ days will be recommended for pause. This should be lower than your target ROAS. For example, if your target ROAS is 3.0×, your minimum might be 1.5× (at least breaking even on ad spend after margins)."
  Store: brand_config.min_acceptable_ar_roas
  Default suggestion: "If unsure, a common starting point is 1.0× (break-even on ad spend) or your profit margin (e.g., if 50% margin, then 2.0× minimum)"

QUESTION 5B.3: "What is your daily budget constraint?"
  Note: The system will NEVER spend more than this without your explicit approval.
  Format: Dollar amount (e.g., $500/day)
  Store: brand_config.daily_budget

QUESTION 5B.4: "What is your monthly budget constraint?"
  Format: Dollar amount (e.g., $15,000/month)
  Store: brand_config.monthly_budget

QUESTION 5B.5: "Do you have historical data to calibrate the AR multiplier?"
  Context: By default, AR = GA4 × 1.2 (assuming GA4 under-counts by ~20%).
  If you have CRM or backend data, we can calibrate the multiplier precisely.
  Options:
    A) Use default 1.2× multiplier
    B) I have CRM data — let's calibrate
  If B: Ask for actual conversions vs. GA4-reported conversions for last 30 days.
        Calculate: AR multiplier = actual conversions / GA4 conversions
  Store: brand_config.ar_multiplier

QUESTION 5B.6: "What market vertical or category is this brand?"
  Examples: "DTC skincare", "premium pet food", "financial services", "organic supplements"
  Purpose: Competitive Intel Analyst uses this for keyword-based Ad Library scanning
  Store: brand_config.market_vertical

QUESTION 5B.7: "What timezone is your Meta ad account set to?"
  Format: IANA timezone (e.g., America/New_York, Europe/London, Asia/Tokyo)
  Where to find: Meta Business Suite → Ad Account Settings → Timezone
  Default: America/New_York
  Store: brand_config.timezone
  Note: ALL metrics will be aligned to this timezone. Must match Meta ad account timezone exactly.

QUESTION 5B.8: "What currency is your Meta ad account set to?"
  Format: ISO 4217 code (e.g., USD, EUR, GBP, AUD)
  Where to find: Meta Business Suite → Ad Account Settings → Currency
  Default: USD
  Store: brand_config.currency
  Note: All spend, revenue, CPA, and budget values will be in this currency.

QUESTION 5B.9: "How many new ad creatives do you want to produce per week?"
  Explain: "This controls creative volume. Each cycle, the system will produce this many new creatives split between: your competitor inspiration ideas (priority), competitive intelligence finds, and variants of your own winning ads."
  Store: brand_config.weekly_ad_volume
  Default: 3
  Range: 1-10 (note: more ads = more Gemini API usage)

QUESTION 5B.10: "Do you want automatic campaign scaling proposals?"
  Explain: "When a campaign is spending its full budget AND has strong ROAS, the system can propose budget increases for your approval. You always approve — it never auto-scales."
  If yes, ask:
    - "Budget increase step size?" (default: 20%, meaning each scaling event proposes +20%)
    - "Minimum AR ROAS required to propose scaling?" (default: 1.5×)
    - "How many consecutive days at budget cap before proposing?" (default: 3)
    - "Cooldown days between scaling proposals?" (default: 2)
    - "Maximum daily budget cap?" (optional, no default)
  Store: brand_config.scaling_config as JSONB
```

### Group C: Creative Configuration

```
QUESTION 5C.1: "Describe 3-5 hero image variants for your ads."
  Purpose: These are the main visual approaches for ad images.
  Per variant, provide:
    - Name (e.g., "Product Hero", "Lifestyle Shot", "Flat Lay")
    - Detailed image description for AI generation
  Example: "Product Hero: White product box centered on gradient blue background,
            soft shadow below, slight 15-degree tilt, premium feel"
  Store: brand_config.hero_variants (JSON array)

QUESTION 5C.2: "What text overlay angles do you use in ads?"
  Default categories provided. Human can customize:
    - Price: ["SAVE 50% TODAY", "LOWEST PRICE GUARANTEED"]
    - Social Proof: ["TRUSTED BY 500K+", "4.9★ RATED"]
    - Benefits: ["RESULTS IN 24 HOURS", "CLINICALLY PROVEN"]
    - Shipping: ["FREE SHIPPING", "ARRIVES TOMORROW"]
    - Urgency: ["ENDS TONIGHT", "ONLY 3 LEFT"]
    - Trust: ["MONEY-BACK GUARANTEE", "30-DAY FREE TRIAL"]
  Ask: "Would you like to customize these, or use the defaults as a starting point?"
  Store: brand_config.text_angles (JSON)

QUESTION 5C.3: "Are there any banned words for your industry?"
  Context: Words that trigger Meta ad rejections or violate your brand guidelines.
  Examples by vertical:
    - Health: "cure", "treat", "prescription", "miracle"
    - Finance: "guaranteed returns", "risk-free", "get rich"
    - Weight loss: "before/after", "overnight results"
  Ask: "List any words that should NEVER appear in your ads."
  Store: brand_config.banned_words (JSON array)

QUESTION 5C.4: "What aspect ratios do you want to produce?"
  Defaults:
    - Feed: 1:1 (1080×1080)
    - Stories/Reels: 9:16 (1080×1920)
    - Link Ads: 1.91:1 (1200×628)
  Ask: "Use these standard ratios, or customize?"
  Store: brand_config.aspect_ratios (JSON)
```

### Group D: Competitors

```
QUESTION 5D.1: "List your top 3-5 competitors to monitor for this brand."
  Per competitor:
    - Brand name
    - Facebook page name or URL (for Ad Library lookup)
    - Priority: HIGH, MEDIUM, or LOW
  Store: competitors table (one row per competitor, linked to this brand_id)
```

### Group E: Landing Pages & Pixel

```
QUESTION 5E.1: "List your active landing page URLs for this brand."
  Per URL:
    - Full URL
    - Page type: product, collection, homepage, lead gen, funnel
    - Primary campaign it's used for (if known)
  Store: landing_pages table (one row per URL, linked to this brand_id)
  Note: Post-Click Analyst will validate these in the first cycle

QUESTION 5E.2: "Is Meta Pixel installed on all landing pages for this brand?"
  Options:
    A) Yes — on all pages
    B) Some pages — need help identifying which ones
    C) Not yet — help me install it
  If B or C: Flag for Data & Placement Analyst to verify tracking health
  Store: brand_config.pixel_status
```

### Group F: Memory Seeding (constraints & history)

These answers become permanent `account_memory` entries (`source = 'HUMAN'`, no expiry). They are what stop the system from re-proposing rejected ideas and re-asking the same questions every cycle.

```
QUESTION 5F.1: "Are there campaigns, audiences, or budgets the system must never touch?"
  Examples: a protected brand campaign, a locked seasonal budget, an audience under legal review
  Store: account_memory (scope='CONSTRAINT', one row per constraint)

QUESTION 5F.2: "What have you already tested that we should NOT re-propose?"
  Examples: "tried Advantage+ Shopping twice, underperformed", "influencer whitelisting didn't work"
  Store: experiments (settled=true, result + conclusion from their description)
        + account_memory (scope matching the finding)

QUESTION 5F.3: "What do you already know works or doesn't for this brand?"
  Examples: "UGC beats studio", "our audience is 90% mobile", "discount codes cheapen the brand — never use them in copy"
  Store: account_memory (appropriate scope, confidence per their certainty, evidence_summary = 'operator-stated at onboarding')

QUESTION 5F.4: "What metric do you actually manage this account to, if not ROAS?"
  Examples: blended CAC, new-customer CPA, contribution margin
  Store: account_memory (scope='ACCOUNT') + note for Orchestrator reporting emphasis

QUESTION 5F.5: "How much latitude does the system have?"
  Options:
    A) Propose everything, execute nothing without explicit approval (default)
    B) Approved plan items may execute without re-confirmation within the cycle
  Note: budget amounts ALWAYS require explicit approval regardless of answer.
  Store: account_memory (scope='CONSTRAINT')

QUESTION 5F.6 (optional): "Any analysis preferences that differ from our defaults?"
  Examples: 28-day click attribution, fiscal-week reporting windows
  Store: brand_config.analysis_defaults (JSONB overrides of analysis-defaults.md)
```

### Write to Database — Per Brand

**Important:** For EACH brand, follow this process:

**Step 1: Store credentials in Supabase Vault**

```sql
-- Store Meta API access token in Vault
INSERT INTO vault_secrets (secret_type, secret_value)
VALUES ('meta_access_token', $meta_access_token)
RETURNING id AS meta_vault_ref_id;

-- Store GA4 service account credentials in Vault
INSERT INTO vault_secrets (secret_type, secret_value)
VALUES ('ga4_credentials', $ga4_credentials_json)
RETURNING id AS ga4_vault_ref_id;
```

**Step 2: Insert Brand Config with vault references**

```sql
INSERT INTO brand_config (
  brand_name, product_description, website_url,
  meta_ad_account_id, meta_access_token_vault_ref,
  ga4_property_id, ga4_credentials_vault_ref,
  special_ad_category,
  target_ar_cpa, target_ar_roas,
  min_acceptable_ar_roas,
  daily_budget, monthly_budget,
  ar_multiplier, market_vertical, pixel_status,
  color_palette, locked_elements, hero_variants,
  text_angles, banned_words, aspect_ratios,
  timezone, currency,
  weekly_ad_volume, scaling_config
) VALUES (
  $brand_name,                               -- Phase 5, Q5A.1
  $product_description,                      -- Phase 5, Q5A.2
  $website_url,                              -- Phase 5, Q5A.3
  $meta_ad_account_id,                       -- Phase 5, Q5A.4
  $meta_vault_ref_id,                        -- ← vault reference from Step 1
  $ga4_property_id,                          -- Phase 5, Q5A.6
  $ga4_vault_ref_id,                         -- ← vault reference from Step 1
  $special_ad_category,                      -- Phase 5, Q5A.8
  $target_ar_cpa,                            -- Phase 5, Q5B.1
  $target_ar_roas,                           -- Phase 5, Q5B.2
  $min_acceptable_ar_roas,                   -- Phase 5, Q5B.2a
  $daily_budget,                             -- Phase 5, Q5B.3 (schema column is daily_budget, not daily_budget_constraint)
  $monthly_budget,                           -- Phase 5, Q5B.4 (schema column is monthly_budget)
  $ar_multiplier,                            -- Phase 5, Q5B.5 (default 1.20)
  $market_vertical,                          -- Phase 5, Q5B.6
  $pixel_status,                             -- Phase 5, Q5E.2
  $color_palette,                            -- Phase 5, Q5A.9
  $locked_elements,                          -- Phase 5, Q5A.10 + Q5A.11 + Q5A.12
  $hero_variants,                            -- Phase 5, Q5C.1
  $text_angles,                              -- Phase 5, Q5C.2
  $banned_words,                             -- Phase 5, Q5C.3
  $aspect_ratios,                            -- Phase 5, Q5C.4
  $timezone,                                 -- Phase 5, Q5B.7
  $currency,                                 -- Phase 5, Q5B.8
  $weekly_ad_volume,                         -- Phase 5, Q5B.9
  $scaling_config                            -- Phase 5, Q5B.10 (JSONB with scaling params)
) RETURNING id AS brand_id;
-- Store BRAND_ID for confirmation display and Cycle creation
```

**Step 3: Insert Competitors (linked to this brand)**

```sql
INSERT INTO competitors (brand_id, name, facebook_page_url, priority) VALUES
  ($brand_id, 'Competitor A', 'https://facebook.com/competitorA', 'HIGH'),
  ($brand_id, 'Competitor B', 'https://facebook.com/competitorB', 'MEDIUM'),
  ...;
```

**Step 4: Insert Landing Pages (linked to this brand)**

```sql
INSERT INTO landing_pages (brand_id, url, page_type) VALUES
  ($brand_id, 'https://brand.com/product', 'product'),
  ($brand_id, 'https://brand.com/checkout', 'funnel'),
  ...;
```

**Step 4b: Seed memory from Group F**

```sql
INSERT INTO account_memory (brand_id, scope, claim, confidence, evidence_summary, source, expires_at)
VALUES
  ($brand_id, 'CONSTRAINT', $constraint_text, 'HIGH', 'operator-stated at onboarding (Q5F.1)', 'HUMAN', NULL),
  ...;

INSERT INTO experiments (brand_id, hypothesis, variable_tested, result, conclusion, settled, concluded_at)
VALUES
  ($brand_id, $prior_test_description, $variable_key, $result, $their_conclusion, true, now()),
  ...;
```

If Q5F.6 produced overrides:
```sql
UPDATE brand_config SET analysis_defaults = $overrides_jsonb WHERE id = $brand_id;
```

**Step 5: Display brand confirmation**

After successful INSERT, display:
```
✅ Brand onboarded: "[Brand Name]"
   Brand ID (UUID): $brand_id
   Ad Account: act_XXXXXXXXX
   GA4 Property: 123456789
   Market Vertical: DTC skincare

Please confirm this looks correct: [YES/NO]
```

**Step 6: Repeat for additional brands**

If NUM_BRANDS > 1, loop back to Group A for the next brand.

### Output

```
Phase 5: Brand Onboarding (Multi-Brand)
✅ Brand 1: "Brand Name A" (UUID: xxxxx...)
   - Targets: AR CPA $XX.XX / AR ROAS X.XX
   - Budget: $XXX/day, $XX,XXX/month
   - Competitors: X | Landing pages: X
✅ Brand 2: "Brand Name B" (UUID: yyyyy...)
   - Targets: AR CPA $XX.XX / AR ROAS X.XX
   - Budget: $XXX/day, $XX,XXX/month
   - Competitors: X | Landing pages: X
...
✅ Total brands onboarded: X
✅ Credentials stored securely in Supabase Vault
→ Phase 5 COMPLETE
```

---

## Phase 6: Agent Testing

**Purpose:** Test each agent one by one, in priority order. Each test verifies the agent can start, read from Supabase, execute its core function, and write results back.

**Multi-Brand Testing:** If multiple brands were onboarded, test the FIRST brand (or ask which brand to test first). All test commands include --brand $BRAND_ID.

### Pre-Test Setup

Before testing, create a test optimization cycle:

```sql
INSERT INTO optimization_cycles (
  brand_id, cycle_number, status, phase, started_at
) VALUES (
  $BRAND_ID, 0, 'TESTING', 'SETUP', NOW()
) RETURNING id;
-- Store returned ID as TEST_CYCLE_ID
```

### Test Protocol — Same for Every Agent

For each agent:

1. **Create test task** in `agent_deliverables`:
```sql
INSERT INTO agent_deliverables (
  cycle_id, agent_name, deliverable_type, status,
  execution_priority, content_json
) VALUES (
  {TEST_CYCLE_ID}, '{agent_name}', 'SETUP_TEST', 'PENDING',
  {priority}, '{"test": true, "mode": "setup_verification"}'
) RETURNING id;
-- Store as TEST_TASK_ID
```

2. **Trigger agent locally as an isolated sub-agent session:**
```
sessions_spawn(
  task="Run the {agent_skill_name} skill. cycle={TEST_CYCLE_ID} task={TEST_TASK_ID} brand={BRAND_ID}. Read the task from agent_deliverables, execute, write results to Supabase, mark DELIVERED.",
  context="isolated", mode="run")
```
(Scriptable fallback: `python3 scripts/dispatch_agent.py --agent {agent} --cycle {TEST_CYCLE_ID} --task {TEST_TASK_ID} --brand {BRAND_ID}`)

3. **Check result** in `agent_deliverables`:
```sql
SELECT status, delivered_at, content_json
FROM agent_deliverables
WHERE id = {TEST_TASK_ID};
```

4. **Pass criteria:**
   - Status = `DELIVERED` (agent completed successfully)
   - OR Status = `BLOCKED` with a specific, reasonable explanation (e.g., "no historical data for first cycle")
   - `delivered_at` is set
   - `content_json` contains meaningful output (not empty)

5. **Fail criteria:**
   - Agent didn't start (spawn/launch error)
   - Agent crashed (no status update, or error in logs)
   - Status still `PENDING` after timeout (agent never picked up the task)
   - Status = `BLOCKED` with a vague or missing explanation

---

### Test 6.1: Data & Placement Analyst (Priority 1)

**What it should do in test mode:**
- Connect to Meta Ads API → pull last 7 days of campaign data
- Connect to GA4 API → pull matching sessions/conversions
- Calculate AR metrics (GA4 × AR multiplier)
- Verify tracking health (do GA4 sessions exist for Meta campaigns?)
- Write results to `daily_metrics` and `tracking_health` tables
- Build at least one audience segment from the data (even if basic)
- Run cannibalization check between active ad sets (if multiple exist)

**Expected outcome:**
- `daily_metrics`: rows inserted for the last 7 days (or explanation if no active campaigns)
- `tracking_health`: at least one row per campaign
- `audiences`: at least one audience segment created (or explanation if insufficient data)
- `cannibalization_scores`: entries if overlapping ad sets detected (or note "no overlap found")
- `agent_deliverables`: DELIVERED with summary of data pulled

**Ask the human after test:**
```
"Data & Placement Analyst test complete. Here's what it found:
- [X] campaigns active in the last 7 days
- [X] days of data imported
- [X] tracking health issues found
- [X] audience segments built
- Cannibalization: [detected/none found]
Does this match your expectations?"
```

**Common issues and fixes:**
- No campaigns found → Meta API token might not have permission on this ad account
- Zero GA4 data → GA4 property ID might be wrong, or UTMs not configured
- AR multiplier producing odd numbers → calibration data may be needed
- No audience segments → expected for brand new accounts with no data

---

### Test 6.2: Creative Analyst (Priority 2)

**What it should do in test mode:**
- Read from `daily_metrics` and `ads` (populated by Test 6.1)
- Rank ads by AR ROAS
- Detect creative fatigue on any ad
- Run text overlay density analysis on top ads (using Gemini vision)
- Run Andromeda diversity audit (cluster ads by visual style)
- Extract color & visual DNA from top performers
- Write to `creative_registry` with analysis results

**Expected outcome:**
- `creative_registry`: entries for analyzed ads with visual DNA data
- `ads`: fatigue scores updated
- Andromeda audit: cluster map showing visual diversity (or note if <5 ads)
- Color analysis: hex codes, palette types, mood for top performers
- `agent_deliverables`: DELIVERED with ad rankings, fatigue flags, diversity score, and color profiles

**Ask the human after test:**
```
"Creative Analyst test complete:
- [X] ads ranked by AR ROAS
- Top performer: [ad name/ID] with AR ROAS of X.XX
- [X] ads flagged for fatigue
- Text density: average X% on top performers, X% on bottom performers
- Andromeda diversity: [X] visual clusters found, diversity score [X/10]
- Color profiles: extracted for top [X] ads
Sound right?"
```

**If no ads exist:** Agent should return DELIVERED with note "No ads to analyze — first campaign not yet launched." Andromeda, color analysis, and text density skipped (need ads to analyze).

---

### Test 6.3: Post-Click Analyst (Priority 3)

**What it should do in test mode:**
- Read landing pages from `landing_pages` table
- Pull GA4 session data for each landing page
- Calculate bounce rates, session duration, conversion rates
- Flag any pages with ultra-short sessions (>20% under 5 seconds)

**Expected outcome:**
- `landing_pages`: updated with performance metrics
- `agent_deliverables`: DELIVERED with landing page scorecard

**Ask the human after test:**
```
"Post-Click Analyst test complete:
- [X] landing pages analyzed
- Best performer: [URL] (X% conversion rate)
- [X] pages flagged for issues
Anything look off?"
```

---

### Test 6.4: Competitive Intel Analyst (Priority 4)

**What it should do in test mode:**
- Read competitors from `competitors` table
- Search Meta Ad Library for each competitor
- Pull active ad count, estimated spend tier, creative styles
- Write findings to `competitor_ads`

**Expected outcome:**
- `competitor_ads`: entries for discovered competitor ads
- `agent_deliverables`: DELIVERED with competitive landscape summary

**Ask the human after test:**
```
"Competitive Intel test complete:
- [X] competitors analyzed
- [Competitor A]: X active ads, estimated $X-$X/month, [creative style]
- [X] competitor ads catalogued
Does this competitor data look accurate?"
```

---

### Test 6.5: Creative Producer (Priority 5)

**What it should do in test mode:**
- Read `brand_config` for hero variants, colors, text angles
- Generate ONE test image using brand DNA (this is a standalone generation — not Mode A or Mode B, since Mode A requires a winning ad to replicate and Mode B requires competitor teardown data)
- Apply ONE text overlay from brand config text_angles
- Run full QC pipeline (all 6 criteria including text density ≤20% check)
- Write to `creative_registry`

**Expected outcome:**
- One test image generated and QC-passed
- `creative_registry`: entry with QC scores and visual metadata
- `agent_deliverables`: DELIVERED with image reference and full QC report

**Ask the human after test:**
```
"Creative Producer test complete. Generated a test ad image:
- QC scores: professional quality X/10, text readability X/10,
  text density: X% (pass/fail), color consistency X/10,
  artifacts X/10, brand integrity X/10
- Average: X.X/10 (PASS/FAIL)
- Image dimensions: [width]×[height], format: [JPG/PNG], size: [X]KB
Would you like to see the test image? [provide path]"
```

**Common issues:**
- Gemini API error → check GEMINI_API_KEY on this machine
- QC fail on text density → text overlay too large. Adjust badge approach in brand config or reduce text angle length.
- Low brand integrity score → improve locked_elements descriptions with more detail
- Image too generic → hero_variants descriptions need to be more specific

---

### Test 6.6: Campaign Creator (Priority 6)

**What it should do in test mode:**
- Read `brand_config`, `audiences`, `creative_registry`
- Build a test campaign structure in DRAFT status (does NOT create in Meta)
- Write campaign plan to `campaigns`, `ad_sets`, `ads` tables
- Include budget proposal in deliverable
- Validate naming convention on all entities
- Validate UTM parameters on every ad (utm_source, utm_medium, utm_campaign, utm_content, utm_term)
- Run the full 19-point launch checklist

**Expected outcome:**
- `campaigns`: one row in DRAFT status
- `ad_sets`: structured ad sets with audience targeting
- `ads`: ads linked to creative assets with valid UTMs
- `agent_deliverables`: DELIVERED with campaign spec sheet, budget proposal, and completed launch checklist

**Ask the human after test:**
```
"Campaign Creator test complete. Proposed campaign:
- Campaign: [name] — DRAFT status (naming convention ✅)
- [X] ad sets targeting [audience descriptions]
- [X] ads with creative assets
- UTM validation: [PASS/FAIL] — all ads have correct UTM parameters
- Launch checklist: [X]/19 items passed
- Budget proposal: $XX/day
- This is DRAFT only — nothing goes live without your approval.
Does this structure look right?"
```

**IMPORTANT:** No campaign goes live during testing. Everything stays in DRAFT.

---

### Test 6.7: Campaign Monitor (Priority 7)

**What it should do in test mode:**
- Read `campaigns`, `daily_metrics`, `ads`, `alerts`, `tracking_health`
- Run daily monitoring checklist on any active campaigns
- Check tracking health: are GA4 sessions appearing for Meta-driven traffic?
- Check budget pacing: is any campaign overspending or underspending?
- Check creative fatigue: any ads with declining CTR?
- Generate a test daily brief
- Write alerts for any issues found

**Expected outcome:**
- `alerts`: any detected issues (tracking gaps, pacing anomalies, fatigue)
- `agent_deliverables`: DELIVERED with daily brief covering:
  - Campaign health overview
  - Tracking status per campaign
  - Budget pacing status
  - Any creative fatigue flags

**Ask the human after test:**
```
"Campaign Monitor test complete:
- [X] active campaigns monitored
- Tracking health: [X] campaigns with healthy tracking, [X] with gaps
- Budget pacing: [on track / overspending / underspending]
- [X] alerts raised ([severity levels])
- Daily brief summary: [brief overview]
Everything checks out?"
```

**If no active campaigns:** Agent should return DELIVERED with note "No active campaigns to monitor — will begin monitoring when first campaign goes live." The test still verifies the agent can connect, read tables, and write a brief.

---

### Post-Testing Cleanup

After all 7 tests pass:

```sql
-- Mark test cycle as complete
UPDATE optimization_cycles
SET status = 'COMPLETED', phase = 'SETUP_COMPLETE', ended_at = NOW()
WHERE id = {TEST_CYCLE_ID};

-- Mark all test deliverables
UPDATE agent_deliverables
SET content_json = content_json || '{"setup_test": true}'
WHERE cycle_id = {TEST_CYCLE_ID};
```

### Output

```
Phase 6: Agent Testing
✅ Data & Placement Analyst: PASS (X campaigns, X days of data)
✅ Creative Analyst: PASS (X ads ranked, X fatigued)
✅ Post-Click Analyst: PASS (X pages scored)
✅ Competitive Intel: PASS (X competitors, X ads catalogued)
✅ Creative Producer: PASS (test image QC X.X/10)
✅ Campaign Creator: PASS (DRAFT campaign structured)
✅ Campaign Monitor: PASS (daily brief generated)
→ Phase 6 COMPLETE — All 7 agents operational
```

---

## Phase 7: System Readiness

**Purpose:** Final checks, create the first real optimization cycle, and hand off to the Orchestrator.

### Final Verification Checklist

```
CHECK 7.1 — All phases complete
  Verify: Phases 0-6 all show COMPLETE
  If any incomplete: list what's still pending

CHECK 7.2 — Supabase data integrity
  Query: SELECT COUNT(*) FROM brand_config → should be ≥ 1 (number of brands onboarded)
  Query: SELECT COUNT(*) FROM competitors → should be ≥ 1 (per brand)
  Query: SELECT COUNT(*) FROM landing_pages → should be ≥ 1 (per brand)
  Query: SELECT brand_id, brand_name FROM brand_config → verify all brands present

CHECK 7.3 — All environment variables set on this machine
  This machine: SUPABASE_URL, SUPABASE_SERVICE_KEY, GEMINI_API_KEY

CHECK 7.4 — All agents still recognized by OpenClaw
  Run: openclaw list
  Pass: All 7 agents listed
```

### Create Cycle #1 (Per Brand)

**If one brand:** Create Cycle #1 for that brand.

**If multiple brands:** Create Cycle #1 for EACH brand.

```sql
-- For each brand onboarded in Phase 5:
INSERT INTO optimization_cycles (
  brand_id, cycle_number, status, phase, started_at
) VALUES (
  $BRAND_ID, 1, 'ACTIVE', 'PHASE_1', NOW()
) RETURNING id;
-- Repeat for each brand in list
```

### Competitor Inspiration Submission

After setup is complete, you can submit competitor ad inspiration at any time by telling the Orchestrator "I have some competitor ads for inspiration." The Orchestrator will walk you through the submission process.

### Write Setup Record

Store the complete setup configuration for future reference:

```sql
INSERT INTO agent_deliverables (
  cycle_id, agent_name, deliverable_type, status,
  content_json, delivered_at
) VALUES (
  {CYCLE_1_ID}, 'orchestrator', 'SETUP_RECORD', 'DELIVERED',
  '{
    "setup_completed_at": "...",
    "host": "single-machine",
    "agents_deployed": 7,
    "agents_tested": 7,
    "brand_name": "...",
    "supabase_project": "...",
    "phases_completed": [0,1,2,3,4,5,6,7]
  }',
  NOW()
);
```

### Present Summary to Human

```
========================================
  META ADS AI SYSTEM — SETUP COMPLETE
========================================

Machines: A (Orchestrator) ←→ B (7 Agents)
Database: Supabase connected, schema applied
Agents: 7/7 deployed and tested

Brands Onboarded: X
  Brand 1: [Brand Name A]
    - AR CPA: $XX.XX / AR ROAS X.XX
    - Daily budget: $XXX / Monthly: $XX,XXX
    - Competitors: X | Landing pages: X
  Brand 2: [Brand Name B]
    - AR CPA: $XX.XX / AR ROAS X.XX
    - Daily budget: $XXX / Monthly: $XX,XXX
    - Competitors: X | Landing pages: X
  ...

Credentials: Stored securely in Supabase Vault
  - Supabase: System-wide
  - Gemini API: System-wide
  - Meta tokens: Per-brand (vault references)
  - GA4 credentials: Per-brand (vault references)

Cycles Created:
  - Cycle #1 ACTIVE for each brand

Next steps:
  1. For each brand, I'll start Cycle #1 by running Data & Placement Analyst for fresh data
  2. I'll present you with a Cycle Summary before taking any action
  3. ALL budget decisions require your approval — the system never spends on its own

Ready to begin? Say "start cycle" and I'll kick things off.
========================================
```

### Output

```
Phase 7: System Readiness
✅ All 7 phases complete
✅ Database populated: X brands, X total competitors, X total landing pages
✅ Credentials stored securely in Vault (system-wide + per-brand)
✅ Environment variables verified on this machine
✅ All 7 agents installed locally and recognized by OpenClaw
✅ Cycles #1 created and ACTIVE for each brand
→ SETUP COMPLETE — System is operational for X brands
```

---

## Re-Running Setup

This skill can be re-invoked for:

- **New brand onboarding** — Skip Phases 0-4, run Phase 5 (new brand) + Phase 6 (re-test) + Phase 7
- **Machine migration** — Run Phase 3 (verify new host) + Phase 4 (verify agents installed) + Phase 6 (re-test)
- **Troubleshooting** — Run Phase 6 to re-test a specific agent

To run a specific phase only:
```bash
openclaw run meta-ads-setup --phase 5
```

---

## Add New Brand (Phase 5 Only)

After initial setup is complete, you can onboard additional brands WITHOUT repeating Phases 0-4.

**Prerequisites:**
- System-wide credentials (Supabase, Gemini) already collected in initial Phase 2
- All 7 agents installed locally

**How to run:**
```bash
openclaw run meta-ads-setup --phase 5 --skip-phases 0-4
```

**What happens:**
1. Phase 5 runs: Collect brand identity, Meta credentials, GA4 credentials, targets, competitors, landing pages
2. Each brand is assigned a new UUID (brand_id)
3. Credentials stored in Supabase Vault with vault references
4. Brand config, competitors, and landing pages inserted into database
5. Human confirms each brand before proceeding to next

**After Phase 5 completes:**
- Run Phase 6 to test all 7 agents with the new brand
- Run Phase 7 to create Cycle #1 for the new brand

**Full new brand setup (without initial infrastructure):**
```bash
openclaw run meta-ads-setup --phase 5 --skip-phases 0-4
openclaw run meta-ads-setup --phase 6 --skip-phases 0-5
openclaw run meta-ads-setup --phase 7 --skip-phases 0-6
```

This allows you to onboard brands on a rolling basis, one at a time, without re-configuring infrastructure.

---

## Troubleshooting Reference

### Common Setup Failures

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Agent skill not found | Skill not installed locally | Verify SKILL.md exists under ~/.openclaw/skills/ |
| Sub-agent session won't spawn | sessions_spawn unavailable/misconfigured | Confirm OpenClaw sub-agent runtime is enabled |
| Meta API returns "Invalid token" | Token expired or wrong permissions | Generate new token with ads_management permission |
| GA4 returns no data | Service account not added to property | Add service account email as Viewer in GA4 Admin |
| Gemini returns 403 | API key invalid or billing not enabled | Check Google AI Studio for key status |
| Agent returns PENDING forever | OpenClaw can't find the skill | Verify SKILL.md is in the correct directory |
| Agent returns BLOCKED on first run | No historical data | Expected for fresh accounts — agent should explain what's missing |
| Supabase INSERT fails | RLS blocking service role | Check service role policy allows all operations |
| QC fails every image | Brand config descriptions too vague | Improve hero_variants and locked_elements descriptions |
| Text density fails | Too many badges/overlays | Reduce to ONE badge per image, use ad copy fields for messaging |

---

## Database (Supabase)

### Tables This Skill WRITES To
- `brand_config` — initial brand configuration (Phase 5)
- `competitors` — competitor entries (Phase 5)
- `landing_pages` — landing page URLs (Phase 5)
- `optimization_cycles` — test cycle #0 and real cycle #1 (Phase 6, 7)
- `agent_deliverables` — test tasks and setup record (Phase 6, 7)

### Tables This Skill READS From
- All tables (for verification in Phase 1 and Phase 7)

### Key Queries

**Verify schema completeness:**
```sql
SELECT table_name FROM information_schema.tables
WHERE table_schema = 'public' ORDER BY table_name;
```

**Check setup status:**
```sql
SELECT agent_name, status, delivered_at
FROM agent_deliverables
WHERE cycle_id = (SELECT id FROM optimization_cycles WHERE cycle_number = 0)
ORDER BY execution_priority;
```

**Verify all agents tested:**
```sql
SELECT agent_name, status
FROM agent_deliverables
WHERE deliverable_type = 'SETUP_TEST'
ORDER BY execution_priority;
-- All 7 should show DELIVERED
```
