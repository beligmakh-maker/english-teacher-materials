# Weekly Teaching Updates

**Period:** 2026-12-02 → 2026-12-09
**Scope:** GitHub — `beligmakh-maker/english-teacher-materials` (own repo), `frappe/education`, `turingschool/lesson_plans`

## 1. Commits (last 7 days)

- **Own repo (`english-teacher-materials`): 3 commits** — weekly summary updates.
- **frappe/education (develop): 2 commits** (both Dec 8, by @tuwafula):
  1. **feat(admissions): add admission pipeline, applicant portal and promotion** (PR #556 merged) — a full admissions workflow: applicant authentication, admission templates with eligibility rules, interview scheduling with a calendar view, admission register updates, and student promotion. ~6,900 lines added across 30+ files.
  2. **fix: check that linked records belong to the document's company** — new company-validation hook for all Education doctypes, company-filtered link queries across fees/enrollment forms, plus fixes for a hidden-course bug in Course Enrollment and a Student Promotion row bug.
- **turingschool/lesson_plans: 0 commits.**

## 2. New Issues (last 7 days) — 1

- **#557** (Dec 8) — **Fees cannot be saved** (v15): `fetch_from fee_structure.income_account` points at a field Fee Structure no longer has, causing SQL error 1054 on every save. Suggested fix is already in the report — remove the stale `fetch_from` or repoint it.

Still open: #551 (report-card print crash), #552 (assessment chart TypeError).

## 3. Pull Requests

**None created** in the last 7 days. Merged this week: **PR #556** (admissions — see above).

Still open, no movement: PR #555 (report-card attendance query fix for #551), #544, #545, #541, #543.

## 4. New Methodologies & Resources

- **No new teaching methodologies** (TPR, GrapeSEED, etc.) added anywhere this week — activity remains school-management platform work.
- **New resources for school administration:**
  - **Admissions system now live on develop** — applicant portal, eligibility rules, interview scheduling, promotion workflow (PR #556 merged).
  - **Company-scoping fix** — Education documents can no longer link records across companies; cleaner multi-branch data.

## Next Steps

1. Add lesson materials to your repo (TPR activities, phonics cards, EGE prep sheets) so future scans track teaching content.
2. Watch PR #555 for the report-card fix; watch a fix for #557 (Fees save broken on v15).

---
*Generated automatically by Ая on 2026-12-09.*
