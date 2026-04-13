# Mode: visa-scan — H-1B Aware Portal Scanner

Extends the standard scan mode with visa sponsorship filtering. Designed for F-1 OPT students and other international candidates who require H-1B sponsorship. Every result is tagged with a sponsorship confidence tier before being added to the pipeline.

---

## Who this mode is for

- F-1 visa holders on OPT or STEM OPT
- Candidates who answered "Yes" to "Will you require sponsorship?" on applications
- Anyone with `visa.h1b_required: true` in `config/profile.yml`

---

## Sponsorship Confidence Tiers

Every offer found gets one of these tags before entering the pipeline:

| Tier | Label | Meaning |
|------|-------|---------|
| ✅ | `sponsor-confirmed` | JD explicitly says "visa sponsorship available" / "we sponsor H-1B" / "sponsorship provided for eligible roles" |
| 🔵 | `sponsor-likely` | Company has filed 10+ H-1B petitions in the last 2 years (h1bdata.info / myvisajobs.com) OR is a known top-100 H-1B sponsor |
| ⚪ | `sponsor-unknown` | No mention of sponsorship in JD; company's H-1B history not verified |
| ❌ | `no-sponsor` | JD explicitly says "no sponsorship" / "must be authorized to work without sponsorship" / "US citizen or permanent resident only" |

**`no-sponsor` offers are NEVER added to the pipeline.** They are logged in `scan-history.tsv` with status `skipped_visa`.

---

## Workflow

Run the full standard scan (all 3 levels from `modes/scan.md`) first, then apply visa filtering as a post-processing step on every candidate offer.

```
1. RUN SCAN       → Execute standard scan (Playwright + API + WebSearch)
2. FILTER TITLES  → Standard title_filter from portals.yml
3. VISA TAG       → Classify each result into sponsorship tier
4. DROP no-sponsor → Log skipped_visa, never add to pipeline
5. ADD TO PIPELINE → Only sponsor-confirmed, sponsor-likely, sponsor-unknown
6. REPORT         → Summary with tier breakdown
```

---

## Step 3 — Visa Tagging Logic

For each offer that passes title filtering:

### Check 1 — JD text (fastest, most reliable)
If the JD or job listing text is already loaded, scan for:

**Signals for `sponsor-confirmed`:**
- "visa sponsorship available"
- "we sponsor H-1B"
- "sponsorship provided"
- "immigration assistance"
- "work authorization sponsorship"
- "visa support"

**Signals for `no-sponsor`:**
- "no visa sponsorship"
- "no sponsorship"
- "must be authorized to work in the US without sponsorship"
- "US citizens and permanent residents only"
- "will not sponsor"
- "authorization to work in the United States is required"
- "must have permanent work authorization"
- "cannot sponsor"

If text signals are found → assign tier immediately. Skip Steps 2-3.

### Check 2 — Company H-1B history (for unknown)
If no JD text signal found, check company's H-1B filing history:

Use WebSearch: `site:h1bdata.info "{company name}"` OR `site:myvisajobs.com "{company name}" H1B`

- 10+ petitions in the last 2 years → `sponsor-likely`
- 1-9 petitions → `sponsor-likely` (with note: "limited history")
- 0 petitions / no results → `sponsor-unknown`

**Known top H-1B sponsors (auto-tag as `sponsor-likely` without web search):**
Amazon, Google, Microsoft, Meta, Apple, Salesforce, IBM, Deloitte, Cognizant, Infosys, TCS, Wipro, Accenture, Oracle, Cisco, Intel, Qualcomm, NVIDIA, Adobe, ServiceNow, Workday, Databricks, Snowflake, Palantir, OpenAI, Anthropic, Scale AI, Cohere, Hugging Face, Stripe, Twilio, Block, Lyft, Uber, Airbnb, LinkedIn, Twitter/X, Zoom, Okta, CrowdStrike, Datadog, MongoDB, Elastic, HashiCorp, GitHub, Atlassian, Asana, Notion, Figma, Canva, DataRobot, C3.ai, UiPath, Automation Anywhere

### Check 3 — Fallback
If company not found in H-1B databases and no JD signal → tag as `sponsor-unknown`.

---

## Handling `visa_filter` from portals.yml

Read `portals.yml → visa_filter`:

```yaml
visa_filter:
  enabled: true               # set false to disable visa filtering
  require_sponsorship: true   # if true, skip sponsor-unknown offers too
  min_tier: "sponsor-likely"  # "sponsor-confirmed" | "sponsor-likely" | "sponsor-unknown"
```

If `require_sponsorship: true` AND `min_tier: "sponsor-likely"`:
- Only add `sponsor-confirmed` and `sponsor-likely` to pipeline
- Log `sponsor-unknown` as `skipped_visa_unknown`

If `require_sponsorship: false` OR `min_tier: "sponsor-unknown"`:
- Add all three tiers to pipeline (still drop `no-sponsor`)

---

## Pipeline Entry Format

Extend the standard pipeline entry with sponsorship tag:

```
- [ ] {url} | {company} | {title} | {tier}
```

Example:
```
- [ ] https://jobs.ashbyhq.com/openai/123 | OpenAI | AI Engineer | ✅ sponsor-confirmed
- [ ] https://job-boards.greenhouse.io/stripe/123 | Stripe | Data Scientist | 🔵 sponsor-likely
- [ ] https://jobs.lever.co/acmecorp/456 | AcmeCorp | ML Engineer | ⚪ sponsor-unknown
```

---

## Scan History

Log `skipped_visa` for no-sponsor offers and `skipped_visa_unknown` for filtered unknowns:

```
url    first_seen    portal    title    company    status
https://...    2026-04-13    Greenhouse    ML Eng    NoCorp    skipped_visa
```

---

## H-1B Aware Search Queries

In addition to the standard `search_queries` from `portals.yml`, run these sponsorship-targeted queries:

```
site:jobs.ashbyhq.com "visa sponsorship" "AI" OR "Data Scientist" OR "ML"
site:boards.greenhouse.io "H-1B" OR "visa sponsorship" "engineer" OR "scientist"
site:jobs.lever.co "sponsorship available" "AI" OR "machine learning"
"visa sponsorship" "AI Engineer" OR "Data Scientist" OR "ML Engineer" site:linkedin.com/jobs
"H1B sponsor" "data scientist" OR "AI engineer" site:indeed.com
```

---

## OPT/CPT Note

If the user is on OPT and the role start date is within OPT validity:
- Tag the offer with `(OPT eligible)` — no H-1B needed immediately
- Still check if company sponsors H-1B for long-term viability
- Read `config/profile.yml → visa.opt_expiry` to determine OPT window

---

## Output Summary

```
Visa-Aware Portal Scan — {YYYY-MM-DD}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total offers found:        N
  ✅ Sponsor-confirmed:    N  → added to pipeline
  🔵 Sponsor-likely:       N  → added to pipeline
  ⚪ Sponsor-unknown:      N  → added / filtered (per visa_filter config)
  ❌ No sponsorship:       N  → skipped (skipped_visa)
Filtered by title:         N
Duplicates:                N
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
New offers added to pipeline: N

  ✅ {company} | {title} | sponsor-confirmed
  🔵 {company} | {title} | sponsor-likely
  ...

→ Run /career-ops pipeline to evaluate new offers.
→ Visa sponsorship will be flagged in Block D of each evaluation.
```

---

## Disabling Visa Filtering

To run a standard scan without visa filtering:
- Use `/career-ops scan` instead
- Or set `visa_filter.enabled: false` in `portals.yml`
