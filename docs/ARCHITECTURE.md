# MarketPulse: High-Level Architecture

> Build. Analyze. Prioritize. Convert.

These diagrams use Mermaid, which GitHub and VS Code (with a Mermaid preview extension) render directly.

---

## 1. System Context

Who and what talks to MarketPulse.

```mermaid
flowchart LR
    subgraph Users["Internal users (JWT-authenticated)"]
        A[Admin]
        SM[Sales Manager]
        SR[Sales Rep]
        MM[Marketing Manager]
    end

    V["Prospect / Visitor<br/>(e.g. ABC Jewellery staff)"]

    subgraph MP["MarketPulse platform"]
        FE["React SPA<br/>(dashboard app)"]
        BE["Express API<br/>+ Socket.IO"]
        DB[("MongoDB Atlas")]
    end

    DEMO["Demo website<br/>'JewelERP' + tracker.js"]
    LLM["LLM API<br/>(optional, AI features)"]

    A & SM & SR & MM -->|HTTPS| FE
    FE -->|REST + WebSocket| BE
    V -->|browses| DEMO
    DEMO -->|"POST /api/track (public, site key)"| BE
    BE --> DB
    BE -.->|summaries, NL search| LLM
```

---

## 2. Container / Component View

```mermaid
flowchart TB
    subgraph Client["frontend/ (React + Vite + Tailwind)"]
        direction TB
        R["React Router<br/>ProtectedRoute + RoleGuard"]
        CTX["AuthContext · SocketContext · Toasts"]
        PAGES["Pages: Dashboard · Companies · CompanyDetail · Contacts · Leads<br/>Campaigns · CampaignDetail · Tasks · Notifications · Users · Profile"]
        UI["Reusable UI: DataTable · Pagination · SearchInput (debounced)<br/>FilterBar · Modal · FormField · StatCard · Charts (Recharts) · Badge"]
        API["api/ (Axios instance + JWT interceptor)"]
        R --> PAGES --> UI
        PAGES --> API
        CTX --- PAGES
    end

    subgraph Demo["demo-site/ (static HTML or small React app)"]
        DP["Home · Product · Pricing · About · Contact · Brochure"]
        TR["tracker.js<br/>visitorId (localStorage) · sessionId (sessionStorage)<br/>eventId (UUID) · utm_campaign"]
        DP --> TR
    end

    subgraph Server["backend/ (Node + Express)"]
        direction TB
        MW["Middleware: helmet · cors · rateLimit · authenticate (JWT)<br/>authorize(roles) · validate (Joi/Zod) · validateObjectId · errorHandler"]
        RT["routes/"]
        CT["controllers/ (HTTP in/out only)"]
        SV["services/ (business logic)"]
        subgraph Services[" "]
            S1[authService]
            S2[companyService]
            S3[leadService]
            S4[activityService]
            S5["intentScoringService"]
            S6[campaignService]
            S7["analyticsService<br/>(aggregation pipelines)"]
            S8[taskService]
            S9["notificationService"]
            S10["aiService (optional)"]
        end
        IO["Socket.IO server<br/>JWT handshake · room per userId"]
        JOB["Scheduler (node-cron)<br/>overdue tasks · due-soon reminders"]
        MD["models/ (Mongoose schemas)"]
        MW --> RT --> CT --> SV
        SV --- Services
        Services --> MD
        S9 --> IO
        JOB --> S8 & S9
    end

    DB[("MongoDB<br/>users · companies · contacts · leads · activities<br/>campaigns · campaignaccounts · tasks · notifications")]

    API -->|REST /api/*| MW
    CTX <-->|WebSocket| IO
    TR -->|"POST /api/track"| MW
    MD --> DB
```

---

## 3. Core Flow: Visitor Activity → Intent Score → Notification

