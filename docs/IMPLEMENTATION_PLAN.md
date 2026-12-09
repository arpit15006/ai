# MarketPulse: Implementation Plan

Companion to [ARCHITECTURE.md](ARCHITECTURE.md). The plan follows the 7 milestones in the brief, re-ordered so
that each phase ends with something that works **end to end** and can be demoed. Suggested pace: **~9 weeks**
for one person. A team of 2–3 can run the frontend and backend tracks in parallel from Phase 2 onward.

---

## 0. Tech Decisions (fixed up front)

| Concern            | Choice                                                         |
|--------------------|----------------------------------------------------------------|
| Repo layout        | Monorepo: `backend/`, `frontend/`, `demo-site/`, `docs/`, `postman/` |
| Frontend           | React 18 + Vite, Tailwind CSS, React Router v6, Axios, Recharts, react-hook-form + zod, socket.io-client |
| Backend            | Node 20, Express, Mongoose, jsonwebtoken, bcrypt, Joi (or zod), helmet, cors, express-rate-limit, socket.io, node-cron, morgan |
| Database           | MongoDB Atlas (free M0); local MongoDB for development is fine |
| Auth               | Short-lived JWT access token (15 min) in memory, plus a refresh token in an httpOnly cookie. A simpler option is acceptable: one JWT (1 day) in localStorage |
| Testing            | Jest + Supertest + mongodb-memory-server (API); Vitest + React Testing Library (UI); Postman collection |
| Deploy             | Frontend and demo-site on Vercel/Netlify; API on Render/Railway; DB on Atlas |

### Folder structure

```
marketpulse/
├── backend/
│   ├── src/
│   │   ├── config/        db.js, env.js (validates required env vars at boot)
│   │   ├── models/        User, Company, Contact, Lead, Activity, Campaign, CampaignAccount, Task, Notification
│   │   ├── controllers/   one per resource (thin: parse req → call service → send res)
│   │   ├── services/      business logic (scoring, scoping, analytics pipelines, notifications)
│   │   ├── routes/        one per resource + index.js mounting /api/*
│   │   ├── middleware/    authenticate, authorize, validate, validateObjectId, errorHandler, rateLimiters
│   │   ├── validators/    Joi schemas per resource
│   │   ├── sockets/       index.js (JWT handshake, rooms)
│   │   ├── jobs/          taskReminders.js (node-cron)
│   │   ├── utils/         ApiError, asyncHandler, pagination, constants (roles, statuses, score rules)
│   │   ├── app.js         express app (no listen; easier to test)
│   │   └── server.js      http server + socket.io + listen
│   ├── scripts/seed.js    demo users, 40 companies, contacts, leads, activities
│   ├── tests/
│   └── .env.example
├── frontend/
│   └── src/
│       ├── api/           axios client + one module per resource
│       ├── context/       AuthContext, SocketContext, ToastContext
│       ├── hooks/         useDebounce, usePaginatedQuery, useAuth
│       ├── components/    ui/ (Button, Modal, DataTable, Pagination, Badge, FormField…), charts/, layout/
│       ├── pages/         one folder per page
│       ├── routes/        AppRoutes, ProtectedRoute, RoleGuard
│       └── utils/         constants (roles, statuses), formatters
├── demo-site/             index, product, pricing, about, contact pages + tracker.js + brochure.pdf
├── postman/               MarketPulse.postman_collection.json + environment
└── docs/                  ARCHITECTURE.md, IMPLEMENTATION_PLAN.md, API.md, screenshots/
```

---

## Phase 1: Planning & Design (Milestone 1) · Week 1

