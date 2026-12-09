# MarketPulse — Architecture

> **Document status:** Proposed target-state architecture. This document is derived from the MarketPulse project brief. It describes the system that should be built; it does not claim that the application modules are already implemented in this repository.

## 1. System overview

MarketPulse is a MERN-based B2B sales and marketing intelligence application. It gives sales and marketing teams one place to manage target companies, contacts, leads, website engagement, buying intent, campaigns, follow-up tasks, notifications, and performance analytics.

The design separates the React user interface, Express API, domain/business services, MongoDB persistence, and real-time notification delivery. A small demonstration ERP website sends visitor events to the same backend so that the platform can build an activity timeline and calculate an account-level buying-intent score.

## 2. Architecture goals

- Keep presentation, HTTP routing, business rules, and persistence responsibilities separate.
- Enforce authentication and role-based authorization on the server for every protected resource.
- Make the backend the source of truth for lead status, campaign targeting, activity processing, and intent scores.
- Use MongoDB references for relationships between companies, contacts, leads, activities, campaigns, tasks, and users.
- Use REST APIs for normal application operations and Socket.IO for live notification delivery.
- Use database-backed analytics rather than hard-coded dashboard values.
- Keep the initial visitor-tracking workflow educational and explicit: visitors can be associated with a demo company or visitor/session identifier. Commercial-grade anonymous company identification is out of scope.

## 3. High-level architecture

![MarketPulse high-level architecture](high-level-diagram.svg)

Editable diagram source: [high-level-diagram.mmd](high-level-diagram.mmd).

```mermaid
flowchart TB
    subgraph Users[Application users]
      Admin[Admin]
      SalesMgr[Sales Manager]
      SalesRep[Sales Representative]
      MarketingMgr[Marketing Manager]
    end

    subgraph Client[Client layer]
      React["React SPA<br/>React Router · Reusable UI · Charts"]
      DemoSite["Demonstration ERP website<br/>Page views · Downloads · Enquiries"]
    end

    subgraph Server[Node.js / Express application]
      API[REST API routes]
      Middleware["JWT authentication · RBAC<br/>Validation · Error handling"]
      Controllers[Controllers]
      Services["Domain services<br/>Accounts · Contacts · Leads · Activities · Scoring<br/>Campaigns · Analytics · Tasks"]
      Socket[Socket.IO notification gateway]
    end

    subgraph Data[Data layer]
      Mongo[("MongoDB<br/>Users · Companies · Contacts · Leads<br/>Activities · Campaigns · Tasks · Notifications")]
    end

    Users --> React
    React <-->|HTTPS JSON| API
    DemoSite -->|Visitor events| API
    API --> Middleware --> Controllers --> Services
    Services <-->|Mongoose| Mongo
    Services --> Socket
    Socket -->|Live updates| React
```

### 3.1 Main components

| Component | Responsibility |
|---|---|
| React application | Login, protected pages, role-aware navigation, forms, company/contact/lead/campaign/task screens, dashboards, and notification UI. |
| Demonstration ERP website | A small fictional product website that emits page-visit, brochure-download, and enquiry events. |
| Express REST API | Exposes the application's resource endpoints and validates incoming requests. |
| Authentication and authorization middleware | Verifies JWTs, loads the authenticated user context, and checks role/resource permissions. |
| Controllers | Translate HTTP requests into service calls and map results/errors to HTTP responses. |
| Domain services | Contain business rules for accounts, leads, activities, scoring, campaigns, analytics, tasks, and notifications. |
| Mongoose models | Define collection schemas, validation, references, timestamps, and indexes. |
| MongoDB | Stores application users and business records. |
| Socket.IO gateway | Delivers live notifications to the relevant authenticated users; notification history remains in MongoDB. |

## 4. Actors and authorization model

