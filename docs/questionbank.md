# MarketPulse & Full-Stack Engineering: Interview Question Bank (500 Questions)

Based on [ARCHITECTURE.md](ARCHITECTURE.md), this question bank covers **500 interview questions** across all formats—conceptual, scenario-based, debugging, MongoDB/code, security, MCQ, True/False, system design, and behavioral defense—ordered from basic to advanced, covering both **Part I (MarketPulse Architecture)** and **Part II (Broader MERN, Web Engineering & System Design)**.

---

## Section 1: System Context, Architecture & Tech Stack (Q1–Q35)

### Basic
1. **What is MarketPulse and what is its tagline?**
   *Answer:* MarketPulse (*"Build. Analyze. Prioritize. Convert."*) is a B2B account-based sales intelligence and CRM platform that tracks prospect website activity, scores company buying intent, and surfaces real-time alerts to sales and marketing teams.
2. **Name the three main runtime components of MarketPulse.**
   *Answer:* `frontend/` (React SPA), `demo-site/` (JewelERP prospect website + `tracker.js`), and `backend/` (Node + Express API + Socket.IO + `node-cron`), backed by MongoDB Atlas.
3. **Which database does MarketPulse use and why?**
   *Answer:* MongoDB (MongoDB Atlas M0 for deployment), which fits flexible nested documents like `scoreBreakdown`, `notes`, `statusHistory`, and `audience` filters while supporting rich aggregation pipelines.
4. **What optional external service is shown in the System Context diagram?**
   *Answer:* An LLM API (`aiService`), optionally used for summaries and natural-language (NL) search.
5. **What protocols are used between the React SPA and the Express backend?**
   *Answer:* HTTPS (REST `/api/*`) and WebSocket (`WSS` via Socket.IO).
6. **How does the demo website communicate with the backend?**
   *Answer:* Via `POST /api/track`, a public endpoint authenticated with a `siteKey`.
7. **Who are the four internal user types in MarketPulse?**
   *Answer:* Admin, Sales Manager, Sales Rep, and Marketing Manager.
8. **What is the monorepo folder structure of MarketPulse?**
   *Answer:* `backend/`, `frontend/`, `demo-site/`, `docs/`, and `postman/`.
9. **Why is `demo-site/` included in the same repository?**
   *Answer:* To simulate a live B2B prospect website ("JewelERP") with `tracker.js` so end-to-end tracking, intent scoring, lead capture, and real-time notifications can be demoed and tested without an external site.
10. **What charting library is used in the frontend?**
    *Answer:* Recharts.

### Intermediate
11. **Why does the architecture separate `controllers/` from `services/`?**
    *Answer:* Controllers handle only HTTP concerns (parsing `req`, calling a service, sending `res`), while `services/` encapsulate business logic (scoring, scoping, analytics, notifications), making services reusable by cron jobs, sockets, and unit tests.
12. **How does `node-cron` interact with the service layer?**
    *Answer:* The scheduler calls `taskService` (to mark overdue tasks) and `notificationService` (to send due-soon reminders) directly, bypassing HTTP controllers.
13. **Why does MarketPulse use a monorepo instead of separate repositories?**
    *Answer:* A monorepo keeps the frontend, backend, demo site, Postman collection, and architecture docs synchronized in one place for a small team or solo developer.
14. **What is the role of `postman/` in the architecture?**
    *Answer:* It stores `MarketPulse.postman_collection.json` and environment files for testing auth, RBAC, tracking deduplication, and API contracts.
15. **What is the difference between internal users and prospects/visitors in the System Context?**
    *Answer:* Internal users authenticate via JWT to use the React SPA; prospects/visitors are unauthenticated external users browsing `demo-site/` whose actions are sent via `tracker.js` using a `siteKey`.
16. **Which backend services are involved when a prospect submits the contact form?**
    *Answer:* `activityService`, `intentScoringService`, `contact`/`leadService`, `campaignService` (for `CampaignAccount` engagement), and `notificationService`.
17. **Why does `ARCHITECTURE.md` separate `app.js` and `server.js`?**
    *Answer:* `app.js` configures Express without calling `.listen()`, making it easy to import in Supertest integration tests, while `server.js` attaches the HTTP server, Socket.IO, and starts listening.
18. **What validation libraries are specified for the frontend and backend?**
    *Answer:* `react-hook-form` + `zod` on the frontend; `Joi` (or `zod`) on the backend.
19. **What is the purpose of `docs/ARCHITECTURE.md` vs `docs/IMPLEMENTATION_PLAN.md`?**
    *Answer:* `ARCHITECTURE.md` defines the system design, flows, data model, indexes, RBAC matrix, and deployment; `IMPLEMENTATION_PLAN.md` breaks execution into phased, demoable milestones.
20. **How does the frontend receive real-time updates without polling?**
    *Answer:* Through a persistent WebSocket connection managed by `SocketContext` connected to the backend's Socket.IO server.

### Advanced
21. **Why is a monolithic Express + Socket.IO server chosen over microservices for MarketPulse?**
    *Answer:* MarketPulse has tightly coupled domain workflows (activity → scoring → lead creation → notification) and a small team. A modular monolith (`services/` separation) avoids distributed transaction complexity, network hops, and deployment overhead while remaining easy to split later.
22. **If you had to extract one component into an independent service first, which would it be and why?**
    *Answer:* `POST /api/track` + `intentScoringService` (ingestion & scoring worker), because public tracking traffic can spike independently of internal CRM users and benefits from asynchronous queue-based processing.
23. **How does the architecture prevent tight coupling between `intentScoringService` and `notificationService`?**
    *Answer:* `intentScoringService.recalculate()` returns `{previousLevel, newLevel}` (or triggers `notificationService` only on level transition to `High`), keeping scoring calculations deterministic and testable without needing a live Socket.IO server.
24. **What happens if the optional LLM API (`aiService`) is down or unconfigured?**
    *Answer:* Because `aiService` is optional and isolated behind its own service module, core CRM, tracking, scoring, campaigns, and notifications continue operating normally without degradation.
25. **Why does `ARCHITECTURE.md` explicitly note "Hiding buttons in the UI is not enough"?**
    *Answer:* Frontend guards (`ProtectedRoute`, `RoleGuard`) only improve UX; a malicious or curious user can still call API endpoints directly via `curl` or Postman, so every authorization and data-scoping rule must be enforced on the backend.
26. **How does the architecture support idempotency across network boundaries?**
    *Answer:* `tracker.js` generates a client-side UUID `eventId` per event, and MongoDB enforces a unique index on `activities.eventId` so retries do not duplicate records or inflate scores.
27. **Why is `Socket.IO` hosted on Render/Railway instead of Vercel Serverless Functions?**
    *Answer:* Serverless functions are stateless and short-lived, which breaks persistent WebSocket connections and in-process `node-cron` schedulers; Render/Railway provides a long-running Node process.
28. **What are the trade-offs of using `MongoDB Atlas M0` (free tier) in production?**
    *Answer:* M0 has shared CPU/RAM, limited storage (512 MB), connection limits, and no dedicated IOPS—fine for demos/MVPs, but heavy aggregation pipelines or high-volume `/api/track` writes would require upgrading tiers or offloading analytics.
29. **How does the architecture balance read performance vs write cost for company intent scores?**
    *Answer:* It uses a CQRS-lite / materialized summary pattern: `activities` is append-only for writes, while `intentScore`, `intentLevel`, and `scoreBreakdown` are precomputed and stored on `COMPANY` for fast `O(1)` reads and sorting.
30. **What single point of failure exists in the current Deployment View?**
    *Answer:* The single long-running Node process on Render/Railway handles REST API, Socket.IO, and `node-cron`; if it crashes or restarts, active WebSockets drop briefly and cron jobs pause until restart.
31. **How does `demo-site/` bridge anonymous browsing to a seeded CRM company?**
    *Answer:* Via an identity simulation bar ("Who are you?") or `?company=<slug>` URL parameter that maps the visitor to a seeded company and stores `companyId` in `localStorage`.
32. **Why does `ARCHITECTURE.md` use `navigator.sendBeacon` with a `fetch(..., {keepalive: true})` fallback?**
    *Answer:* Tracking events often fire right as a user navigates away or closes a tab; `sendBeacon` and `keepalive` ensure the browser finishes sending the request asynchronously without blocking page unload.
33. **What security headers and protections are applied at the Express middleware layer?**
    *Answer:* `helmet` (HTTP security headers), `cors` (origin control), `express-rate-limit` (brute-force and tracking flood protection), `validate` (Joi/Zod input validation), and `validateObjectId` (preventing malformed ID CastErrors).
34. **How does the architecture ensure `analyticsService` remains fast as data grows?**
    *Answer:* By placing `scopeQuery(user)` in the first `$match` stage of every aggregation pipeline and backing common filters/sorts with compound indexes (e.g., `{assignedTo: 1, status: 1}`, `{createdAt: -1}`).
35. **What makes MarketPulse's architecture "event-driven" internally even without Kafka/RabbitMQ?**
    *Answer:* Domain events like `contact_submit`, `intentLevel` crossing into `High`, lead assignment, and task due-soon checks trigger downstream side effects (lead creation, `CampaignAccount` stage updates, and Socket.IO notifications).

---

## Section 2: Frontend Architecture (`frontend/`) (Q36–Q70)

### Basic
36. **What build tool and CSS framework does `frontend/` use?**
    *Answer:* Vite and Tailwind CSS.
37. **Name the three React Contexts shown in the frontend component view.**
    *Answer:* `AuthContext`, `SocketContext`, and `ToastContext` (Toasts).
38. **What is the difference between `ProtectedRoute` and `RoleGuard`?**
    *Answer:* `ProtectedRoute` checks whether a user is authenticated (logged in); `RoleGuard` checks whether the authenticated user has one of the allowed roles for that route.
39. **List the main pages in `frontend/`.**
    *Answer:* Dashboard, Companies, CompanyDetail, Contacts, Leads, Campaigns, CampaignDetail, Tasks, Notifications, Users, and Profile (plus Login/Register).
40. **What reusable UI components are part of the frontend design?**
    *Answer:* `DataTable`, `Pagination`, `SearchInput` (debounced), `FilterBar`, `Modal`, `FormField`, `StatCard`, `Charts` (Recharts), and `Badge`.
41. **Why is `SearchInput` debounced (e.g., 400 ms)?**
    *Answer:* To avoid firing an API request on every keystroke, reducing server load and preventing race conditions from out-of-order responses.
42. **What is the role of `api/` in `frontend/src/`?**
    *Answer:* It configures a centralized Axios instance (base URL from `VITE_API_URL`, auth token attachment, 401 handling) and exposes resource-specific API modules.
43. **How does the frontend display intent levels visually?**
    *Answer:* Using color-coded `Badge` components for `Low`, `Medium`, and `High` intent, plus a score gauge and breakdown chart on `CompanyDetail`.
44. **What two views are supported on the Leads page?**
    *Answer:* A filterable **table view** and a **Kanban board** grouped by lead status.
45. **How does the topbar notify users of new events?**
    *Answer:* Via a notification bell showing an unread count badge, a dropdown of recent notifications, and live toast popups on Socket.IO arrival.

### Intermediate
46. **How does `AuthContext` restore user state on a full page refresh?**
    *Answer:* On boot, `AuthContext` sets a `loading` state and calls `GET /api/auth/me` (using the stored token or refresh cookie) to rehydrate the current user before rendering protected routes.
47. **What should the Axios 401 response interceptor do?**
    *Answer:* Attempt a token refresh (if using refresh tokens) or clear auth state/log the user out and redirect to Login, normalizing error messages for UI components.
48. **Why is storing a short-lived JWT (15 min) in memory + refresh token in an `httpOnly` cookie more secure than storing a 1-day JWT in `localStorage`?**
    *Answer:* `localStorage` is readable by any JavaScript on the page (vulnerable to XSS), whereas an `httpOnly` cookie cannot be accessed via `document.cookie` in JS.
49. **How does `usePaginatedQuery` (or similar custom hook) simplify list pages like Companies and Leads?**
    *Answer:* It encapsulates `page`, `limit`, `sort`, `filters`, `loading`, `error`, and total count state so every list page doesn't duplicate pagination and fetch logic.
50. **How does the sidebar navigation adapt to different roles?**
    *Answer:* Navigation items are filtered by `user.role`—for example, `Users` is only shown to `admin`, and `Campaigns` is hidden from `sales_rep`.
51. **What happens if a `sales_rep` manually types `/users` or `/campaigns` into the browser address bar?**
    *Answer:* `RoleGuard` detects that `sales_rep` is not authorized for that route and redirects them (e.g., to Dashboard or an unauthorized page).
52. **Why should `DataTable` use server-side sorting and pagination for Companies instead of sorting in the browser?**
    *Answer:* Because the backend only returns one page (`limit`, capped at 100) at a time; sorting in the browser would only sort the current page rather than the entire dataset.
53. **How does `SocketContext` avoid connecting before the user logs in?**
    *Answer:* It depends on `AuthContext`: it opens the Socket.IO connection with the user's JWT only when `user` is authenticated, and disconnects cleanly on logout.
54. **What tabs are on the `CompanyDetail` page?**
    *Answer:* Overview, Score breakdown, Activity timeline, Contacts, Leads, and Tasks.
55. **How does the Campaign Builder UI preview its target audience before saving?**
    *Answer:* It calls `POST /api/campaigns/preview-audience` with `{industry, location, minIntent, sizes[]}` and renders the paginated matching companies live.

### Advanced
56. **Suppose a user types `"Jewel"` in `SearchInput`, then immediately clears it, and the `"Jewel"` response arrives *after* the empty-search response. How do you prevent stale UI?**
    *Answer:* Use an `AbortController` passed to Axios (canceling the previous in-flight request when the query changes) or ignore responses whose request ID doesn't match the latest request.
57. **How should `SocketContext` update the UI when a `high_intent` notification arrives while the user is already viewing the Companies list?**
    *Answer:* In addition to incrementing the unread bell count and showing a toast, it can invalidate/refetch the companies query (or update the matching company row in state) so the new score appears without a manual refresh.
58. **Why should `react-hook-form` + `zod` be paired with backend Joi/Zod validation instead of replacing it?**
    *Answer:* Client-side validation gives instant UX feedback, but anyone can bypass the browser and hit the API directly; backend validation is the security and data-integrity boundary.
59. **What memory leak risk exists in `SocketContext` if event listeners are registered inside `useEffect`?**
    *Answer:* If `socket.on("notification", handler)` isn't cleaned up with `socket.off("notification", handler)` in the `useEffect` return function, re-renders or re-logins will attach duplicate listeners and fire duplicate toasts.
60. **How would you handle optimistic UI updates on the Leads Kanban board vs pessimistic updates?**
    *Answer:* Optimistically move the lead card immediately on status change for snappy UX, then call `PUT /api/leads/:id`; if the API returns 403/400/500, roll back the card to its previous column and show an error toast.
61. **Why must `VITE_API_URL` be prefixed with `VITE_` in the frontend?**
    *Answer:* Vite only exposes environment variables starting with `VITE_` to client-side bundle code (`import.meta.env.VITE_API_URL`) to prevent accidentally leaking server secrets.
62. **How do you prevent a flash of the Login page on refresh when `AuthContext` is still checking `/api/auth/me`?**
    *Answer:* `ProtectedRoute` checks `isLoading` from `AuthContext` and renders a full-page `Spinner`/`Skeleton` until `/auth/me` resolves, rather than redirecting immediately while `user` is `null`.
63. **In `Recharts`, what happens if the API returns 0 leads for certain months in the "12-month lead generation" chart?**
    *Answer:* MongoDB `$group` omits months with 0 documents; either the backend or frontend should backfill missing `YYYY-MM` months with `0` so the chart's X-axis has no gaps.
64. **How can `RoleGuard` be designed cleanly to avoid prop-drilling or repetition?**
    *Answer:* Wrap route groups in `<RoleGuard allowedRoles={['admin', 'sales_manager']} />` using React Router's `<Outlet />` so nested routes inherit the guard automatically.
