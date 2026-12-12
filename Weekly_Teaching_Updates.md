# Weekly Teaching Updates

**Period:** 2026-12-05 → 2026-12-12
**Scope:** GitHub — `beligmakh-maker/english-teacher-materials` (own repo), `frappe/education`, `turingschool/lesson_plans`

## 1. Commits (last 7 days)

- **Own repo (`english-teacher-materials`): 6 commits** — weekly summary updates.
- **frappe/education (develop): 0 new commits** — but major merges landed on the `revamp/main` branch (below).
- **turingschool/lesson_plans: 0 commits.**

## 2. New Issues (last 7 days)

**None.** Still open: #551 (report-card print crash), #552 (assessment chart TypeError), #557 (Fees cannot be saved on v15).

## 3. Pull Requests — 3 new

1. **PR #563** (open, targets version-16) — **fix: render the assessment result chart on Frappe 16** — closes #552. `chart_area.empty()` no longer exists on Frappe 16; switched to `frm.dashboard.render_graph`. 1-line fix, awaiting review.
2. **PR #564** (merged Dec 11 → `revamp/main`) — **feat: institution profile with Company and Program overrides** — big architectural change (~1,250 lines added): a single Institution Profile doctype holds site-wide rules; Institution Settings override per Company; Program rebuilt as the program of study with its own rule overrides. `get_profile()` resolves rules in three layers with caching.
3. **PR #565** (merged Dec 11 → `revamp/main`) — **feat: qualification and academic levels as the stage model** — new Qualification Level and Academic Level doctypes with sequence ordering and no-loop validation; replaces Program Level; Qualification Level now mandatory on Program.

**Still open, no movement:** PR #558 (Fees income_account fix for #557), PR #555 (report-card fix for #551), #544, #545, #541, #543.

## 4. New Methodologies & Resources

- **No new teaching methodologies** (TPR, GrapeSEED, etc.) added anywhere this week — work continues on the school-management platform, now a major core revamp.
- **Resource notes:**
  - **Stage model is in** — programs can now ladder through qualification levels (e.g. Primary → Diploma → Bachelor) and academic stages (Grade 7, Year 2, Module II), which will matter for multi-stage schools.
  - **Institution profiles** mean multi-branch setups can differ per Company/Program without forking rules.

## Next Steps

1. Add lesson materials to your repo (TPR activities, phonics cards, EGE prep sheets) so future scans track teaching content.
2. Watch PR #563 (assessment chart fix) and the long-idle PR #558 / #555.

---
*Generated automatically by Ая on 2026-12-12.*
