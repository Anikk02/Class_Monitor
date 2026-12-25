# SRS and Implementation Plan
## Coaching Class Tracker (working title)

**Version:** Draft 0.2  
**Date:** 25 December 2026  
**Product direction:** Android-first mobile application with a web version, Expo SDK 58, Python/FastAPI backend.

## 1. Purpose and product goal

Build a lightweight tool for independent tutors and small coaching centers to maintain class attendance and fee status, then prepare timely parent/student reminders. The product should be faster to learn than a full coaching-center ERP and work well on an Android phone.

**Primary user outcome:** An owner can see who attended and whose fees are due, then contact the right people without searching through notebooks or spreadsheets.

**Assumptions for this draft**

- Initial market: India; English UI first. Hindi and other languages can follow after user validation.
- Initial customer: one tutor or a small center, one or more batches, and a small staff group.
- Android is the primary experience. The same Expo React Native codebase should provide a responsive web build.
- WhatsApp reminders are prepared and opened through the platform share/deep-link flow for the user to review and send. The MVP does not send messages silently or depend on WhatsApp Business API access.
- The first release is online-first. Offline attendance capture and sync are a later enhancement unless pilot users identify connectivity as a blocker.
- Payment collection, accounting, exams, learning content, and institution-wide ERP features are outside the MVP.

## 2. Users and roles

| Role | Description | MVP permissions |
|---|---|---|
| Owner/admin | Creates and manages a coaching workspace | Full access to workspace, batches, learners, attendance, fees, staff, and settings |
| Teacher/staff | Conducts classes and records attendance | View assigned batches and learners; mark attendance; view fee status only if enabled by owner |
| Parent/student contact | Receives a reminder; does not need an account in MVP | No app access required |

A workspace is the tenant boundary. A user may belong to more than one workspace in a later release; MVP can support one workspace per user if it materially simplifies launch, but the data model should retain `workspace_id` isolation from day one.

## 3. Scope

### 3.1 MVP includes

1. Account registration, login, logout, and password reset.
2. Workspace setup and basic profile.
3. Batch creation and learner records with contact details and enrollment status.
4. Attendance sessions and attendance marking by batch/date.
5. Fee plans or monthly fee amount, due date, and manual payment-status recording.
6. Dashboard for today’s classes, attendance completion, and due/overdue fees.
7. Search and filters for batches, learners, attendance, and fee status.
8. Reminder draft generation and WhatsApp/share handoff, with confirmation before leaving the app.
9. Basic roles for owner and staff, scoped by workspace and assigned batch.
10. Responsive web build with the same core workflows.
11. Audit timestamps and a small activity history for attendance and fee changes.
12. Export of learner/fee data to CSV for owner use (if feasible in MVP; otherwise P1).

### 3.2 Out of scope for MVP

- Automatic WhatsApp message delivery or WhatsApp Business API integration.
- UPI payment processing, payment reconciliation, or bank integrations.
- Payroll, accounting, GST invoicing, or full CRM.
- Student learning management, content delivery, tests, grading, or video classes.
- Biometric attendance, geolocation tracking, or student-facing social features.
- AI recommendations or chatbot features.
- Multi-branch reporting and advanced analytics.

## 4. Functional requirements

Priority uses **P0** (required for pilot), **P1** (valuable shortly after pilot), and **P2** (later).

### FR-01: Authentication and workspace

- **P0** A user can register using name, email or phone, and password; log in and log out securely.
- **P0** An authenticated user can create a workspace with name, timezone, currency, and optional contact details.
- **P0** Every business record is associated with a workspace and access is checked on the server.
- **P1** Owner can invite staff and deactivate staff access.

### FR-02: Batches

- **P0** Owner/staff with permission can create, view, edit, archive, and list batches.
- **P0** A batch includes name, optional subject/description, schedule notes, and active/archive status.
- **P0** A batch list shows learner count and its next/today class where available.

### FR-03: Learners and contacts

- **P0** User can add a learner with name, batch membership, contact phone, optional parent/guardian name and phone, enrollment date, and active status.
- **P0** Phone numbers are stored in normalized form where possible and validated without assuming every learner has a separate number.
- **P0** User can search learners by name/phone and filter by batch or active status.
- **P0** User can edit learner details and mark a learner inactive without deleting historical records.
- **P1** Bulk CSV import with validation preview and row-level errors.

### FR-04: Attendance

- **P0** User can open a batch roster for a selected date and mark each active learner present, absent, or late.
- **P0** The app indicates which learners remain unmarked and requires a deliberate save/confirmation action.
- **P0** Attendance can be edited by an authorized user; each change records who changed it and when.
- **P0** Reopening a batch/date loads the saved state, not a duplicate session.
- **P1** Optional attendance note and correction reason.