65. **What happens if `frontend/` on Vercel tries to call `backend/` on Render without proper CORS configuration?**
    *Answer:* The browser blocks the cross-origin response with a CORS error. The backend's `cors` middleware must explicitly allow the Vercel origin (and `credentials: true` if using httpOnly cookies).

### MCQ & Quick-Fire (Frontend)
66. **Which hook/utility in `frontend/` prevents excessive API calls while typing in a search box?**
    *A)* `useMemo`  *B)* `useDebounce`  *C)* `useRef`  *D)* `useLayoutEffect`
    *Answer:* **B** (`useDebounce`).
67. **Where is the Axios JWT attachment typically implemented?**
    *A)* React Router loader  *B)* Axios request interceptor  *C)* Tailwind config  *D)* `vite.config.js`
    *Answer:* **B** (Axios request interceptor).
68. **Which component checks if a user is logged in at all before rendering a page?**
    *A)* `RoleGuard`  *B)* `ProtectedRoute`  *C)* `DataTable`  *D)* `ToastContext`
    *Answer:* **B** (`ProtectedRoute`).
69. **Which storage is used on the frontend if the simpler auth option (1-day JWT) is chosen?**
    *A)* `IndexedDB`  *B)* `localStorage`  *C)* `CacheStorage`  *D)* `URLSearchParams`
    *Answer:* **B** (`localStorage`).
70. **True or False: `RoleGuard` on the frontend is sufficient to stop a Sales Rep from viewing Admin data.**
    *Answer:* **False.** Frontend guards are for UX only; backend `authorize` middleware and `scopeQuery` are required for real security.

---

## Section 3: Demo Site & Activity Tracking (`demo-site/`, `tracker.js`, `/api/track`) (Q71–Q105)

### Basic
71. **What is the fictional product showcased on `demo-site/`?**
    *Answer:* "JewelERP" (an ERP vendor for jewellery/retail businesses).
72. **List the 5 pages on `demo-site/` and its downloadable asset.**
    *Answer:* Home, Product, Pricing, About, Contact, plus a downloadable `brochure.pdf`.
73. **What are the 5 client-side event types sent by `tracker.js`?**
    *Answer:* `home_view`, `product_view`, `pricing_view`, `brochure_download`, and `contact_submit`.
74. **Which event type is NOT sent by `tracker.js`?**
    *Answer:* `repeat_visit`—it is detected and inserted by the backend server.
75. **How does `demo-site/` know which seeded company a visitor belongs to?**
    *Answer:* Through a "Who are you?" identity simulation bar or a `?company=<slug>` query parameter that stores `companyId` in `localStorage`.
76. **Where is `visitorId` stored in the browser?**
    *Answer:* `localStorage` (persists across tabs and browser restarts).
77. **Where is `sessionId` stored in the browser?**
    *Answer:* `sessionStorage` (unique per tab/session).
78. **What unique identifier is generated per tracking call?**
    *Answer:* `eventId` (a UUID).
79. **Which endpoint receives events from `tracker.js`?**
    *Answer:* `POST /api/track`.
80. **How are marketing campaigns attributed from `demo-site/` links?**
    *Answer:* Using the `?utm_campaign=<id>` URL query parameter, which `tracker.js` reads and includes in the event payload.

### Intermediate
81. **Why is `sessionId` stored in `sessionStorage` instead of `localStorage`?**
    *Answer:* `sessionStorage` automatically creates a new isolated session when the user opens a new tab or closes and reopens the browser, which cleanly models distinct visits for per-session scoring and `repeat_visit` detection.
82. **Why does `tracker.js` use `navigator.sendBeacon` first and `fetch(..., {keepalive: true})` as a fallback?**
    *Answer:* `sendBeacon` is designed for analytics beacons during page unload/navigation without delaying the user, and `fetch` with `keepalive: true` provides the same unload-survival guarantee in environments or payloads where `sendBeacon` isn't used.
83. **What fields are inside the JSON payload sent by `tracker.js`?**
    *Answer:* `{eventId, siteKey, visitorId, sessionId, companyId, type, page, utm_campaign, occurredAt}`.
84. **How does `POST /api/track` validate incoming requests without a user JWT?**
    *Answer:* It checks `siteKey` against the server's environment variable, applies a dedicated rate limiter, and validates the payload shape against a strict Joi/Zod schema.
85. **What is the difference between `POST /api/track` and `POST /api/activities`?**
    *Answer:* `POST /api/track` is public (uses `siteKey`) for automated website tracking; `POST /api/activities` is JWT-authenticated for internal staff to manually log activities (e.g., calls, meetings).
86. **Why does `tracker.js` include `occurredAt` from the client, and should the backend trust it blindly?**
    *Answer:* `occurredAt` records when the user actually performed the action (helpful if beacons are slightly delayed). However, the backend should validate it as a reasonable date (e.g., not far in the future) or fall back to server time to prevent tampering.
87. **What happens if a visitor clicks the brochure download link 3 times in the same session?**
    *Answer:* `tracker.js` sends 3 `brochure_download` events with 3 different `eventId`s, all sharing the same `sessionId`. The backend stores them, but `intentScoringService` counts `brochure_download` only **once per session** (+15 pts).
88. **If a visitor submits the Contact form on `demo-site/` with an email that already exists in `contacts`, what happens?**
    *Answer:* `activityService` **upserts** the `Contact` by email (updating/reusing the existing contact rather than creating a duplicate) and creates a new `Lead` (`source: "website"`).
89. **How does `utm_campaign` flow from a demo-site click to campaign analytics?**
    *Answer:* `demo-site/?utm_campaign=<id>` → `tracker.js` attaches `utm_campaign` → `Activity` stores `campaignId` → on `contact_submit`, `Lead` gets `campaignId` and `CampaignAccount` is marked `engaged` → `GET /api/campaigns/:id/analytics` counts enquiries and converted leads.
90. **What happens if `POST /api/track` receives an unknown or invalid `siteKey`?**
    *Answer:* The backend rejects the request (e.g., `401 Unauthorized` or `403 Forbidden`) before touching the database.

### Advanced
91. **What limitation does `navigator.sendBeacon` have regarding custom HTTP headers?**
    *Answer:* `sendBeacon` does not allow setting custom headers like `Authorization: Bearer ...`—which is another reason `siteKey` is sent in the JSON body (and why `POST /api/track` uses `siteKey` rather than a Bearer token).
92. **If `sendBeacon` sends data with `Content-Type: text/plain` (to avoid CORS preflight), how must Express handle it?**
    *Answer:* If sent as `Blob` with `application/json`, a CORS preflight `OPTIONS` request occurs; if sent as `text/plain`, Express needs a text/raw parser or `express.json({ type: ['application/json', 'text/plain'] })` so `req.body` is parsed properly.
93. **How would you resolve `companyId` in a real-world production version of MarketPulse where visitors don't have a "Who are you?" bar?**
    *Answer:* Through reverse-IP enrichment (Clearbit/6sense/IPinfo), email domain matching upon form submission, CRM tracking links with signed tokens (`?cid=...`), or first-party cookies set after login/webinar registration.
94. **What happens if `localStorage` is cleared by the user between visits?**
    *Answer:* A new `visitorId` is generated; if the company is re-identified (via `?company=<slug>` or email match), the new `sessionId` still maps to the same `companyId` and triggers `repeat_visit` based on `companyId` having prior sessions.
95. **Why is a separate rate limiter recommended for `POST /api/track` vs `POST /api/auth/login`?**
    *Answer:* Login needs a very strict limiter (e.g., 5 tries / 15 min / IP) to stop credential stuffing, whereas `/api/track` receives legitimate bursts of page-view events from active visitors and needs a higher threshold.
96. **Could a malicious user spoof `POST /api/track` since `siteKey` is visible in client-side `tracker.js`?**
    *Answer:* Yes, a `siteKey` in client JS is a public identifier (like a Google Analytics ID), not a true secret. To mitigate abuse, you pair it with CORS origin allowlists, strict Joi schema validation, rate limiting, and per-session scoring caps.
97. **What happens if `companyId` in a `POST /api/track` payload does not exist in MongoDB?**
    *Answer:* `activityService` should verify the `companyId` exists (and is not archived) before inserting the `Activity` and triggering `recalculate()`, returning 404/400 if invalid.
98. **Suppose a visitor opens two tabs at the exact same time. How does `sessionStorage` behave?**
    *Answer:* Each tab gets its own `sessionStorage` and therefore a distinct `sessionId`. If the visitor had no prior sessions, the first event creates session 1, and the second tab's first event will detect an earlier session and trigger `repeat_visit`.
99. **How would you handle offline or flaky mobile connections in `tracker.js`?**
    *Answer:* Queue failed events in `localStorage` with their original `eventId` and `occurredAt`, then flush them on `window.online` or next page load—relying on `eventId` uniqueness on the backend to safely handle retries.
100. **Why does `tracker.js` generate `eventId` on the client instead of letting MongoDB generate `_id`?**
     *Answer:* If the client retries a timed-out request, the server wouldn't know it's the same event if it only relied on server-generated `_id`. A client-generated UUID `eventId` enables true end-to-end idempotency.

### MCQ & True/False (Tracking)
101. **Which browser storage gives a new `sessionId` per tab or visit?**
     *A)* `localStorage`  *B)* `sessionStorage`  *C)* `document.cookie`  *D)* `window.name`
     *Answer:* **B** (`sessionStorage`).
102. **What HTTP status code does `POST /api/track` return when a duplicate `eventId` is received?**
     *A)* `201 Created`  *B)* `200 OK` with `{duplicate: true}`  *C)* `409 Conflict`  *D)* `500 Internal Server Error`
     *Answer:* **B** (`200 {duplicate: true}`).
103. **True or False: `POST /api/track` triggers `intentScoringService.recalculate()` even when `E11000` is thrown for a duplicate `eventId`.**
     *Answer:* **False.** Duplicate events return `{duplicate: true}` and skip rescoring.
104. **True or False: `utm_campaign` is only used for `home_view` events.**
     *Answer:* **False.** It can be carried on any tracked event and is especially important on `contact_submit` to attribute the created `Lead` and mark `CampaignAccount` as `engaged`.
105. **Which event type awards +15 points?**
     *A)* `home_view`  *B)* `product_view`  *C)* `brochure_download`  *D)* `pricing_view`
     *Answer:* **C** (`brochure_download`).

---

## Section 4: Intent Scoring Engine (`intentScoringService`) (Q106–Q140)

### Basic
106. **List all 6 event types and their point values in `SCORE_RULES`.**
     *Answer:* `home_view` (+5), `product_view` (+10), `pricing_view` (+20), `brochure_download` (+15), `contact_submit` (+30), `repeat_visit` (+10).
107. **What is the maximum possible `intentScore` for a company?**
     *Answer:* `100` (via `min(rawScore, 100)`).
108. **How is `intentLevel` derived from `intentScore`?**
     *Answer:* `score >= 70 ? "High" : score >= 40 ? "Medium" : "Low"`.
109. **What is stored in `company.scoreBreakdown`?**
     *Answer:* An array of objects showing how each event type contributed to the score, e.g., `[{type: "pricing_view", count: 2, points: 40}]`.
110. **What does `intentScoringService.recalculate(companyId)` return?**
     *Answer:* `{previousLevel, newLevel}` (along with updated score info), so callers can detect when a company crosses into `High` intent.

### Intermediate
111. **Calculate the score: A visitor views Home, Product, and Pricing in Session 1, then returns in Session 2 and views Pricing again and downloads the brochure.**
     *Answer:*
     - Session 1: `home_view` (5) + `product_view` (10) + `pricing_view` (20) = 35.
     - Session 2: `repeat_visit` (10) + `pricing_view` (20) + `brochure_download` (15) = 45.
     - Total = **80** → `intentLevel: "High"`.
112. **What happens if a company's `rawScore` is 135?**
     *Answer:* `intentScore` is capped at **100**, and `intentLevel` is `"High"`.
113. **Why does `intentScoringService` group by `(sessionId, type)` first, and then by `type`?**
     *Answer:* Grouping by `(sessionId, type)` deduplicates repeated identical actions within the same session (anti-inflation), and grouping by `type` counts how many distinct sessions had that event type to multiply by `SCORE_RULES[type]`.
114. **Why is `repeat_visit` awarded once per *new* session after the first, rather than on the very first session?**
     *Answer:* A first visit is baseline engagement; returning in a subsequent session signals sustained interest, so `repeat_visit` only triggers when the company already has earlier sessions.
115. **What is the purpose of `POST /api/companies/:id/rescore` and `scripts/rescoreAll.js`?**
     *Answer:* To recompute `intentScore`, `intentLevel`, and `scoreBreakdown` from raw `activities` after an admin/developer changes `SCORE_RULES` or fixes scoring logic.
116. **When does `intentScoringService` trigger a "High-intent account" notification?**
     *Answer:* Only when `previousLevel !== "High"` and `newLevel === "High"` (i.e., when the company *crosses* the threshold into High), preventing spam on every subsequent event.
117. **Who receives the "High-intent account" notification?**
     *Answer:* The company's owner (`ownerId`) and managers.
118. **Why is `intentScoringService` a prime target for unit testing?**
     *Answer:* It contains pure, deterministic business rules (caps, thresholds, dedupe, repeat visits) that are core to the product and easy to break with subtle aggregation bugs.
119. **What 5 test cases does `IMPLEMENTATION_PLAN.md` highlight for the scoring unit tests?**
     *Answer:* The brief example (`5+10+20+15+30 = 80 → High`), cap at 100, duplicate `eventId`, refresh within the same session, and the `repeat_visit` bonus.
120. **If a company is at score 75 (`High`) and receives a `contact_submit` (+30) in a new session, what happens to its score and notification?**
     *Answer:* `rawScore` becomes 105 → capped at `100` (`High`). Because `previousLevel` was already `High`, it does *not* re-fire the "crossed into High" notification (though `contact_submit` still notifies about the new lead).

### Advanced
121. **Write the MongoDB aggregation pipeline stages used by `intentScoringService.recalculate(companyId)`.**
     *Answer:*
     ```js
     [
       { $match: { companyId: new ObjectId(companyId) } },
       { $group: { _id: { sessionId: "$sessionId", type: "$type" } } },
       { $group: { _id: "$_id.type", count: { $sum: 1 } } }
     ]
     ```
     Then in JS, map each `_id` (event type) using `SCORE_RULES`, compute `points = count * rule`, build `scoreBreakdown`, sum `rawScore`, and cap at `100`.
122. **What edge case occurs if an `Activity` is logged manually by staff (`POST /api/activities`) without a `sessionId`?**
     *Answer:* If `sessionId` is `null`/`undefined` for all manual activities, grouping by `(sessionId, type)` would collapse all manual activities of the same type into 1! Fix: either exclude manual non-web types from web-session scoring or assign each manual activity a unique synthetic `sessionId` (e.g., `manual-<activityId>`).
123. **How could a race condition happen if two different events from the same company arrive at `POST /api/track` simultaneously?**
     *Answer:* Both requests might read `previousLevel = "Medium"`, both compute `newLevel = "High"`, and both fire a "crossed into High" notification. Fix: use an atomic `findOneAndUpdate` with condition `{_id: companyId, intentLevel: {$ne: "High"}}` when checking/updating the transition, or process scoring per company via a serialized queue.
124. **Another race condition: two events for a brand-new `sessionId` arrive simultaneously. Could `repeat_visit` be inserted twice?**
     *Answer:* Yes, if both check "is this the first event of `sessionId`?" before either commits. Fix: use a deterministic `eventId` for the synthetic `repeat_visit` such as `repeat:${companyId}:${sessionId}`, letting the unique `eventId` index guarantee at most one `repeat_visit` per session!
125. **Why doesn't MarketPulse currently decay intent scores over time, and how would you add time-decay?**
     *Answer:* Currently, all historical activities contribute equally (`SCORE_RULES`). To add time-decay, filter `$match` to `{ occurredAt: { $gte: thirtyDaysAgo } }` or apply a weight multiplier based on age (e.g., 100% within 7 days, 50% within 30 days) inside the aggregation pipeline, and run a nightly `rescoreAll` job.
