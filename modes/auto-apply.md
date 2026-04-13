# Mode: auto-apply — Autonomous Application Submission

**WARNING: This mode submits applications automatically without a confirmation gate.**
The user has explicitly opted into this mode. Apply the score threshold from `config/profile.yml → apply_settings.min_score_for_auto` as the only safety gate.

---

## Prerequisites

Before running, verify:
1. Playwright is available (this mode requires a live browser — it will NOT work in batch/headless mode)
2. A valid job URL is provided
3. An existing evaluation report exists in `reports/` for this offer (or run auto-pipeline first)

If any prerequisite is missing, halt and tell the user what's needed.

---

## Workflow

```
1. SCORE CHECK   → Verify offer score meets min_score_for_auto threshold
2. NAVIGATE      → Open application URL in browser
3. VERIFY        → Confirm offer is still active (Apply button present, JD visible)
4. LOAD CONTEXT  → Read report + Section G + cv.md + profile.yml
5. FILL          → Complete every form field
6. REVIEW PASS   → Internal check: all required fields filled, no placeholder text
7. SUBMIT        → Click Submit/Apply
8. CONFIRM       → Verify submission success page or confirmation message
9. UPDATE        → Update tracker status to "Applied"
```

---

## Step 1 — Score Gate

Read `config/profile.yml → apply_settings.min_score_for_auto` (default: 4.0 if not set).

Find the report for this offer in `reports/`. Extract the Global score.

If score < threshold:
> "Auto-apply blocked: this offer scored {score}/5, below your auto-apply threshold of {threshold}/5.
> Use `/career-ops apply` to review and submit manually, or raise the threshold in config/profile.yml."

**Do NOT proceed if score is below threshold. This is the only automated safety check.**

---

## Step 2 — Navigate

```
browser_navigate(url)
browser_snapshot()
```

Extract: company name, role title, ATS platform (Greenhouse, Lever, Ashby, Workday, etc.)

---

## Step 3 — Verify Offer is Active

Apply the same liveness check as `liveness-core.mjs`:
- Apply button present → active
- Only footer/navbar visible, no JD content → closed

If closed:
> "Offer appears closed — no JD content or Apply button found. Updating tracker to Discarded."
Update `applications.md` status to `Discarded`. Stop.

---

## Step 4 — Load Context

Read in this order:
1. `cv.md`
2. `config/profile.yml`
3. `modes/_profile.md`
4. `article-digest.md` (if exists)
5. Matching report from `reports/` — load Section G answers if present
6. `interview-prep/{company}-{role}.md` if exists

---

## Step 5 — Fill Form

For each visible field:

| Field type | Source | Rule |
|------------|--------|------|
| Name, email, phone, location | `config/profile.yml → candidate` | Exact values |
| Resume upload | `output/{latest}.pdf` | Upload most recent PDF |
| Cover letter upload | Generate inline (see below) | Same visual style as CV |
| Why this role / cover letter text | Report Block F + proof points | Max 300 words, JD-specific |
| "Authorized to work in the US?" | `visa.authorized_to_work` | Yes (F-1 OPT is valid authorization) |
| "Require sponsorship now?" | `visa.requires_sponsorship_now` | No (OPT covers current period) |
| "Require sponsorship in the future?" | `visa.requires_sponsorship_future` | **Yes — never answer No if `h1b_required: true`** |
| Visa / authorization type | `visa.work_authorization` | Exact value from profile |
| Salary expectation | `profile.yml → compensation.target_range` | Use midpoint |
| LinkedIn / GitHub / portfolio | `profile.yml → candidate` | Exact URLs |
| How did you hear | "LinkedIn" (default) | Unless known |
| Open-ended questions | Section G of report → adapt | If no Section G, generate fresh |
| Relocation | `profile.yml → location.open_to_relocate` | Honest answer |

**Cover letter (if field exists):**
- Generate in the language of the JD
- Max 300 words
- Quote 1-2 specific JD phrases mapped to proof points
- End with "I'm choosing [Company] because [specific reason from research]"
- No clichés (see `_shared.md` writing rules)

**Scroll handling:** After filling visible fields, scroll down and take another snapshot. Repeat until no new fields appear.

---

## Step 6 — Internal Review Pass

Before submitting, verify:
- [ ] All required fields (marked with * or "required") are filled
- [ ] No placeholder text remains (e.g., "Your answer here", "[INSERT]")
- [ ] Email matches `profile.yml`
- [ ] No invented metrics (cross-check against cv.md)
- [ ] Salary field is within `compensation.target_range`

If any check fails: halt, report the issue, ask user to fix manually.

---

## Step 7 — Submit

```
browser_click(submit_button)
browser_snapshot()
```

Do NOT use `browser_fill` on the submit button — find and click the actual Submit/Apply/Send Application button.

---

## Step 8 — Confirm Submission

Read the post-submit page:
- Success confirmation → proceed to Step 9
- Error message → report the error to the user with a screenshot description
- Redirect to login → report that the platform requires authentication (halt)
- No visible change → take another snapshot and check for modal confirmations

---

## Step 9 — Update Tracker

1. Write TSV to `batch/tracker-additions/{num}-{company-slug}.tsv`:
   - Status: `Applied`
   - Note: `Auto-submitted via auto-apply mode`

2. Run `node merge-tracker.mjs`

3. Update Section G of the report with final submitted answers.

4. Report to user:
```
Applied: {Company} — {Role}
Score: {score}/5 | Report: reports/{report-file}
Submitted: {timestamp}
Next: /career-ops contacto to find hiring manager on LinkedIn
```

---

## Platform-Specific Notes

| ATS | Known quirks |
|-----|-------------|
| Greenhouse | Multi-step forms — handle each page separately |
| Lever | Single-page form, file upload via button click |
| Ashby | May require account login before applying |
| Workday | Heavy JS, slow loads — wait for network idle between steps |
| LinkedIn Easy Apply | Multi-step modal — scroll within modal, not page |
| iCIMS | Often requires creating an account — halt and report to user |

If the platform requires creating an account or mandatory login: halt and tell the user. Do NOT create accounts autonomously.

---

## Disabling Auto-Apply

To switch back to review mode:
- Set `apply_settings.default_mode: review` in `config/profile.yml`
- Or use `/career-ops apply` explicitly for individual applications