### FR-05: Fees

- **P0** Owner can define a learner’s monthly or one-off fee amount and due date. For MVP, fees are recorded in INR; currency should be a workspace setting in the schema.
- **P0** User can mark a fee as paid, partially paid, or unpaid/overdue and record amount, date, and optional note.
- **P0** Fee status is derived from amount due, amount recorded paid, and due date; manual status must not contradict recorded amounts.
- **P0** Fee list supports due-this-month, overdue, paid, batch, and learner filters.
- **P1** Record payment method as cash, UPI, bank transfer, or other; no processing or verification is implied.

### FR-06: Dashboard and reminders

- **P0** Dashboard shows today’s batches or attendance tasks, learners needing attendance marking, and fee dues/overdues.
- **P0** User can select a learner and generate a reminder with learner/contact name, fee amount due, due date, and a polite editable message.
- **P0** User explicitly reviews and taps a share/open action to send the reminder via WhatsApp or another available app. The app records only that the handoff was initiated, not that the message was delivered or read.
- **P0** User can choose parent/guardian phone or learner phone when both are present.
- **P1** Batch-level reminder preparation for selected learners, one handoff at a time, with recipient preview.

### FR-07: Authorization and data isolation

- **P0** API requests must verify authentication, workspace membership, role, and batch assignment where applicable.
- **P0** A user must not read or mutate another workspace’s records by changing IDs in a request.
- **P0** Staff permissions are least-privilege. Only owners manage staff, workspace settings, and fee configuration.

### FR-08: Account/data controls

- **P0** Owner can deactivate a learner and export basic workspace data.
- **P1** Owner can request workspace deletion, with confirmation and documented retention behavior.
- **P1** Provide a privacy notice that explains contact data use and reminder handoff behavior.

## 5. Non-functional requirements