126. **What happens to `scoreBreakdown` if `rawScore` is 120 and gets capped at 100?**
     *Answer:* Individual breakdown items still reflect actual counts/points (e.g., `pricing_view: 3 × 20 = 60`, `contact_submit: 2 × 30 = 60`), while `intentScore` is `min(120, 100) = 100`. The UI can note that the total is capped at 100.
127. **How would you support custom per-tenant `SCORE_RULES` in the future?**
     *Answer:* Store `SCORE_RULES` in a `Settings` or `Organization` collection (with defaults as fallback) and pass the rules map into `intentScoringService.recalculate(companyId, rules)`.
128. **If a company is archived (`isArchived: true`), should `recalculate()` still run on `POST /api/track`?**
     *Answer:* Generally no—archived companies are soft-deleted; `activityService` should either reject or ignore tracking for archived companies.
129. **Why is `recalculate()` full-recomputation from `activities` better than incremental `intentScore += points`?**
     *Answer:* Incremental `+=` drifts out of sync if an activity is deleted, deduplicated, or if scoring rules change. Recomputing from the `activities` source of truth is self-healing and idempotent.
130. **What is the time complexity of `recalculate(companyId)` as a company accumulates thousands of activities?**
     *Answer:* With the `{companyId: 1, sessionId: 1, type: 1}` index, MongoDB can satisfy the `$match` and first `$group` using an index scan, keeping it fast—though at millions of events per company, you'd window by recent days (e.g., last 90 days).

### MCQ & True/False (Scoring)
131. **A visitor refreshes `/pricing` 8 times in one session. How many points are added?**
     *A)* 160  *B)* 100  *C)* 20  *D)* 0
     *Answer:* **C** (`20` — counted once per session).
132. **Which formula correctly represents MarketPulse's `intentScore`?**
     *A)* `sum(all events)`  *B)* `min(sum over distinct (sessionId, eventType), 100)`  *C)* `max(session scores)`  *D)* `avg(event points)`
     *Answer:* **B**.
133. **True or False: `repeat_visit` is +10 points and is counted once per company lifetime.**
     *Answer:* **False.** It is counted for *each new session after the first*.
134. **What `intentLevel` corresponds to a score of `40`?**
     *A)* Low  *B)* Medium  *C)* High  *D)* Critical
     *Answer:* **B** (`Medium`, since `score >= 40` and `< 70`).
135. **True or False: `scoreBreakdown` is computed on the fly by React on the `CompanyDetail` page.**
     *Answer:* **False.** It is computed by `intentScoringService` and stored on the `COMPANY` document.
136. **If `home_view` (+5) and `product_view` (+10) happen in Session 1, and `home_view` (+5) happens in Session 2, what is the total score?**
     *A)* 15  *B)* 20  *C)* 30  *D)* 25
     *Answer:* **C** (`30`: Session 1 = 5+10=15; Session 2 = `repeat_visit` 10 + `home_view` 5 = 15; Total = 30).
137. **Which index directly optimizes `intentScoringService`'s grouping?**
     *A)* `{eventId: 1}`  *B)* `{companyId: 1, sessionId: 1, type: 1}`  *C)* `{name: "text"}`  *D)* `{ownerId: 1}`
     *Answer:* **B**.
138. **What does `intentScoringService.recalculate()` return to help callers decide whether to notify?**
     *A)* `boolean`  *B)* `{previousLevel, newLevel}`  *C)* `scoreBreakdown` only  *D)* `userId`
     *Answer:* **B**.
139. **True or False: `contact_submit` gives +30 points and is counted once per session.**
     *Answer:* **True.**
140. **Which role can trigger `POST /api/companies/:id/rescore`?**
     *A)* `sales_rep`  *B)* `admin`  *C)* anonymous visitor  *D)* `contact`
     *Answer:* **B** (`admin`).

---

## Section 5: Backend Express Architecture, Middleware & Error Handling (Q141–Q175)

### Basic
141. **What is the order of execution in the Express request pipeline?**
     *Answer:* Middleware (`helmet`, `cors`, `rateLimit`, `authenticate`, `authorize`, `validate`, `validateObjectId`) → `routes/` → `controllers/` → `services/` → `models/` → (on error) `errorHandler`.
142. **What does `helmet` middleware do?**
     *Answer:* Sets security-related HTTP response headers (e.g., `X-Content-Type-Options`, `X-Frame-Options`, HSTS, etc.) to protect against common web vulnerabilities.
143. **What is the purpose of `validateObjectId` middleware?**
     *Answer:* Checks that `:id` route parameters are valid 24-character hex MongoDB ObjectIds before hitting Mongoose, returning a clean `400 Bad Request` instead of letting Mongoose throw a `CastError`.
144. **What is `asyncHandler` used for?**
     *Answer:* A wrapper around async route/controller functions that catches rejected promises and forwards them to Express's `next(err)` error handler without repetitive `try/catch` blocks.
145. **What is `ApiError`?**
     *Answer:* A custom `Error` subclass that carries an HTTP `statusCode` (e.g., 400, 401, 403, 404, 409) and message for consistent error responses.
146. **What HTTP status code should the central `errorHandler` return for Mongoose `ValidationError`?**
     *Answer:* `400 Bad Request`.
147. **What HTTP status code should `errorHandler` return for MongoDB duplicate key error `E11000`?**
     *Answer:* `409 Conflict` (except in `activityService` where `eventId` `E11000` is caught and returned as `200 {duplicate: true}`).
148. **What should `errorHandler` hide in production for unknown `500` errors?**
     *Answer:* Stack traces and internal error details.
149. **What does `config/env.js` do at server startup?**
     *Answer:* Validates that all required environment variables (e.g., `MONGO_URI`, `JWT_SECRET`, `SITE_KEY`) are present at boot, failing fast if any are missing.
150. **What is `morgan` used for in the backend?**
     *Answer:* HTTP request logging.

### Intermediate
151. **Why is `express-rate-limit` applied differently to `/api/auth/login` vs `/api/track`?**
     *Answer:* `/api/auth/login` needs a tight limit (e.g., 5 attempts / 15 min / IP) to stop brute-force password guessing, while `/api/track` needs a higher limit to accommodate legitimate multi-page browsing bursts.
152. **Why should `GET /api/companies` whitelist allowed `sort` fields and cap `limit` at 100?**
     *Answer:* Allowing arbitrary `sort` fields could let users sort on unindexed/sensitive fields or cause slow collection scans; capping `limit` prevents memory exhaustion / DoS from `?limit=1000000`.
153. **What is the standard paginated response shape for list endpoints like `GET /api/companies`?**
     *Answer:* `{ data, page, limit, total, totalPages }`.
154. **How does `DELETE /api/companies/:id` behave for non-admin vs admin?**
     *Answer:* Normal `DELETE` performs a soft archive (`isArchived: true`); hard deletion is restricted to `admin` only.
155. **Why does `PUT /api/leads/:id` append to `statusHistory` instead of just overwriting `status`?**
     *Answer:* To maintain an audit trail (`{from, to, by, at}`) of how and when a lead progressed through the pipeline, and to set `convertedAt` when reaching `Converted`.
156. **Where should the check "a `sales_rep` may only update leads where `assignedTo = me`" live?**
     *Answer:* Inside `leadService` (not only on the route), so any caller—controller, socket, or internal function—respects the ownership rule.
157. **How does `POST /api/campaigns/:id/accounts` handle adding companies that are already targeted in that campaign?**
     *Answer:* It uses `insertMany(..., { ordered: false })` paired with the unique `{campaignId: 1, companyId: 1}` index, making re-adding a company harmless.
158. **Why does `POST /api/campaigns/preview-audience` share the same query builder as `GET /api/companies`?**
     *Answer:* To guarantee the companies shown in the live preview match the exact companies that will be added to `CampaignAccount`, avoiding filter drift.
159. **What happens in `errorHandler` if a JWT is expired (`TokenExpiredError`) or malformed (`JsonWebTokenError`)?**
     *Answer:* It maps both to `401 Unauthorized` with a clear auth-failure message so the frontend Axios interceptor can trigger logout/refresh.
160. **Why shouldn't `controllers/` contain `mongoose` model queries directly?**
     *Answer:* Putting queries in controllers mixes HTTP transport with data access, making unit testing without Express harder and duplicating scoping/validation logic across endpoints.

### Advanced
161. **If `app.js` mounts `errorHandler` *before* routes, what happens?**
     *Answer:* Express error-handling middleware `(err, req, res, next)` must be registered *after* all routes; if mounted before routes, errors thrown in routes will not reach it and Express will fall back to its default HTML error handler.
162. **How do you write `validate(schema)` middleware using Joi/Zod so it handles both `req.body` and `req.query`?**
     *Answer:* Design `validate({ body: bodySchema, query: querySchema, params: paramsSchema })` to validate each present key with `{ abortEarly: false, stripUnknown: true }`, replacing `req.body`/`req.query` with sanitized values and forwarding a `400 ApiError` on failure.
163. **Why is `stripUnknown: true` important in Joi validation on `PUT /api/users/:id` or `PUT /api/companies/:id`?**
     *Answer:* It prevents mass-assignment vulnerabilities (e.g., a user sending `{ role: "admin" }` or `{ intentScore: 100 }` in a profile/company update body).
164. **In `insertMany(..., { ordered: false })`, if 2 of 50 companies are duplicates (`E11000`), what does Mongoose do?**
     *Answer:* With `ordered: false`, MongoDB inserts the 48 non-duplicate documents and throws a `BulkWriteError` for the 2 duplicates. The service catches `BulkWriteError` (code `11000`) and treats the partial insert as success.
165. **How does `pagination.js` avoid negative `skip()` or `NaN` values from malformed query strings like `?page=-1&limit=abc`?**
     *Answer:* Parse with `Math.max(1, parseInt(page, 10) || 1)` and `Math.min(100, Math.max(1, parseInt(limit, 10) || 20))`.
166. **What happens in `GET /api/companies?search=...` if the user enters regex metacharacters like `.*+?(`?**
     *Answer:* If using `$regex`, unescaped characters can cause a `SyntaxError` or ReDoS (Regular Expression Denial of Service). Either use MongoDB `$text` search (using the `{name: "text"}` index) or escape regex special characters first.
167. **Why does `POST /api/auth/login` return a generic `"Invalid email or password"` for both unknown emails and wrong passwords?**
     *Answer:* To prevent user enumeration (revealing which email addresses are registered in the system).
168. **What is the risk of returning `totalPages` via `countDocuments()` on very large collections?**
     *Answer:* `countDocuments()` scans index entries for the filter, which can become slow at millions of rows; for MarketPulse's scale it's fine, or you can run `find()` and `countDocuments()` concurrently with `Promise.all()`.
169. **How do you test Express routes in `backend/tests/` without binding to a real TCP port or real Atlas DB?**
     *Answer:* Import `app` from `app.js` into `supertest(app)` and connect Mongoose to `mongodb-memory-server`.
170. **If `PUT /api/companies/:id/owner` changes a company's owner, what two things must happen?**
     *Answer:* Validate the target `ownerId` is an active user (and within the manager's team if applicable), update `company.ownerId`, and call `notificationService.notify(...)` to alert the new owner.

### Debugging & Code Questions (Backend)
171. **Debug: A developer calls `User.findById(id)` in `authService.login` and `bcrypt.compare(password, user.passwordHash)` throws `Illegal arguments: string, undefined`. Why?**
     *Answer:* `passwordHash` has `select: false` in the `USER` schema. Login must explicitly use `.select("+passwordHash")`.
172. **Debug: `POST /api/leads/not-an-id` returns `500 Internal Server Error` instead of `400`. What's missing?**
     *Answer:* Either `validateObjectId` middleware isn't attached to the route, or `errorHandler` isn't mapping Mongoose `CastError` to `400`.
173. **Debug: `GET /api/companies?sort=intentScore` sorts ascending instead of highest-first. What should the query param be?**
     *Answer:* `sort=-intentScore`.
174. **True or False: `app.js` calls `server.listen(PORT)`.**
     *Answer:* **False.** `app.js` exports the Express app without listening; `server.js` creates the HTTP server, attaches Socket.IO, and calls `.listen()`.
175. **Which error code does MongoDB return for a unique index violation?**
     *A)* `ECONNREFUSED`  *B)* `E11000`  *C)* `422`  *D)* `ValidationError`
     *Answer:* **B** (`E11000`).

---

## Section 6: MongoDB Data Modeling, Mongoose, Indexes & Aggregations (Q176–Q215)

### Basic
176. **List all 9 collections in MarketPulse's MongoDB database.**
     *Answer:* `users`, `companies`, `contacts`, `leads`, `activities`, `campaigns`, `campaignaccounts`, `tasks`, `notifications`.
177. **What are the allowed `size` and `status` values on the `COMPANY` model?**
     *Answer:* `size`: `"Small" | "Medium" | "Large"`; `status`: `"Prospect" | "Customer" | "Inactive"`.
178. **What are the allowed `source` values on the `LEAD` model?**
     *Answer:* `"website" | "manual" | "campaign"`.
179. **What are the allowed `status` values on the `TASK` model?**
     *Answer:* `"Pending" | "In Progress" | "Completed" | "Overdue"`.
180. **What are the allowed `stage` values on `CAMPAIGN_ACCOUNT`?**
     *Answer:* `"targeted" | "engaged" | "converted"`.
181. **How is a Sales Rep linked to their Sales Manager in the `USER` model?**
     *Answer:* Via the self-referencing `managerId` foreign key (`USER ||--o{ USER : "manages (managerId)"`).
182. **Why does `USER` have an `isActive` boolean instead of hard-deleting users?**
     *Answer:* Soft-deactivating preserves historical references (`ownerId`, `assignedTo`, `createdBy`, `notes.by`) without breaking foreign keys or losing audit history.
183. **Which fields are unique-indexed across the database?**
     *Answer:* `users.email`, `companies.website`, `activities.eventId`, and `campaignaccounts.(campaignId, companyId)`.
184. **What does `convertedAt` on `LEAD` represent?**
     *Answer:* The timestamp when the lead's status transitions to `Converted`.
185. **Why does `TASK` have both `companyId` and `leadId`?**
     *Answer:* A follow-up task can be created from either a Company page or a specific Lead page, so linking both supports quick-add and filtering from either context.

### Intermediate
186. **Why are `notes` and `statusHistory` embedded as arrays inside `LEAD` rather than separate collections?**
     *Answer:* They are bounded, always read together with the lead on the Lead Detail view, and don't need independent top-level queries—embedding avoids extra `$lookup` joins.
187. **Why is `ACTIVITY` its own collection instead of an embedded array inside `COMPANY`?**
     *Answer:* A company can accumulate thousands of activities over time, which would hit MongoDB's 16 MB document size limit, cause constant document rewrites, and prevent global unique indexing on `eventId`.
188. **Why is `CAMPAIGN_ACCOUNT` a separate join collection instead of an array of `companyIds` inside `CAMPAIGN`?**
     *Answer:* Each `(campaignId, companyId)` pair has its own `stage` (`targeted` → `engaged` → `converted`), a campaign could target thousands of companies, and a separate collection allows a unique compound index `{campaignId: 1, companyId: 1}`.
189. **Explain the purpose of `{userId: 1, isRead: 1, createdAt: -1}` on `notifications`.**
     *Answer:* It supports three hot queries with one index: unread count (`{userId, isRead: false}`), latest 10 notifications dropdown (`{userId}` sorted by `createdAt: -1`), and full notification history.
190. **Explain the purpose of `{assignedTo: 1, status: 1, dueDate: 1}` on `tasks`.**
     *Answer:* It optimizes rep task lists filtered by assignee + status (`Pending`/`Overdue`) and sorted by `dueDate`, as well as the cron job querying overdue/due-soon tasks.