| Role | Intended access |
|---|---|
| **Admin** | Manage users and roles; view all companies, leads, campaigns, application analytics, and system settings. |
| **Sales Manager** | View accounts, manage representatives, assign accounts/leads, monitor team conversion, and view sales analytics. |
| **Sales Representative** | Work with assigned companies and leads, record interactions/notes, update lead status, and manage follow-up tasks. |
| **Marketing Manager** | Create campaigns, define target audiences, select companies, and review marketing performance. |

The frontend may hide unavailable actions for usability, but backend authorization is mandatory. Authorization should check both the user's role and the user's relationship to the requested record (for example, whether a sales representative is assigned to a lead).

## 5. Core business workflows

### 5.1 Account and lead workflow

1. An authorized user creates a company account.
2. Contacts are associated with that company.
3. A lead is associated with a company and, where applicable, a contact.
4. A sales manager assigns the lead to a sales representative.
5. The representative updates the lead stage, records notes/interactions, and schedules follow-ups.
6. Managers review conversion and pipeline metrics through analytics endpoints.

Lead stages defined in the brief: `New`, `Contacted`, `Qualified`, `Proposal`, `Negotiation`, `Converted`, and `Lost`.

### 5.2 Visitor activity and intent workflow

1. A visitor opens a tracked page on the demonstration ERP website or performs a tracked action.
2. The demo site sends an event to `POST /api/activities` with an event type, page, timestamp/session information, and the demo company or visitor association.
3. The backend validates the event and prevents the same event from being processed twice.
4. The activity is stored in MongoDB and added to the company's activity timeline.
5. The intent-scoring service recalculates the company's score on the backend and stores the normalized result.
6. If the score meets the high-intent threshold, the backend may create a notification record and emit a Socket.IO event to authorized users.

The initial educational version uses simulated company identities or a demonstration form. It does not require IP-based company enrichment.

### 5.3 Campaign workflow

1. A marketing manager defines campaign criteria such as industry, location, minimum intent score, and company size.
2. The backend selects matching companies and records the campaign-to-company associations.
3. Campaign performance is derived from related contacts, enquiries, and converted leads.
4. The campaign dashboard reads aggregated values from backend analytics endpoints.

Email delivery and advertising integrations are not required for the initial educational implementation; engagement may be simulated or recorded through the demonstration site.

### 5.4 Tasks and notifications workflow

Tasks are assigned to users and can be associated with a company or lead. The backend stores due dates and task status. Important events (such as a new assignment, high-intent account, lead-stage change, approaching task deadline, or campaign target) create persistent notification records. Socket.IO sends live updates to connected, authorized users.

## 6. Data architecture

The initial design uses the following MongoDB collections. Use ObjectId references where records belong to another collection, and enable Mongoose timestamps for created/updated dates.

| Collection | Purpose and important relationships |
|---|---|
| `Users` | Application accounts, password hash, role, and profile data. Referenced by assignments, task ownership, campaign creators, and notifications. |
| `Companies` | Target business accounts, company profile, status, and current intent score. Parent record for contacts, leads, and activities. |
| `Contacts` | People associated with one company. |
| `Leads` | Sales opportunities associated with a company and optionally a contact; assigned to a sales representative. |
| `Activities` | Website events associated with a company or visitor/session identity. |
| `Campaigns` | Campaign definition, target criteria, dates, status, and creator. |
| `CampaignAccounts` | Join collection linking campaigns to selected companies. |
| `Tasks` | Follow-up work associated with a user and optionally a company or lead. |
| `Notifications` | Persistent notification records addressed to users. |

### 6.1 Relationship summary

- One company can have many contacts, leads, and activity records.
- A lead belongs to a company and may reference a contact; it is assigned to a user.
- A campaign can target many companies, and a company can belong to many campaigns. `CampaignAccounts` represents this many-to-many relationship.
- A task is assigned to a user and may reference a company or lead.
- A notification is addressed to a user and may reference the record that caused it.

