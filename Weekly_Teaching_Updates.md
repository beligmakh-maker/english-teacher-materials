# Weekly Teaching Updates

**Period:** 2026-12-16 → 2026-12-23
**Scope:** GitHub — `beligmakh-maker/english-teacher-materials` (own repo), `frappe/education`, `turingschool/lesson_plans`

## 1. Commits (last 7 days)

- **Own repo (`english-teacher-materials`): 17 commits** — weekly summary updates.
- **frappe/education: 2 new commits on Dec 22** — a new feature merged to develop:
  - **Merge PR #574 — feat: show Frappe Cloud trial banner in sidebar** (merged Dec 22 by raizasafeel, +89 lines). Adds a `TrialBanner.vue` component to the new frontend, wires it into the sidebar, and exposes trial status via `education/www/student_portal.py`. UI/marketplace feature, no teaching impact.
- **turingschool/lesson_plans: 0 commits.**

## 2. New Issues (last 7 days)

**1 new — Issue #573 «ระบบตามงาน»** (opened Dec 22 by chattiyaja10): a full Google Apps Script for tracking student homework through LINE OA + Google Sheets — student registration, assignment lists, "missing work" checks via Flex messages, and weekly push reminders (quota-capped at 40 messages/run). Off-topic for frappe/education, but the script itself is a useful ready-made resource for classroom assignment tracking.

Still open: #551 (report-card print crash), #552 (assessment chart TypeError), #557 (Fees cannot be saved on v15).

## 3. Pull Requests — 1 new

- **PR #574 — feat: show Frappe Cloud trial banner in sidebar** (opened and merged Dec 22). See commit section above.

**Context from last week:** PR #572 (cohorts with curriculum versions and study modes) opened Dec 21 and shows closed — final merge state still unconfirmed.

**Still open, no movement:** PR #568 (Docker image fix), PR #563 (assessment chart fix, #552), PR #558 (Fees fix, #557), PR #555 (report-card fix, #551), #544, #545, #541, #543.

## 4. New Methodologies & Resources

- **No new teaching methodologies** (TPR, GrapeSEED, etc.).
- **New resource — Issue #573:** a complete, copy-paste-ready LINE + Google Sheets homework tracker (Apps Script) with reminder triggers. Useful if you ever want automated "missing homework" nudges for your classes; could be adapted to Telegram or VK.
- **Standing:** the `revamp/main` branch carries Units, rebuilt Students/Guardians/campus, versioned grading scales, program curricula (#569–#571) and cohorts (#572).

## Next Steps

1. Skim issue #573's Apps Script — potential homework-tracking tool for your classes.
2. Add lesson materials to your repo (TPR activities, phonics cards, EGE prep sheets) so future scans track teaching content.
3. Confirm final state of PR #572; watch the long-idle PR #563 / #558 / #555 and #568.

---
*Generated automatically by Ая on 2026-12-23.*