191. **What is a compound index's ESR (Equality, Sort, Range) rule, and how does `{companyId: 1, occurredAt: -1}` follow it?**
     *Answer:* Equality (`companyId`) comes first, followed by Sort (`occurredAt: -1`), allowing MongoDB to return a paginated, newest-first activity timeline without an in-memory sort.
192. **Why does `contacts` have `{email: 1}` indexed?**
     *Answer:* For fast contact lookup/upsert by email when a `contact_submit` event arrives from `demo-site/`.
193. **What is the difference between `isArchived` on `COMPANY` and `status: "Archived"` on `CAMPAIGN`?**
     *Answer:* `COMPANY` uses a boolean `isArchived` flag so `status` (`Prospect | Customer | Inactive`) remains intact for historical reporting; `CAMPAIGN` models `Archived` as part of its lifecycle `status` enum (`Draft | Active | Completed | Archived`).
194. **In `GET /api/analytics/dashboard`, how is "revenue pipeline" calculated?**
     *Answer:* `$sum` of `dealValue` across scoped `leads` where `status` is **not** `Converted` and **not** `Lost` (i.e., active open deals).
195. **How does `GET /api/analytics/dashboard` compute "monthly lead generation" for the last 12 months?**
     *Answer:* `$match` leads from the last 12 months (plus user scope), then `$group` by `{ $dateToString: { format: "%Y-%m", date: "$createdAt" } }` with `{ $sum: 1 }`.

### Advanced
196. **Write the MongoDB aggregation pipeline for `GET /api/campaigns/:id/analytics` concepts.**
     *Answer:* It combines:
     - `CampaignAccount` count (`targeted` companies)
     - `Contact` count for those targeted `companyId`s
     - `Activity` count where `campaignId = id` and `type = "contact_submit"` (enquiries)
     - `Lead` count where `campaignId = id` and `status = "Converted"` (converted leads)
     - Derived `conversionRate = converted / targeted` (or enquiries) and progress vs `campaign.targetConversions`.
197. **What happens in MongoDB if you have `{industry: 1, country: 1, size: 1, status: 1}` and a user queries ONLY `{size: "Large"}`?**
     *Answer:* Because `size` is not a prefix of the compound index (`industry` is first), MongoDB cannot efficiently use that index for a `{size: "Large"}`-only query and may fall back to a collection scan (COLLSCAN).
198. **Why can't you create a single MongoDB compound index that includes two array fields?**
     *Answer:* MongoDB prohibits indexing two array fields in the same compound index (parallel arrays) because it would cause a Cartesian explosion of index keys.
199. **In `analyticsService`, what happens if you place `scopeQuery(user)` *after* `$group` instead of in the first `$match`?**
     *Answer:* First, `$group` discards individual `assignedTo`/`ownerId` fields unless explicitly projected, breaking scoping; second, MongoDB would scan and aggregate the entire collection instead of using indexes on the scoped subset.
200. **How does Mongoose's `.lean()` improve performance in read-only list and analytics queries?**
     *Answer:* `.lean()` returns plain JavaScript objects instead of full Mongoose Documents (skipping hydration, change tracking, and getters/setters), significantly reducing memory and CPU overhead on large lists.
201. **If `companies.website` has a unique index, what happens if two companies are created with `website: undefined` or `null`?**
     *Answer:* A standard unique index allows only **one** document with `null` (or missing field) and throws `E11000` on the second! Fix: use `{ unique: true, sparse: true }` or a `partialFilterExpression: { website: { $type: "string" } }`.
202. **How do you prevent N+1 query problems when displaying Leads with their Company name and Assigned Rep name?**
     *Answer:* Use Mongoose `.populate("companyId", "name intentLevel").populate("assignedTo", "name email")` (which batches `$in` queries) or an aggregation `$lookup`.
203. **What is the difference between `populate()` and `$lookup`?**
     *Answer:* `populate()` performs separate application-level queries (`$in`) and stitches results in Node.js; `$lookup` performs a server-side join inside MongoDB's aggregation engine (useful when you need to filter or sort by joined fields).
204. **Why is `{name: "text"}` used on `companies` instead of just `$regex`?**
     *Answer:* Text indexes tokenize words for fast full-text search, whereas unanchored `$regex` (`/term/i`) cannot use a standard B-tree index and forces a full collection scan.
205. **How would you handle soft-archived companies (`isArchived: true`) in `GET /api/companies` and `analyticsService`?**
     *Answer:* Default `scopeQuery` / base filter to `{ isArchived: false }` (unless an admin explicitly requests archived records), and consider adding `isArchived` to key filter indexes.

### Query / Code / MCQ (MongoDB)
206. **Write a Mongoose query to find all overdue tasks for a specific rep, sorted by earliest due date.**
     *Answer:*
     ```js
     Task.find({ assignedTo: repId, status: "Overdue" }).sort({ dueDate: 1 }).lean();
     ```
207. **Write an aggregation `$group` stage to count leads by `status`.**
     *Answer:*
     ```js
     { $group: { _id: "$status", count: { $sum: 1 } } }
     ```
208. **Which index on `leads` best supports a rep's Kanban board?**
     *A)* `{createdAt: -1}`  *B)* `{assignedTo: 1, status: 1}`  *C)* `{campaignId: 1}`  *D)* `{companyId: 1}`
     *Answer:* **B** (`{assignedTo: 1, status: 1}`).
209. **True or False: `activities` has a unique index on `{companyId: 1, sessionId: 1, type: 1}`.**
     *Answer:* **False.** That index is non-unique (multiple `pricing_view` events can occur in one session); the unique index on `activities` is `{eventId: 1}`.
210. **Which field on `TASK` prevents sending duplicate "due soon" notifications?**
     *A)* `isRead`  *B)* `isArchived`  *C)* `reminderSent`  *D)* `statusHistory`
     *Answer:* **C** (`reminderSent`).
211. **What happens if `Lead.updateOne` is used instead of `findById` + `.save()` when changing status?**
     *Answer:* Mongoose pre-save hooks won't run, and you must manually push to `statusHistory` and set `convertedAt` in the update payload (`$push`, `$set`).
212. **True or False: `CampaignAccount` has a unique index on `{campaignId: 1, companyId: 1}`.**
     *Answer:* **True.**
213. **Which collection stores `scoreBreakdown`?**
     *A)* `activities`  *B)* `companies`  *C)* `leads`  *D)* `notifications`
     *Answer:* **B** (`companies`).
214. **In `USER`, what does `managerId` reference?**
     *A)* `Company`  *B)* `Team`  *C)* `User`  *D)* `Campaign`
     *Answer:* **C** (`User`).
215. **True or False: `CONTACT` documents are embedded inside `COMPANY`.**
     *Answer:* **False.** `contacts` is a separate collection with a `companyId` foreign key.

---

## Section 7: Authentication, Authorization & RBAC (`scopeQuery`, JWT, Security) (Q216–Q245)

### Basic
216. **What role is assigned when a user signs up via public `POST /api/auth/register`?**
     *Answer:* `sales_rep` (or a default low-privilege/pending role). Only an `admin` can assign or elevate roles.
217. **What are the two JWT auth options described in `IMPLEMENTATION_PLAN.md`?**
     *Answer:* (1) Short-lived access token (15 min) in memory + refresh token in an `httpOnly` cookie, or (2) a simpler 1-day JWT stored in `localStorage`.
218. **What does the `authenticate` middleware do?**
     *Answer:* Verifies the JWT signature/expiration, loads the user from MongoDB, rejects inactive users (`isActive: false`), and attaches `req.user`.
219. **What does `authorize(...roles)` do?**
     *Answer:* Checks if `req.user.role` is included in the allowed `roles` list; if not, returns `403 Forbidden`.
220. **What is the difference between `401 Unauthorized` and `403 Forbidden`?**
     *Answer:* `401` means the caller is unauthenticated (missing, invalid, or expired token); `403` means the caller is authenticated, but their role or ownership does not permit the action.

### Intermediate
221. **According to the Role-Based Access Matrix, what can a `marketing_manager` do vs a `sales_manager`?**
     *Answer:*
     - `marketing_manager`: Full CRUD on `Campaigns`, view all `Companies` and `Activities`, view `Contacts` and campaign `Leads`, own `Tasks`, marketing charts on Dashboard. Cannot edit companies/leads or assign owners/leads.
     - `sales_manager`: Create/edit `Companies`, assign company owners (to own reps), CRUD `Contacts`, view/assign/update team `Leads`, view `Campaigns`, manage team `Tasks`, team + sales charts on Dashboard.
222. **Can a `sales_rep` create or edit a `Company`?**
     *Answer:* No—per the matrix, a `sales_rep` can view only their assigned companies and add notes, while `admin` and `sales_manager` can create/edit companies.
223. **Can a `sales_manager` create new user accounts or change user roles?**
     *Answer:* No—only `admin` can manage users/roles. A `sales_manager` can only view their own team.
224. **How does `scopeQuery(user)` work for `admin`, `sales_manager`, and `sales_rep` on Leads?**
     *Answer:*
     - `admin`: `{}` (no filter; sees all leads)
     - `sales_manager`: `{ assignedTo: { $in: teamRepIds } }` (plus self)
     - `sales_rep`: `{ assignedTo: user._id }`
225. **What happens if an `admin` deactivates a `sales_rep` (`isActive: false`) while that rep still has a valid 15-minute JWT?**
     *Answer:* Because `authenticate` loads the user from the database (or checks active status) on each request, the deactivated user is immediately rejected with `401`/`403` even before the JWT expires.
226. **Why does the `User` model hash passwords with `bcrypt` in a pre-save hook?**
     *Answer:* So plaintext passwords are never stored in MongoDB, and any password creation or update (`PUT /api/auth/password`) automatically hashes the password consistently.
227. **Why should `PUT /api/auth/profile` NOT allow updating `role`, `isActive`, or `managerId`?**
     *Answer:* Allowing a user to update their own `role` via their profile endpoint would be a critical privilege-escalation vulnerability. Those fields are only mutable via admin-only `PUT /api/users/:id`.
228. **How does `sales_manager` know which `sales_rep`s belong to their team?**
     *Answer:* By querying `User.find({ managerId: manager._id })` (and caching or attaching team IDs during scoping).
229. **In `PUT /api/companies/:id/owner`, what restriction applies to a `sales_manager`?**
     *Answer:* A `sales_manager` can only assign companies to reps on their own team (`own reps`), whereas `admin` can assign to any rep.
230. **Why is `Postman` configured with a collection-level `{{token}}` set by the login test script?**
     *Answer:* To automate RBAC testing across endpoints—logging in as `admin`, `sales_manager`, `sales_rep`, or `marketing_manager` automatically updates `{{token}}` for subsequent requests.

### Advanced
231. **What is an IDOR (Insecure Direct Object Reference) vulnerability, and how does `scopeQuery` prevent it in MarketPulse?**
     *Answer:* An IDOR occurs when a user guesses/changes an `:id` in `/api/leads/:id` or `/api/companies/:id` to access another user's record. By combining `_id` lookup with `scopeQuery(user)` (e.g., `Lead.findOne({ _id: id, ...scopeQuery(user) })`), unauthorized IDs return `404`/`403`.
232. **If you use `httpOnly` refresh cookies across `vercel.app` (frontend) and `onrender.com` (backend), what cookie attributes are required?**
     *Answer:* `httpOnly: true`, `secure: true`, `sameSite: "none"` (because Vercel and Render are different domains—cross-site), plus `cors({ origin: FRONTEND_URL, credentials: true })`.
233. **What is the trade-off of `authenticate` querying MongoDB on every API request vs trusting a stateless JWT?**
     *Answer:* Querying MongoDB adds one small indexed `_id` lookup per request, but it guarantees immediate revocation when `isActive` is set to `false` or a user's `role` changes. (At higher scale, you can cache user status/role in Redis with short TTL.)
234. **How do you prevent `bcrypt` pre-save hooks from double-hashing a password when a user updates their `name` and calls `user.save()`?**
     *Answer:* Guard the pre-save hook with `if (!this.isModified("passwordHash")) return next();`.
235. **How should `PUT /api/auth/password` invalidate existing sessions?**
     *Answer:* Increment a `tokenVersion` on the `User` document (and verify `payload.tokenVersion === user.tokenVersion` in `authenticate`) or revoke stored refresh tokens.
236. **What happens if a `sales_rep` calls `GET /api/activities?companyId=<otherRepCompanyId>`?**
     *Answer:* `activityService` must verify the company passes `scopeQuery(user)` (i.e., `ownerId === req.user._id` for a rep) before returning its activity timeline; otherwise return `403`/`404`.
237. **How does `Dashboard` scoping differ for all four roles?**
     *Answer:*
     - `admin`: org-wide metrics
     - `sales_manager`: team + sales charts
     - `sales_rep`: personal metrics only
     - `marketing_manager`: marketing/campaign charts
238. **Why should `JWT_SECRET` be validated in `config/env.js` at boot?**
     *Answer:* If `JWT_SECRET` were `undefined`, `jsonwebtoken` would throw at runtime or (worse) sign with an empty/weak fallback, compromising all tokens.
239. **Suppose a `sales_rep` is reassigned from Manager A to Manager B (`managerId` changes). What happens to their leads and tasks?**
     *Answer:* Their `assignedTo` stays the same, so they keep their leads/tasks; Manager B's `scopeQuery` (`managerId = B`) immediately includes this rep's records, and Manager A loses visibility.
240. **Why is `express-rate-limit` on `/api/auth/login` normally keyed by IP, and what happens behind a reverse proxy like Render?**
     *Answer:* Behind a reverse proxy, `req.ip` will be the proxy's IP unless `app.set("trust proxy", 1)` is configured—without it, all users share one rate-limit bucket!

### MCQ & True/False (Security & RBAC)
241. **Which role(s) can perform CRUD on `Campaigns`?**
     *A)* `admin` and `sales_manager`  *B)* `admin` and `marketing_manager`  *C)* `marketing_manager` only  *D)* All roles
     *Answer:* **B** (`admin` and `marketing_manager`).
242. **Which HTTP status code is returned when a `sales_rep` tries to call `POST /api/users`?**
     *A)* `400`  *B)* `401`  *C)* `403`  *D)* `404`
     *Answer:* **C** (`403 Forbidden`).
243. **True or False: A `sales_manager` can view `Campaigns` but cannot create or edit them.**
     *Answer:* **True.**
244. **True or False: Public registration (`POST /api/auth/register`) lets the user choose `"admin"` in `req.body.role`.**
     *Answer:* **False.** Public registration creates a `sales_rep` (or pending user); only an `admin` can assign roles.
245. **Which field on `USER` is excluded from queries by default via `select: false`?**
     *A)* `email`  *B)* `role`  *C)* `passwordHash`  *D)* `managerId`
     *Answer:* **C** (`passwordHash`).

---

## Section 8: Real-Time Notifications (Socket.IO), Campaigns & Cron Jobs (Q246–Q275)

### Basic
246. **What library powers real-time notifications in MarketPulse?**
     *Answer:* Socket.IO (`socket.io` on the backend, `socket.io-client` on the frontend).
247. **How are Socket.IO rooms structured in MarketPulse?**
     *Answer:* One room per user, named `user:<id>` (e.g., `user:65f...`).
