# MarketPulse: Interview Question Bank (Basic to Advanced)

Based on [ARCHITECTURE.md](ARCHITECTURE.md), this question bank prepares you for technical interviews covering **MarketPulse**—from high-level system context to deep-dive backend, database, real-time, and scaling questions.

---

## Level 1: Basic (System Context, Stack & Core Concepts)

### 1. What is MarketPulse and what problem does it solve?
**Answer:**
MarketPulse (*"Build. Analyze. Prioritize. Convert."*) is a B2B account-based sales and buyer-intent platform. It tracks prospect activity on a website, computes an **intent score (0–100)** per company, and combines that with a role-scoped CRM (Companies, Contacts, Leads, Campaigns, Tasks, and real-time Notifications) so sales teams know which accounts to prioritize.

### 2. What are the three main runtime components in the MarketPulse architecture?
**Answer:**
1. **`frontend/`**: A React + Vite + Tailwind CSS Single Page Application (SPA) for internal users, using React Router, Axios, Recharts, and Socket.IO client.
2. **`demo-site/`**: A 5-page prospect-facing website ("JewelERP") embedded with `tracker.js` to simulate real visitor behavior and send tracking events.
3. **`backend/`**: A Node.js + Express REST API + Socket.IO WebSocket server + `node-cron` scheduler backed by MongoDB Atlas.

### 3. Who are the four internal user roles, and what is the difference between a `sales_rep` and a `sales_manager`?
**Answer:**
The four roles are `admin`, `sales_manager`, `sales_rep`, and `marketing_manager`.
- **`sales_rep`** has a personal, scoped view: they only see/edit companies they own (`ownerId = me`), leads assigned to them (`assignedTo = me`), contacts for their companies, and their own tasks.
- **`sales_manager`** can view all companies, view and assign leads across their team, manage team tasks, and view team + sales analytics charts.

### 4. What are the three `intentLevel` tiers and their score thresholds?
**Answer:**
- **Low:** `< 40`
- **Medium:** `40 – 69`
- **High:** `>= 70` (capped at `100` maximum)

### 5. What does `tracker.js` collect and where does it send the data?
**Answer:**
`tracker.js` tracks `visitorId` (stored in `localStorage`), `sessionId` (stored in `sessionStorage`), a client-generated `eventId` (UUID), `type` (e.g., `pricing_view`), `page`, `utm_campaign`, and `occurredAt`. It sends this payload to the public endpoint `POST /api/track` authenticated by a `siteKey`.

### 6. Why does `POST /api/track` not require a JWT?
**Answer:**
Because `POST /api/track` is called by anonymous or external prospect visitors browsing the public demo website (`demo-site/`), who do not have MarketPulse user accounts. Instead of a JWT, it is secured with a `siteKey`, strict schema validation (Joi/Zod), and a dedicated rate limiter.

---

## Level 2: Intermediate (Data Modeling, Auth, Services & Flows)

### 7. Walk through the layered architecture inside `backend/`.
**Answer:**
Requests flow through:
`Middleware` (`helmet`, `cors`, `rateLimit`, `authenticate`, `authorize`, `validate`, `validateObjectId`, `errorHandler`) → `routes/` → `controllers/` (HTTP parsing/response only) → `services/` (business logic like `intentScoringService`, `analyticsService`) → `models/` (Mongoose schemas) → `MongoDB`.

### 8. How does MarketPulse protect sensitive user fields in Mongoose?
**Answer:**
In the `USER` model, `passwordHash` is defined with `select: false` so it is excluded from queries by default, and the schema's `toJSON` transform strips secrets before sending user objects in API responses.

### 9. Explain the two-layer RBAC enforcement in MarketPulse. Why isn't route middleware alone enough?
**Answer:**
1. **Route-level (`authorize(...roles)`):** Controls *which roles* can hit an endpoint (e.g., only `admin` and `marketing_manager` can create campaigns).
2. **Service-level (`scopeQuery(user)`):** Injects ownership/team filters (`{ownerId}`, `{assignedTo}`, or `{assignedTo: {$in: teamIds}}`) into database queries.

