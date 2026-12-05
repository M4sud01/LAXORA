# Architecture and API guide

## Request path

Browser → Next.js same-origin `/api/*` rewrite → FastAPI → PostgreSQL. Credential bytes live in a private Docker volume mounted only by the API. Next.js does not receive database credentials or JWT signing secrets. The session cookie is HttpOnly and forwarded by the server rewrite. All user writes require an explicit request header when a session cookie exists; Origin is checked when supplied.

## Data model

- **users**: unique normalized email, Argon2 password hash, role, personal profile, active/deleted flags, token version.
- **practice_areas**: unique category name.
- **lawyers**: one-to-one user profile, category FK, professional fields and verification state.
- **credentials**: lawyer FK, kind, original filename and randomized stored filename. Files are not publicly mounted.
- **slots**: lawyer FK and UTC start. Unique (lawyer, start). Slots are 30 minutes and must start on :00 or :30.
- **appointments**: client/lawyer/slot FKs, legal issue, contact and lifecycle. A partial unique index permits only one pending/approved appointment per slot.
- **messages**: appointment and sender FKs; authorized participants only (admins may read for support but not send).
- **notifications**: recipient FK, content and read state.
- **activities**: actor FK, platform event and timestamp.

Foreign keys, unique constraints, role guards and transaction commits enforce integrity. PostgreSQL row locking serializes transitions on the same appointment; the partial index arbitrates different concurrent bookings for one slot. IDs and categories are indexed; lawyer filters target indexed fields. The search currently uses ILIKE contains matching; add pg_trgm indexes and query profiling if a large catalogue makes this slow. Admin lists are appropriate for a modest initial deployment and should gain pagination for very large accounts.

## REST groups

| Group | Methods and routes | Authorization |
| --- | --- | --- |
| Health | GET `/api/health` | Public; DB probe |
| Registration/login | POST `/api/auth/register`, `/login` | Public; throttled |
| Session/profile | GET/PUT `/api/auth/me`, PUT `/password`, POST `/logout` | Authenticated |
| Discovery | GET `/api/areas`, `/api/lawyers`, `/api/lawyers/{id}`, `/api/lawyers/{id}/slots` | Public |
| Professional profile | GET/PUT `/api/lawyers/me/profile` | Lawyer |
| Availability | POST `/api/lawyers/me/slots`, DELETE `/api/lawyers/me/slots/{id}` | Owning lawyer |
| Credentials | POST `/api/lawyers/me/credentials` (multipart), GET `/api/lawyers/{id}/credentials`, GET `/api/credentials/{id}/download`, DELETE `/api/credentials/{id}` | Owner/admin read; owner upload/delete |
| Consultations | GET/POST `/api/appointments`, PATCH `/api/appointments/{id}` | Participant/admin; only client creates |
| Messages | GET/POST `/api/appointments/{id}/messages` | Participant; admin read-only |
| Notifications | GET `/api/notifications`, POST `/api/notifications/read` | Recipient |
| Admin users | GET `/api/admin/users`, PATCH/DELETE `/api/admin/users/{id}` | Admin |
| Admin lawyers | GET/POST `/api/admin/lawyers`, PATCH `/api/admin/lawyers/{id}/verification` | Admin |
| Admin categories | POST `/api/admin/areas`, PUT/DELETE `/api/admin/areas/{id}` | Admin |
| Reports | GET `/api/admin/reports`, `/api/admin/reports.csv` | Admin |

The generated `openapi.json` is the authoritative field/validation contract. Interactive Swagger UI is at `http://localhost:8000/docs` after startup. Log in through the web app first on the same hostname; cookie ports are shared, so docs requests also carry the session. For writes from Swagger, the custom `X-Laxora-Request: 1` header is required; use curl or an API client to set it explicitly if the interactive UI does not expose it.

Example API session (terminal, local deployment):

```sh
curl -c cookies.txt -H 'Content-Type: application/json' -d '{"email":"client@laxora.example","password":"YOUR_DEMO_PASSWORD"}' http://localhost:8000/api/auth/login
curl -b cookies.txt http://localhost:8000/api/appointments
curl -b cookies.txt -H 'X-Laxora-Request: 1' -X POST http://localhost:8000/api/auth/logout
```