248. **Name the 5 notification triggers listed in `IMPLEMENTATION_PLAN.md`.**
     *Answer:*
     1. High-intent company (to its owner and managers)
     2. Lead assigned (to the rep)
     3. Task due soon (to the assignee)
     4. Lead status change (to the rep's manager)
     5. Campaign reached its target (to its creator)
249. **What are the three Notification REST endpoints?**
     *Answer:* `GET /api/notifications?unread=`, `PUT /api/notifications/:id/read`, and `PUT /api/notifications/read-all`.
250. **What does `notificationService.notify(userIds, {type, message, link})` do?**
     *Answer:* Persists a `Notification` document in MongoDB for each target user **and** emits the event to each user's Socket.IO room `user:<id>`.

### Intermediate
251. **Why does `notificationService` both save to MongoDB AND emit via Socket.IO?**
     *Answer:* Socket.IO only delivers to currently connected browsers. Persisting in MongoDB ensures offline users still see missed notifications in the bell dropdown and Notifications page when they log in later.
252. **How does the Socket.IO server authenticate incoming WebSocket connections?**
     *Answer:* Using `io.use()` middleware during the handshake to verify the client's JWT (sent in `socket.handshake.auth.token`), rejecting invalid tokens before joining `user:<id>`.
253. **What happens if a user has MarketPulse open in 3 browser tabs when a notification arrives?**
     *Answer:* All 3 sockets joined the same `user:<id>` room, so `io.to("user:" + id).emit(...)` delivers the toast and updates the unread badge in all 3 tabs simultaneously.
254. **How often does the `node-cron` task job run and what two checks does it perform?**
     *Answer:* Every 15 minutes: (1) marks tasks with `dueDate < now` and `status !== "Completed"` as `Overdue`; (2) sends "due soon" notifications for tasks due within 24 hours where `reminderSent === false`, then sets `reminderSent = true`.
255. **In the Campaign Builder, what criteria are inside `campaign.audience`?**
     *Answer:* `{ industry, location, minIntent, sizes[] }`.
256. **How does `CampaignAccount.stage` progress from `targeted` to `engaged` to `converted`?**
     *Answer:*
     - `targeted`: Company is added to the campaign via `POST /api/campaigns/:id/accounts`.
     - `engaged`: A `contact_submit` activity arrives with that `campaignId`.
     - `converted`: The attributed `Lead` transitions to `Converted` (which can also check if `targetConversions` is reached and notify the campaign creator).
257. **Why does `GET /api/notifications` return only the latest 10 in the topbar dropdown, with a separate Notifications page?**
     *Answer:* To keep the topbar payload lightweight and fast while still allowing users to browse their full history on `/notifications`.
258. **What happens when a user clicks "Mark all as read" (`PUT /api/notifications/read-all`)?**
     *Answer:* Updates `{ userId: req.user._id, isRead: false }` to `{ $set: { isRead: true } }` and resets the frontend unread badge to `0`.
259. **Why is `reminderSent` checked and updated in the 15-minute cron job?**
     *Answer:* Because a task due in 20 hours will still be "due within 24 hours" on the next cron tick 15 minutes later; `reminderSent: true` ensures the assignee is notified only once.
260. **What if a `contact_submit` happens for a company that has NO `ownerId` yet?**
     *Answer:* Per `ARCHITECTURE.md §3`, the notification is sent to the **managers** instead of an owner.

### Advanced
261. **In the 15-minute cron job, what happens if the server crashes *after* sending the notification but *before* setting `reminderSent = true`?**
     *Answer:* On the next tick, the user could receive a duplicate reminder. To make it safer, use `findOneAndUpdate({ _id: task._id, reminderSent: false }, { $set: { reminderSent: true } })` atomically before emitting, or wrap in a transaction.
262. **How do you prevent a user from marking *another* user's notification as read via `PUT /api/notifications/:id/read`?**
     *Answer:* Query with `{ _id: req.params.id, userId: req.user._id }` instead of `findById(req.params.id)`.
263. **If a company is targeted by Campaign A, and a visitor clicks a link with `?utm_campaign=CampaignA` and submits the contact form, what if the company wasn't in `CampaignAccount` yet?**
     *Answer:* `upsert` on `CampaignAccount` (`{campaignId, companyId}`, `$set: {stage: "engaged"}`) safely handles both pre-targeted companies and organic campaign-attributed engagements.
264. **Why should `io.use()` verify the JWT on handshake rather than trusting a `join` event sent by the client like `socket.emit("join", userId)`?**
     *Answer:* If the server trusted a client-supplied `userId` in a `join` event, any user could join another user's room (`user:<victimId>`) and eavesdrop on their private notifications!
265. **How can `SocketContext` handle JWT expiration on a long-lived WebSocket connection?**
     *Answer:* On `connect_error` (when `io.use()` rejects an expired token), refresh the JWT via HTTP and update `socket.auth.token` before reconnecting.

### MCQ & True/False (Real-Time, Campaigns & Cron)
266. **Which Socket.IO room naming convention is used?**
     *A)* `role:<roleName>`  *B)* `company:<id>`  *C)* `user:<id>`  *D)* `global`
     *Answer:* **C** (`user:<id>`).
267. **True or False: `node-cron` runs every 15 seconds to check overdue tasks.**
     *Answer:* **False.** It runs every **15 minutes**.
268. **Which `CampaignAccount` stage indicates a visitor submitted a contact form with that campaign's `utm_campaign`?**
     *A)* `targeted`  *B)* `engaged`  *C)* `converted`  *D)* `archived`
     *Answer:* **B** (`engaged`).
269. **What happens if a company is added twice to `POST /api/campaigns/:id/accounts`?**
     *A)* Two `CampaignAccount` rows are created  *B)* The entire request fails with 500  *C)* The unique index + `ordered: false` makes re-adding harmless  *D)* The campaign is archived
     *Answer:* **C**.
270. **True or False: `PUT /api/leads/:id/assign` is accessible to `sales_rep`.**
     *Answer:* **False.** Only `admin` and `sales_manager` can assign leads.
271. **Who is notified when a `sales_rep` changes a lead's status?**
     *A)* All admins  *B)* The rep's manager  *C)* All marketing managers  *D)* The prospect
     *Answer:* **B** (the rep's manager).
272. **Who is notified when a campaign reaches its `targetConversions`?**
     *A)* All sales reps  *B)* The campaign's creator (`createdBy`)  *C)* The demo-site visitor  *D)* Nobody
     *Answer:* **B** (the campaign's creator).
273. **True or False: `notificationService` skips saving to MongoDB if the user is currently online via Socket.IO.**
     *Answer:* **False.** It always saves to MongoDB *and* emits to Socket.IO.
274. **Which tasks are marked `Overdue` by the cron job?**
     *A)* `dueDate < now` and `status !== "Completed"`  *B)* `dueDate < now` and `status === "Completed"`  *C)* All tasks older than 7 days  *D)* Only tasks without a `leadId`
     *Answer:* **A**.
275. **What does `GET /api/campaigns/:id/analytics` return?**
     *Answer:* Targeted companies count, contacts in those companies, enquiries (`contact_submit` activities with that `campaignId`), converted leads, conversion rate, and progress against `targetConversions`.

---

## Section 9: Debugging, True/False & Quick-Fire Mixed Review (Q276–Q300)

276. **Debug: A Sales Rep browses `demo-site/` as "ABC Jewellery" until the score hits 80, but no toast pops up in their MarketPulse browser tab.**
     *Checklist:*
     1. Is the Sales Rep actually the `ownerId` of "ABC Jewellery"?
     2. Did the score *cross* into `High` (`previousLevel !== "High"`), or was it already `>= 70`?
     3. Did `io.use()` reject the Socket.IO handshake (expired JWT / wrong `VITE_API_URL`)?
     4. Did the server join the socket to `user:<id>`?
277. **Debug: Replaying the exact same `POST /api/track` request in Postman increases the company's `intentScore` every time.**
     *Answer:* The unique index on `activities.eventId` is missing in MongoDB, or `activityService` isn't catching `E11000` and is calling `intentScoringService.recalculate()` anyway.
278. **Debug: `POST /api/campaigns/preview-audience` returns 50 companies, but `GET /api/companies` with the same filters returns 45.**
     *Answer:* They are not sharing the exact same query builder (e.g., one forgot `{ isArchived: false }` or `scopeQuery(user)`).
279. **Debug: On Vercel, the React app loads, but refreshing `/companies/123` shows a 404 Not Found.**
     *Answer:* SPA fallback rewrite is missing in Vercel/Netlify config (`vercel.json` / `_redirects` must rewrite all routes to `/index.html`).
280. **Debug: `GET /api/analytics/dashboard` shows `$0` revenue pipeline even though there are 10 `Qualified` leads with `dealValue: 5000`.**
     *Answer:* Check the `$match` filter in `analyticsService` (e.g., it might be filtering `status: "Converted"` instead of `status: { $nin: ["Converted", "Lost"] }`, or `dealValue` was stored as a string instead of a number).
281. **True or False: `demo-site/` requires JWT authentication to load `tracker.js`.**
     *Answer:* **False.**
282. **True or False: A `Contact` can belong to a `Company` and be linked as the primary contact on a `Lead`.**
     *Answer:* **True.**
283. **True or False: `intentScore` can exceed 100 if a company has 5 `contact_submit` events across 5 sessions.**
     *Answer:* **False.** It is capped at `100` (`min(rawScore, 100)`).
284. **True or False: `Marketing Manager` can delete a `Company`.**
     *Answer:* **False.**
285. **True or False: `Admin` is the only role that can hard-delete a `Company`.**
     *Answer:* **True.**
286. **True or False: `statusHistory` on `Lead` is stored in a separate MongoDB collection.**
     *Answer:* **False.** It is an embedded array on `LEAD`.
287. **True or False: `GET /api/companies` caps `limit` at 100.**
     *Answer:* **True.**
288. **True or False: `Lead` status `Converted` sets `convertedAt`.**
     *Answer:* **True.**
289. **True or False: `helmet` is a frontend Tailwind plugin.**
     *Answer:* **False.** It is an Express security middleware.
290. **True or False: `vitest` and `React Testing Library` are used for backend API testing.**
     *Answer:* **False.** They are used for frontend UI testing; `Jest + Supertest + mongodb-memory-server` are used for backend API testing.
291. **MCQ: Which tool is used to run `backend/tests/` against an in-memory MongoDB?**
     *A)* `sqlite3`  *B)* `mongodb-memory-server`  *C)* `docker-compose`  *D)* `mockgoose-cli`
     *Answer:* **B**.
292. **MCQ: Which HTTP status code should `POST /api/track` return for a brand-new valid event?**
     *A)* `200`  *B)* `201`  *C)* `204`  *D)* `302`
     *Answer:* **B** (`201 Created`).
293. **MCQ: Which field on `LEAD` tracks how the lead originated (`website`, `manual`, `campaign`)?**
     *A)* `origin`  *B)* `channel`  *C)* `source`  *D)* `utm_medium`
     *Answer:* **C** (`source`).
294. **MCQ: Which `COMPANY` field is indexed for full-text search?**
     *A)* `industry`  *B)* `website`  *C)* `name`  *D)* `city`
     *Answer:* **C** (`{name: "text"}`).
295. **MCQ: Which service owns the `SCORE_RULES` calculation?**
     *A)* `activityService`  *B)* `intentScoringService`  *C)* `analyticsService`  *D)* `companyService`
     *Answer:* **B**.
296. **MCQ: What happens in `AuthContext` if `/api/auth/me` returns `401` on boot?**
     *A)* The user is logged in as guest  *B)* The user is treated as unauthenticated and redirected to Login  *C)* The app crashes  *D)* `AuthContext` retries infinitely
     *Answer:* **B**.
297. **MCQ: Which collection links `Campaign` and `Company`?**
     *A)* `Lead`  *B)* `Activity`  *C)* `CampaignAccount`  *D)* `Contact`
     *Answer:* **C**.
298. **MCQ: What is the default `status` of a Lead auto-created from `contact_submit`?**
     *A)* `Qualified`  *B)* `New`  *C)* `Contacted`  *D)* `Converted`
     *Answer:* **B** (`New`).
299. **MCQ: Which middleware runs *last* in an Express app?**
     *A)* `cors`  *B)* `helmet`  *C)* `authenticate`  *D)* `errorHandler`
     *Answer:* **D** (`errorHandler`).
300. **MCQ: Where is `demo-site/` deployed in the Deployment View?**
     *A)* MongoDB Atlas  *B)* Render/Railway  *C)* Vercel/Netlify  *D)* AWS Lambda
     *Answer:* **C** (`Vercel/Netlify`).

---

## Section 10: System Design, Scaling & Behavioral Interview Defense (Q301–Q320)

301. **System Design: How would you migrate `POST /api/track` to handle 10,000 events/second?**
     *Answer:* Put an API gateway / load balancer in front of stateless ingestion nodes that validate `siteKey` + schema, push events to a message broker (Kafka / SQS / Redis Streams), and return `202 Accepted`. Separate worker consumers batch-insert `activities` (`insertMany` with `ordered: false` for `eventId` dedupe) and debounce `intentScoringService.recalculate(companyId)` per company.
302. **System Design: How would you scale Socket.IO across multiple Render/Railway backend instances?**
     *Answer:* Add `@socket.io/redis-adapter` connected to a managed Redis instance so `io.to("user:<id>").emit(...)` broadcasts across all Node instances, and enable sticky sessions on the load balancer for the initial HTTP long-polling handshake.
303. **System Design: How would you prevent duplicate `node-cron` execution if you run 3 backend replicas?**
     *Answer:* Extract `jobs/` into a single dedicated worker process, or use a distributed lock (e.g., Redis `SET NX EX` or a MongoDB lease document) so only one replica acquires the lock per 15-minute window.
304. **System Design: How would you add multi-tenancy (multiple B2B customers using MarketPulse) to the current data model?**
     *Answer:* Add an `organizationId` (tenant ID) to every collection, include `organizationId` as the leading field in compound indexes, inject `{ organizationId: req.user.organizationId }` in `scopeQuery(user)`, and map each `siteKey` to an `organizationId`.
305. **System Design: How would you implement `aiService` (summaries and natural-language search) safely without leaking private data across roles?**
     *Answer:* Always run `scopeQuery(user)` *before* fetching company/activity context to send to the LLM, strip PII/secrets before prompting, and validate any LLM-generated filter JSON against the same Joi whitelist used by `GET /api/companies`.
306. **System Design: What observability (logging, metrics, alerts) would you add before launching MarketPulse in production?**
     *Answer:* Structured JSON logging (Pino/Winston with request IDs), error tracking (Sentry), healthcheck endpoint (`GET /health` checking MongoDB + Redis connectivity), latency/error-rate metrics on `/api/track` and `/api/analytics/dashboard`, and alerts on cron failures.
307. **System Design: If `activities` grows to 50 million documents, what MongoDB strategy would you use?**
     *Answer:* Add a TTL index on old raw `activities` (or archive events > 180 days to cold storage like S3/Atlas Data Federation), keep `scoreBreakdown` materialized on `COMPANY`, and use time-bounded scoring windows.
308. **System Design: How would you implement real-time updates on the Leads Kanban board when two managers edit leads at the same time?**
     *Answer:* Emit a `lead:updated` Socket.IO event to a team/role room when `PUT /api/leads/:id` succeeds, or include a `version` (`__v`) check for optimistic concurrency control (`409 Conflict` if stale).
309. **System Design: Why might you replace `localStorage` identity simulation on `demo-site/` with server-side signed cookies in a real SaaS product?**
     *Answer:* `localStorage` is vulnerable to XSS and cannot be read by the server on initial HTML requests; `httpOnly`, `SameSite=Lax` first-party cookies are safer and automatically sent with requests.
310. **System Design: How would you zero-downtime deploy a breaking schema change on `COMPANY`?**
     *Answer:* Use expand-and-contract migrations: (1) deploy code that reads/writes both old and new fields, (2) run a backfill script (`scripts/`), (3) switch reads to the new field, and (4) remove the old field.

### Behavioral & Project-Defense Questions
311. **"Walk me through the end-to-end flow of your project in 60 seconds."**
     *Tip:* Follow `ARCHITECTURE.md §3`: Prospect visits `demo-site/` → `tracker.js` sends `eventId` + `sessionId` to `POST /api/track` → `activityService` deduplicates (`E11000`) & detects `repeat_visit` → `intentScoringService` aggregates distinct `(sessionId, type)` pairs (capped at 100) → if crossing `>= 70`, `notificationService` persists to MongoDB and emits via Socket.IO to `user:<id>` → Sales Rep sees live toast & prioritizes the account.
312. **"What was the hardest technical problem in designing MarketPulse?"**
     *Tip:* Discuss **anti-inflation & idempotency** in intent scoring: preventing page refreshes (`(sessionId, type)` grouping), network retries (`eventId` unique index), and duplicate `High` alerts (`previousLevel !== "High" && newLevel === "High"`).
