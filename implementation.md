# MarketPulse — Implementation Plan

> **Document status:** Planned implementation guide based on the project brief. The steps below are recommendations for building and verifying the application; they are not a claim that the features are already implemented.

## 1. Delivery approach

Build the application incrementally. Complete and test each backend capability before integrating its React screens. Keep business rules on the backend, use MongoDB as the source of truth, and commit work in small, reviewable changes.

The required stack is:

- **Frontend:** React.js, JavaScript, HTML5, CSS3, Tailwind CSS or Bootstrap, React Router, Axios or Fetch API, and Recharts or Chart.js.
- **Backend:** Node.js, Express.js, REST APIs, JWT authentication, bcrypt, and Mongoose.
- **Database:** MongoDB (local installation or MongoDB Atlas).
- **Supporting tools:** Git/GitHub and Postman. Socket.IO is required for real-time notifications. Multer may be used where file uploads are needed.

## 2. Suggested repository layout

```text
DATA-ENG/
├── frontend/
│   ├── public/
│   └── src/
│       ├── app/                 # app entry and route configuration
│       ├── components/          # reusable buttons, tables, modals, forms
│       ├── features/
│       │   ├── auth/
│       │   ├── companies/
│       │   ├── contacts/
│       │   ├── leads/
│       │   ├── activities/
│       │   ├── campaigns/
│       │   ├── tasks/
│       │   ├── notifications/
│       │   └── analytics/
│       ├── pages/
│       ├── services/            # shared API client and endpoint modules
│       ├── hooks/
│       └── utils/
├── backend/
│   ├── config/
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── services/
│   ├── sockets/
│   ├── utils/
│   ├── app.js
│   └── server.js
├── docs/
├── architecture.md
├── implementation.md
├── high-level-diagram.mmd
├── high-level-diagram.svg
└── README.md
```

The top-level documentation files are shown here for convenience. A team may move them into `docs/` if it updates the README links accordingly.

## 3. Implementation milestones

### Milestone 1 — Requirements, UI planning, and data design

1. Confirm the four roles and the permissions for each screen and API.
2. Sketch the login, dashboard, company, company-detail, contact, lead, campaign, task, notification, user-management, and profile pages.
3. Design the Mongoose collections and references before implementing CRUD routes.
4. Agree on lead and task status enums, validation rules, API response shape, and pagination conventions.
5. Review the high-level architecture and diagram with the team.

**Done when:** the page flow, authorization matrix, collection design, and initial API contract are documented.

### Milestone 2 — Project setup and shared foundations

1. Create `frontend/` and `backend/` applications.
2. Configure the Express app, JSON parsing, CORS for the known frontend origin, centralized error handling, and a health-check route.
3. Configure the MongoDB connection and Mongoose model conventions.
4. Create a shared frontend API client with a consistent base URL and error handling.
5. Add environment-variable examples and ensure secrets are excluded from Git.

**Done when:** the frontend can call the backend health route and the backend can connect to the development database.

### Milestone 3 — Authentication and role-based access

1. Create the `User` schema with validated email, password hash, role, profile fields, and timestamps.
2. Implement registration and login controllers/services.
3. Hash new passwords with bcrypt and compare hashes at login.
4. Issue a JWT after successful login; validate it in backend authentication middleware.
5. Implement role authorization middleware and record-level access checks.
6. Add protected React routes and role-aware navigation for user experience.
7. Add profile and password-change functionality.

**Done when:** valid users can register/login, invalid credentials are rejected, protected APIs reject unauthenticated requests, and each role can access only permitted operations.

### Milestone 4 — Company and contact management

1. Implement Company and Contact Mongoose schemas with required-field validation and references.
2. Add company create, list, detail, update, and delete/archive operations.
3. Add server-side search, filters, sorting, and pagination for companies.
4. Implement contact create, list, update, delete, and company association.
5. Build React tables and forms with validation, loading states, empty states, and error/success messages.

**Done when:** company and contact records persist in MongoDB and all listing controls use backend data.

### Milestone 5 — Lead management and follow-up tasks

1. Define the Lead schema with company, optional contact, assignee, status, notes, and timestamps.
2. Implement lead creation, assignment, listing, detail, and status updates.
3. Enforce the lead stages: `New`, `Contacted`, `Qualified`, `Proposal`, `Negotiation`, `Converted`, and `Lost`.
4. Define the Task schema with assignee, optional company/lead references, due date, and status.
5. Implement task create, assign, list, update, completion, pending, and overdue views.
6. Add role- and assignment-aware React screens.