The schema must validate required fields, enum values, referenced ObjectIds, and business constraints. Add indexes for common lookups such as company name, industry, location, status, intent score, lead status, assignee, activity company/timestamp, campaign status, task assignee/due date, and notification recipient/read state.

## 7. Intent-scoring rules

The initial scoring weights from the project brief are:

| Activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visit | +10 |

The backend sums eligible activity points and normalizes the final score to a maximum of 100. The score classification is:

| Normalized score | Classification |
|---:|---|
| 0–39 | Low Intent |
| 40–69 | Medium Intent |
| 70–100 | High Intent |

The scoring service should be idempotent: retrying the same event must not increase the score twice. A stable event identifier or equivalent deduplication key should be checked before applying a score. The score breakdown should be available in company details so users can understand how the total was calculated.

## 8. API and service boundaries

The backend exposes REST resources under `/api`. The project brief identifies these initial endpoints:

| Resource | Initial endpoints |
|---|---|
| Authentication | `POST /api/auth/register`, `POST /api/auth/login` |
| Users | `GET /api/users` |
| Companies | `GET /api/companies`, `POST /api/companies`, `GET /api/companies/:id`, `PUT /api/companies/:id`, `DELETE /api/companies/:id` |
| Contacts | `GET /api/contacts`, `POST /api/contacts` |
| Leads | `GET /api/leads`, `POST /api/leads`, `PUT /api/leads/:id` |
| Activities | `GET /api/activities`, `POST /api/activities` |
| Campaigns | `GET /api/campaigns`, `POST /api/campaigns` |
| Tasks | `GET /api/tasks`, `POST /api/tasks` |
| Notifications | `GET /api/notifications` |
| Analytics | `GET /api/analytics/dashboard` |

Additional endpoints can be added for profile updates, password changes, contact/lead/task updates, campaign maintenance, and record details as needed. Keep route definitions thin: routes map URLs to middleware and controllers; controllers call services; services implement business rules and use models/repositories.

## 9. Security and reliability boundaries

- Hash passwords with bcrypt; never store or return plaintext passwords.
- Verify JWTs on protected backend routes. The frontend route guard is not a security boundary.
- Apply role-based and record-level authorization on reads and writes.
- Validate and sanitize request bodies, query parameters, and path identifiers.
- Keep MongoDB credentials, JWT secrets, and other configuration in environment variables; commit only a safe `.env.example`.
- Return safe error messages and use centralized error handling with appropriate HTTP status codes.
- Prevent duplicate activity processing and unauthorized changes to another user's records.
- Use server-side pagination and database indexes for list endpoints.
- Persist notifications before attempting real-time delivery so disconnected users can retrieve them later.

## 10. Proposed code organization

```text
DATA-ENG/
├── frontend/
│   └── src/
│       ├── app/                 # router and application setup
│       ├── components/          # shared UI components
│       ├── features/            # companies, contacts, leads, campaigns, tasks
│       ├── pages/               # route-level pages
│       ├── services/             # API client and feature API modules
│       ├── hooks/
│       └── utils/
├── backend/
│   ├── config/                  # database and app configuration
│   ├── models/                  # Mongoose schemas
│   ├── routes/                  # REST route definitions
│   ├── controllers/             # HTTP request/response handling
│   ├── middleware/              # auth, RBAC, validation, errors
│   ├── services/                # domain logic and scoring
│   ├── sockets/                 # Socket.IO setup and events
│   ├── utils/
│   ├── app.js
│   └── server.js
├── docs/
└── README.md
```

This is a recommended structure, not a description of files currently present in the repository.

## 11. Architecture decisions still to finalize

The brief defines the required capabilities and core stack but does not prescribe every implementation detail. Confirm these during development: token transport/storage strategy, exact Mongoose field schemas, pagination response format, visitor event identity/deduplication key, deployment host, production logging/monitoring, and whether the demo website is a separate frontend package or a route within the React application.