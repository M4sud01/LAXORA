# LAXORA V4 — Lawyer Explorer & Appointment Platform

A full-stack source project implementing the attached specification with Next.js + React + TypeScript + CSS, Python/FastAPI REST API, and PostgreSQL. The original navy/gold LAXORA logo is included. No paid API keys are required.

V4 fixes cross-role browser-session confusion, removes administrator messaging access, and adds Our Team (your five supplied portraits) and Our Vision. Client/lawyer messages show the actual sender name and role on opposite sides. Read UPGRADE.md for the current folder-specific update command.

## Already running the earlier version?

Read **UPGRADE.md first**. Preserve your original `.env` and use the same existing project directory so your database and uploaded documents stay connected. The included Windows updater backs up the previous project and data before rebuilding.

V3 adds a branded animated landing page, prominent logout for every role, secure profile-photo uploads and complete client/lawyer verification applications with an administrator review queue. It retains the V2 separate branded client/lawyer/admin registration and login pages, updated navy–gold workspaces, two original 3D artwork assets, direct messaging with read status, full administrator account views and single-use admin invitations. Account settings now include city, address and biography. Admin registration requires an invitation; existing admin accounts can still sign in normally.

## Start here — Windows, macOS or Linux

Install **Docker Desktop with Compose v2** (or Docker Engine + Compose on Linux) and **Python 3.12+**. On Windows start Docker Desktop in Linux-container mode. Extract this ZIP, open the `laxora` folder in a terminal, then run:

```sh
python scripts/setup.py
docker compose up --build -d
```

On systems where Python is named `python3`, replace `python` accordingly. The first build downloads dependencies. Ports 3000 and 8000 must be free. Open **http://localhost:3000**. API documentation: **http://localhost:8000/docs**. Health check: **http://localhost:8000/api/health**.

The setup script generates unique database and JWT secrets in `.env`; it never overwrites an existing file. Do not commit or share `.env`.

### Option A: use fictional demonstration accounts

Choose your own password (10+ characters) and replace the example below:

```sh
docker compose exec -e DEMO_PASSWORD=ChooseYourOwnStrongPassword api python -m app.manage seed-demo
```

| Role | Email | Password |
| --- | --- | --- |
| Admin | admin@laxora.example | The DEMO_PASSWORD you supplied |
| Client | client@laxora.example | The DEMO_PASSWORD you supplied |
| Lawyer | lawyer1@laxora.example | The DEMO_PASSWORD you supplied |
| More lawyers | lawyer2@laxora.example through lawyer6@laxora.example | The DEMO_PASSWORD you supplied |

All seeded people are fictional and visibly marked `(Demo)`. Seeded verified badges are demonstration fixtures, not real credential checks. Demo lawyers receive slots for the next seven days. The seed is optional and is not run automatically. Do not use demo data on a public service.

### Option B: start with real accounts and no demo data

```sh
docker compose exec api python -m app.manage create-admin
```

Enter administrator details interactively. Sign in as admin, add practice areas, then clients and lawyers can self-register. Admin can also create lawyer accounts manually. Admin registration at `/admin/register` requires a single-use invitation created by an existing admin or the `invite-admin` operator command.

### বাংলায় সংক্ষিপ্ত নির্দেশনা

1. ZIP extract করে `laxora` ফোল্ডারে Terminal/PowerShell খুলুন।
2. Docker Desktop চালু রাখুন। `python scripts/setup.py` চালান।
3. `docker compose up --build -d` চালিয়ে build শেষ হওয়া পর্যন্ত অপেক্ষা করুন।
4. উপরের demo seed command দিয়ে sample accounts তৈরি করুন, অথবা `create-admin` command চালান।
5. ব্রাউজারে `http://localhost:3000` খুলুন।
6. Client দিয়ে lawyer খুঁজে appointment request দিন। Lawyer দিয়ে login করে approve/reject/reschedule ও message করুন। Admin দিয়ে verification, users ও reports দেখুন।

