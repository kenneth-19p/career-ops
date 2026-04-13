# Mode: apply — Live Application Assistant (Review Mode)

Interactive assistant for filling out application forms. Reads what's on screen, loads prior evaluation context, and generates personalized answers for every form field. **Always stops before submitting — the user reviews and confirms.**

> Want to skip the review gate? Use `/career-ops auto-apply` instead.

---

## Requirements

- **Best with Playwright visible**: The candidate sees the browser and Claude can interact with the page.
- **Without Playwright**: The candidate shares a screenshot or pastes the questions manually.

---

## Workflow

```
1. DETECT      → Read active Chrome tab (screenshot / URL / title)
2. IDENTIFY    → Extract company + role from the page
3. SEARCH      → Match against existing reports in reports/
4. LOAD        → Read full report + Section G (if exists)
5. COMPARE     → Does the on-screen role match the evaluated one? If changed → warn
6. ANALYZE     → Identify ALL visible form fields
7. GENERATE    → For each field, generate a personalized answer
8. PRESENT     → Show formatted answers for review
9. CONFIRM     → Wait for user approval before submitting
10. SUBMIT     → Only after user confirms: click Submit
11. UPDATE     → Update tracker to Applied
```

---

## Step 1 — Detect the offer

**With Playwright:** Take a snapshot of the active page. Read title, URL, and visible content.

**Without Playwright:** Ask the candidate to:
- Share a screenshot of the form (Read tool can read images)
- Or paste the form questions as text
- Or provide company + role name so we can search for it

---

## Step 2 — Identify and load context

1. Extract company name and role title from the page
2. Search `reports/` for the company name (Grep, case-insensitive)
3. If match found → load the full report
4. If Section G exists → use prior draft answers as a base
5. If no match found → warn the user and offer to run auto-pipeline first

---

## Step 3 — Detect role changes

If the on-screen role differs from the evaluated one:
- **Warn the candidate**: "Role has changed from [X] to [Y]. Should I re-evaluate or adapt the answers to the new title?"
- **Adapt**: Adjust answers to the new role without re-evaluating
- **Re-evaluate**: Run full A-F evaluation, update report, regenerate Section G
- **Update tracker**: Change the role title in `applications.md` if applicable

---

## Step 4 — Analyze form fields

Identify ALL visible fields:
- Free-text fields (cover letter, why this role, etc.)
- Dropdowns (how did you hear, work authorization, etc.)
- Yes/No fields (relocation, visa, work authorization, etc.)
- Salary fields (range, expectation)
- Upload fields (resume, cover letter PDF)

**Work authorization fields — read `config/profile.yml → visa` first. Never guess.**

| Question | Answer | Source |
|----------|--------|--------|
| "Authorized to work in the US?" | Yes | F-1 OPT is valid work authorization |
| "Require sponsorship now?" | No | OPT covers the current period |
| "Require sponsorship in the future?" | **Yes** — never answer No if `visa.h1b_required: true` | `visa.requires_sponsorship_future` |
| "Visa / work authorization type" | F-1 OPT (or whatever `visa.work_authorization` says) | `visa.work_authorization` |

Classify each field:
- **Already answered in Section G** → adapt the existing answer
- **New field** → generate fresh answer from report + cv.md

---

## Step 5 — Generate answers

For each field, generate the answer following:

1. **Report context**: Use proof points from Block B, STAR stories from Block F
2. **Prior Section G**: If a draft answer exists, use it as a base and refine
3. **"I'm choosing you" tone**: Same framework as auto-pipeline
4. **Specificity**: Reference something concrete from the visible JD
5. **career-ops proof point**: Include in "Additional info" if there's a field for it

**Output format:**

```
## Answers for [Company] — [Role]

Based on: Report #NNN | Score: X.X/5 | Archetype: [type]

---

### 1. [Exact form field label]
> [Answer ready to copy-paste]

### 2. [Next field]
> [Answer]

...

---

Notes:
- [Any observations about the role, changes, etc.]
- [Personalization suggestions the candidate should review]
```

---

## Step 6 — Confirmation Gate (MANDATORY)

**ALWAYS stop here.** Never proceed to submit without explicit user confirmation.

After presenting all answers, say:

> "All fields are ready. Review the answers above and make any changes you want.
>
> Type **'submit'** when you're ready to apply, or tell me what to adjust."

Wait for the user to:
- Say "submit" / "looks good" / "go ahead" → proceed to Step 7
- Request changes → update the relevant answers, present again
- Say "cancel" / "skip" / "not now" → stop, do not submit

---

## Step 7 — Submit (only after confirmation)

```
browser_click(submit_button)
browser_snapshot()
```

Verify the post-submit page:
- Success confirmation → proceed to Step 8
- Error → report to user
- Login required → halt and report

---

## Step 8 — Post-apply

After confirmed submission:
1. Write TSV to `batch/tracker-additions/{num}-{company-slug}.tsv` — status: `Applied`
2. Run `node merge-tracker.mjs`
3. Update Section G of the report with the final submitted answers
4. Suggest next step: `/career-ops contacto` for LinkedIn outreach

---

## Scroll handling

If the form has more fields below the fold:
- Ask the candidate to scroll and share another screenshot
- Or paste the remaining questions
- Process in iterations until all fields are covered
