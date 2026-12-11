# Weekly Teaching Updates

**Period:** 2026-12-04 → 2026-12-11
**Scope:** GitHub — `beligmakh-maker/english-teacher-materials` (own repo), `frappe/education`, `turingschool/lesson_plans`

## 1. Commits (last 7 days)

- **Own repo (`english-teacher-materials`): 5 commits** — weekly summary updates.
- **frappe/education (develop): 2 commits** (both Dec 10, by @tanmoysrt) — all CI/build work:
  1. **ci: Pre-build assets and declare the erpnext dependency** (PR #559 merged) — pilot benches now download the pre-built student portal instead of building it, and install erpnext before education as hooks.py requires.
  2. **ci: Declare the student portal SPA for prebuilt assets** (PR #560 merged) — fixes an assets-workflow failure when the app has a build script but no `[tool.bench.assets]` declaration.
- **turingschool/lesson_plans: 0 commits.**

## 2. New Issues (last 7 days)

**None.** Still open: #551 (report-card print crash), #552 (assessment chart TypeError), #557 (Fees cannot be saved on v15 — SQL 1054 from a stale `fetch_from`).

## 3. Pull Requests — 4 new (all CI, all merged/closed same day)

1. **PR #559** — ci: Pre-build assets and declare the erpnext dependency (merged into develop).
2. **PR #560** — ci: Declare the student portal SPA for prebuilt assets (merged into develop).
3. **PR #561** — backport of #559 (closed).
4. **PR #562** — ci: Pre-build assets on version-16-hotfix (closed).

**Still open, no movement:** PR #558 (Fees income_account fix for #557), PR #555 (report-card fix for #551), #544, #545, #541, #543.

## 4. New Methodologies & Resources

- **No new teaching methodologies** (TPR, GrapeSEED, etc.) added anywhere this week — activity remains school-management platform work, and this week it's purely build/CI infrastructure.
- **Resource note:** the student portal build is now pre-built and distributed, so installs get the refreshed portal faster with no local Node build step.

## Next Steps

1. Add lesson materials to your repo (TPR activities, phonics cards, EGE prep sheets) so future scans track teaching content.
2. Watch PR #558 (Fees fix) and PR #555 (report-card fix) — both unchanged for over a week.

---
*Generated automatically by Ая on 2026-12-11.*