Delete the temporary cookies file afterwards. The JSON error shape is `{"detail":"message"}` or Pydantic's field-error array. The frontend handles both. Validation uses 422, unauthenticated 401, unauthorized 403, missing records 404, conflicting states/unique records 409.

## Lifecycle

Pending → approved, rejected or cancelled. Approved → completed or cancelled. Pending/approved appointments may be rescheduled by lawyer/admin to an open future slot and then become approved. Completion requires the appointment start to be in the past. Terminal states cannot be reopened. Notifications are committed in the same transaction as the state change.

Professional information changes or credential submission/deletion reset verification to pending. Admin approval requires a bar license and identity file. The demo seeder intentionally bypasses document checks to create fictional fixtures; never use it to certify real people.

## Extension boundaries

New migrations belong in `backend/migrations/versions`; never modify the initial migration after a deployment. Request schemas are in `schemas.py`, password/session logic in `security.py`, database models in `models.py`, and handlers/workflow helpers in `main.py`. Operator-only account/bootstrap commands are isolated in `manage.py`. Frontend field, modal, badge, form and profile components share a single API adapter. Future payment/video/recommendation integrations can attach to appointment IDs without changing client/lawyer identity relationships.


## V2 additions

`features.py` contains role-onboarding, direct-messaging and administrative detail routes; `002_role_experience.py` is an additive migration after frozen revision 001. New tables: `admin_invites` (hashed token, email, expiration, one-use flag), `conversations` (unique client/lawyer pair), `direct_messages` (body, sender, timestamp, read timestamp). Users gain city/address/bio fields. Invitation redemption uses a conditional SQL update within the user-creation transaction to prevent token reuse.

- `POST /api/auth/admin-register` redeems an email-bound invitation.
- `POST /api/admin/invites` creates an invitation for authenticated admins.
- `GET /api/admin/users/{id}/details` returns a complete authorized account view and logs access.
- `GET /api/contacts` exposes a minimal authorized contact picker, not a public client directory.
- `GET/POST /api/conversations` lists or starts direct conversations.
- `GET/POST /api/conversations/{id}/messages` reads paginated history or sends a message.
- `POST /api/conversations/{id}/read` marks incoming messages read for a participant.

UI modules: `components/AuthPage.tsx`, `Workspace.tsx`, `Inbox.tsx`, `AccountDetails.tsx`, shared `lib/api.ts`. The role/action route validates static supported roles/actions. UI role routing never replaces backend role checks. Direct messages refresh every four seconds; inbox summaries refresh every six seconds. Admins cannot access message lists, contents, previews or read receipts.

## V3 additions

Migration 003 adds `users.avatar`, `verification_applications` and `verification_documents`. `app/verification.py` owns photo decoding, owner/admin file authorization, completeness checks, explicit submission and versioned admin review. Application rows are locked for mutations on PostgreSQL. Legacy credential routes remain for existing files, and mutations invalidate current approval; legacy approval calls return 409 directing callers to the application review endpoint.

`Landing.tsx` is served at `/`; public discovery moves to `/lawyers`. `ProfilePhoto.tsx` serves all roles. `Verification.tsx` supplies owner forms and administrator review. User-management and verification queues refresh every 15 seconds while open. Existing auth, booking and direct-messaging controls remain in place.

## V4 session and messaging isolation

Login/password refresh set role-specific HttpOnly cookies in addition to a compatibility cookie. The frontend API adapter sends X-Laxora-Role and X-Laxora-User from the workspace context. Authentication verifies the chosen cookie, required role and expected identity; a stale same-role tab gets 409 instead of sending as another user. GET document links supply workspace_role to select the correct authenticated role session. No header/query can grant a role without a valid corresponding signed cookie. Logout revokes the current user's tokens and clears its role cookie; other role sessions remain valid.

Conversation list routes permit client/lawyer only. Message access requires participant identity and excludes admin. Appointment chat reads also require client/lawyer. Admin account details omit conversation data. This is application access control, not end-to-end encryption; operators with direct database access are outside application-role permissions.

TeamVision.tsx adds the requested five portraits, exact member order, shared-team count explanation, university/department details and Mehedi's supplied GitHub link. Original portrait bytes are retained; CSS supplies card crops and depth effects. Separate vision content uses existing justice artwork and native CSS decoration.
