# Weekly Teaching Updates

**Period:** 2026-12-10 → 2026-12-17
**Scope:** GitHub — `beligmakh-maker/english-teacher-materials` (own repo), `frappe/education`, `turingschool/lesson_plans`

## 1. Commits (last 7 days)

- **Own repo (`english-teacher-materials`): 11 commits** — weekly summary updates.
- **frappe/education (develop): 0 new commits** — the revamp continues on `revamp/main` (below).
- **turingschool/lesson_plans: 0 commits.**

## 2. New Issues (last 7 days)

**None.** Still open: #551 (report-card print crash), #552 (assessment chart TypeError), #557 (Fees cannot be saved on v15).

## 3. Pull Requests — 2 new, both merged to `revamp/main`

1. **PR #570** (merged Dec 16, ~1,100 net lines) — **feat: rebuild grading scales with types, bands and versions** — Grading Scale rebuilt in place:
   - **Six scale types**: Marks to grade, Marks to grade points, Levels, Competence, Pass/Fail, Classification.
   - **New Band child table** replaces Grading Scale Interval: score ranges must cover the full range with no gaps/overlaps; grade points required for grade-point scales; every scale needs a passing band.
   - **Lock + versioning**: a scale locks permanently once a result uses it; "New Version" copies it into a new named record with a later effective date; `get_effective_version(scale, date)` picks the version in force on a date.
   - New **Default Grading Scale** setting (per Company) and **Load Example Bands** presets.

2. **PR #571** (merged Dec 16, ~1,360 lines) — **feat: add versioned program curricula with credits and categories**:
   - **New Program Curriculum doctype**: lists a program's units per Academic Level and period, with per-unit credits and category minimums; totals are declared, not summed.
   - **New Unit Category doctype** (site-wide: Core, Elective, General...).
   - **Versioned like grading scales**: each cohort follows one curriculum version, so earlier cohorts keep the rules they joined under; locking on first use; "New Version" flow.
   - Saves with warnings (not errors) when listed credits fall short, so curricula can be built in steps.

**Still open, no movement:** PR #568 (Docker image fix), PR #563 (assessment chart fix, #552), PR #558 (Fees fix, #557), PR #555 (report-card fix, #551), #544, #545, #541, #543.

## 4. New Methodologies & Resources

- **No new teaching methodologies** (TPR, GrapeSEED, etc.) — activity remains school-management platform work.
- **Resource note:** with PRs #569/#570/#571, the `revamp/main` branch now has Units, rebuilt Students/Guardians/campus, versioned grading scales and program curricula. Grading Scale Interval and the old flat Program structure are gone — migration scripts will be needed for anyone piloting the app.

## Next Steps

1. Add lesson materials to your repo (TPR activities, phonics cards, EGE prep sheets) so future scans track teaching content.
2. Watch PR #568 (Docker image fix) and the long-idle PR #563 / #558 / #555.

---
*Generated automatically by Ая on 2026-12-17.*