**Done when:** representatives can manage their assigned leads and follow-ups, and managers can review the records allowed by their role.

### Milestone 6 — Website activity tracking and intent scoring

1. Build the demonstration ERP website with home, product, pricing, about, contact, and brochure-download pages.
2. Define a consistent activity payload containing event type, page, timestamp, session identifier, and demo company or visitor association.
3. Implement `POST /api/activities` and validate the event type and association.
4. Add a stable event identifier or equivalent deduplication mechanism so retried events are processed once.
5. Persist the event and update the relevant company's score in a backend service.
6. Apply the initial point weights and cap the final normalized score at 100.
7. Expose the activity timeline and score breakdown in company details.
8. Trigger a high-intent notification when the company crosses into the high-intent classification.

**Done when:** the demonstration site sends events, the activity timeline updates, duplicate events do not add points twice, and the backend returns the expected score/classification.

### Milestone 7 — Marketing campaigns

1. Define Campaign and CampaignAccount schemas.
2. Implement campaign create, list, detail, update, archive/delete, and status handling.
3. Implement audience filters for target industry, location, minimum intent score, and company size.
4. Save the selected campaign-company relationships.
5. Aggregate targeted companies, targeted contacts, enquiries, converted leads, and conversion rate.
6. Build campaign creation and performance screens.

**Done when:** audience selection is performed from database records and campaign metrics reflect related records rather than hard-coded values.

### Milestone 8 — Analytics dashboard

1. Implement `GET /api/analytics/dashboard` and any supporting analytics endpoints.
2. Use MongoDB aggregation pipelines for counts, groupings, and time-based summaries.
3. Return total companies, contacts, leads, high-intent accounts, active campaigns, converted leads, conversion rate, and revenue pipeline.
4. Build charts for leads by status, companies by industry, monthly lead generation, campaign performance, high-intent companies, and representative performance.
5. Apply role-specific filters so users see only authorized data.

**Done when:** dashboard metrics and charts are based on MongoDB records and update when the underlying data changes.

### Milestone 9 — Persistent and real-time notifications

1. Define the Notification schema with recipient, event type, message/metadata, related-record reference, read state, and timestamps.
2. Generate notification records for the events in the project brief: high-intent company, lead assignment, approaching task due date, lead-stage change, and campaign target reached.
3. Configure Socket.IO on the server and authenticate socket connections.
4. Emit events to the intended user's channel/room only.
5. Add a React notification view that loads persisted notifications and updates when socket events arrive.

**Done when:** connected users receive live updates and users who were offline can still retrieve the stored notification history.

### Milestone 10 — Testing, deployment, and demonstration

1. Test API endpoints independently with Postman.
2. Test form validation, loading/error states, protected routes, and role-based UI behaviour.
3. Test authorization at the backend even when requests bypass the frontend.
4. Test activity deduplication, score capping, score classification, and notification triggers.
5. Test dashboard aggregates against known database fixtures.
6. Fix defects, document setup/API usage, and prepare `.env.example` without secrets.
7. Deploy the frontend, backend, and database using the hosting choices approved by the team.
8. Prepare screenshots, a walkthrough, and a demo video.

**Done when:** required user journeys pass, no secrets are committed, and the team can explain the database, API boundaries, scoring rules, and access-control decisions.

## 4. Initial API checklist

