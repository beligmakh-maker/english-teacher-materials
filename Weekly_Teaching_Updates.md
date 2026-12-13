# Weekly Teaching Updates

**Period:** 2026-12-06 → 2026-12-13
**Scope:** GitHub — `beligmakh-maker/english-teacher-materials` (own repo), `frappe/education`, `turingschool/lesson_plans`

## 1. Commits (last 7 days)

- **Own repo (`english-teacher-materials`): 7 commits** — weekly summary updates.
- **frappe/education (develop): 0 new commits** — the core revamp continues on `revamp/main` (below).
- **turingschool/lesson_plans: 0 commits.**

## 2. New Issues (last 7 days)

**None.** Still open: #551 (report-card print crash), #552 (assessment chart TypeError), #557 (Fees cannot be saved on v15).

## 3. Pull Requests — 2 new (both merged Dec 12 → `revamp/main`)

1. **PR #566** (merged, ~1,030 lines) — **feat: academic years, periods and intakes per company** — each Company now owns its academic calendar:
   - **Academic Year** rebuilt with `start_date`/`end_date`, years may overlap (e.g. a January year next to a September one).
   - **Academic Period** (new doctype) replaces Academic Term for new work — semesters, trimesters, quarters, modules with per-type sequence and overlap rules.
   - **Intake** (new doctype) replaces Intake Year for admission windows.
   - New `academic_calendar.py` helpers: `get_current_period(program, date)` and `get_program_periods(program, academic_year)`.
2. **PR #567** (merged, ~370 lines) — **feat: share the company rules between institution doctypes** — Company auto-fill and consistency checks moved into shared helpers in `education/company.py`; new Branding section on Institution Settings with a per-Company email sender.

**Still open, no movement:** PR #563 (assessment chart fix for Frappe 16, #552), PR #558 (Fees fix, #557), PR #555 (report-card fix, #551), #544, #545, #541, #543.

## 4. New Methodologies & Resources

- **No new teaching methodologies** (TPR, GrapeSEED, etc.) added anywhere this week — the revamp of the school-management core continues.
- **Resource notes:**
  - **Per-company academic calendars** are in — multi-branch schools can run different year structures (semesters vs. modules vs. rolling intakes) side by side on one site.
  - Shared Company-rule helpers + branding (logo, letterhead, email sender per Company) tidy up multi-institution deployments.

## Next Steps

1. Add lesson materials to your repo (TPR activities, phonics cards, EGE prep sheets) so future scans track teaching content.
2. Watch PR #563 (assessment chart fix) and the long-idle PR #558 / #555.

---
*Generated automatically by Ая on 2026-12-13.*