```mermaid
sequenceDiagram
    autonumber
    participant V as Visitor (demo site)
    participant T as tracker.js
    participant API as POST /api/track
    participant AS as activityService
    participant IS as intentScoringService
    participant DB as MongoDB
    participant NS as notificationService
    participant IO as Socket.IO
    participant FE as Sales Rep (React)

    V->>T: opens /pricing
    T->>API: {eventId, siteKey, visitorId, sessionId, type:"pricing_view", page, utm}
    API->>AS: validate + resolve companyId (visitor→company map)
    AS->>DB: insert Activity (unique index on eventId)
    alt duplicate eventId
        DB-->>AS: E11000 duplicate key
        AS-->>API: 200 {duplicate:true}, no rescore
    else new event
        AS->>IS: recalculate(companyId)
        IS->>DB: aggregate activities by type for company
        IS->>DB: update company {intentScore, intentLevel, scoreBreakdown}
        alt level crossed into HIGH
            IS->>NS: notify(owner + managers, "High-intent account")
            NS->>DB: insert Notification
            NS->>IO: emit to room user:{id}
            IO-->>FE: toast + bell badge update
        end
        AS-->>API: 201 Created
    end
```

**Contact-form flow:** a `contact_submit` event also upserts a Contact and creates a Lead
(status `New`, source `website`, campaign attribution from `utm_campaign`). It then notifies the
company owner, or the managers if nobody owns the company.

---

## 4. Intent Scoring Rules (backend, `services/intentScoringService.js`)

| Event type            | Points | Counting rule (anti-inflation)                       |
|-----------------------|-------:|------------------------------------------------------|
| `home_view`           | +5     | once per session                                     |
| `product_view`        | +10    | once per session                                     |
| `pricing_view`        | +20    | once per session                                     |
| `brochure_download`   | +15    | once per session                                     |
| `contact_submit`      | +30    | once per session                                     |
| `repeat_visit`        | +10    | each new session after the first (server-detected)   |

```
rawScore     = Σ points over distinct (sessionId, eventType) pairs
intentScore  = min(rawScore, 100)
intentLevel  = score >= 70 ? "High" : score >= 40 ? "Medium" : "Low"
```

Duplicate protection has two layers:
1. A **client-generated `eventId` (UUID)** with a unique index, so retries and double-fires are ignored.
2. **Per-session dedupe**, so refreshing a page in the same session adds no extra points.

`scoreBreakdown` is stored on the company, for example `[{type:"pricing_view", count:2, points:40}]`,
so the Company Details page can show where the score came from.

---

## 5. Data Model (ER Diagram)

```mermaid
erDiagram
    USER ||--o{ USER : "manages (managerId)"
    USER ||--o{ COMPANY : "owns (ownerId)"
    USER ||--o{ LEAD : "assigned (assignedTo)"
    USER ||--o{ TASK : "assigned (assignedTo)"
    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ CAMPAIGN : "creates (createdBy)"

    COMPANY ||--o{ CONTACT : has
    COMPANY ||--o{ LEAD : has
    COMPANY ||--o{ ACTIVITY : generates
    COMPANY ||--o{ CAMPAIGN_ACCOUNT : "targeted in"
    CAMPAIGN ||--o{ CAMPAIGN_ACCOUNT : targets
    CAMPAIGN ||--o{ LEAD : "attributed to"
    CONTACT ||--o{ LEAD : "primary contact"
    LEAD ||--o{ TASK : "follow-ups"
    COMPANY ||--o{ TASK : "related to"

    USER {
        ObjectId _id
        string name
        string email UK
        string passwordHash "select:false"
        enum role "admin|sales_manager|sales_rep|marketing_manager"
        ObjectId managerId FK
        bool isActive
    }
    COMPANY {
        ObjectId _id
        string name
        string website UK
        string industry
        string city
        string country
        number employeeCount
        number annualRevenue
        enum size "Small|Medium|Large"
        enum status "Prospect|Customer|Inactive"
        number intentScore
        enum intentLevel "Low|Medium|High"
        array scoreBreakdown
        ObjectId ownerId FK
        bool isArchived
    }
    CONTACT {
        ObjectId _id
        string firstName
        string lastName
        string email
        string phone
        string designation
        ObjectId companyId FK
    }
    LEAD {
        ObjectId _id
        string title
        ObjectId companyId FK
        ObjectId contactId FK
        ObjectId assignedTo FK
        ObjectId campaignId FK
        enum status "New..Converted|Lost"
        number dealValue
        enum source "website|manual|campaign"
        array notes "{text, by, at}"
        array statusHistory "{from, to, by, at}"
        date convertedAt
    }
    ACTIVITY {
        ObjectId _id
        string eventId UK
        ObjectId companyId FK
        string visitorId
        string sessionId
        enum type
        string page
        ObjectId campaignId FK
        object metadata
        date occurredAt
    }
    CAMPAIGN {
        ObjectId _id
        string name
        string description
        object audience "industry, location, minIntent, sizes[]"
        date startDate
        date endDate
        enum status "Draft|Active|Completed|Archived"
        number targetConversions
        ObjectId createdBy FK
    }
    CAMPAIGN_ACCOUNT {
        ObjectId _id
        ObjectId campaignId FK
        ObjectId companyId FK
        enum stage "targeted|engaged|converted"
    }
    TASK {
        ObjectId _id
        string title
        ObjectId assignedTo FK
        ObjectId createdBy FK
        ObjectId companyId FK
        ObjectId leadId FK
        date dueDate
        enum status "Pending|In Progress|Completed|Overdue"
        bool reminderSent
    }
    NOTIFICATION {
        ObjectId _id
        ObjectId userId FK
        enum type
        string message
        string link
        bool isRead
    }
```