Route middleware alone cannot stop a `sales_rep` from requesting `GET /api/leads` or `GET /api/leads/:id` for another rep's lead, and hiding buttons in React only affects the UI, not direct API calls.

### 10. What is the difference between `visitorId`, `sessionId`, and `eventId` in `tracker.js`?
**Answer:**
- **`visitorId`** (`localStorage`): Persists across browser tabs and restarts to identify the same browser/visitor over time.
- **`sessionId`** (`sessionStorage`): Scoped to a single tab/visit; a new tab or visit generates a new `sessionId`, which allows the backend to detect a `repeat_visit`.
- **`eventId`** (UUID per event): Uniquely identifies a single tracking event so network retries or double-fires can be deduplicated.

### 11. What happens on the backend when a visitor submits the contact form (`contact_submit`)?
**Answer:**
1. The `Activity` is recorded (with `eventId` deduplication).
2. A `Contact` is upserted (by email) for that company.
3. A `Lead` is created with status `New`, `source: "website"`, and `campaignId` attributed from `utm_campaign` (if present).
4. If linked to a campaign, the `CampaignAccount` stage is updated to `engaged`.
5. `intentScoringService.recalculate(companyId)` runs (+30 points for `contact_submit`), and a notification is sent to the company owner (or managers if unowned).

### 12. How are Campaigns linked to Companies and Leads in the data model?
**Answer:**
- `CAMPAIGN` targets many companies through the `CAMPAIGN_ACCOUNT` join collection (`campaignId`, `companyId`, `stage: "targeted" | "engaged" | "converted"`), with a unique compound index on `{campaignId: 1, companyId: 1}` to prevent duplicate targeting.
- `LEAD` has an optional `campaignId` foreign key for attribution when a lead originates from a campaign or `utm_campaign` link.

### 13. What does the `node-cron` scheduler do?
**Answer:**
It runs periodic background jobs in `taskService` / `notificationService` to:
1. Mark tasks as `Overdue` when `dueDate < now` and status is not `Completed`.
2. Send "due soon" notifications for tasks due within 24 hours where `reminderSent === false`, then set `reminderSent = true` to avoid duplicate alerts.

---

## Level 3: Advanced (Scoring Engine, Indexes, Real-Time & Deployment)

### 14. How does `intentScoringService` prevent score inflation and duplicate counting?
**Answer:**
It uses two layers of protection:
1. **Event-level idempotency:** `activities` has a unique index on `eventId`. If a client retries or double-fires, MongoDB throws `E11000` (duplicate key), and `activityService` returns `200 {duplicate: true}` without rescoring.
2. **Session-level deduplication:** `intentScoringService.recalculate(companyId)` aggregates distinct `(sessionId, eventType)` pairs rather than raw event counts. Refreshing `/pricing` 10 times in the same session only awards `+20` points once.

### 15. How is `repeat_visit` detected and scored?
**Answer:**
`repeat_visit` (+10 points) is **server-detected**, not sent by `tracker.js`. When `activityService` receives the first event of a new `sessionId` for a company that already has earlier sessions in `activities`, it inserts a synthetic `repeat_visit` activity for that session.

### 16. Why store `scoreBreakdown` directly on the `COMPANY` document instead of computing it on every read?
**Answer:**
Storing `intentScore`, `intentLevel`, and `scoreBreakdown` (e.g., `[{type: "pricing_view", count: 2, points: 40}]`) on `COMPANY` makes list views, sorting (`{intentScore: -1}`), and Company Details renders fast `O(1)` reads without running an aggregation over all `activities` on every page load. It is updated only when a new non-duplicate activity is recorded (or via admin rescore).

### 17. Explain the MongoDB index strategy for `companies` and `activities`.
**Answer:**
- **`companies`**:
  - `{name: "text"}` for text search.
  - `{industry: 1, country: 1, size: 1, status: 1}` compound index for multi-filter directory queries.
  - `{intentScore: -1}` for sorting companies by highest intent.
  - `{ownerId: 1}` for fast `sales_rep` scoping.