- [ ] Finalize the ER diagram and schemas ([ARCHITECTURE.md §5](ARCHITECTURE.md#5-data-model-er-diagram)) and submit them for review **before** writing backend code
- [ ] Finalize the role-access matrix (§6) and the scoring rules (§4)
- [ ] Wireframes (Figma or paper) for: Login, Dashboard, Companies list, Company detail (info + score breakdown + timeline + contacts + leads tabs), Leads (table + kanban), Campaign builder, Tasks
- [ ] Write `docs/API.md` as a skeleton: endpoints, request/response shapes, status codes
- [ ] Repo setup: monorepo folders, `.gitignore` (node_modules, `.env`), ESLint + Prettier, `README.md` skeleton, branch strategy (`main` + `feature/*`)

**Done when:** the schema/ERD is submitted and the wireframes cover every page in brief §7.

---

## Phase 2: Backend Foundation + Auth (Milestones 3 & 4) · Week 2

The brief lists frontend before backend. Build auth first anyway: every other API depends on it.

- [ ] Express app skeleton: `app.js`/`server.js`, env validation, Mongo connection, `morgan`, `helmet`, `cors`
- [ ] Shared utilities: `ApiError`, `asyncHandler`, central `errorHandler` (maps Mongoose `ValidationError` → 400, `CastError` → 400, `E11000` → 409, unknown → 500 without stack in prod), `validateObjectId`
- [ ] **User model**: bcrypt pre-save hook, `passwordHash` with `select:false`, `toJSON` that strips secrets
- [ ] Auth endpoints: `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`, `PUT /api/auth/password`, `PUT /api/auth/profile`
  - Public registration creates a `sales_rep` (or "pending") user. **Only an admin can assign roles.**
  - Login rate limiter (e.g. 5 tries / 15 min / IP); use a generic "Invalid email or password" message
- [ ] `authenticate` (verify JWT, load user, reject inactive) and `authorize(...roles)` middleware
- [ ] Users admin API: `GET/POST /api/users`, `PUT /api/users/:id` (role, managerId, isActive), `DELETE /api/users/:id` (soft-deactivate)
- [ ] `scripts/seed.js`: 1 admin, 1 sales manager, 3 reps, 1 marketing manager
- [ ] Postman: auth folder with a collection-level `{{token}}` set by the login test script

**Done when:** Postman shows 401 without a token, 403 with the wrong role, and 200 for admin on `/api/users`.

---

## Phase 3: Frontend Shell + Auth UI (Milestones 2 & 4) · Week 3

- [ ] Vite + Tailwind setup and a design-token pass (colors, spacing, `intentLevel` badge colors)
- [ ] Axios client: base URL from `VITE_API_URL`, attaches the token, a 401 interceptor that logs out (or refreshes), and normalized error messages
- [ ] `AuthContext` (user, login, logout, loading on boot via `/auth/me`), `ProtectedRoute`, `RoleGuard`
- [ ] Layout: sidebar navigation filtered by role, topbar with notification bell (placeholder) and user menu
- [ ] Pages: Login, Register, Profile (edit + change password), Admin › User Management (table, create/edit modal, role assignment)
- [ ] Reusable UI kit: `Button`, `Input/FormField` (shows validation errors), `Select`, `Modal`, `ConfirmDialog`, `DataTable` (sortable headers), `Pagination`, `SearchInput` (uses `useDebounce`, 400 ms), `EmptyState`, `Spinner/Skeleton`, `Toast`

**Done when:** you can log in as each seeded role, see a different sidebar for each, and a direct URL to a forbidden page redirects.

---

## Phase 4: Companies, Contacts, Leads (Milestone 5a) · Weeks 4–5

### Backend
- [ ] **Company** model + CRUD + archive (`isArchived`; `DELETE` = archive, admin-only hard delete)
- [ ] `GET /api/companies` supports a **single query builder**:
      `?search=&industry=&country=&city=&size=&status=&intentLevel=&sort=-intentScore|-annualRevenue|name&page=&limit=`
      returns `{data, page, limit, total, totalPages}`. Whitelist the sort fields and cap `limit` at 100.
- [ ] `scopeQuery(user)` helper: reps see only `ownerId = me`; managers see everything plus team filters
- [ ] `PUT /api/companies/:id/owner` (manager/admin assigns a rep and triggers a notification in Phase 6)
- [ ] **Contact** model + CRUD, `GET /api/contacts?companyId=&search=`
- [ ] **Lead** model + CRUD
  - `PUT /api/leads/:id` validates allowed status values and appends to `statusHistory`; sets `convertedAt` on `Converted`
  - `POST /api/leads/:id/notes`
  - `PUT /api/leads/:id/assign` (manager/admin only)
  - A rep may only update leads where `assignedTo = me` (check this in the service, not only the route)
- [ ] Extend the seed: ~40 companies across industries (Jewellery, Retail, Manufacturing…), cities and sizes, plus contacts and leads

### Frontend
- [ ] Companies list: filter bar, debounced search, sortable columns, server-side pagination, intent badge (Low/Medium/High)
- [ ] Company form (create/edit) with validation; archive confirm dialog
- [ ] Company Details page with tabs: Overview · Score breakdown (filled in Phase 5) · Activity timeline (Phase 5) · Contacts · Leads · Tasks
- [ ] Contacts page plus a contacts tab on the company page
- [ ] Leads page: table view with filters (status, assignee, company) **and** a Kanban board by status (drag-and-drop is optional; a status dropdown is enough), a notes panel and an assign modal

**Done when:** a rep logs in, sees only their companies and leads, moves a lead from New to Qualified, and the history is stored.

---

## Phase 5: Activity Tracking + Intent Scoring (Milestone 5b) · Week 5–6

This phase is the core of the project and the part you will be asked to explain, so test it most heavily.

### Demo website (`demo-site/`)
- [ ] 5 pages (Home, Product, Pricing, About, Contact) for a fictional "JewelERP" vendor, plus a brochure PDF download
- [ ] **Identity simulation:** a small "Who are you?" bar (or a `?company=<slug>` link) maps the visitor to a seeded company and stores `companyId` in localStorage. The brief explicitly allows this.
- [ ] `tracker.js`:
  - `visitorId` (localStorage UUID), `sessionId` (sessionStorage UUID, which gives a new session per tab or visit)
  - `track(type, metadata)` sends `{eventId: uuid(), siteKey, visitorId, sessionId, companyId, type, page, utm_campaign, occurredAt}` using `navigator.sendBeacon`, falling back to `fetch` with `keepalive`
  - Auto `*_view` events on page load; `brochure_download` on click; `contact_submit` on form submit

### Backend
- [ ] **Public** `POST /api/track`: validates `siteKey` (from env), uses its own rate limiter and a strict Joi schema, and needs no JWT
- [ ] Authenticated `POST /api/activities` (manual activity entry by staff) and `GET /api/activities?companyId=&type=&page=`
- [ ] `activityService.record()`:
  1. Insert the activity. If the unique `eventId` index throws `E11000`, return `{duplicate:true}` and skip rescoring
  2. Detect a **repeat visit**: if this is the first event of a new `sessionId` and the company has earlier sessions, insert a synthetic `repeat_visit` activity
  3. On `contact_submit`: upsert a Contact by email, create a Lead (`source: website`, `campaignId` from utm), and mark the CampaignAccount `engaged`
  4. Call `intentScoringService.recalculate(companyId)`
- [ ] `intentScoringService.recalculate()`: an aggregation pipeline that groups by `(sessionId, type)`, then by `type`, multiplies by `SCORE_RULES`, caps the total at 100, sets the level, and saves `intentScore`, `intentLevel` and `scoreBreakdown`. Return `{previousLevel, newLevel}` so callers can fire notifications.
- [ ] `POST /api/companies/:id/rescore` (admin) plus a `scripts/rescoreAll.js` to run after any rule change
- [ ] **Unit-test the scoring service**: the brief example (5+10+20+15+30 = 80 → High), the cap at 100, duplicate `eventId`, refresh within the same session, and the repeat-visit bonus

### Frontend
- [ ] Company Details › Score breakdown: score gauge, level badge, table/bar chart of points per event type
- [ ] Company Details › Activity timeline: newest first, icon per type, session grouping, paginated
- [ ] Companies list sorted by intent score shows the change after browsing the demo site

**Done when:** you browse the demo site as "ABC Jewellery", the company page shows the timeline and a score of 80 (High), and replaying the same request in Postman does not change the score.

---

## Phase 6: Campaigns, Tasks, Notifications (Milestones 5c & 6) · Week 7

### Campaigns
- [ ] Campaign model + CRUD + archive (marketing_manager and admin only)
- [ ] `POST /api/campaigns/preview-audience`: takes `{industry, location, minIntent, sizes[]}` and returns the matching companies (paginated) using the same query builder as the Companies list
- [ ] `POST /api/campaigns/:id/accounts`: adds all matching companies or a selected subset to `CampaignAccount` (`insertMany` with `ordered:false`; the unique index makes re-adding a company harmless)
- [ ] `GET /api/campaigns/:id/analytics` (aggregation): targeted companies, contacts in those companies, enquiries (contact_submit activities with this campaignId), converted leads, conversion rate, and progress against `targetConversions`
- [ ] UI: campaign list, a builder with a live audience preview, and a Campaign Details page with KPI cards, a funnel chart and the targeted companies table
- [ ] Simulate engagement with demo-site links that carry `?utm_campaign=<id>`

### Tasks
- [ ] Task model + CRUD; filters `?status=&due=today|overdue|upcoming&assignedTo=`
- [ ] Mark complete; managers can assign tasks to their reps
- [ ] **Cron job** (every 15 min):
  - set `status=Overdue` where `dueDate < now` and status is not Completed
  - send a "due soon" notification for tasks due within 24 h where `reminderSent=false`, then set the flag
- [ ] UI: Tasks page with tabs (Pending / Overdue / Completed); quick-add from the Company and Lead pages

### Notifications
- [ ] `notificationService.notify(userIds, {type, message, link})` saves to MongoDB **and** emits to Socket.IO room `user:<id>`
- [ ] Socket.IO server: verify the JWT in `io.use()` and join `user:<id>` on connect
- [ ] Triggers: high-intent company (to its owner and managers), lead assigned (to the rep), task due soon (to the assignee), lead status change (to the rep's manager), campaign reached its target (to its creator)
- [ ] API: `GET /api/notifications?unread=`, `PUT /api/notifications/:id/read`, `PUT /api/notifications/read-all`
- [ ] UI: `SocketContext`, a bell with an unread count, a dropdown with the latest 10, a full Notifications page, and a toast on arrival

**Done when:** browsing the demo site until a company crosses 70 makes a toast pop up in another browser where the company owner is logged in, without a refresh.

---

## Phase 7: Analytics Dashboard (Milestone 6) · Week 8

All metrics come from `analyticsService` using **aggregation pipelines**, and the user's scope is applied in the first `$match`.

- [ ] `GET /api/analytics/dashboard` returns the KPI cards: total companies, contacts, leads, high-intent accounts, active campaigns, converted leads, conversion rate, and revenue pipeline (`$sum dealValue` where status is not Converted or Lost)
- [ ] Chart endpoints (or one combined response):
  - leads by status: `$group` on status
  - companies by industry: `$group` on industry
  - monthly lead generation: `$group` on `$dateToString {format:"%Y-%m"}` for the last 12 months
  - campaign performance: per-campaign targeted, enquiries and conversions (`$lookup`)
  - top high-intent companies: `$match intentLevel:"High"`, `$sort`, `$limit 10`
  - sales rep performance: leads per `assignedTo`, converted count and win rate (`$lookup` users)
- [ ] Role-specific dashboard: a rep sees personal numbers, a marketing manager sees campaign charts first, admins and managers see everything
- [ ] Frontend: `StatCard` grid plus 6 Recharts charts with loading skeletons and empty states. Refetch on window focus and when a relevant socket event arrives, so the dashboard updates when the data changes.
- [ ] Never hardcode numbers. The seed data should make the charts meaningful.

**Done when:** converting a lead changes the KPI and the chart after a refresh or socket event.

---

## Phase 8: Testing, Hardening, Deployment (Milestone 7) · Week 9

### Testing (brief §14)
- [ ] **API (Jest + Supertest + mongodb-memory-server):** auth (valid/invalid register and login), 401/403 matrix per role, company CRUD and filters, lead status rules, activity dedupe, scoring cases, campaign audience matching, task overdue job, notification creation
- [ ] **Postman collection** organised by module, with tests (`pm.expect(status)`) and an environment file; export it to `postman/`
- [ ] **Frontend (Vitest + RTL):** ProtectedRoute and RoleGuard, form validation, DataTable pagination; manually check failed-API behaviour (stop the backend and confirm toasts and error states)
- [ ] Manual E2E script that follows the "Expected final outcome" (brief §17) step by step. This doubles as the demo-video script.

### Hardening checklist
- [ ] Every write route has Joi validation, and unknown fields are stripped
- [ ] Every `:id` route goes through `validateObjectId`, and missing records return 404
- [ ] No `passwordHash` or tokens in responses; CORS limited to the frontend and demo-site origins
- [ ] Secrets only in `.env`; `.env.example` committed; run `git log -p | grep -i mongodb+srv` to check nothing leaked
- [ ] `React.memo` / `useMemo` on large tables; debounced search; no request loops in `useEffect`

### Deployment
- [ ] Atlas cluster, a database user, and network access configured
- [ ] Backend on Render: env vars, health check `GET /api/health`, WebSocket enabled
- [ ] Frontend and demo-site on Vercel/Netlify with `VITE_API_URL` set; SPA fallback rewrite
- [ ] Run the seed against production; create demo logins for every role and list them in the README

### Deliverables (brief §15)
- [ ] README: overview, screenshots, architecture diagram link, setup steps, env vars, demo credentials, deployed URLs
- [ ] `docs/API.md`, the ERD, the Postman collection, `.env.example`
- [ ] Presentation slides plus a 5–8 min demo video that follows the E2E script

---

## Phase 9 (Optional): AI Extensions · after core is done

Do these in order of value-to-effort. All of them go through `aiService` on the **backend**, and the API key stays server-side.

| # | Feature | Approach |
|---|---------|----------|
| 1 | **Natural-language search** | Send the LLM the query and a JSON schema of the allowed filters (`industry, city, size, intentLevel, status, sort`) and get JSON back. Validate it with Joi, then pass it to the existing company query builder. The LLM never writes raw Mongo queries. |
| 2 | **AI account summary** | Aggregate the last 30 days of activities, the score breakdown and lead status into a compact fact sheet. Ask the LLM for a 3-sentence summary. Cache it on the company with a timestamp. |
| 3 | **Advanced intent scoring** | Recency decay (`points × 0.5^(ageDays/14)`), frequency bonus, size multiplier, and a past-conversion boost. Keep the basic engine behind a `SCORING_MODE` flag so you can compare the two. |
| 4 | **"Who should I call today?" assistant** | Rank the rep's companies by score delta over 7 days, overdue tasks and stale leads, then have the LLM explain the top 5. |
| 5 | **Campaign content generator** | A prompt that uses the campaign audience and product info, with output in a draft field the user can edit. |

---

## Timeline Summary

| Week | Phase | Milestone(s) | Demo-able outcome |
|-----:|-------|--------------|-------------------|
| 1 | Planning & design | M1 | ERD, wireframes, API skeleton |
| 2 | Backend foundation + auth | M3, M4 | Auth + RBAC working in Postman |
| 3 | Frontend shell + auth UI | M2, M4 | Role-aware app shell, user admin |
| 4–5 | Companies, contacts, leads | M5 | Full CRUD with search, filter, sort and pagination |
| 5–6 | Tracking + intent scoring | M5 | Demo site → live score + timeline |
| 7 | Campaigns, tasks, notifications | M5, M6 | Real-time high-intent alert |
| 8 | Analytics dashboard | M6 | Role-scoped live charts |
| 9 | Testing + deploy | M7 | Deployed app, Postman, video |
| + | AI extensions | Optional | NL search, AI summaries |

## Top Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Role scoping leaks data (for example, a rep calls `/api/leads` and sees every lead) | A single `scopeQuery(user)` used by every service read, plus a 403/visibility test per role |
| Score inflation from refreshes or retried requests | Unique `eventId` plus per-session dedupe, both covered by unit tests |
| Socket.IO breaks after deployment | Deploy the API on Render or Railway, not serverless. Set CORS for the socket origin. Test WSS early in Week 7. |
| Empty-looking dashboard during the demo | A rich seed script, plus a "simulate traffic" script that replays demo-site events for 10 companies |
| Scope creep from the AI features | Start them only after Phase 8 is complete |
