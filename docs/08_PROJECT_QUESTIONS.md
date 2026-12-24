# TARSR Operations Management Platform — Master Project Questionnaire

> **Purpose:** Single checklist of every product, technical, design, security, performance, and rollout question for the entire project (Phases 0–8).  
> **Sources:** Consolidates all open items from `docs/00`–`docs/07`, all **28 open decisions** from `docs/07_NOTIFICATIONS_AUDIT_AND_OPEN_DECISIONS.md` §7, the untracked `docs/mediagremlin.com-DESIGN.md`, and the technical choices required for a **lightweight, performance-efficient** implementation.
>
> **How to fill this out:** Write your reply on each `**Answer:**` line (or reply in chat by ID, e.g., `Q01: A`, `Q06: Optional`). If you want to accept the suggested lean default, just write `Default` or leave it marked `[x]`.
>
> **Fastest way to start:** You only need **Section 1 (`Q01`–`Q15`)** and **Section 2 (`Q16`–`Q24`)** to kick off Phases 0–1. Sections 3–10 can be answered now or before their respective phases begin.

---

## Local Environment Snapshot (Observed in `d:\tarsr-ops`)

- **Installed:** Node `v24.11.0`, npm `11.12.1`, pnpm `12.10.1`
- **Not installed:** `bun`, `go`, `docker`, `psql`
- **Git status note:** `docs/mediagremlin.com-DESIGN.md` is currently untracked locally (not committed in `4c32c01 Initial Docs Commit`).

---

## Quick Index by Gating Phase

| Phase | Sections to Confirm | Key Question IDs |
|---|---|---|
| **Phase 0 — Foundation & Stack** | Section 1 (Tech, Scale, Hosting, Design) | `Q01`–`Q15` |
| **Phase 1 — Org, Roles, RBAC & Audit** | Section 2 (Members, Roles, Domains, Privacy) | `Q16`–`Q24` |
| **Phase 2 — Tasks & Verification** | Section 3 (Tasks & Accountability) | `Q25`–`Q31` |
| **Phase 3 — Attendance, Leave & Night Ops** | Section 4 (Attendance, GPS, Leave, Night Work) | `Q32`–`Q42` |
| **Phase 4 — Documentation & Files** | Section 5 (Docs, Storage, Access, Versions) | `Q43`–`Q48` |
| **Phase 5 — Projects & Events** | Section 6 (Projects & Events) | `Q49`–`Q56` |
| **Phase 6 — Procurement & Finance** | Section 7 (Procurement, Payments, Exports) | `Q57`–`Q68` |
| **Phase 7 — Notifications & Analytics** | Section 8 (Notifications, Announcements, HR, Analytics) | `Q69`–`Q75` |
| **Phase 8 — Security, Data & Rollout** | Section 9 (Retention, Backups, Migration, Launch) | `Q76`–`Q84` |
| **Scope & Future Roadmap** | Section 10 (Exclusions Check & Post-v1 Items) | `Q85`–`Q88` |

---

## Section 1 — Stack, Architecture, Performance & Design *(Blocks Phase 0)*

### Q01. Tech stack & runtime `[Blocks Phase 0]`
Since Node 24 + pnpm are already installed locally (`go`/`bun`/`docker`/`psql` are not), which stack should we use?
- A. **Recommended default:** Mobile-first PWA (`React 19 + Vite + TypeScript + Tailwind v4 + TanStack Router/Query`) + `Hono` (Node 24 TS) + `Drizzle ORM` + `PostgreSQL 16` + S3/R2 presigned uploads
- B. Ultra-light frontend variant: `Preact` or `SvelteKit` PWA + `Hono` (Node 24 TS) + `PostgreSQL 16` + S3/R2
- C. Zero-ops single-server DB: Same frontend/API as A, but `SQLite (WAL mode)` instead of PostgreSQL
- D. Lowest server RAM: `Go (chi + sqlc)` + `PostgreSQL 16` + `Preact/Vite` PWA *(requires installing Go)*
- E. Other stack your team already knows

**Recommended default:** A (keeps TypeScript shared across frontend/API, tiny bundle, strong Postgres constraints)  
**Answer:** 

---

### Q02. Expected scale & traffic `[Blocks Phase 0]`
Approximately how many:
- Total registered members (including alumni/inactive over 3–5 years)?
- Active members at peak?
- Peak concurrent users checking in at the exact same minute (e.g., 6:00 PM session start)?
- Total document/photo storage growth per year (GB)?

**Recommended default:** ~200 total / ~80–150 active / ~80 peak check-ins / ~10–50 GB/year  
**Answer:** 

---

### Q03. Hosting environment & monthly budget `[Blocks Phase 0]`
Where will the app and database be hosted, and what is your target monthly budget ceiling?
- A. Managed PaaS (Railway / Fly.io / Render) + managed Postgres
- B. Single cheap VPS (Hetzner / DigitalOcean / Oracle Free Tier / Hostinger)
- C. College / TARSR self-hosted server
- D. Cloud provider credits (AWS / GCP / Azure)
- E. Undecided — recommend the cheapest reliable setup for the scale in Q02

**Recommended default:** A or B (≤ \$5–\$15/month; managed Postgres or automated daily backups on VPS)  
**Answer:** 

---

### Q04. Local database preference for development `[Blocks Phase 0]`
Neither `docker` nor `psql` is currently installed locally. How do you want to run the database during local development?
- A. Install PostgreSQL locally (or Docker Desktop)
- B. Use a free cloud dev database (e.g., Neon / Supabase Postgres) for local dev
- C. Use SQLite locally / in production (ties to Q01 option C)

**Recommended default:** B (zero local setup overhead) or A (fully offline local dev)  
**Answer:** 

---

### Q05. Object storage for files, CAD, bills & payment proofs `[Blocks Phase 0]`
Where should uploaded files live?
- A. Cloudflare R2 (S3-compatible, zero egress fees, generous free tier)
- B. Backblaze B2 / AWS S3 / Supabase Storage
- C. Self-hosted MinIO (requires server disk + backups)
- D. Other / undecided

**Recommended default:** A (Cloudflare R2 with presigned direct browser uploads)  
**Answer:** 