- **Usability:** Core attendance marking should be practical on a phone with one hand; common actions should take few taps. Forms should preserve entered values when validation fails.
- **Performance:** On a normal mobile connection, common list/dashboard API responses should target p95 under 500 ms at pilot scale (excluding network delay to the device). Attendance roster of 100 learners should render without blocking interactions.
- **Reliability:** API errors should be visible and recoverable; avoid silent data loss. Attendance and fee updates should be transactional.
- **Security:** HTTPS in deployed environments; password hashing with a modern password hash; short-lived access tokens and revocable refresh/session strategy; secrets outside source control; input validation; rate limits on authentication endpoints; audit sensitive changes.
- **Privacy:** Collect only the contact data required to manage classes and reminders. Do not expose learner data in analytics or logs. Provide a clear deletion/export policy before public launch.
- **Compatibility:** Android-first, tested on the user’s SDK 58-capable Android setup; web should support current Chrome and Edge responsive layouts. Check installed Expo Go support and native module compatibility during project bootstrap. Expo’s SDK 58 reference identifies React Native 0.88; the Expo SDK 58 notes recommend a development build for new SDK 58 projects, so the exact phone test path should be confirmed before relying on Expo Go. ([SDK 58 reference](https://docs.expo.dev/versions/v58.0.0/), [SDK 58 release notes](https://expo.dev/changelog/sdk-58))
- **Maintainability:** Typed frontend API contracts, versioned API prefix, migrations for schema changes, structured logs with sensitive fields redacted, and documented local setup.
- **Accessibility:** Labels for controls, adequate contrast, scalable text, and non-color-only status indicators.

## 6. Key workflows

### 6.1 First-time owner setup

Register → create workspace → create first batch → add learners → configure fee amount/due date → arrive at dashboard.

### 6.2 Mark attendance

Select batch → select today/date → mark roster statuses → review unmarked learners → save → see confirmation and updated attendance summary.

### 6.3 Fee follow-up

Open due/overdue list → select learner → review amount and contact → edit reminder text if desired → tap WhatsApp/share → confirm send in the external app → return to the app. The app must not claim delivery confirmation.

## 7. Data model (initial)

- `User`: id, name, email/phone, password_hash, status, created_at.
- `Workspace`: id, name, timezone, currency, created_at.
- `Membership`: id, workspace_id, user_id, role, status.
- `Batch`: id, workspace_id, name, description, schedule_text, status, created_at.
- `BatchStaff`: batch_id, membership_id.
- `Learner`: id, workspace_id, name, learner_phone, guardian_name, guardian_phone, enrollment_date, status, created_at, updated_at.
- `BatchEnrollment`: id, workspace_id, batch_id, learner_id, start_date, end_date, status.
- `AttendanceSession`: id, workspace_id, batch_id, session_date, created_by, updated_by, timestamps; unique per batch/date unless later supporting multiple sessions per day.
- `AttendanceRecord`: id, session_id, learner_id, status, note, marked_by, updated_at; unique per session/learner.
- `FeePlan`: id, workspace_id, learner_id, amount, cadence, due_day or due_date, effective dates, status.
- `FeeCharge`: id, workspace_id, learner_id, period, amount_due, due_date, status; unique per learner/period/plan.
- `FeePayment`: id, workspace_id, fee_charge_id, amount, paid_at, method, note, recorded_by.
- `ReminderHandoff`: id, workspace_id, learner_id, fee_charge_id, channel, initiated_by, initiated_at. Store no message body by default; do not represent this as delivery confirmation.
- `AuditEvent`: id, workspace_id, actor_id, entity_type, entity_id, action, created_at, safe metadata.

Use UUID identifiers, UTC timestamps, and explicit workspace foreign keys. Add indexes for `(workspace_id, batch_id)`, `(workspace_id, status)`, learner search fields, session date, due date, and foreign keys. Apply database constraints for uniqueness and valid amounts/statuses.

## 8. API outline

Base path: `/api/v1`. JSON request/response. Authentication through bearer access token or equivalent session strategy.

| Method / endpoint | Purpose |
|---|---|
| `POST /auth/register` | Create account |
| `POST /auth/login` | Start session |
| `POST /auth/refresh` | Refresh session |
| `POST /workspaces` / `GET /workspaces/current` | Workspace setup and current workspace |
| `GET, POST /batches`; `GET, PATCH /batches/{id}` | Batch management |
| `GET, POST /learners`; `GET, PATCH /learners/{id}` | Learner management |
| `POST /batches/{id}/enrollments` | Add learner to batch |
| `GET /batches/{id}/attendance?date=YYYY-MM-DD` | Get roster and attendance state |
| `PUT /batches/{id}/attendance/{date}` | Upsert attendance for roster |
| `GET /fees?status=&batch_id=&period=` | Fee list and filters |
| `POST /learners/{id}/fee-plans` | Configure fee plan |
| `POST /fee-charges/{id}/payments` | Record payment |
| `GET /dashboard/summary` | Dashboard aggregates |
| `POST /reminders/handoff` | Record user-initiated handoff metadata |
| `GET /exports/learners.csv` | Export basic data (P1 if excluded from MVP) |

Use pagination for lists, stable error shape, request validation, idempotency for attendance save and payment recording, and server-side authorization on every endpoint. Generate OpenAPI from FastAPI and keep the frontend client aligned to it.

## 9. Proposed architecture and stack

**Android and web client**

- Expo SDK 58 + React Native + TypeScript.
- Expo Router for navigation; responsive layouts for web.
- A small API client with typed DTOs, token/session handling, request cancellation, and consistent errors.
- React state/query library choice should be made after the first scaffold; keep server state separate from transient form state.
- Use Expo-compatible packages only; run Expo dependency checks and verify native module requirements. If a required feature needs a native module, use a development build rather than assuming Expo Go supports it.

**Backend**

- Python 3.12+ (pin exact supported runtime during deployment), FastAPI, Pydantic, SQLAlchemy 2, Alembic.
- PostgreSQL as system of record.
- Redis only where justified for rate limiting, short-lived session state, or caching; do not require it for core correctness.
- Background jobs are not required for MVP. Reminder handoff is initiated on-device. Add a queue only if scheduled notifications or imports require it.
- pytest and API-level test coverage are part of engineering implementation; CI should run lint/type checks and tests.

**Deployment**

- Separate dev/staging/production settings and secrets.
- Managed PostgreSQL, HTTPS reverse proxy/platform, automated backups, basic monitoring and error reporting.
- Publish web client separately from API. Android distribution begins with internal testing; public store release follows pilot validation and privacy/policy review.

## 10. Acceptance criteria for MVP

1. An owner can register, create a workspace, create a batch, and add at least 100 learners without duplicate or cross-workspace records.
2. Owner/staff can load and save attendance for a batch/date; a second save updates existing records rather than creating duplicates.
3. Fee charges and payments show correct remaining amount, due/overdue status, and history after app refresh.
4. Dashboard totals match the underlying learner, attendance, and fee records for the selected workspace.
5. A user can prepare a reminder, select the intended recipient, and hand off to WhatsApp/share with editable text; no false “sent/delivered” state appears in the app.
6. A user from workspace A cannot access workspace B data, even by requesting a known record ID directly.
7. Core flows work on an Android phone and in a desktop/mobile web browser.
8. The app presents actionable errors for offline/network/server failures and does not silently discard unsaved attendance or payment input.

## 11. Implementation plan

### Phase 0 — Validate the problem (3–5 days)

- Interview 5–8 independent tutors/coaching operators.
- Observe how attendance and fee follow-up are currently recorded.
- Confirm who performs the task, typical roster size, reminder channel, privacy expectations, and willingness to pilot/pay.
- Test prototype screens or a paper flow. Decide whether fees or attendance is the strongest initial wedge.
- **Exit:** at least three interviewees describe the same frequent pain and agree to try a pilot workflow.

### Phase 1 — Product and technical foundation (3–5 days)

- Lock MVP journeys, terminology, status rules, and sample data.
- Scaffold Expo SDK 58 mobile/web project and FastAPI service.
- Confirm device compatibility: current Expo Go version vs SDK 58, or create an SDK 58 development build as needed; verify Expo Router and chosen UI packages against SDK 58 docs.
- Configure formatting, linting, environment handling, API schema generation, database migrations, and CI.
- Create clickable or working shells for dashboard, roster, learner list, and fee list.
- **Exit:** app opens on the user’s Android test phone and web, API health check works, first migration applies.

### Phase 2 — Backend core and authentication (1 week)

- Implement user/workspace/membership models and auth flows.
- Add workspace scoping and role authorization helpers before business endpoints.
- Add batches, learners, enrollment, pagination, and search.
- Document API schemas and seed development data.
- **Exit:** authenticated API supports owner setup and learner management; authorization cases are covered.

### Phase 3 — Attendance workflow (1 week)

- Implement attendance session and record schema/constraints.
- Build mobile-first roster and date selection; add web-responsive equivalent.
- Support bulk roster save, edit, loading/error/empty states, and audit data.
- **Exit:** a tutor can record and revisit attendance on-device without duplicates.

### Phase 4 — Fees, dashboard, and reminder handoff (1–2 weeks)

- Implement fee plans, charges, payments, remaining balance, and due/overdue rules.
- Build fee lists and dashboard summary.
- Add reminder preview and native/web share handoff; make clear that sending and delivery happen outside the app.
- **Exit:** user can identify due learners, record a payment, and hand off an accurate reminder.

### Phase 5 — Hardening and pilot (1 week)

- Validate permissions, tenant isolation, input validation, backups, and error states.
- Check Android small-screen UX, slow network behavior, keyboard/input usability, and web layout.
- Add CSV export if needed for pilot; prepare privacy notice and support/contact route.
- Pilot with 2–3 coaching operators, collect issues, and prioritize fixes by frequency and impact.
- **Exit:** no unresolved critical data-loss or cross-tenant access issues; pilot users complete the core workflows.

### Phase 6 — Release and next iteration

- Stabilize deployment, monitoring, backup restore procedure, onboarding, and release notes.
- Ship web pilot and Android internal test build; move to public Android release after feedback and store requirements are met.
- Review product usage and interviews. Consider Hindi UI, CSV import, recurring fee generation, staff invitations, offline attendance, and payment links only after validating demand.

## 12. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Existing products already cover the problem | Focus on a clearly underserved small-center workflow; interview before expanding scope. |
| Tutors may not want a separate app | Optimize common tasks for Android and test the real workflow with pilot users; keep setup short. |
| WhatsApp handoff behaves differently across devices/web | Use platform share/deep links with fallback copy/share; test on actual Android and browser. Do not claim delivery status. |
| Wrong fee status harms trust | Keep payment records auditable; derive balances from amounts; show edits and confirmation. |
| Learner contact data is sensitive | Minimize fields, restrict access, avoid sensitive logs, define deletion/export behavior. |
| SDK 58 package compatibility or Expo Go mismatch | Pin SDK-compatible versions, check Expo documentation, and use a development build if native capabilities or store client support require it. |
| Offline connectivity disrupts attendance | MVP shows save state and retry path; validate connectivity needs during interviews before adding sync complexity. |

## 13. Open decisions for pilot validation

1. Is the first buyer an independent tutor, a small coaching center owner, or a teacher?
2. Should the MVP lead with attendance or fee follow-up?
3. Do guardians, students, or both receive reminders by default?
4. Is staff access needed in the first pilot, or can the first version be owner-only?
5. What pricing hypothesis will be tested (free pilot, monthly per center, or per learner)?
6. Are payment receipts or recurring fee generation essential for the first cohort?

## 14. Version note

Expo SDK 58 was released in October 2026 and is documented with React Native 0.88. Expo’s SDK 58 release notes recommend a development build for new SDK 58 projects. Confirm the exact Expo Go build on the test phone and verify each dependency during bootstrap before treating Expo Go as the guaranteed test runner. ([Expo SDK 58 docs](https://docs.expo.dev/versions/v58.0.0/), [Expo SDK 58 release notes](https://expo.dev/changelog/sdk-58))