313. **"Why did you choose MongoDB over PostgreSQL for this project?"**
     *Tip:* Cite nested arrays (`scoreBreakdown`, `notes`, `statusHistory`), flexible `audience` criteria, native aggregation pipelines for `analyticsService` and `intentScoringService`, and fast iteration with Mongoose—while acknowledging that relational joins like `CampaignAccount` required careful indexing (`{campaignId: 1, companyId: 1}`).
314. **"How did you make sure a Sales Rep can't cheat RBAC by calling APIs directly?"**
     *Tip:* Explain the two-layer defense: `authorize(...roles)` on routes + `scopeQuery(user)` inside every service and as the first `$match` in analytics pipelines, plus `stripUnknown: true` in Joi validators.
315. **"Why did you build `app.js` separate from `server.js`?"**
     *Tip:* Explain testability: Supertest can import `app` directly with `mongodb-memory-server` without binding ports or starting Socket.IO/cron side effects.
316. **"What would you do differently if you rebuilt MarketPulse from scratch?"**
     *Tip:* Mention TypeScript end-to-end (shared types between `frontend/` and `backend/`), time-decay on intent scores, Redis adapter for Socket.IO scaling, and moving `/api/track` ingestion behind a queue for burst resilience.
317. **"How did you test the intent scoring logic to be confident it has no bugs?"**
     *Tip:* Reference the 5 targeted unit/integration tests: the `80 → High` scenario, the `100` cap, duplicate `eventId` returning `{duplicate: true}`, same-session refresh dedupe, and `repeat_visit` across new sessions.
318. **"Why did you choose `Render/Railway` for the backend instead of deploying everything on Vercel?"**
     *Tip:* Explain that Socket.IO requires persistent WebSocket connections and `node-cron` requires a long-running process, which Vercel's stateless serverless functions don't support.
319. **"How does your architecture handle a visitor who submits the contact form—why is that a special case?"**
     *Tip:* Explain that `contact_submit` bridges marketing tracking and CRM sales: it awards +30 points, upserts `Contact` by email, creates a `Lead` (`source: "website"`), links `utm_campaign`, marks `CampaignAccount` as `engaged`, and notifies the owner/managers.
320. **"If I change `pricing_view` from 20 points to 30 points tomorrow, do all existing company scores break?"**
     *Tip:* No—raw events remain intact in `activities`, and `intentScoringService.recalculate()` is deterministic, so running `POST /api/companies/:id/rescore` or `scripts/rescoreAll.js` cleanly updates every company's `intentScore`, `intentLevel`, and `scoreBreakdown`.

---

# PART II: Broader Full-Stack, MERN & System Design Questions (Q321–Q500)

Beyond MarketPulse-specific details, interviewers will test your underlying mastery of **JavaScript, React, Node.js/Express, MongoDB, Security, WebSockets, Testing, and System Design**.

---

## Section 11: JavaScript & Async Internals (Q321–Q355)

### Basic
321. **What is the difference between `let`, `const`, and `var`?**
     *Answer:* `var` is function-scoped and hoisted (initialized as `undefined`); `let` and `const` are block-scoped and stay in the Temporal Dead Zone (TDZ) until declaration. `const` prevents reassignment of the binding (not mutation of objects/arrays).
322. **What is a closure in JavaScript?**
     *Answer:* A function bundled together with its lexical environment, allowing it to remember and access variables from an outer scope even after the outer function has returned.
323. **What is the difference between `==` and `===`?**
     *Answer:* `==` performs type coercion before comparing; `===` (strict equality) compares both value and type without coercion.
324. **What is event bubbling vs event capturing?**
     *Answer:* In capturing, the event travels from `window` down to the target element; in bubbling (the default for most listeners), it travels from the target element back up to `window`.
325. **What is the difference between `null` and `undefined`?**
     *Answer:* `undefined` means a variable has been declared but not assigned a value; `null` is an explicit assignment representing "no value".
326. **What does `Array.prototype.map()` return vs `forEach()`?**
     *Answer:* `map()` returns a new array of the same length with transformed elements; `forEach()` returns `undefined` and is used for side effects.
327. **What is the spread operator (`...`) vs rest parameter (`...`)?**
     *Answer:* Spread expands an iterable/object into elements/properties; rest collects multiple arguments or remaining properties into an array/object.
328. **What is hoisting?**
     *Answer:* JavaScript's behavior of moving declarations (`var`, `function`) to the top of their scope during compilation before code execution.

### Intermediate
329. **Explain the JavaScript Event Loop, Call Stack, Microtask Queue, and Macrotask Queue.**
     *Answer:* Synchronous code runs on the Call Stack. When async callbacks finish, Promises/queueMicrotask go to the **Microtask Queue**, while `setTimeout`/`setInterval`/I/O callbacks go to the **Macrotask Queue**. After each macrotask (and the initial script), the Event Loop drains **all** microtasks before picking the next macrotask.
330. **What is the output order of: `console.log(1); setTimeout(() => console.log(2), 0); Promise.resolve().then(() => console.log(3)); console.log(4);`?**
     *Answer:* `1`, `4`, `3`, `2` (sync first, then microtask `Promise`, then macrotask `setTimeout`).
331. **Compare `Promise.all`, `Promise.allSettled`, `Promise.race`, and `Promise.any`.**
     *Answer:*
     - `Promise.all`: Resolves when all resolve; rejects immediately on the first rejection.
     - `Promise.allSettled`: Waits for all to settle and returns `{status, value/reason}` for each.
     - `Promise.race`: Settles as soon as the first promise settles (resolve or reject).
     - `Promise.any`: Resolves on the first *fulfilled* promise; rejects only if all reject (`AggregateError`).
332. **Explain debouncing vs throttling and when to use each.**
     *Answer:* **Debouncing** delays execution until `X` ms after the *last* event (e.g., search input). **Throttling** guarantees execution at most once every `X` ms during continuous events (e.g., scroll/resize listeners).
333. **How does `this` binding work in regular functions vs arrow functions?**
     *Answer:* Regular functions determine `this` dynamically based on how they are called (`obj.fn()`, `call`/`apply`/`bind`, `new`, or global/`undefined` in strict mode). Arrow functions lexically inherit `this` from their enclosing scope.
334. **What is a shallow copy vs a deep copy, and how do you create each in modern JS?**
     *Answer:* Shallow copy (`{...obj}`, `Object.assign`) copies top-level properties (nested objects share references). Deep copy (`structuredClone(obj)`) recursively clones nested objects.
335. **What is the difference between CommonJS (`require`/`module.exports`) and ES Modules (`import`/`export`)?**
     *Answer:* CommonJS loads synchronously at runtime and exports values/objects; ESM is statically analyzable at parse time (enabling tree-shaking), supports top-level `await`, and uses live read-only bindings.
336. **What are `WeakMap` and `WeakSet`, and why are they useful?**
     *Answer:* They hold *weak* references to object keys/values, allowing garbage collection when no other references exist—useful for caching or metadata without causing memory leaks.

### Advanced
337. **How can closures cause memory leaks, and how do you prevent them?**
     *Answer:* If a long-lived closure (like a global event listener or timer) references a large outer-scope object, that object cannot be garbage-collected. Prevent it by removing listeners/timers on cleanup and nullifying unused references.
338. **What is Prototype Inheritance in JS, and how does `class` syntax relate to it?**
     *Answer:* Every JS object has an internal `[[Prototype]]` link; property lookups walk up the prototype chain until `null`. ES6 `class` is syntactic sugar over constructor functions and `prototype` delegation.
339. **Explain `AbortController` and how it cancels async operations.**
     *Answer:* `AbortController` exposes an `AbortSignal` passed to `fetch`, `axios`, or event listeners; calling `controller.abort()` rejects the in-flight request with `AbortError` and frees resources.
340. **Why shouldn't you use `JSON.parse(JSON.stringify(obj))` for deep cloning?**
     *Answer:* It drops `undefined`, functions, `Symbol`s, converts `Date` to ISO strings, breaks `Map`/`Set`/`RegExp`, and throws on circular references. `structuredClone()` handles most of these safely.
341. **What is `async/await` under the hood?**
     *Answer:* Syntactic sugar over Generators/Promises: `async` functions always return a `Promise`, and `await` pauses the function's execution, scheduling the remainder as a `.then()` microtask once the awaited promise settles.
342. **What is tail-call optimization (TCO) and does V8/Node support it?**
     *Answer:* TCO reuses the current stack frame when a function's last action is returning a recursive call; although in ES6 spec, V8/Node does **not** enable it in practice, so deep recursion still causes stack overflow (use iteration instead).
343. **MCQ: Which queue has higher priority after a macrotask finishes?**
     *A)* Timer queue  *B)* Microtask queue  *C)* I/O polling queue  *D)* Check queue
     *Answer:* **B** (Microtask queue).
344. **True or False: `const user = { name: "A" }; user.name = "B";` throws a TypeError.**
     *Answer:* **False.** `const` prevents reassigning `user`, not mutating its properties.
345. **True or False: `typeof null === "object"` in JavaScript.**
     *Answer:* **True** (a famous legacy quirk in JS).

### Coding / Mini-Tasks (JS)
346. **Write a `debounce(fn, delay)` utility function.**
     *Answer:*
     ```js
     function debounce(fn, delay) {
       let timer;
       return (...args) => {
         clearTimeout(timer);
         timer = setTimeout(() => fn(...args), delay);
       };
     }
     ```
347. **What happens if you use `async/await` inside `Array.prototype.forEach`?**
     *Answer:* `forEach` does not await the async callbacks—it fires all iterations concurrently and returns `undefined` immediately. Use `for...of` for sequential execution or `Promise.all(arr.map(...))` for concurrent execution.
348. **What is `Object.freeze()` vs `Object.seal()`?**
     *Answer:* `seal` prevents adding/deleting properties but allows modifying existing ones; `freeze` prevents adding, deleting, *and* modifying top-level properties.
349. **Why does `0.1 + 0.2 === 0.3` evaluate to `false`?**
     *Answer:* IEEE 754 binary floating-point representation cannot represent `0.1` or `0.2` exactly (`0.1 + 0.2 === 0.30000000000000004`). For currency/scores, use integers (cents) or `Number.EPSILON` tolerance.
350. **What is optional chaining (`?.`) vs nullish coalescing (`??`)?**
     *Answer:* `?.` short-circuits to `undefined` if a reference is `null`/`undefined`. `??` returns the right-hand operand only when the left-hand side is `null` or `undefined` (unlike `||`, which triggers on `0`, `""`, or `false`).
351. **What is tree-shaking?**
     *Answer:* Dead-code elimination performed by bundlers (Vite/Rollup/Webpack) using static ES Module `import`/`export` analysis to strip unused exports from production bundles.
352. **What is the difference between `call`, `apply`, and `bind`?**
     *Answer:* `call` invokes immediately with comma-separated args; `apply` invokes immediately with an array of args; `bind` returns a new function with `this` permanently bound.
353. **True or False: `NaN === NaN` is `true`.**
     *Answer:* **False.** Use `Number.isNaN(val)`.
354. **What is a pure function?**
     *Answer:* A function that always returns the same output for the same inputs and produces no side effects (doesn't mutate external state or perform I/O).
355. **Why is mutating function arguments discouraged in React/Redux/stateful apps?**
     *Answer:* Reference equality checks (`prev === next`) fail to detect in-place mutations, causing missed UI re-renders and hard-to-trace bugs.

---

## Section 12: React & Frontend Engineering (Q356–Q395)

### Basic
356. **What is the Virtual DOM and why does React use it?**
     *Answer:* A lightweight in-memory JS representation of the real DOM. React diffs the previous and next Virtual DOM trees (reconciliation) and batches minimal updates to the real DOM.
357. **What is the difference between `state` and `props`?**
     *Answer:* `props` are read-only inputs passed from parent to child; `state` is mutable data managed internally by a component.
358. **Why do you need a unique `key` prop when rendering lists in React?**
     *Answer:* `key` helps React's diffing algorithm identify which items were added, removed, or reordered, avoiding unnecessary DOM re-creation and state bugs (never use array index if the list can reorder/filter).
359. **What is a controlled vs uncontrolled component in React forms?**
     *Answer:* Controlled inputs have their value driven by React `state` (`value` + `onChange`); uncontrolled inputs store their own state in the DOM accessed via `ref` (e.g., `react-hook-form` uses uncontrolled refs for performance).
360. **What is JSX?**
     *Answer:* Syntax extension for JavaScript that compiles down to `React.createElement` / `_jsx` function calls.
361. **What is prop drilling and how do you avoid it?**
     *Answer:* Passing props through multiple intermediate components that don't need them. Avoid via React Context, component composition (`children`), or state libraries.
362. **What are the two rules of React Hooks?**
     *Answer:* (1) Only call hooks at the top level (never inside loops, conditions, or nested functions); (2) Only call hooks from React function components or custom hooks.
363. **What does the dependency array in `useEffect` control?**
     *Answer:* `[]` runs once on mount (and cleanup on unmount); `[a, b]` re-runs whenever `a` or `b` changes; omitting the array runs on every render.

### Intermediate
364. **Explain `useMemo` vs `useCallback` vs `React.memo`.**
     *Answer:*
     - `useMemo`: Memoizes a computed *value* between renders.
     - `useCallback`: Memoizes a *function reference* between renders.
     - `React.memo`: Higher-order component that skips re-rendering a child if its props haven't shallowly changed.
365. **What is a stale closure in `useEffect` or `useCallback`?**
     *Answer:* When an effect/callback captures an old `state` or `prop` value because that variable was omitted from the dependency array. Fix by including it in dependencies or using functional state updates `setCount(c => c + 1)`.
366. **Why does React Context cause unnecessary re-renders, and how do you optimize it?**
     *Answer:* Every consumer of a Context re-renders whenever the `value` prop reference changes. Optimize by splitting contexts (e.g., `AuthStateContext` vs `AuthActionsContext`, or separate `AuthContext` and `SocketContext`) and memoizing the provider's `value` with `useMemo`.
367. **What is `StrictMode` in React 18 development, and why does `useEffect` run twice?**
     *Answer:* In dev mode, React 18 intentionally mounts → unmounts → remounts components to surface missing `useEffect` cleanups (like unclosed WebSockets or timers).
368. **How does code splitting (`React.lazy` + `Suspense`) improve SPA performance?**
     *Answer:* It splits route/heavy components into separate JS chunks loaded on demand, shrinking the initial bundle size and speeding up First Contentful Paint.
369. **Compare `localStorage`, `sessionStorage`, and `httpOnly` cookies for storing auth tokens.**
     *Answer:*
     - `localStorage`: Persists across tabs/restarts; accessible to JS (XSS risk).
     - `sessionStorage`: Per-tab, cleared on tab close; accessible to JS (XSS risk).
     - `httpOnly` cookie: Inaccessible to JS (XSS-safe), sent automatically by browser; requires CSRF protection (`SameSite=Lax/Strict` or CSRF tokens).
370. **What triggers a CORS preflight `OPTIONS` request?**
     *Answer:* Cross-origin requests that aren't "simple" requests—for example, using `PUT`/`DELETE`, `Content-Type: application/json`, or custom headers like `Authorization: Bearer ...`.
371. **What is the difference between `useRef` and `useState`?**
     *Answer:* Updating `useState` triggers a re-render; mutating `ref.current` persists across renders *without* triggering a re-render (ideal for DOM refs, timer IDs, or previous values).
372. **How do Error Boundaries work in React?**
     *Answer:* Class components (or libraries like `react-error-boundary`) implementing `getDerivedStateFromError` / `componentDidCatch` catch rendering errors in their child tree and show a fallback UI instead of crashing the whole app.
373. **Why is `Vite` faster in development than traditional `Create React App` (Webpack)?**
     *Answer:* Vite serves source files via native browser ES Modules and pre-bundles dependencies with `esbuild` (Go), so dev server startup is instant and HMR only recompiles the edited module.

### Advanced
374. **Explain React 18 Automatic Batching and `startTransition`.**
     *Answer:* React 18 batches multiple `setState` calls even inside `Promise`, `setTimeout`, and native event handlers into a single render. `startTransition` marks a state update as non-urgent so urgent updates (typing) aren't blocked.
375. **How do you prevent race conditions in `useEffect` data fetching?**
     *Answer:* Use an `AbortController` in the `useEffect` cleanup (`return () => controller.abort()`) or a boolean `ignore` flag so out-of-order responses from older queries are discarded.
376. **What is Hydration in SSR/Next.js vs Client-Side Rendering (CSR) in Vite?**
     *Answer:* In CSR (Vite), the browser downloads an empty HTML shell and JS builds the DOM. In SSR, the server sends pre-rendered HTML and React "hydrates" it by attaching event listeners.
377. **How does `useLayoutEffect` differ from `useEffect`?**
     *Answer:* `useLayoutEffect` runs synchronously *after* DOM mutations but *before* browser paint (preventing visual flicker for measurements); `useEffect` runs asynchronously after paint.
378. **Why shouldn't you spread `{...props}` blindly onto native DOM elements?**
     *Answer:* Custom props can leak onto HTML tags causing React warnings, and unexpected attributes (like `dangerouslySetInnerHTML`) could be injected.
379. **How do you handle a token refresh when 5 parallel Axios requests all get `401` at the exact same moment?**
     *Answer:* Use a shared in-flight `refreshPromise` (mutex/queue) in the Axios interceptor: the first 401 triggers `/auth/refresh`, while the other 4 await the same promise and then retry with the new token.
380. **MCQ: Which hook persists a mutable value across renders WITHOUT causing a re-render?**
     *A)* `useState`  *B)* `useReducer`  *C)* `useRef`  *D)* `useMemo`
     *Answer:* **C** (`useRef`).