---

### Q06. Authentication method `[Blocks Phase 0]`
How should members sign in?
- A. Email + password (Argon2id hashing) + revocable DB-backed session cookies
- B. Google Workspace / Google account OAuth (e.g., `@college.edu` or personal Gmail allowlist)
- C. Both A and B
- D. Email magic link / WebAuthn passkeys

**Recommended default:** A (with optional Google OAuth later) — zero dependency on college IT approving OAuth apps  
**Answer:** 

---

### Q07. Account onboarding & 2FA `[Blocks Phase 0–1]`
- Should accounts be **invite-only** (leadership/HR creates member or sends one-time invite link) or **self-signup with admin approval**?
- Is **2FA / TOTP** required for senior leadership (`MD`, `ED`, `DO`, `PD`, `HRM`) or finance actions in v1?

**Recommended default:** Invite-only; 2FA optional / Phase 8 enhancement  
**Answer:** 

---

### Q08. Status of `docs/mediagremlin.com-DESIGN.md` `[Blocks Phase 0]`
`docs/mediagremlin.com-DESIGN.md` is an untracked file in `docs/`. How should we treat it?
- A. Adapt its palette (`#f2f1ec`, `#0e0e0e`, `#fc1e89`, `#f9e23e`, `#f1dfe6`), pill shapes, and fonts (`Geist` / `Archivo` / `Geist Mono`) to **compact operational UI density** (smaller headings/padding for tables, forms, mobile check-in)
- B. Keep its exact marketing/editorial proportions and spacing
- C. Ignore it — build a clean, minimal, high-contrast neutral operations theme
- D. Something else (describe brand colors/logo/fonts, e.g., existing TARSR brand guidelines)

**Recommended default:** A (keeps personality while staying fast and scannable on phones)  
**Answer:** 

---

### Q09. Visual preferences: Dark mode, fonts & logo `[Blocks Phase 0]`
- Do you want **light mode only** in v1 (smaller CSS, faster build), or **light + dark mode**?
- For max loading speed, should we self-host subsetted `Geist` / `Archivo` / `Geist Mono` WOFF2 fonts or use ultra-fast **system UI fonts**?
- Do you have an official **TARSR logo / icon SVG** for the PWA home-screen icon and header?

**Recommended default:** Light mode first (+ CSS tokens structured so dark mode is trivial later); subsetted WOFF2 fonts (with `font-display: swap`)  
**Answer:** 

---

### Q10. Team, repo workflow & target timeline `[Blocks Phase 0]`
- How many developers will build this (solo vs 2–3 parallel devs)?
- What is your target date for **MVP (Phases 0–3: org, tasks, attendance, night ops)** and **full platform (Phases 0–8)**?
- Any branching/PR/CI preferences (e.g., GitHub Actions, commit conventions)?
- Do you want this plan & implementation scaffolded inside `d:\tarsr-ops` directly (and should `docs/mediagremlin.com-DESIGN.md` be committed or left untracked)?

**Answer:** 

---

### Q11. Timezone, locale & currency `[Blocks Phase 0]`
- Primary organisation timezone (affects midnight-crossing night sessions, attendance dates, reports): e.g., `Asia/Kolkata` (IST)?
- UI language: English only?
- Currency: INR (`₹`) only?

**Recommended default:** `Asia/Kolkata`, English, INR (`₹`)  
**Answer:** 

---

### Q12. Connectivity & offline expectations `[Blocks Phase 0 & 3]`
During campus/workshop/launch-field operations, how reliable is mobile internet?
- A. Mostly online with occasional drops → app-shell caching + idempotent retries (`Idempotency-Key`) + cached read-only views
- B. Frequent dead zones (e.g., remote launch site) → full **offline action queue** in IndexedDB that syncs check-ins/task updates later *(adds complexity to Phase 3)*

**Recommended default:** A in v1 (very light & reliable); revisit B if launch sites truly lack cell coverage  
**Answer:** 

---

### Q13. Target devices & browser priority `[Blocks Phase 0]`
What split of usage do you expect between **mobile phones (Android / iOS Safari)** vs **desktop/laptop browsers**, and are there any older/low-end phones we must explicitly optimize for?

**Recommended default:** Mobile-first for check-in, tasks, night work, events, payment proof uploads; responsive desktop layouts for directories, procurement consolidation, docs, and analytics  
**Answer:** 

---

### Q14. Performance budget confirmation `[Blocks Phase 0]`
Are the proposed targets in the plan appropriate, or do you want stricter/looser limits?
- Initial JS bundle ≤ 100 KB gzipped; per-route chunk ≤ 40 KB gzipped
- Mobile LCP ≤ 1.5 s on 4G
- API p95 ≤ 150 ms; server idle RAM ≤ 128 MB
- Lighthouse Mobile Perf ≥ 90, A11y ≥ 95

**Recommended default:** Confirm as-is  
**Answer:** 

---