### Key indexes
| Collection        | Index                                                                 | Why                                |
|-------------------|-----------------------------------------------------------------------|------------------------------------|
| users             | `{email:1}` unique                                                    | login                              |
| companies         | `{name:"text"}`, `{industry:1, country:1, size:1, status:1}`, `{intentScore:-1}`, `{ownerId:1}` | search, filter, sort, scoping |
| contacts          | `{companyId:1}`, `{email:1}`                                          | company contact list, lookup        |
| leads             | `{assignedTo:1, status:1}`, `{companyId:1}`, `{campaignId:1}`, `{createdAt:-1}` | rep views, analytics      |
| activities        | `{eventId:1}` unique, `{companyId:1, occurredAt:-1}`, `{companyId:1, sessionId:1, type:1}` | dedupe, timeline, scoring |
| campaignaccounts  | `{campaignId:1, companyId:1}` unique                                  | no duplicate targeting              |
| tasks             | `{assignedTo:1, status:1, dueDate:1}`                                 | pending/overdue lists               |
| notifications     | `{userId:1, isRead:1, createdAt:-1}`                                  | bell + history                      |

---

## 6. Role-Based Access Matrix

| Resource / action             | Admin | Sales Manager           | Sales Rep              | Marketing Manager |
|-------------------------------|:-----:|:-----------------------:|:----------------------:|:-----------------:|
| Manage users / roles          | ✅    | ❌ (view own team)      | ❌                     | ❌                |
| Companies: view               | all   | all                     | assigned only          | all               |
| Companies: create/edit        | ✅    | ✅                      | ❌ (notes only)        | ❌                |
| Companies: assign owner       | ✅    | ✅ (to own reps)        | ❌                     | ❌                |
| Contacts CRUD                 | ✅    | ✅                      | on assigned companies  | view              |
| Leads: view                   | all   | team's leads            | assigned only          | campaign leads    |
| Leads: assign                 | ✅    | ✅                      | ❌                     | ❌                |
| Leads: update status / notes  | ✅    | ✅                      | assigned only          | ❌                |
| Activities timeline           | ✅    | ✅                      | assigned companies     | ✅                |
| Campaigns CRUD                | ✅    | view                    | ❌                     | ✅                |
| Tasks                         | all   | team                    | own                    | own               |
| Dashboard scope               | org   | team + sales charts     | personal               | marketing charts  |

The backend enforces this in two places:
- `authorize(...roles)` decides who may call a route.
- A **`scopeQuery(user)`** helper in each service adds `{ownerId}`, `{assignedTo}` or `{assignedTo: {$in: teamIds}}` filters to every read. Hiding buttons in the UI is not enough.

---

## 7. Deployment View

```mermaid
flowchart LR
    U[Browser] -->|HTTPS| VF["Vercel / Netlify<br/>React SPA + demo-site"]
    U -->|"HTTPS + WSS"| RN["Render / Railway<br/>Node API + Socket.IO<br/>(long-running process)"]
    VF -.->|VITE_API_URL| RN
    RN -->|MONGO_URI| AT[("MongoDB Atlas<br/>M0 free cluster")]
    RN -.->|LLM_API_KEY| LLM[LLM API]
```

> Socket.IO needs a long-running server, so host the backend on Render or Railway, **not** on Vercel serverless functions.