381. **MCQ: Why should you avoid `key={index}` in a dynamic list?**
     *A)* It causes a syntax error  *B)* Reordering/deleting items mixes up component state and DOM elements  *C)* React forbids numbers as keys  *D)* It disables CSS
     *Answer:* **B**.
382. **True or False: `React.memo` performs a deep comparison of props by default.**
     *Answer:* **False.** It performs a shallow comparison.
383. **True or False: Calling `setState` inside `useEffect` without a dependency array causes an infinite render loop.**
     *Answer:* **True.**
384. **What is XSS (Cross-Site Scripting) in React, and how does React protect against it by default?**
     *Answer:* React automatically escapes values rendered in JSX (`{userInput}`), preventing injected `<script>` tags—unless you bypass it with `dangerouslySetInnerHTML` or `javascript:` URLs in `href`.
385. **What is the difference between optimistic and pessimistic UI updates?**
     *Answer:* Optimistic updates apply the change in UI immediately before the server responds (rolling back on error); pessimistic updates wait for the `200/201` API response before updating UI.
386. **Why does Tailwind CSS produce a tiny CSS bundle in production?**
     *Answer:* Tailwind's JIT/content scanner strips all unused utility classes at build time, shipping only the classes actually used in your templates.
387. **What is `Outlet` in React Router v6?**
     *Answer:* A placeholder component in parent/layout/guard routes where matching child routes render.
388. **How do you make a `DataTable` accessible (`a11y`)?**
     *Answer:* Use semantic `<table>`, `<thead>`, `<th scope="col">`, `aria-sort` on sortable headers, keyboard-focusable controls, and proper contrast on status badges.
389. **What is Web Vitals (LCP, INP, CLS)?**
     *Answer:* Core performance metrics: **LCP** (Largest Contentful Paint — loading), **INP** (Interaction to Next Paint — responsiveness), **CLS** (Cumulative Layout Shift — visual stability).
390. **True or False: `useEffect` runs before the browser paints the screen.**
     *Answer:* **False.** `useEffect` runs after paint; `useLayoutEffect` runs before paint.
391. **What is a custom hook and what naming convention must it follow?**
     *Answer:* A reusable JS function starting with `use` (e.g., `useDebounce`, `useAuth`) that composes built-in React hooks.
392. **Why is `axios` often preferred over raw `fetch` in enterprise React apps?**
     *Answer:* Built-in request/response interceptors (for auth/401 refresh), automatic JSON parsing, request timeouts, and throwing errors on non-2xx HTTP statuses (whereas `fetch` only rejects on network errors).
393. **What is a Service Worker / Keepalive beacon vs standard XHR?**
     *Answer:* Standard XHR/`fetch` requests may be aborted by the browser when a tab closes; `navigator.sendBeacon` and `fetch(..., {keepalive: true})` are guaranteed to complete in the background.
394. **MCQ: Which HTTP method is used in a CORS preflight check?**
     *A)* `HEAD`  *B)* `GET`  *C)* `OPTIONS`  *D)* `TRACE`
     *Answer:* **C** (`OPTIONS`).
395. **True or False: Vite exposes all `.env` variables to browser code automatically.**
     *Answer:* **False.** Only variables prefixed with `VITE_` are exposed.

---

## Section 13: Node.js & Express Internals (Q396–Q430)

### Basic
396. **Is Node.js single-threaded or multi-threaded?**
     *Answer:* JavaScript execution runs on a single main thread, while `libuv` uses a thread pool (default 4 threads) under the hood for blocking OS operations like file I/O, DNS, and crypto (`bcrypt`).
397. **What is Express middleware?**
     *Answer:* Functions `(req, res, next)` that have access to the request/response cycle to run code, modify `req`/`res`, end the response, or call `next()` to pass control.
398. **What distinguishes an Express error-handling middleware from regular middleware?**
     *Answer:* It takes **4 parameters**: `(err, req, res, next)`.
399. **What is the difference between `PUT` and `PATCH`?**
     *Answer:* `PUT` replaces the entire resource (idempotent); `PATCH` applies a partial update to specific fields.
400. **What is the difference between `req.params`, `req.query`, and `req.body`?**
     *Answer:* `req.params` = URL path parameters (`/users/:id`); `req.query` = query string (`?page=2`); `req.body` = parsed request payload.
401. **What does `express.json()` do?**
     *Answer:* Built-in middleware that parses incoming `application/json` request bodies and populates `req.body`.
402. **What is `status 204 No Content` used for?**
     *Answer:* Successful requests that return no response body (e.g., some `DELETE` or `PUT` operations).
403. **Why should you never use synchronous `fs.readFileSync` inside an Express route handler?**
     *Answer:* It blocks the single main event loop thread, freezing the entire server for all concurrent users until the file read finishes.

### Intermediate
404. **Explain `process.nextTick()` vs `setImmediate()`.**
     *Answer:* `process.nextTick()` runs immediately after the current operation *before* the event loop continues (even before microtasks); `setImmediate()` runs in the `check` phase of the next event loop tick.
405. **Why does `bcrypt` use `libuv`'s thread pool, and what happens if 100 users log in at once?**
     *Answer:* `bcrypt` is CPU-intensive and runs asynchronously on `libuv`'s 4-thread pool; 100 concurrent logins queue on those 4 threads, which is why login rate-limiting and reasonable salt rounds (e.g., 10–12) matter.
406. **What is idempotency in REST APIs, and which HTTP methods are idempotent?**
     *Answer:* An operation is idempotent if making the same request multiple times produces the same server state as making it once. `GET`, `PUT`, `DELETE`, `HEAD`, `OPTIONS` are idempotent; `POST` is not (unless you add an idempotency key like `eventId`).
407. **How does graceful shutdown work in a Node.js + Express + MongoDB + Socket.IO server?**
     *Answer:* Listen for `SIGTERM`/`SIGINT`, stop accepting new HTTP connections (`server.close()`), close Socket.IO connections, stop cron jobs, close the MongoDB connection (`mongoose.connection.close()`), and exit cleanly.
408. **What are Node.js Streams and why are they used?**
     *Answer:* Streams process data chunk-by-chunk (Readable, Writable, Duplex, Transform) without loading an entire large file into RAM—handling backpressure automatically via `.pipe()`.
409. **Compare `cluster` module vs `worker_threads` in Node.js.**
     *Answer:* `cluster` forks multiple Node *processes* sharing a TCP port (great for scaling HTTP across CPU cores); `worker_threads` spawns lightweight threads sharing memory (`SharedArrayBuffer`) for CPU-heavy tasks.
410. **Explain Token Bucket vs Sliding Window rate limiting.**
     *Answer:* **Token Bucket** refills tokens at a steady rate and allows short bursts up to bucket capacity; **Sliding Window** tracks timestamps/counters over a rolling time window to prevent boundary spikes of Fixed Window counters.
411. **Why is `app.set('trust proxy', 1)` needed behind Render, Railway, Nginx, or Heroku?**
     *Answer:* Reverse proxies terminate TLS and forward client IPs in `X-Forwarded-For`. Without `trust proxy`, Express sees `req.ip` as the proxy's IP, breaking IP-based rate limiting and `req.secure`.
412. **What is the difference between `400 Bad Request` and `422 Unprocessable Entity`?**
     *Answer:* `400` indicates malformed syntax or invalid request structure; `422` indicates syntactically valid JSON that fails semantic/business validation rules.
413. **What is `Content-Security-Policy` (CSP) in `helmet`?**
     *Answer:* An HTTP header restricting which origins scripts, styles, and images can load from, mitigating XSS attacks.

### Advanced
414. **If an unhandled Promise rejection or uncaught exception happens in Node.js, what should the process do?**
     *Answer:* Log the error, perform graceful cleanup if possible, and **exit** (`process.exit(1)`) so a process manager (Render/PM2/Kubernetes) restarts it in a clean state—never continue running in an unknown corrupted state.
415. **What is Event Loop Lag and how do you detect it?**
     *Answer:* The delay between when a timer/callback is scheduled and when the event loop actually executes it (caused by synchronous CPU work or huge JSON parsing). Measure it with `perf_hooks.monitorEventLoopDelay()`.
416. **How do you prevent Prototype Pollution in Express JSON bodies?**
     *Answer:* Validate and strip unknown keys with Joi/Zod, avoid recursive merging of untrusted objects into `{}` without checking `__proto__`/`constructor`/`prototype`, and keep dependencies updated.
417. **What is HTTP Keep-Alive and how does it affect Node.js servers?**
     *Answer:* Keep-Alive reuses TCP connections across multiple HTTP requests, reducing TLS/TCP handshake overhead. Behind a load balancer (like AWS ALB), Node's `server.keepAliveTimeout` should be slightly *longer* than the LB's idle timeout to avoid `502 Bad Gateway` race conditions.
418. **Why does `JSON.parse()` on a 50 MB payload block Node.js?**
     *Answer:* `JSON.parse` is synchronous and CPU-bound on the main thread; always enforce body size limits like `express.json({ limit: '100kb' })` to prevent DoS.
419. **MCQ: Which HTTP status code means "Too Many Requests" (returned by `express-rate-limit`)?**
     *A)* `403`  *B)* `409`  *C)* `429`  *D)* `503`
     *Answer:* **C** (`429`).
420. **MCQ: What is the default thread pool size of `libuv`?**
     *A)* `1`  *B)* `2`  *C)* `4`  *D)* `16`
     *Answer:* **C** (`4`).
421. **True or False: `setTimeout(fn, 0)` always executes before `Promise.resolve().then(fn)`.**
     *Answer:* **False.** `Promise.then` (microtask) executes before `setTimeout` (macrotask).
422. **True or False: Calling `next(err)` in Express skips all remaining non-error middleware and jumps directly to the error handler.**
     *Answer:* **True.**
423. **What is `ECONNRESET` vs `ETIMEDOUT`?**
     *Answer:* `ECONNRESET` means the remote peer abruptly closed the TCP connection; `ETIMEDOUT` means no response was received within the timeout window.
424. **Why should passwords use `bcrypt` / `argon2` instead of `SHA-256`?**
     *Answer:* `SHA-256` is designed to be fast (billions of hashes/sec on GPUs); `bcrypt`/`argon2` are intentionally slow, salted, and memory/CPU-hard to resist brute-force cracking.
425. **What is timing-safe comparison (`crypto.timingSafeEqual`) and where does it matter?**
     *Answer:* Standard `===` returns early on the first mismatched byte, leaking secret length/prefix via response timing. `timingSafeEqual` compares in constant time—important when comparing API keys, HMAC signatures, or `siteKey`s.
426. **What is `asyncLocalStorage` in Node.js?**
     *Answer:* A built-in `async_hooks` API that stores request-scoped context (like a `requestId` or `userId`) across async `await` boundaries without passing it through every function parameter.
427. **How do you stream a large CSV/PDF export from Express without buffering it in memory?**
     *Answer:* Set `Content-Disposition: attachment` and pipe a Node Readable stream (or MongoDB `.cursor()`) directly to `res`.
428. **True or False: `helmet()` disables CORS.**
     *Answer:* **False.** CORS is handled by the `cors` middleware.
429. **What is the purpose of `ETag` / `304 Not Modified`?**
     *Answer:* HTTP caching headers that let the server tell the browser "your cached response is still valid," saving bandwidth.
430. **Why is `PATCH /api/resource/:id` semantically better than `POST` for partial updates?**
     *Answer:* `PATCH` signals a partial modification to an existing resource, whereas `POST` creates a new resource or triggers a non-idempotent action.

---

## Section 14: MongoDB & Database Engineering (Q431–Q465)

### Basic
431. **What is the difference between a SQL database (PostgreSQL) and a NoSQL document database (MongoDB)?**
     *Answer:* SQL stores normalized tables with rigid schemas and ACID joins; MongoDB stores flexible JSON-like BSON documents, favors embedding/denormalization for fast reads, and scales horizontally via sharding.
432. **What is BSON and how does it differ from JSON?**
     *Answer:* Binary JSON—MongoDB's storage/wire format that adds extra types not in JSON, such as `ObjectId`, `Date`, `Decimal128`, and binary data, and supports fast field traversal.
433. **What is an `ObjectId` composed of?**
     *Answer:* A 12-byte identifier: 4-byte Unix timestamp, 5-byte random process/machine value, and 3-byte incrementing counter.
434. **What is the difference between embedding and referencing (normalizing) in MongoDB?**
     *Answer:* Embedding stores related subdocuments inside the parent document (1-to-few, read together); referencing stores an `ObjectId` FK to another collection (1-to-many unbounded, many-to-many, or independently queried).
435. **What is a `TTL` (Time-To-Live) index in MongoDB?**
     *Answer:* A single-field index on a `Date` field with `expireAfterSeconds` that automatically deletes expired documents in the background (e.g., temporary sessions or old logs).
436. **What is the difference between `findOneAndUpdate` and `updateOne`?**
     *Answer:* `updateOne` returns write acknowledgement (`modifiedCount`); `findOneAndUpdate` atomically updates and returns the document itself (`{ new: true }` for the updated version).

### Intermediate
437. **Explain the ESR (Equality, Sort, Range) rule for designing MongoDB compound indexes.**
     *Answer:* Order index fields as: (1) **Equality** (`=`) filters first, (2) **Sort** fields second, (3) **Range** (`$gt`, `$lt`, `$in`) filters last—so MongoDB narrows down matches, returns them already sorted, and avoids expensive in-memory sorts.
438. **What is a "covered query" in MongoDB?**
     *Answer:* A query where all filter fields *and* all projected return fields are present in the index (`{ _id: 0, email: 1 }`), allowing MongoDB to answer completely from RAM/index without reading documents from disk (`totalDocsExamined: 0`).
439. **How do you diagnose a slow MongoDB query?**
     *Answer:* Run `.explain("executionStats")` and inspect `winningPlan`: look for `COLLSCAN` (bad—missing index) vs `IXSCAN` (good), check `totalDocsExamined` vs `nReturned` ratio, and watch for in-memory `SORT` stages (32 MB / 100 MB limit).
440. **Why is `skip(100000).limit(20)` slow in MongoDB pagination, and what is the alternative?**
     *Answer:* `skip(N)` still scans and discards `N` index/document entries. For deep pagination, use **cursor-based (keyset) pagination** (`{ _id: { $lt: lastId } }.limit(20)`).