- **`activities`**:
  - `{eventId: 1}` (unique) for idempotency.
  - `{companyId: 1, occurredAt: -1}` for paginated, newest-first company activity timelines.
  - `{companyId: 1, sessionId: 1, type: 1}` for fast `(sessionId, eventType)` grouping in intent scoring.

### 18. How does Socket.IO authentication and targeted delivery work?
**Answer:**
During the WebSocket handshake, `io.use()` verifies the client's JWT. Upon connection, the server joins the socket to a private room named `user:<userId>`. When `notificationService.notify(userIds, payload)` is called, it persists the `Notification` in MongoDB and emits only to `user:<id>` rooms—ensuring users only receive their own notifications.

### 19. Why does `ARCHITECTURE.md` specify hosting the backend on Render/Railway rather than Vercel serverless functions?
**Answer:**
Socket.IO requires persistent, stateful WebSocket connections and a long-running Node process (also needed for `node-cron` background jobs). Serverless platforms like Vercel spin up ephemeral, stateless functions with short execution timeouts, which break WebSocket state and cron schedulers.

### 20. How does `analyticsService` enforce role scoping in MongoDB aggregation pipelines?
**Answer:**
Every aggregation pipeline applies `scopeQuery(user)` in the **very first `$match` stage** before any `$group`, `$sort`, or `$sum` stages. This both enforces data security and reduces the number of documents entering the pipeline, allowing MongoDB to use indexes like `{assignedTo: 1, status: 1}`.

---

## Level 4: Scenario & System Design Questions

### 21. Scenario: A prospect opens `/home` (+5), `/product` (+10), `/pricing` (+20), downloads the brochure (+15), refreshes `/pricing` 5 times, and submits the contact form (+30). What is their `intentScore` and `intentLevel`?
**Answer:**
- `home_view` (5) + `product_view` (10) + `pricing_view` (20, counted once per session despite 5 refreshes) + `brochure_download` (15) + `contact_submit` (30) = **80**.
- Since `80 >= 70`, `intentLevel` is **High**, which triggers a real-time notification to the company owner and managers.

### 22. Scenario: Product decides to change `pricing_view` from +20 to +25 points. How do you update existing companies without breaking historical data?
**Answer:**
Because raw events are preserved in the `activities` collection and scoring is deterministic, you update the `SCORE_RULES` constant and run an admin rescore job (`POST /api/companies/:id/rescore` or a batch `rescoreAll` script) that re-runs `intentScoringService.recalculate(companyId)` across all companies.

### 23. Scenario: You need to scale the backend to 3 Node instances behind a load balancer. What breaks in the current architecture and how do you fix it?
**Answer:**
Two things break:
1. **Socket.IO rooms:** A user connected to Instance A won't receive events emitted by Instance B. **Fix:** Add `@socket.io/redis-adapter` backed by Redis Pub/Sub so rooms sync across all instances, and enable sticky sessions if using long-polling fallback.
2. **`node-cron` jobs:** All 3 instances would run the 15-minute task reminder cron simultaneously, risking duplicate work/emails. **Fix:** Move cron jobs to a dedicated single worker process, use distributed locking (e.g., Redis/Mongo lock), or use a queue like BullMQ.

### 24. Scenario: `POST /api/track` experiences a massive traffic spike. How would you prevent it from overwhelming MongoDB or slowing down the CRM API?
**Answer:**
1. Keep the dedicated rate limiter on `/api/track` to drop abusive bursts.
2. Decouple ingestion from scoring: have `POST /api/track` push validated events onto a message queue (e.g., SQS, RabbitMQ, or Redis Streams/BullMQ) and return `202 Accepted` immediately, while background workers handle `Activity` inserts, `repeat_visit` checks, and `intentScoringService.recalculate()` asynchronously (debouncing rescores per `companyId` if needed).
3. Ensure `activities` indexes remain lean so write throughput stays high.