## What is implemented

- Client, lawyer and admin accounts; separate workspaces and API role enforcement.
- Email/password login, Argon2 password hashes, expiring JWT in an HttpOnly cookie, logout revocation, profile updates and password changes.
- Lawyer name, practice area, jurisdiction, location and minimum-experience search, with paginated results.
- Complete professional profile, uploaded profile photo (or legacy HTTPS photo URL), education, biography, experience and verification badge.
- Private bar-license, professional-certificate and identity upload/download. PDF/PNG/JPEG, 10 MB/file, max 20 documents/lawyer. The complete verification checklist also requires identity/contact information, a profile photo, and law degree evidence for lawyers. See docs/VERIFICATION.md.
- Future 30-minute availability slots, consultation requests (issue/date/contact), appointment history, approval/rejection, cancellation, rescheduling and completion.
- Database-enforced unique active booking per slot; transaction-protected appointment state transitions.
- Appointment-scoped messages and in-app notifications; client polls notifications every 30 seconds and open conversations every 10 seconds.
- Admin manual lawyer creation, credential review, verification decisions, user edit/block/soft-delete, practice area CRUD.
- Admin summary, status breakdown, process health/latency counters, activity log and downloadable CSV report.
- Responsive navy/gold UI; account settings; loading, empty, success and error states.
- Alembic migration, Docker services and persistent volumes, backup/restore scripts, API documentation, test suite and PostgreSQL CI configuration.

Consultation requests and appointments share one lifecycle record: a pending appointment is the consultation request. No payments, video calls, AI recommendations or ratings are included: the PDF lists these as **future integrations**.

## Typical acceptance walkthrough

1. Seed demo data; sign in as a client. Filter by Family Law or Dhaka, open a lawyer, choose a slot and submit a description/contact.
2. Sign out and sign in as the matching lawyer. Open Consultations, approve the request and send a message. Reschedule to another available slot if needed.
3. Sign in as the client. Confirm the status/time/message and notifications. A client can cancel but cannot approve or inspect someone else's consultation.
4. Register a new lawyer. Add a photo and contact information in Account settings, complete Professional profile, then fill in Verification details and upload all required evidence. Click Submit for admin review.
5. Sign in as admin. Open Verification, review the pending application and all supporting files, then approve or reject with notes. Approved lawyers can publish availability and receive bookings.
6. Change profile details, photo or documents. The application returns to draft and the public lawyer badge to pending; resubmit when ready.
7. Admin can create/edit practice areas, manage users and export reports.

Appointment times are stored in UTC and displayed in the browser's timezone. A booking must use a future slot within the published schedule. Closed appointments cannot be reopened or messaged. A future appointment cannot be marked completed. Rescheduling by the lawyer/admin updates the confirmed time and notifies both parties; it does not introduce a separate client approval workflow.

## Project layout

```text
backend/app/             Models, request validation, auth, REST handlers, operator commands
backend/migrations/      Alembic initial schema
backend/tests/           API integration and PostgreSQL concurrency tests
frontend/app/            Next.js app, role workspaces, responsive CSS
frontend/public/logo.png Original supplied logo
scripts/                 Secret setup, database/document backup and restore
.github/workflows/       Build and PostgreSQL integration checks
docs/                   Requirements, architecture, coverage, OpenAPI and validation notes
```

## Development without Docker

Provide a running PostgreSQL 17 instance and create a database/user. Backend:

```sh
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
# Set DATABASE_URL=postgresql+psycopg://USER:PASSWORD@localhost:5432/laxora
# Set JWT_SECRET to at least 32 random characters
# Set ALLOWED_ORIGINS=http://localhost:3000
alembic upgrade head
uvicorn app.main:app --reload
```

Set environment variables using your shell (`export NAME=value` on bash or `$env:NAME="value"` on PowerShell). The root `.env` is consumed by Compose; standalone Python does not automatically load it.

