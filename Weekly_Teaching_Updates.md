# Weekly Teaching Updates

**Period:** 2026-12-08 → 2026-12-15
**Scope:** GitHub — `beligmakh-maker/english-teacher-materials` (own repo), `frappe/education`, `turingschool/lesson_plans`

## 1. Commits (last 7 days)

- **Own repo (`english-teacher-materials`): 9 commits** — weekly summary updates.
- **frappe/education (develop): 0 new commits** — the core revamp continues on `revamp/main` (below).
- **turingschool/lesson_plans: 0 commits.**

## 2. New Issues (last 7 days)

**None.** Still open: #551 (report-card print crash), #552 (assessment chart TypeError), #557 (Fees cannot be saved on v15).

## 3. Pull Requests — 1 new

1. **PR #569** (merged Dec 14 → `revamp/main`, ~1,900 lines, 60 files) — **feat: add units and rebuild students, guardians and campus facilities** — the biggest revamp PR yet:
   - **Unit** (new doctype): course unit with code, department, credits and contact/notional hours, per Company.
   - **Student rebuilt**: links to a shared Contact (one person → one Contact, multiple Student records across Companies) and auto-creates a Customer per Student; new "Create Student Users" rule for portal logins; strict date validation; disabled students hidden from searches.
   - **Guardian rebuilt**: no Company (can have children at several institutions); read-only Students table assembled from all Companies; portal invites use a new Guardian role with no desk access.
   - **Campus / Building / Room rebuilt**: IDs scoped per Company (`"Main Campus - UON"`), rooms unique per building, new Workshop room type.
   - **Breaking change:** every Education record now requires a Company — no shared records anymore.

**Still open, no movement:** PR #568 (Docker image fix), PR #563 (assessment chart fix, #552), PR #558 (Fees fix, #557), PR #555 (report-card fix, #551), #544, #545, #541, #543.

## 4. New Methodologies & Resources

- **No new teaching methodologies** (TPR, GrapeSEED, etc.) added anywhere this week — all activity remains school-management platform work.
- **Resource note:** the Student/Guardian rebuild is significant for anyone piloting the app — data migration from the old Student doctype will need attention (addresses moved to ERPNext Address records, customer/user creation rewritten).

## Next Steps

1. Add lesson materials to your repo (TPR activities, phonics cards, EGE prep sheets) so future scans track teaching content.
2. Watch PR #568 (Docker image fix) and the long-idle PR #563 / #558 / #555.

---
*Generated automatically by Ая on 2026-12-15.*