These routes are the starting set from the project brief. Add update/detail/delete endpoints as required by the UI and the final API contract.

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/auth/register` | Register a user |
| `POST` | `/api/auth/login` | Authenticate a user |
| `GET` | `/api/users` | List users (admin/authorized access only) |
| `GET` | `/api/companies` | List/search/filter companies |
| `POST` | `/api/companies` | Create a company |
| `GET` | `/api/companies/:id` | Get company details |
| `PUT` | `/api/companies/:id` | Update a company |
| `DELETE` | `/api/companies/:id` | Delete/archive a company |
| `GET` | `/api/contacts` | List contacts |
| `POST` | `/api/contacts` | Create a contact |
| `GET` | `/api/leads` | List authorized leads |
| `POST` | `/api/leads` | Create a lead |
| `PUT` | `/api/leads/:id` | Update a lead |
| `GET` | `/api/activities` | List authorized activity records |
| `POST` | `/api/activities` | Record a visitor event |
| `GET` | `/api/campaigns` | List campaigns |
| `POST` | `/api/campaigns` | Create a campaign |
| `GET` | `/api/tasks` | List authorized tasks |
| `POST` | `/api/tasks` | Create a task |
| `GET` | `/api/notifications` | Get the current user's notifications |
| `GET` | `/api/analytics/dashboard` | Get dashboard analytics |

## 5. Suggested model fields

The exact schemas should be reviewed before implementation. The following captures the minimum domain information described in the brief.

| Model | Suggested fields |
|---|---|
| User | `name`, `email` (unique), `passwordHash`, `role`, `profile`, timestamps |
| Company | `name`, `website`, `industry`, `location`, `employeeCount`, `annualRevenue`, `size`, `status`, `intentScore`, timestamps |
| Contact | `firstName`, `lastName`, `email`, `phone`, `designation`, `companyId`, timestamps |
| Lead | `companyId`, `contactId`, `assignedTo`, `status`, `notes`, `estimatedValue`, timestamps |
| Activity | `companyId` or `visitorId`, `eventId`, `eventType`, `page`, `timestamp`, `sessionId`, `metadata` |
| Campaign | `name`, `description`, `targetCriteria`, `startDate`, `endDate`, `status`, `createdBy`, timestamps |
| CampaignAccount | `campaignId`, `companyId`, association/engagement metadata |
| Task | `title`, `description`, `assignedTo`, `companyId`, `leadId`, `dueDate`, `status`, timestamps |
| Notification | `recipientId`, `type`, `message`, `relatedRecord`, `readAt`, timestamps |

## 6. Intent scoring implementation reference

| Event | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visit | +10 |

After calculating the total, cap the normalized value at 100 and classify it using the agreed boundaries: 0–39 Low Intent, 40–69 Medium Intent, and 70–100 High Intent. Store enough detail to show the point contribution of each activity. Deduplicate using the event identity before changing the score.

## 7. Frontend pages checklist

- Login and registration
- Dashboard
- Companies list and company details/activity timeline
- Contacts
- Leads
- Campaigns and campaign details
- Tasks
- Notifications
- User management (Admin)
- User profile

Use React Router for navigation, reusable components for common UI, validated forms, loading and empty states, pagination for tables, and debounced search where appropriate.

## 8. Environment configuration

Create a `.env.example` containing variable names and safe placeholders only. For example:

```dotenv
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/marketpulse
JWT_SECRET=replace-with-a-long-random-secret
CLIENT_ORIGIN=http://localhost:5173
```

Do not commit a real database URI, password, API key, JWT secret, or any other credential. The actual variable names should be kept consistent across the server configuration and deployment environment.

## 9. Verification checklist

- [ ] Registration validates input and stores only a password hash.
- [ ] Login accepts valid credentials and rejects invalid credentials.
- [ ] Protected APIs reject missing or invalid JWTs.
- [ ] Each role is blocked from unauthorized operations at the backend.
- [ ] Company CRUD, filtering, sorting, and pagination work with database data.
- [ ] Contacts are linked to the correct company.
- [ ] Leads follow the defined status stages and assignment rules.
- [ ] Task due dates and statuses are handled correctly.
- [ ] Visitor events appear in the correct activity timeline.
- [ ] Replayed/duplicate activity events do not change the score twice.
- [ ] Intent scores are calculated on the backend and capped at 100.
- [ ] Low, medium, and high classifications use the specified ranges.
- [ ] Campaign audiences and performance metrics use persisted records.
- [ ] Dashboard values are produced by backend aggregation queries.
- [ ] Notifications are stored and delivered in real time to the correct user.
- [ ] The frontend displays loading, success, empty, and error states.
- [ ] `.env.example` contains placeholders and no secrets are committed.
- [ ] API and end-to-end flows are tested before the final demonstration.

## 10. Build order at a glance

`Plan & schema → project setup → authentication/RBAC → companies & contacts → leads & tasks → visitor tracking & intent scoring → campaigns → analytics → notifications → testing & deployment`.

Follow this sequence to establish the data and authorization foundations before implementing modules that depend on them.