441. **What is `NoSQL Injection` and how do you prevent it in Express + Mongoose?**
     *Answer:* Attackers send JSON objects like `{ "email": { "$ne": "" }, "password": { "$ne": "" } }` in `req.body` or `req.query` to bypass auth. Prevent it with strict Joi/Zod schema validation (requiring strings, not objects) and `express-mongo-sanitize` / Mongoose `sanitizeFilter`.
442. **When does MongoDB support ACID multi-document transactions, and what is their cost?**
     *Answer:* Since MongoDB 4.0+ on Replica Sets (like Atlas), you can use `session.withTransaction()`. However, transactions hold locks and add latency/retry complexity, so single-document atomic updates are preferred whenever possible.
443. **What is a `sparse` index vs a `partialFilterExpression` index?**
     *Answer:* `sparse` skips documents where the indexed field is missing (but still indexes explicit `null`); `partialFilterExpression` lets you define exact conditions (e.g., `{ website: { $type: "string" } }` or `{ isArchived: false }`) for smaller, faster indexes.
444. **What is a MongoDB Replica Set?**
     *Answer:* A group of `mongod` nodes (1 Primary + multiple Secondaries) maintaining the same dataset for high availability and automatic failover via elections if the Primary goes down.
445. **Explain `Write Concern` (`w: "majority"`) and `Read Preference` (`primary` vs `secondaryPreferred`).**
     *Answer:* `w: "majority"` waits until a majority of replica set members persist the write (durability against rollback). `secondaryPreferred` offloads heavy read/analytics queries to secondaries at the cost of slight replication lag (eventual consistency).

### Advanced
446. **What is the 16 MB BSON document limit and how does it influence schema design?**
     *Answer:* No single MongoDB document can exceed 16 MB. Unbounded arrays (activity logs, comments, followers) must be modeled in a separate collection or bucketed (e.g., 100 events per bucket document).
447. **What is `$facet` in a MongoDB aggregation pipeline?**
     *Answer:* `$facet` runs multiple sub-pipelines in parallel on the same `$match` input—ideal for returning paginated `data` and `totalCount` (or multiple dashboard charts) in a single database round-trip.
448. **What is optimistic concurrency control (OCC) in Mongoose?**
     *Answer:* Using a version key (`__v`) or `optimisticConcurrency: true` in the schema so concurrent `.save()` calls check `{ _id, __v }` and throw `VersionError` if another request modified the document in between.
449. **Why can `$lookup` become a performance bottleneck, and how do you optimize it?**
     *Answer:* `$lookup` performs nested queries per input document; ensure the foreign collection's `foreignField` is indexed, `$match` and `$limit` *before* `$lookup`, and use `$lookup` pipeline syntax to project only needed fields.
450. **What is the difference between Horizontal Sharding and Vertical Scaling in MongoDB?**
     *Answer:* Vertical scaling adds CPU/RAM to existing nodes; Sharding partitions a collection across multiple shards using a **shard key** (chosen for high cardinality and even write distribution to avoid hot shards).
451. **MCQ: Which stage in `explain("executionStats")` indicates a missing index?**
     *A)* `IXSCAN`  *B)* `COLLSCAN`  *C)* `FETCH`  *D)* `PROJECTION_COVERED`
     *Answer:* **B** (`COLLSCAN`).
452. **MCQ: What is the maximum size of a single MongoDB BSON document?**
     *A)* 1 MB  *B)* 4 MB  *C)* 16 MB  *D)* 64 MB
     *Answer:* **C** (`16 MB`).
453. **True or False: Adding more indexes always improves database performance.**
     *Answer:* **False.** Every index slows down writes (`insert`/`update`/`delete`) and consumes RAM.
454. **True or False: In MongoDB, single-document writes are atomic.**
     *Answer:* **True.**
455. **How does `Mongoose` Connection Pooling work?**
     *Answer:* Mongoose maintains a pool of persistent TCP connections (`maxPoolSize`, default 100) to MongoDB so concurrent requests reuse open connections instead of opening a new handshake per query.
456. **What happens if `maxPoolSize` is exhausted under heavy load?**
     *Answer:* Incoming queries wait in a queue until a connection frees up or `waitQueueTimeoutMS` expires and throws a timeout error.
457. **What is the difference between `Model.find().cursor()` and `Model.find()`?**
     *Answer:* `find()` loads all matching documents into a Node array in RAM; `.cursor()` streams documents one-by-one (or in batches), keeping memory usage constant for huge exports/migrations.
458. **Why should you avoid `$where` or `$regex` with leading wildcards on large collections?**
     *Answer:* `$where` executes JS per document (slow + security risk); unanchored `$regex` cannot use B-tree indexes efficiently and forces a collection/index scan.
459. **What is `upsert: true` in `updateOne` / `findOneAndUpdate`?**
     *Answer:* Inserts a new document if no document matches the filter; updates the existing one if a match is found. (Requires a unique index on the filter field to be race-condition safe!)
460. **True or False: `ObjectId` values are roughly ordered by creation time.**
     *Answer:* **True** (the first 4 bytes are a Unix timestamp in seconds).
461. **What is `Denormalization` and when is it worth it?**
     *Answer:* Duplicating a read-heavy value (like `intentScore` on `Company` or `companyName` on `Lead`) to avoid expensive joins on every read, accepting the extra work to keep it in sync on writes.
462. **How do you handle schema migrations in a schemaless database like MongoDB?**
     *Answer:* Add a `schemaVersion` field, write idempotent backfill scripts, and handle missing/legacy fields gracefully in application code (expand-and-contract).
463. **MCQ: Which operator prevents NoSQL injection if an attacker passes `{"$gt": ""}` as a password?**
     *A)* Strict string validation (Joi/Zod)  *B)* `JSON.stringify`  *C)* `helmet`  *D)* `cors`
     *Answer:* **A** (strict schema validation).
464. **What is the difference between `deleteOne` and soft-delete (`isArchived: true`)?**
     *Answer:* `deleteOne` permanently removes the document; soft-delete hides it from normal queries while preserving audit trails and referential integrity.
465. **True or False: `lean()` returns full Mongoose documents with `.save()` methods attached.**
     *Answer:* **False.** `.lean()` returns plain JS objects without Mongoose methods.

---

## Section 15: WebSockets, Security, Testing & System Design (Q466–Q500)

### WebSockets & Real-Time
466. **Compare WebSockets, Server-Sent Events (SSE), and Short/Long Polling.**
     *Answer:*
     - **Short Polling:** Client sends HTTP requests every `N` seconds (wasteful, high latency).
     - **Long Polling:** Server holds HTTP request open until new data arrives, then client reconnects.
     - **SSE (`EventSource`):** Unidirectional (server → client) over standard HTTP; auto-reconnects; great for feeds/notifications.
     - **WebSockets:** Full-duplex bidirectional persistent TCP connection (low overhead, ideal for chat, live collaboration, Socket.IO rooms).
467. **What extra features does `Socket.IO` provide on top of raw `WebSocket`?**
     *Answer:* Automatic reconnection with backoff, rooms/namespaces, event-based messaging, acknowledgments, and HTTP long-polling fallback if WebSockets are blocked by a proxy.
468. **What is a "sticky session" and why does Socket.IO need it when scaled horizontally?**
     *Answer:* Socket.IO's initial handshake uses multiple HTTP requests before upgrading to WebSocket; if those requests hit different servers, the handshake fails with `400 Session ID unknown`. Sticky sessions route a client's requests to the same instance.
469. **How do WebSockets authenticate if browsers don't let `new WebSocket(url)` set custom `Authorization` headers?**
     *Answer:* Pass the JWT in `socket.handshake.auth` (Socket.IO), `Sec-WebSocket-Protocol`, or via an `httpOnly` cookie sent on the upgrade request.
470. **What is backpressure in WebSockets?**
     *Answer:* When the server emits messages faster than a slow client can read them, causing server send buffers to grow and exhaust RAM—mitigated by checking `bufferedAmount` or dropping/coalescing stale updates.

### Authentication & OWASP Security
471. **What are the three parts of a JWT (`header.payload.signature`)?**
     *Answer:*
     1. **Header:** Algorithm (`HS256`/`RS256`) and token type (`JWT`), Base64Url-encoded.
     2. **Payload:** Claims (`sub`, `role`, `iat`, `exp`), Base64Url-encoded (**not encrypted**—anyone can decode it!).
     3. **Signature:** HMAC/RSA signature verifying integrity against tampering.
472. **What is Refresh Token Rotation and why use it?**
     *Answer:* Every time a refresh token is used to get a new access token, a *new* refresh token is issued and the old one is invalidated. If an attacker steals and reuses an old refresh token, the server detects reuse and revokes the entire token family.
473. **Explain CSRF (Cross-Site Request Forgery) and how to prevent it.**
     *Answer:* A malicious site tricks a victim's browser into sending an authenticated request (with cookies attached) to your API. Prevent via `SameSite=Lax/Strict` cookies, anti-CSRF tokens, or `Authorization: Bearer` headers (which browsers don't auto-send).
474. **What is the difference between Authentication (`AuthN`) and Authorization (`AuthZ`)?**
     *Answer:* `AuthN` verifies *who* you are (login/JWT); `AuthZ` verifies *what* you are allowed to do (RBAC/ownership).
475. **Explain the Principle of Least Privilege.**
     *Answer:* Every user, service, and database credential should have only the minimum permissions necessary to perform its job (e.g., `sales_rep` only sees assigned accounts; public registration defaults to lowest role).
476. **What is SSRF (Server-Side Request Forgery)?**
     *Answer:* When an attacker tricks the server into making HTTP requests to internal/metadata URLs (like `http://169.254.169.254` on AWS) via a user-supplied URL. Prevent by allowlisting domains/schemes and blocking private IP ranges.
477. **Why should secrets never be committed to Git, even in private repos?**
     *Answer:* Git history retains secrets permanently even after deletion, and repo leaks/clones expose them; always use `.env` (gitignored) + `.env.example` + platform secret managers.
478. **What is `CORS` (`Access-Control-Allow-Origin`) and is it a server-side or browser-enforced security control?**
     *Answer:* CORS is enforced **by the browser** to stop unauthorized websites from reading responses from your API. It does *not* stop `curl`, Postman, or server-to-server scripts—you still need auth and rate limiting.

### Testing & CI/CD
479. **Explain the Testing Pyramid (Unit vs Integration vs E2E).**
     *Answer:*
     - **Unit (base, most tests):** Fast, isolated tests of pure logic (e.g., `intentScoringService`).
     - **Integration (middle):** Test API routes + middleware + real/in-memory DB (`Supertest` + `mongodb-memory-server`).
     - **E2E (top, fewest tests):** Full browser flows (Playwright/Cypress) testing UI + API together.
480. **What is the difference between a Mock, a Stub, and a Spy in Jest/Vitest?**
     *Answer:* A **Stub** returns canned data; a **Spy** records calls/arguments while optionally calling the real implementation; a **Mock** replaces an entire dependency and asserts expectations on how it was called.
481. **Why is `mongodb-memory-server` great for backend integration tests?**
     *Answer:* It runs a real MongoDB binary in RAM, so Mongoose schemas, unique indexes (`E11000`), and aggregation pipelines behave identically to production without polluting a shared DB or needing Docker in simple setups.
482. **What is Test Isolation and why should tests clean up collections in `beforeEach`/`afterEach`?**
     *Answer:* Each test should pass independently regardless of execution order; shared leftover DB state causes flaky tests.
483. **What should a CI pipeline run on every Pull Request?**
     *Answer:* Linting (ESLint/Prettier), unit & integration tests, build check (`vite build`), and dependency vulnerability audit (`npm audit`).

### System Design & Architecture
484. **Explain the CAP Theorem.**
     *Answer:* In a distributed data store during a Network Partition (**P**), you must choose between **Consistency** (**C** — every read receives the most recent write) and **Availability** (**A** — every request receives a non-error response).
485. **Compare Cache-Aside (Lazy Loading) vs Write-Through caching.**
     *Answer:*
     - **Cache-Aside:** App checks Redis; on miss, reads DB and populates Redis. Simple, only caches what's read, but first read is a miss and stale data possible until TTL expires.
     - **Write-Through:** App writes to Redis and DB together. Cache is always fresh, but adds write latency and caches infrequently read data.
486. **What is Cache Stampede (Thundering Herd) and how do you prevent it?**
     *Answer:* When a hot cache key expires and hundreds of concurrent requests hit the DB simultaneously. Prevent via mutex/single-flight locking, probabilistic early expiration, or background refresh.
487. **When should you use a Message Queue (RabbitMQ / SQS / BullMQ) instead of synchronous HTTP calls?**
     *Answer:* For slow or bursty tasks that don't need an immediate response in the HTTP request—emails, PDF generation, webhook ingestion, analytics aggregation, and retryable background jobs.
488. **What is a Dead-Letter Queue (DLQ)?**
     *Answer:* A secondary queue where messages that fail processing after `N` retries are moved for inspection/alerting instead of blocking the main queue forever.
489. **Explain Horizontal Scaling vs Vertical Scaling.**
     *Answer:* Vertical = bigger machine (more CPU/RAM, hits hardware ceiling). Horizontal = more machines behind a load balancer (requires stateless app servers and externalized session/cache/socket state).
490. **What is a Circuit Breaker pattern?**
     *Answer:* If a downstream dependency (like an LLM API) fails repeatedly, the circuit breaker "opens" and fails fast for a cooldown period instead of piling up timeouts and cascading failures, then tests recovery ("half-open").
491. **What is Graceful Degradation?**
     *Answer:* Designing non-critical features (like AI summaries or analytics widgets) so that if they fail, the core application (CRM CRUD, auth, tracking) continues working smoothly.
492. **Compare Reverse Proxy vs Load Balancer vs API Gateway.**
     *Answer:* A **Reverse Proxy** forwards client requests to backend servers (TLS termination, compression). A **Load Balancer** distributes traffic across multiple instances with health checks. An **API Gateway** adds API-level concerns: auth, rate limiting, routing, and request transformation.
493. **What is Blue-Green Deployment vs Canary Deployment?**
     *Answer:* **Blue-Green** runs two identical environments and switches 100% of traffic from old (Blue) to new (Green) for instant rollback. **Canary** shifts a small percentage (e.g., 5%) of traffic to the new version first to monitor errors before full rollout.
494. **MCQ: Which HTTP status code should a health check endpoint return when MongoDB is disconnected?**
     *A)* `200 OK`  *B)* `301 Moved`  *C)* `503 Service Unavailable`  *D)* `404 Not Found`
     *Answer:* **C** (`503 Service Unavailable`).
495. **MCQ: Which caching strategy only caches data when it is actually requested?**
     *A)* Write-Through  *B)* Cache-Aside  *C)* Write-Behind  *D)* Read-Through
     *Answer:* **B** (`Cache-Aside`).
496. **True or False: JWT payloads are encrypted by default so users cannot read their contents.**
     *Answer:* **False.** Standard JWTs are Base64Url-*encoded* (readable by anyone), not encrypted (use JWE for encryption).
497. **True or False: Horizontal scaling works seamlessly even if you store user sessions in Node.js process memory.**
     *Answer:* **False.** In-memory sessions break across multiple instances unless you use sticky sessions or externalize state to Redis/DB.
498. **What is the difference between Latency and Throughput?**
     *Answer:* **Latency** is the time for a single request to complete (ms); **Throughput** is the number of requests handled per unit time (RPS).
499. **How do you prevent duplicate webhook or event processing in any distributed system?**
     *Answer:* Store a unique idempotency key (`eventId`) with a unique database constraint or Redis `SET NX` and ignore/return `200` on duplicates.
500. **Final Interview Question: How do you decide whether to optimize a slow endpoint with an index, a cache, or a queue?**
     *Answer:* Profile first! If the DB query is scanning too many docs → **add an index**. If the same expensive read is repeated frequently → **add a cache (Redis)**. If the work is a slow write/side-effect the user doesn't need to wait for → **offload to a queue**.
