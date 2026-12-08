# Weekly Teaching Updates

**Period:** 2026-12-01 → 2026-12-08
**Scope:** GitHub — `beligmakh-maker/english-teacher-materials` (own repo), `frappe/education`, `turingschool/lesson_plans`

## 1. Commits (last 7 days)

- **Own repo (`english-teacher-materials`): 2 commits** — the first `Weekly_Teaching_Updates.md` summary and its weekly refresh.
- **frappe/education (develop): 5 commits** (all Dec 4, by @tuwafula):
  1. **chore(student-portal): migrate frontend to frappe-ui v1** (PR #553 merged) — Vite 2 → 5.4, Vue 3.5, Tailwind 3.4.17, Node ≥ 20.19; Feather icons → Lucide; new toast/dialog/popover APIs; stale `Login.vue` removed. ~3,400 lines changed.
  2. fix: install frontend build tools as dependencies
  3. ci: run the MariaDB service on 11.8
  4. style: apply Prettier formatting to student portal and sidebar banner
  5. Supporting fix for the frappe-ui v1 migration.
- **turingschool/lesson_plans: 0 commits.**

## 2. New Issues (last 7 days)

None this week. Still open and relevant:
- **#551** — Student Report Generation Tool crashes on "Print Report Card" (`count(student) as count` not allowed).
- **#552** — Assessment Result chart TypeError on Frappe 16 (`frm.dashboard.chart_area.empty is not a function`).

## 3. New Pull Requests (last 7 days) — 3

1. **PR #556** (Dec 7, @tuwafula) — **feat(admissions): add admission pipeline, applicant portal and promotion**. Largest new feature: a full admissions workflow with applicant portal.
2. **PR #555** (Dec 7, @dhirajsingh-rgb) — **fix: use dict syntax for report card attendance count query** — directly targets the #551 report-card crash; good news for term report cards once merged.
3. **PR #554** (Dec 7, @sokumon) — **refactor: serve the admission lists from their own pages**.

Previously open, no movement: PRs #544 (email vs user ID), #545 (broken symlink), #541 (v16 blank-instructor fix), #543 (portal security hardening).

## 4. New Methodologies & Resources

- **No new teaching methodologies** (TPR, GrapeSEED, etc.) added anywhere this week — activity remains school-management platform work.
- **New resources for school administration:**
  - **Admissions pipeline + applicant portal** (PR #556) — end-to-end application tracking, if adopted.
  - **Modernized Student Portal** (frappe-ui v1, merged) — refreshed calendar, fees, grades and attendance pages.
  - **Report-card fix pending** (PR #555) — watch for merge to clear the #551 crash.

## Next Steps

1. Add actual lesson materials to your repo (TPR activities, phonics cards, EGE prep sheets) so future scans track teaching content.
2. Watch PR #555 — merging it should fix report-card printing.

---
*Generated automatically by Ая on 2026-12-08.*
