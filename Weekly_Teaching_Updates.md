# Weekly Teaching Updates

**Period:** 2026-11-29 → 2026-12-06
**Scope:** GitHub repositories — `beligmakh-maker/english-teacher-materials` (own repo), `frappe/education`, `turingschool/lesson_plans`

> Note: Your own repo (`english-teacher-materials`) is currently **empty** — no commits, issues, or PRs. No 'education' or 'lesson_plans' repository exists under your account, so the two most relevant public repositories were monitored instead.

## 1. Commits (5) — frappe/education (develop)

All by @tuwafula, dated 2026-12-04:

1. **chore(student-portal): migrate frontend to frappe-ui v1** (PR #553 merged) — major upgrade: Vite 2 → 5.4, Vue 3.5, Tailwind 3.4.17, Node ≥ 20.19. Icon system moved from Feather to Lucide; toast/dialog/popover APIs updated; stale `Login.vue` removed. ~3,400 lines changed.
2. **fix: install frontend build tools as dependencies** — build tooling fixes after the migration.
3. **ci: run the MariaDB service on 11.8** — CI database version bump.
4. **style: apply Prettier formatting to student portal and sidebar banner** — formatting only.
5. Supporting fix-commit for the frappe-ui v1 migration.

## 2. New Issues (2) — frappe/education

- **#552** (2026-12-03): Assessment Result form chart crashes on Frappe 16 (`frm.dashboard.chart_area.empty is not a function`). Maintainers asked to backport the Grade Book refactor removal.
- **#551** (2026-12-02): Student Report Generation Tool crashes on "Print Report Card" (`count(student) as count` not allowed) — report cards unprintable on Frappe Cloud.

## 3. Pull Requests (created in last 7 days)

**None created.** Worth noting: PR #544 ("find students and users by email, not by user ID") was **updated 2026-12-03** — relevant to Frappe v17 where new users get random IDs instead of emails.

## 4. turingschool/lesson_plans

No commits in the last 7 days.

## 5. New Methodologies & Resources

- **No new teaching methodologies** (e.g., TPR, GrapeSEED) were added anywhere this week — updates were platform/engineering work on the Frappe Education school-management system.
- **New resources to note for teaching practice:**
  - Modernized **Student Portal** (frappe-ui v1): refreshed calendar, fees, grades, and attendance pages — relevant if you administer classes digitally.
  - **Assessment & report-card tooling**: two open bugs (#551, #552) directly affect report cards and assessment charts on Frappe 16 — if your school uses Frappe Education for grades, hold off on printing term report cards until fixes land.

## Next Steps

1. Initialize your `english-teacher-materials` repo with content (README + first lesson materials) so weekly scans have something to report.
2. Watch PRs #544 and #532 for merge — both fix student-data/report bugs.

---
*Generated automatically by Ая on 2026-12-06.*