In another terminal:

```sh
cd frontend
npm ci
npm run dev
```

Use Node.js 24 LTS. For standalone frontend development the API target defaults to `http://127.0.0.1:8000`. Set `API_INTERNAL_URL` before a build if the backend URL differs; Next.js rewrites are resolved at build time. The Docker build configures this as `http://api:8000`.

## Updated page routes

- Client: `/client/register`, `/client/login`, `/client/dashboard`
- Lawyer: `/lawyer/register`, `/lawyer/login`, `/lawyer/dashboard`
- Admin: `/admin/register`, `/admin/login`, `/admin/dashboard`

Direct messages and account details are available from the role workspaces. Messaging access is limited to the participating client and lawyer. Clients can contact lawyers before booking; lawyers can start conversations with existing appointment clients. Admins have no messaging interface or API access to messages.

## Tests

```sh
cd backend
python -m pytest -q
```

By default tests use a temporary SQLite database. To run the PostgreSQL concurrency test, set `TEST_DATABASE_URL` to a **dedicated disposable PostgreSQL database**. Tests drop and recreate all application tables in that database. Never point tests at development or production data. The included CI job provides a disposable PostgreSQL service.

```sh
cd frontend
npm ci
npm run build
```

See `docs/VALIDATION.md` for checks actually run in the delivery environment. Docker deployment, real PostgreSQL concurrency, browser visual QA, load targets, cross-browser compatibility and uptime were not verified here. Their configuration or code is provided, but this is not a claim of production certification.

## Backup and recovery

```sh
python scripts/backup.py
```

This creates `backups/<UTC timestamp>/database.dump` and `documents.tar`. Schedule it daily using Task Scheduler/cron as appropriate; scheduling is not automatically installed. A live backup is database-consistent, but a concurrent file upload/delete can make the document archive differ from the database snapshot.

For a strict coordinated backup, block incoming requests at the reverse proxy while leaving the API container running, run `backup.py`, then restore traffic. Preserve an encrypted off-host copy of backups and your `.env` separately. Treat credential documents as sensitive. Restore into a test instance periodically:

```sh
python scripts/restore.py backups/YOUR_TIMESTAMP --confirm-replace-data
```

Restore replaces current database and documents and stops web/API during the operation. Only restore trusted archives produced by this project. Docker volumes survive `docker compose down`; `docker compose down -v` permanently deletes them.

## Operations and production configuration

- Local Compose binds ports only to localhost. Production requires an HTTPS reverse proxy, a real domain, `COOKIE_SECURE=true`, and matching `ALLOWED_ORIGINS`. Rebuild frontend if changing its internal API origin.
- JWT sessions last eight hours. Password changes, logout and account blocking invalidate earlier sessions using a token version. Logout invalidates all sessions of that user.
- The login throttle and metrics are in-process. Deploy a shared rate-limit store and centralized metrics before running multiple API replicas. Never trust a client-supplied forwarded IP without a trusted-proxy configuration.
- Documents have randomized private disk names; only owner/admin downloads are permitted. File magic/type/size checks are included. Add malware scanning and retention/consent policies for a public deployment.
- No automatic email or SMS is sent. Notifications are in-app. No password-reset email workflow was specified; administrators should establish a secure recovery procedure before public launch.
- Removed users are soft-deleted; history is preserved. This is not a data-erasure feature.
- Reports contain operational data. Restrict administrator accounts and protect database/document backups.
- Health checks and restart policies are included; measured availability and 2–3 second response targets require environment-specific load/operational testing.
- `docker compose logs -f api web` shows runtime errors. Detailed exception traces stay on the server, not in client responses.

## Reference documentation

Implementation uses the official Next.js App Router and FastAPI security patterns. See https://nextjs.org/docs/app/getting-started/installation and https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/ . Dependency versions are pinned in package-lock.json and backend/requirements.txt.
