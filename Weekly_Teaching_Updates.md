# Weekly Teaching Updates

**Period:** 2026-12-07 → 2026-12-14
**Scope:** GitHub — `beligmakh-maker/english-teacher-materials` (own repo), `frappe/education`, `turingschool/lesson_plans`

## 1. Commits (last 7 days)

- **Own repo (`english-teacher-materials`): 8 commits** — weekly summary updates.
- **frappe/education (develop): 0 new commits** — the core revamp continues on `revamp/main` (last merges Dec 12, covered previously).
- **turingschool/lesson_plans: 0 commits.**

## 2. New Issues (last 7 days)

**None.** Still open: #551 (report-card print crash), #552 (assessment chart TypeError), #557 (Fees cannot be saved on v15).

## 3. Pull Requests — 1 new

1. **PR #568** (open, targets develop) — **ci(build): pass apps.json as BuildKit secret so images include erpnext and education** — the published Docker images currently contain only frappe; frappe_docker stopped reading the `APPS_JSON_BASE64` build-arg and now expects an `apps_json` BuildKit secret, so `bench init` ran without the app list. 3-line CI fix with before/after evidence; also explains the "installs but doesn't work in docker" reports (#370, #328). Awaiting review (blocked on checks).

**Still open, no movement:** PR #563 (assessment chart fix for Frappe 16, #552), PR #558 (Fees fix, #557), PR #555 (report-card fix, #551), #544, #545, #541, #543.

## 4. New Methodologies & Resources

- **No new teaching methodologies** (TPR, GrapeSEED, etc.) added anywhere this week — all activity remains platform/CI work.
- **Resource note:** once PR #568 merges, the Docker images will again ship the full education + erpnext stack — useful for anyone piloting the app in a bench container.

## Next Steps

1. Add lesson materials to your repo (TPR activities, phonics cards, EGE prep sheets) so future scans track teaching content.
2. Watch PR #568 (Docker image fix) and the long-idle PR #563 / #558 / #555.

---
*Generated automatically by Ая on 2026-12-14.*