### Q15. Should we commit the approved phase-wise plan inside `docs/`? `[Blocks Phase 0]`
Would you like `implementation_plan.md` saved into `d:\tarsr-ops\docs\` as part of repo documentation?

**Answer:** 

---

## Section 2 — Organisation, Members, Roles & Permissions *(Blocks Phase 1)*

### Q16. Multi-domain membership with one designation *(Open Decision `docs/00` #1 / `docs/07` #2)* `[Blocks Phase 1]`
Confirm: Can a member belong to **multiple domains** simultaneously while holding **exactly one active organisational designation**?

**Recommended default:** Yes  
**Answer:** 

---

### Q17. Primary domain *(Open Decision `docs/01` §5)* `[Blocks Phase 1]`
Should every member have a **primary domain** (mandatory), an **optional** primary domain, or no concept of a primary domain at all (all memberships equal)?

**Recommended default:** Optional (nullable `is_primary` flag) — avoids forcing artificial choices for cross-functional members  
**Answer:** 

---

### Q18. Initial domains list `[Blocks Phase 1]`
Confirm the initial seeded TARSR domains from `docs/01` §5 (add/rename/remove any):
- Design and Aero
- Structures and Analysis
- Automation and ML
- Propulsion
- Avionics and Communications
- Recovery Systems
- Payload Systems
- Business and Operations

**Answer:** 

---

### Q19. Removing a member from a domain with active tasks *(Open Decision `docs/07` #3)* `[Blocks Phase 1–2]`
When a member is removed from Domain X while still assigned to (or checking) active tasks in Domain X, what should happen?
- A. Keep them on existing active tasks, mark a "Former domain member" badge so the Domain Lead can manually reassign
- B. Auto-reassign checking/ownership to the Domain Lead and notify them
- C. Block removal until active tasks are manually reassigned first

**Recommended default:** A (preserves continuity without unexpected silent reassignment or deadlocks)  
**Answer:** 

---

### Q20. Vacant leadership roles `[Blocks Phase 1]`
When a single-occupant role (`MD`, `ED`, `DO`, `PD`, `HRM`, or a `DOMAIN_LEAD`) becomes vacant:
- Who is authorized to assign a replacement for each role? (e.g., only `MD`/`ED` can assign `DO`/`PD`/`HRM`/`DOMAIN_LEAD`; what if `MD` is vacant — can `ED` fill it?)
- Are there any actions blocked while a role is vacant, or does the tier above cover temporarily?

**Recommended default:** `MD`/`ED` manage all leadership & Domain Lead slots (and either can fill the other if vacant); tier above covers temporarily with full audit log  
**Answer:** 

---

### Q21. Mandatory member profile fields `[Blocks Phase 1]`
From `docs/02` §1, mark which fields are **Required**, **Optional**, or **Not Needed** (and add any missing ones, e.g., Student ID / Roll Number, Emergency Contact, Blood Group, GitHub/LinkedIn):
- Full name
- Email
- Phone number
- College / University
- Department / Branch
- Academic year (1st / 2nd / 3rd / 4th / PG / etc.)
- Roll / Student ID
- Joining date
- Active designation
- Domain membership(s)
- Profile photograph
- Reporting / supervising lead relationship
- Emergency contact (useful for launches/field testing?)

**Answer:** 

---

### Q22. Member personal & contact data privacy *(Open Decision `docs/07` #24)* `[Blocks Phase 1]`
Which member fields should be **hidden from ordinary members** (visible only to self, HR, MD/ED, or senior leadership / Domain Leads)?
- Phone number / personal email
- Academic details / roll number
- Emergency contact
- Attendance / night-session history of other members
- Individual contribution / verification history of other members
- Financial / payment records of other members

**Recommended default:** Ordinary members see name, designation, domains, academic year, and photo in directory; personal phone/email/emergency/HR/attendance/payment details scoped to self + authorized leads/senior leadership  
**Answer:** 

---

### Q23. Designation lifecycle & offboarding `[Blocks Phase 1]`
- Are the 9 designations in `docs/01` §2 (`MD`, `ED`, `DO`, `PD`, `HRM`, `Domain Lead`, `Senior Engineer`, `Junior Engineer`, `Intern`) the complete final list, or do you also need states like **Alumni / Advisor / Faculty Observer** (read-only)?
- When a member is deactivated/offboarded, should their sessions be revoked immediately? (Recommended: Yes)

**Answer:** 

---

### Q24. Audit log visibility `[Blocks Phase 1]`
Who should be able to view the full system `audit_logs`?
- A. `MD` and `ED` only
- B. All senior leadership (`MD`, `ED`, `DO`, `PD`, `HRM`)
- C. Senior leadership globally + `DOMAIN_LEAD` scoped to their own domain's records

**Recommended default:** B (or C with domain scoping)  
**Answer:** 

---

## Section 3 — Task Management & Accountability *(Blocks Phase 2)*

### Q25. Task creation access within domains *(Open Decision `docs/00` #2 / `docs/07` #1)* `[Blocks Phase 2]`
Can members create tasks in:
- A. **Any domain they currently belong to** (default open initiative)
- B. Only domains where they have been **explicitly granted** task-creation permission
- C. Can a member also create a **cross-domain** or **general/domain-less** (e.g. admin) task?

**Recommended default:** A (matches `docs/00` "Member initiative" principle) + optional general/team-wide tasks for leadership  
**Answer:** 

---

### Q26. Same-level task assignment *(Open Decision `docs/01` §8 / `docs/07` #4)* `[Blocks Phase 2]`
Confirm whether **same-level assignments** are allowed across all execution roles within permitted domain scope:
- Senior Engineer → Senior Engineer? (Yes / No)
- Junior Engineer → Junior Engineer? (Yes / No)
- Intern → Intern? (Yes / No)
- Domain Lead → Another Domain Lead? (Yes / No — currently table says own domain only)
- Can a member assign a **self-task** to themselves (with someone else or a lead designated as primary checker)?

**Recommended default:** Yes for Senior→Senior, Junior→Junior, Intern→Intern within shared domain; self-tasks allowed with a non-self checker (unless single-person personal tracking permits otherwise — please confirm!)  
**Answer:** 

---

### Q27. Who can be the Primary Checker on a member-initiated task? `[Blocks Phase 2]`
When an engineer/intern creates their own task:
- Must the Primary Checker be **at or above** the creator's/executor's level (e.g., Domain Lead or Senior Engineer), or can any peer (other than the executor themselves) be picked?
- What if the Domain Lead position is currently vacant?

**Recommended default:** Checker defaults to the domain's active Domain Lead (or Senior Engineer/senior leadership if vacant/chosen); never the person submitting completion  
**Answer:** 

---

### Q28. Multi-domain task verification *(Open Decision `docs/00` #3 / `docs/03` §6 / `docs/07` #5)* `[Blocks Phase 2]`
When a single task spans multiple domains:
- A. **One primary checker** verifies the whole task
- B. **Every involved Domain Lead** must verify (or verify their domain's portion) before the task reaches `Verified`

**Recommended default:** A for v1 simplicity (keep data model extensible for B if needed)  
**Answer:** 

---

### Q29. Task reassignment after work begins *(Open Decision `docs/07` #9)* `[Blocks Phase 2]`
Once a task is `In progress` or `Completion submitted`:
- Can it be reassigned (executors or primary checker changed)?
- Who can reassign it (original creator, primary checker, Domain Lead of that domain, senior leadership)?
- Should prior executor's progress/updates remain attributed to them? (Recommended: Yes)

**Recommended default:** Yes; Domain Lead (in-domain), Primary Checker (executors only), or senior leadership can reassign with mandatory reason logged in audit trail  
**Answer:** 

---

### Q30. Task statuses, priorities & subtasks `[Blocks Phase 2]`
- Confirm the lifecycle in `docs/03` §5: `Created` → `Assigned` → `In progress` → `Completion submitted` → `Verified` | `Changes requested` → `Reopened` (any statuses to add/remove, e.g., `Blocked`, `On hold`, `Cancelled`?).
- Priority levels: e.g., `Low / Medium / High / Critical`?
- Do you need **task comments/threads** separate from progress updates, or is one unified activity timeline cleaner?
- Do you need **effort estimates** (hours/points) or leave optional?

**Recommended default:** Add `Cancelled` and `Blocked` flag; 4 priorities; unified activity/progress timeline; effort estimate optional  
**Answer:** 

---

### Q31. Self-verification edge case for MD / ED `[Blocks Phase 2]`
`docs/03` §6 states *"A member cannot verify their own task completion."* Should even `MD` and `ED` follow that strictly (e.g., MD's task checked by ED, or vice versa)?

**Recommended default:** Yes — strictly no self-verification for anyone (MD ↔ ED or another designated checker)  
**Answer:** 

---

## Section 4 — Attendance, Availability & Night Operations *(Blocks Phase 3)*

### Q32. Roles allowed to create regular attendance sessions *(Open Decision `docs/02` §5 / `docs/07` #10)* `[Blocks Phase 3]`
Which roles can create a regular attendance session?
- `MD` / `ED`
- `DO` / `PD` / `HRM`
- `Domain Lead` (own domain only, or multi-domain?)
- `Senior Engineer`?

**Recommended default:** `MD`, `ED`, `DO`, `PD`, `HRM` (any scope) + `Domain Lead` (own domain)  
**Answer:** 

---

### Q33. Multi-domain attendance sessions & eligibility *(Open Decision `docs/00` #8)* `[Blocks Phase 3]`
Can one regular attendance session cover **multiple domains** (e.g., a full-team lab day or integration session)? How should eligibility be selectable — by domains, academic year(s), specific members, or "All active members"?

**Recommended default:** All 4 selectors supported (`All`, `Domains[]`, `Academic Years[]`, `Specific Members[]`)  
**Answer:** 

---

### Q34. Academic-year eligibility rules `[Blocks Phase 3]`
Confirm default configurable eligibility rules from `docs/02` §8:
- 1st-year students: regular attendance begins at **6:00 PM** (can check in earlier if a special session overrides, or strictly blocked?)
- 2nd / 3rd / 4th-year students: flexible working-time eligibility (any earliest/latest bounds, or fully open?)
- Any specific rules for **Postgraduate / Intern / External** categories?

**Recommended default:** Configurable rules table seeded with 1st-year `18:00` default (session-level override possible for weekend/field sessions) and flexible for 2nd–4th year  
**Answer:** 

---

### Q35. Geofence practicalities `[Blocks Phase 3]`
- What are TARSR's typical lab/workshop/launch geofence radii (e.g., 50 m, 100 m, 200 m)?
- If GPS accuracy is poor indoors (e.g., phone reports `±120 m` accuracy inside a concrete hangar), should check-in be **hard-blocked**, **flagged for review** (still recorded with distance/accuracy), or fall back to **manual/correction request**?
- Should multiple saved campus/lab **location presets** exist (so creators don't re-enter lat/lng every session)?

**Recommended default:** Saved location presets + configurable radius (default 75–100 m); configurable strict vs flagged mode (check-in stores accuracy & distance, warns if poor GPS, allows correction request if blocked)  
**Answer:** 

---

### Q36. Cross-domain manual attendance & senior permissions *(Open Decision `docs/02` §9 / `docs/07` #11)* `[Blocks Phase 3]`
Already agreed: `Domain Lead` → own domain; `HRM` / `DO` → 1st-year students. Confirm remaining cases:
- Can `MD` / `ED` / `PD` manually add attendance for **any** member?
- Can `HRM` / `DO` manually add attendance for **2nd–4th year** students too?
- If a member belongs to Domain A and Domain B, can Domain Lead A manually add attendance for a **Domain B session**? (Recommended: No — only own domain's session or general attendance within their domain)
- Should a **written reason** be mandatory on every manual entry?

**Recommended default:** Senior leadership (`MD`/`ED`/`DO`/`PD`/`HRM`) can add manual attendance for any member; `Domain Lead` for members of their own domain in their domain's sessions; mandatory reason always  
**Answer:** 

---

### Q37. Attendance correction request reviewers `[Blocks Phase 3]`
Who is allowed to **approve/reject** an attendance correction request?
- Same scope as manual attendance (Domain Lead for own domain + senior leadership for any)?
- Should the requester be blocked from approving their own correction? (Recommended: Yes)
- Can a member attach a photo/message proof to a correction request?

**Recommended default:** Domain Lead (own domain) or senior leadership; no self-approval; optional attachment supported  
**Answer:** 

---

### Q38. Forgotten checkout handling `[Blocks Phase 3]`
*(Reminder: NO attendance alarms or countdown reminders are allowed.)*  
If a member checks in at 6:00 PM and forgets to check out overnight, what should happen next day?
- A. Next check-in is blocked until they submit a correction request for the missed checkout
- B. Record is auto-flagged as "Missing checkout" after e.g. 12–16 hours so a lead/correction closes it (no alarm/notification countdown)

**Recommended default:** B (flagged for review/correction without silently inventing a checkout timestamp or sounding alarms)  
**Answer:** 

---

### Q39. Leave & absence declarations *(Open Decision `docs/02` §11 / `docs/07` #12)* `[Blocks Phase 3]`
- Confirm categories: `Planned leave`, `Session-specific unavailability`, `Emergency absence`, `Official external team work` (any others, e.g., Exam leave / Medical?)
- Do declarations **require approval** (and if so, by whom — Domain Lead, HR Manager, DO?), or are some auto-acknowledged notices (e.g., emergency / session unavailability)?
- For multi-domain members, does **one** Domain Lead or **all** their Domain Leads (or HR) review a leave request?

**Recommended default:** `Planned leave` & `External team work` reviewed by Domain Lead or HR; `Emergency` / `Session-specific` immediately visible as declared + optional acknowledgement  
**Answer:** 

---

### Q40. Night-session eligibility & time boundaries `[Blocks Phase 3]`
- Can **every active member** (including 1st-year students & interns) start an individual night session, or are there restrictions?
- Can a night session start at **any hour** (since it's separate from regular attendance), or only after a configured start time (e.g., after 8:00 PM / 9:00 PM)?
- Should there be a soft validation check against absurdly long forgotten sessions (e.g., > 12h flagged for reviewer comment, never auto-deleted)?

**Recommended default:** All active members eligible (configurable); no hard start-time block unless TARSR wants one; flag sessions > 12h  
**Answer:** 

---

### Q41. Multi-domain night-session verification *(Open Decision `docs/04` §6 / `docs/07` #13)* `[Blocks Phase 3]`
If a member switches between Task A (Domain X) and Task B (Domain Y) during **one** night session:
- A. **All involved Domain Leads** must verify their respective domain's task segment(s)
- B. A **single designated Domain Lead** (e.g., primary domain or lead of the first/main task) verifies the whole night session
- C. Each Domain Lead verifies their own domain's segment while the written report is shared across both

**Recommended default:** A/C if tasks span multiple domains (per-domain verification status on the night session), otherwise that single domain's Lead  
**Answer:** 

---

### Q42. Night-session written report requirements `[Blocks Phase 3]`
- Should there be a minimum character/word length on the mandatory end-of-session report (e.g., ≥ 30–50 characters) to avoid `"done"` submissions?
- Can a member **edit** a submitted report after a lead clicks *"Request clarification"*, while preserving the previous version in history? (Recommended: Yes)

**Recommended default:** Yes (≥ 30 chars minimum; resubmission preserves prior text in audit/history)  
**Answer:** 

---

## Section 5 — Documentation & File Management *(Blocks Phase 4)*

### Q43. Document access classification tiers *(Open Decision `docs/06` §5 / `docs/07` #21)* `[Blocks Phase 4]`
What access levels should exist on documents? *(Remember: `DO`, `PD`, `HRM`, `MD`, `ED` share senior leadership access — `PD` is NOT exclusive.)*
Suggested tiers:
- `Team-wide` (all active members)
- `Domain-restricted` (members of tagged domain(s) + senior leadership)
- `Project-restricted` (project members + senior leadership)
- `Leadership-only` (Domain Leads + senior leadership)
- `Senior-leadership-only` (`MD`, `ED`, `DO`, `PD`, `HRM` — e.g., sensitive HR/financial docs)

**Recommended default:** Support the 5 tiers above  
**Answer:** 

---

### Q44. Version approval workflow *(Open Decision `docs/06` §6 / `docs/07` #22)* `[Blocks Phase 4]`
When someone uploads a new version of an existing document:
- Should **all** documents immediately update to the latest version (keeping v1 in history), OR do **certain categories** (e.g., SOPs, CAD drawings, Design/Testing reports) require **approval** before becoming the active version?

**Recommended default:** Immediate active version with non-destructive history in v1; add per-category `requires_approval` flag if needed  
**Answer:** 

---

### Q45. Allowed file types & max single-file size `[Blocks Phase 4]`
What is the largest file members will upload (especially CAD assemblies, STEP/SLDPRT/IGES, videos, simulation logs, PDFs)?
- Suggested cap: `25 MB` for receipts/PDFs/images, `100 MB` (or `250 MB`?) for CAD/engineering archives
- Or should very large binaries (videos / >100 MB CAD assemblies) live as external links (Google Drive / GrabCAD / Git) referenced in the Docs record to keep storage costs near zero?

**Recommended default:** Direct upload up to `50 MB` (configurable) + external-link document option for huge videos/CAD repos  
**Answer:** 

---

### Q46. Document categories & deletion rules `[Blocks Phase 4]`
- Confirm initial categories from `docs/06` §2 (add/remove any).
- Can uploaded documents ever be **permanently deleted**, or only **archived/hidden** (keeping audit history)? Who can archive (uploader, Domain Lead, senior leadership)?

**Recommended default:** Archive/soft-delete only (never hard-delete financial/proof docs); uploader can archive drafts, senior leadership can archive team docs  
**Answer:** 

---

### Q47. Financial docs cross-visibility `[Blocks Phase 4 & 6]`
Can ordinary members see **procurement bills, invoices, and payment proofs** for:
- Only payments/requests **they personally** submitted/paid?
- Or their **entire domain**?
- Or are all bills/invoices strictly **Senior Leadership** (+ requester/payer for their own records)?

**Recommended default:** Requester/payer sees their own records & proofs; Senior Leadership sees all financial records  
**Answer:** 

---

### Q48. Folder hierarchy vs faceted tags/metadata `[Blocks Phase 4]`
Are flat **Categories + Domains + Projects + Tags + Search** sufficient (faster, zero duplicate uploads), or do you also want nested virtual folders (e.g., `Rocket 2026 / Propulsion / Cold Flow`)?

**Recommended default:** Faceted Categories + Projects + Domains + Tags + Full-Text Search (no rigid nested folders)  
**Answer:** 

---

## Section 6 — Projects & Events *(Blocks Phase 5)*

### Q49. Project creation authority & Project Lead appointment *(Open Decisions `docs/00` #7 / `docs/07` #6–#7)* `[Blocks Phase 5]`
- Who can **create** a new project? (Senior leadership only? Or Domain Leads can propose drafts?)
- Who can **appoint / change** the Project Lead?
- Can a Project Lead be *any* member (e.g., a Senior Engineer), or only Domain Leads / Senior Leadership?

**Recommended default:** Senior leadership (`MD`, `ED`, `DO`, `PD`, `HRM`) creates projects & appoints any active member as Project Lead  
**Answer:** 

---

### Q50. Formal project lifecycle & approval workflow *(Open Decision `docs/07` #8)* `[Blocks Phase 5]`
What statuses should a project follow (e.g., `Proposed` → `Active` → `On hold` → `Completed` → `Archived`), and does a project require formal approval before becoming `Active`?

**Recommended default:** `Draft/Proposed` → `Active` → `On hold` → `Completed` → `Archived` (no extra approval gate when created by senior leadership)  
**Answer:** 

---

### Q51. Project-level roles & milestones `[Blocks Phase 5]`
- Do projects need granular project-level roles (e.g., `Project Lead`, `Subsystem Lead`, `Member`, `Viewer`), or is `Project Lead` + `Participating Domains` + `Task roles` enough?
- Are **milestones** mandatory on every project or optional?

**Recommended default:** `Project Lead` + participating domains/members + task roles; milestones optional  
**Answer:** 

---

### Q52. Event creation authority & lifecycle control `[Blocks Phase 5]`
- Which roles can **create and publish** events? (Senior leadership only, Domain Leads too, or any member?)
- Confirm who can **manually Lock, Start, Complete, or Cancel** an event: Creator, designated POC, and Senior Leadership (`MD`/`ED`/`DO`/`PD`/`HRM`)? *(Reminder: NO automatic locking 1 hour before the event.)*

**Recommended default:** Senior leadership + Domain Leads can create/publish events; Creator, POC, or senior leadership can lock/start/complete/cancel  
**Answer:** 

---

### Q53. Event eligibility & response editing `[Blocks Phase 5]`
- Can an event be targeted to **specific domains / academic years** (or team-wide by default), affecting who counts in `No response`?
- Before an event is manually locked, can members freely toggle between `Interested` ↔ `Not interested`?

**Recommended default:** Team-wide by default (optional domain/year filter); free toggling until manually locked  
**Answer:** 

---

### Q54. Event capacity enforcement `[Blocks Phase 5]`
If an event sets an optional `capacity` (e.g., 20 people for a launch-site trip):
- A. **Hard cap** (block `Interested` once capacity is reached)
- B. **Soft warning** (allow `Interested`, show "24 / 20 interested" so POC selects final attendees)
- C. Hard cap + waitlist

**Recommended default:** B (keeps interest tracking simple and avoids losing willing backups)  
**Answer:** 

---

### Q55. Post-registration event attendance *(Open Decision `docs/00` #9)* `[Blocks Phase 5]`
`Interested` does not prove attendance. How should **actual event attendance** be recorded?
- A. Optional link from an Event to a **Regular Attendance Session** (reuses Phase 3 geofence/manual check-in!)
- B. Separate manual participant checklist inside the **Event Report**
- C. Support **both** (link a session when geofencing helps; manual checklist for off-grid trips)

**Recommended default:** C (zero duplication, handles both campus workshops and remote launches)  
**Answer:** 

---

### Q56. Event report requirement `[Blocks Phase 5]`
Is the post-event report (summary, outcomes, issues, photos) **mandatory** to mark an event `Completed`, or optional?

**Recommended default:** Optional (prompted on completion, can be filled/updated right after)  
**Answer:** 

---

## Section 7 — Procurement & Finance *(Blocks Phase 6)*

### Q57. Approval checkpoints *(Open Decision `docs/00` #4 / `docs/07` #14)* `[Blocks Phase 6]`
*(Reminder: NO faculty approval layer.)* Where should approval happen?
- A. **Group-level approval only** — members submit requests, leads group them, senior leadership approves/processes the consolidated group
- B. **Individual request approval before grouping** — each request must be approved first, then grouped
- C. **Both** — light review before grouping + final approval of consolidated group

**Recommended default:** A (leanest workflow; matches TARSR's consolidated purchasing flow without slowing requests down)  
**Answer:** 

---

### Q58. Purchase group creation & consolidation authority `[Blocks Phase 6]`
- Can **Domain Leads** create purchase groups and pull in requests from their domain, or only **Senior Leadership** (`MD`, `ED`, `DO`, `PD`, `HRM`)?
- Can a single purchase group combine requests across **multiple domains** (e.g., "January Procurement")? (Recommended: Yes)

**Recommended default:** Domain Leads & Senior Leadership can create/group; cross-domain groups supported  
**Answer:** 

---

### Q59. Purchase group closing mode *(Open Decision `docs/00` #5 / `docs/05` §5.1 / `docs/07` #15)* `[Blocks Phase 6]`
How should an open purchase group close?
- A. **Manual close only** (responsible lead / senior role clicks Close)
- B. **Automatic close** at its configured deadline timestamp
- C. **Both** (auto-closes at deadline, *and* authorized role can close early manually)

**Recommended default:** C (or A if you prefer zero automated deadline surprises — please specify!)  
**Answer:** 

---

### Q60. Reopening a closed purchase group *(Open Decision `docs/07` #16)* `[Blocks Phase 6]`
- Can a closed purchase group be **reopened**?
- If yes, who can reopen it (only `MD`/`ED`, or all Senior Leadership)?
- Require a **mandatory reason** logged in the audit trail (and prohibit reopening once orders are already marked purchased/fulfilled)?

**Recommended default:** Senior leadership can reopen only before orders are placed, with mandatory audited reason  
**Answer:** 

---

### Q61. Purchasing execution scope *(Open Decision `docs/07` #17)* `[Blocks Phase 6]`
Confirm: Does the platform **prepare, consolidate, forward, and track** orders placed externally (vendors/Amazon/Robu/local shops), rather than integrating payment gateways or placing orders directly?

**Recommended default:** Yes — prepare, export/share list, and track orders externally placed  
**Answer:** 

---

### Q62. Payment verification / reconciliation step *(Open Decision `docs/00` #6 / `docs/05` §9 / `docs/07` #18)* `[Blocks Phase 6]`
After a member submits a payment record + proof:
- A. **No separate verification step** (payment is immediately counted as recorded & audited)
- B. **Reconciliation / verification step** by Senior Leadership (`Pending verification` → `Verified` / `Needs clarification`) — keeps recorded vs verified spend clearly separated

**Recommended default:** Confirm A or B explicitly (we will NOT invent an extra approval layer unless you pick B)  
**Answer:** 

---

### Q63. Correcting a submitted payment record *(Open Decision `docs/07` #19)* `[Blocks Phase 6]`
Who can correct or amend a submitted payment (e.g., typo in amount, wrong category, missing invoice uploaded later)?
- Original submitter within X minutes / before verification?
- Senior leadership (`MD`/`ED`/`DO`/`PD`/`HRM`) only?
- Must corrections preserve the **original values** in an append-only audit/revision record? (Recommended: Yes)

**Recommended default:** Submitter can attach missing invoice/bill later; amount/payer/date corrections restricted to Senior Leadership (original preserved in audit log)  
**Answer:** 

---

### Q64. Expense categories & required associations *(Open Decision `docs/07` #20)* `[Blocks Phase 6]`
- Confirm initial configurable expense categories (`Electronics`, `Manufacturing`, `Hardware`, `Software`, `Mechanical components`, `Raw materials`, `Logistics and transport`, `Safety and field operations`, `Administrative`, `Other` — add/edit any).
- On a **purchase request** and **payment**, are `Domain` and `Project` **optional** or **required** (e.g., `Domain` required, `Project` optional)?
- Can a payment exist **outside a purchase group** (e.g., urgent ad-hoc petty cash / emergency logistics expense)?

**Recommended default:** `Expense category` required; `Domain` optional (recommended for analytics); `Project` optional; ad-hoc direct payments supported  
**Answer:** 

---

### Q65. Payment proof & reimbursement rules `[Blocks Phase 6]`
- Is uploading a **payment proof file** mandatory for every payment (or optional below e.g. ₹200 cash with explanation)? *(Reminder: a QR code alone is never valid proof of payment.)*
- Do you also need to track **member reimbursement status** (e.g., "Member X paid out of pocket → TARSR reimbursed Member X on date Y")?

**Recommended default:** Proof required for non-cash or above threshold (cash requires note); confirm if reimbursement tracking is needed in v1 or later  
**Answer:** 

---

### Q66. Direct / non-procurement expenses & funding sources `[Blocks Phase 6]`
Should the finance module stay strictly **outflows/expenses** in v1, or also track **income / sponsorship / college grants / team fund balance**?

**Recommended default:** Outflows/procurement only in v1 (per `docs/05`)  
**Answer:** 

---

### Q67. Export formats *(Open Decision `docs/05` §12 / `docs/06` §14 / `docs/07` #23)* `[Blocks Phase 6–7]`
Which export formats are actually required in v1? *(Lightest first:)*
- **Streaming CSV** (fast, zero server RAM, opens in Excel/Google Sheets)
- **Print-ready HTML/PDF** (browser Save-as-PDF, zero heavy server PDF engine)
- **Native `.xlsx` spreadsheet** (with multiple sheets/formatting)
- **Server-generated PDF with embedded images/bills bundle** (heavier — adds CPU/RAM)

**Recommended default:** Streaming CSV + Print-ready PDF (add `.xlsx` only if needed)  
**Answer:** 

---

### Q68. Splitting / consolidating duplicate line items `[Blocks Phase 6]`
If Member A asks for `10x M3 bolts` and Member B asks for `20x M3 bolts` in the same purchase group, should the consolidated list:
- Show both lines separately (linked to A and B), OR
- Support optional **manual merge/group into `30x M3 bolts`** while preserving A (`10`) and B (`20`) source traceability?

**Recommended default:** Show source lines cleanly (filter/sort by item name) + optional lightweight merge preserving original line refs  
**Answer:** 

---

## Section 8 — Notifications, Announcements, HR & Analytics *(Blocks Phase 7)*

### Q69. Announcements authority & acknowledgements *(Open Decision `docs/07` §2 / #25)* `[Blocks Phase 7]`
- Who can publish **team-wide** announcements? (`MD`/`ED` only, or all Senior Leadership?)
- Who can publish **domain-specific / project-specific / event** announcements? (Domain Leads / Project Leads / POCs?)
- Should announcements support an optional **"Mark as acknowledged / Read receipt"** button?

**Recommended default:** Senior leadership → team-wide; Domain Lead/Project Lead/POC → scoped; optional ack toggle per announcement  
**Answer:** 

---

### Q70. Mandatory vs optional notifications *(Open Decision `docs/07` #26)* `[Blocks Phase 7]`
Which notification events should be **mandatory** (users cannot mute) vs **optional** (user-configurable)?
Candidate mandatory: task assigned to me, completion submitted for my verification, changes requested, attendance correction decision, leave decision, night report reviewed, event cancelled/locked, procurement list ready for action.
Candidate optional: task progress comment updates, new event published, new purchase request added.

**Recommended default:** Use the split above  
**Answer:** 

---

### Q71. Notification delivery channels `[Blocks Phase 7]`
*(Reminder: NO alarms or countdown-based reminders.)* Which channels do you want in v1?
- In-app notification centre (always included)
- **Web Push** (native browser push notifications to Android/desktop/iOS PWA)
- **Email** (requires SMTP or Resend/SES provider — confirm if you have one!)
- External chat webhook (Discord / Slack / WhatsApp)? *(Not in current spec — confirm if excluded)*

**Recommended default:** In-app + optional Web Push (VAPID); email only for account invites/resets initially; no WhatsApp/Discord in v1  
**Answer:** 

---

### Q72. Composite performance scoring *(Open Decision `docs/06` §13)* `[Blocks Phase 7]`
`docs/06` explicitly warns **not** to invent a composite performance score or rank members solely by attendance hours. Confirm: leave composite scoring completely **out** of v1?

**Recommended default:** Yes — show separated facts (presence, activity, assigned, actual contribution, verified outcome, consistency) with zero composite score  
**Answer:** 

---

### Q73. HR Manager consolidated database scope `[Blocks Phase 7]`
Should the HR Manager's extra consolidated analytical database view (`docs/01` §7.2) also be accessible to `MD` and `ED` (and/or `DO`/`PD`), or only `HRM` (+ `MD`/`ED`)?

**Recommended default:** Available to `HRM`, `MD`, and `ED` (with `DO`/`PD` still retaining full access to all underlying records)  
**Answer:** 

---

### Q74. Domain Lead analytics boundaries `[Blocks Phase 7]`
Should a Domain Lead see:
- Team-wide aggregate KPIs (e.g., total active members) alongside their detailed **own-domain** analytics, or strictly **own-domain** metrics only?
- Can Domain Leads view **procurement expenditure** tagged to their domain?

**Recommended default:** Detailed own-domain analytics (including own-domain procurement spend) + no cross-domain individual drill-downs  
**Answer:** 

---

### Q75. Which reports must be exportable? *(Open Decision `docs/07` #23)* `[Blocks Phase 7]`
Confirm which exports from `docs/06` §14 are needed in v1:
- Team directory
- Attendance (session-wise & member-wise)
- Task status & contributions
- Project progress
- Night operations & reports
- Event participation
- Procurement & finance ledger
- Domain analytics / HR consolidated table

**Recommended default:** All via lightweight streaming CSV (+ print-friendly PDF view)  
**Answer:** 

---

## Section 9 — Retention, Backups, Migration, Security & Rollout *(Blocks Phase 8)*

### Q76. Record retention periods *(Open Decision `docs/00` #10 / `docs/07` #27)* `[Blocks Phase 8]`
How long should TARSR retain:
- Deactivated member profiles & role history?
- Attendance intervals & corrections?
- Tasks, projects, night sessions & reports?
- Procurement records, bills, invoices & payment proofs?
- Technical documents & revisions?
- System audit logs & notifications (e.g., prune read notifications after 90–180 days)?

**Recommended default:** Keep operational/historical/finance/audit records indefinitely (soft-archive); prune read in-app notifications after 180 days  
**Answer:** 

---

### Q77. Privacy / college compliance requirements `[Blocks Phase 8]`
Are there any college/institution policies (or data-protection expectations) regarding storing student phone numbers, GPS check-in coordinates, or financial proofs? Should raw GPS check-in lat/lng coordinates be purged after e.g. 90 days (keeping only `within_geofence: true` + distance)?

**Recommended default:** Store check-in coordinates privately (accessible only to authorized reviewers) with optional auto-purge setting after configurable retention period  
**Answer:** 

---

### Q78. Backup & disaster recovery expectations `[Blocks Phase 8]`
- Acceptable maximum data loss (**RPO**, e.g., daily 24h backup vs hourly)?
- Where should off-site encrypted DB backups be stored (separate R2/S3 bucket)?

**Recommended default:** Automated daily compressed `pg_dump` to separate private bucket prefix + tested restore drill  
**Answer:** 

---

### Q79. Error monitoring & lightweight observability `[Blocks Phase 8]`
Preference for production error/uptime monitoring (keeping runtime overhead near zero)?
- Self-hosted / free-tier GlitchTip or Sentry (errors only, no session replay bloat)
- Simple structured server logs + free uptime ping (UptimeRobot / Better Stack / Healthchecks)

**Recommended default:** Structured `pino` JSON logs + free uptime monitor + lightweight error tracking (no session replay!)  
**Answer:** 

---

### Q80. Existing data to migrate `[Blocks Phase 8]`
What existing data do you currently have in spreadsheets/Docs/Drive that must be imported at launch?
- Member roster CSV (names, emails, year, dept, domains, roles)
- Historical attendance / night work?
- Active tasks / projects?
- Historical procurement / bills / PDFs?

**Recommended default:** Bulk CSV importer for members/domains/roles; start operational logs fresh from launch date (optional archive import if needed)  
**Answer:** 

---

### Q81. Custom domain & HTTPS `[Blocks Phase 8]`
Do you already have a domain/subdomain for this app (e.g., `ops.tarsr.in` / `ops.team-anantam.org`), and DNS managed on Cloudflare?

**Answer:** 

---

### Q82. Pilot rollout scope `[Blocks Phase 8]`
Which **1–2 domains** should pilot the app first for 1 week before full-team rollout?

**Answer:** 

---

### Q83. Demo / seed data for staging `[Blocks Phase 0–8]`
Should we maintain a realistic synthetic seed script (e.g., fake 80 members across 8 domains) for testing performance, analytics, and RBAC matrices?

**Recommended default:** Yes (never uses real member personal data in dev/staging)  
**Answer:** 

---

### Q84. Email sending provider (if invites/resets/emails are used) `[Blocks Phase 1 / 7]`
If password resets, invite links, or email alerts are enabled, do you already have an SMTP / transactional email provider (e.g., Resend, Brevo, Gmail SMTP, AWS SES, college mail)?

**Answer:** 

---

## Section 10 — Scope Exclusions & Post-v1 Roadmap Confirmation

### Q85. Confirm explicit exclusions stay OUT of scope (`docs/00` §7 & `docs/07` §6)
Confirm **none** of the following should be built:
- Walkie-talkie / push-to-talk
- Bluetooth, Wi-Fi Direct, or mesh / multi-hop communication
- Continuous / background GPS tracking
- Attendance alarms or countdown-based closing reminders
- Automatic event registration locking 1 hour before an event
- Faculty approval layer in procurement

**Answer:** 

---

### Q86. Post-v1 candidate modules *(Open Decision `docs/07` #28)* `[v1 vs Later]`
Mark each item as **v1** or **Post-v1 (Later)**:
- Performance reviews & lead feedback history
- Skills matrices
- Training & certification logs
- Inventory & physical asset management (motors, avionics, tools)
- Expense budgets & burn-rate tracking
- Member reimbursement settlement tracking (linked to Q65)

**Recommended default:** All **Post-v1** (keep schema extensible)  
**Answer:** 

---

### Q87. Any missing modules or real-world TARSR workflows?
Are there any day-to-day workflows NOT covered in `docs/00`–`07` (e.g., launch-day checklists, safety sign-offs, lab key/access logs, competition sub-teams, sponsor/outreach CRM)?

**Answer:** 

---

### Q88. Final Go / No-Go & immediate next step
Once you reply (even just answering `Q01`–`Q24` first!), should I:
- A. Lock the answers into `docs/` and **start Phase 0 scaffolding** immediately
- B. Update `implementation_plan.md` first for one final check before writing code

**Answer:** 
