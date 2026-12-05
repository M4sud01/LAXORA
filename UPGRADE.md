# Latest update: V4 — private chat and team/vision sections

Your running project is now `E:\Downloads\LAXORA-Updated (1)\laxora`. Keep this folder and its recovered `.env`. Extract this release separately (for example `E:\Downloads\LAXORA-v4`), open PowerShell in the NEW extracted `laxora` folder, and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\update-existing.ps1 -ExistingProject "E:\Downloads\LAXORA-Updated (1)\laxora"
```

The updater backs up the current database/uploads and rebuilds in the existing folder. Do not run setup/seed again. After update, close old workspace tabs, reopen `http://localhost:3000`, press Ctrl+F5 and sign in again to each role you use.

## V4 behaviour

- Separate role session cookies allow client and lawyer workspaces in the same browser. Requests identify the intended workspace and expected signed-in user; a same-role account switch blocks stale-tab requests instead of silently sending under the new account. The backend always derives sender identity from a validated session, never a supplied sender name/ID.
- Your own messages appear on the right; the other participant’s messages appear on the left. Actual sender name and role are displayed. The composer shows who is sending.
- Admin messaging menu, dashboard link, appointment chat button and account-detail conversation tab are removed. All admin messaging API calls are denied, and account details no longer include chat previews. Existing conversations remain available only to their participants through the application.
- Existing message authors are not rewritten: a message previously sent while signed in to the wrong account cannot be safely attributed to someone else. Test with new client messages and lawyer replies after signing in again.
- Our Team uses the five supplied photographs in the requested order, with a three-plus-two desktop layout. Mehedi contributes to both teams: three frontend roles, three backend roles, five unique people.
- Our Vision is a separate section with the supplied copy, 3D justice artwork, floating cards and responsive/reduced-motion styling.

No new database migration is required beyond revision 003.

---

# LAXORA V4 — update your running project

This release is based on your uploaded `LAXORA-Fullstack-Project(1).zip`, not a replacement template. It retains the original functional modules and adds branded role portals, redesigned workspaces, two original 3D images, complete administrator account views and direct client/lawyer messaging.

## Windows: keep your current data

1. Keep Docker Desktop running and leave your original project folder in place.
2. Extract this new ZIP into a **different folder**, for example `E:\Downloads\LAXORA-v4`.
3. Open PowerShell inside the newly extracted `laxora` folder.
4. Run the updater, pointing to your original folder:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\update-existing.ps1 -ExistingProject "E:\Downloads\LAXORA-Updated (1)\laxora"
```

This applies the execution-policy setting only to that PowerShell process. The script takes a database/document backup, saves the old source in `backups`, copies the update while preserving `.env`, and rebuilds the existing Docker project. Use it only with this trusted project script. The existing API must be running for the backup; if needed, run `docker compose up -d` in your original project first.

The script stops the web interface during backup; avoid direct API writes while updating. Existing database volumes, documents, users and passwords remain in place. Migrations **002 and 003** add new tables/fields without dropping existing tables. Do not run `docker compose down -v`, delete `.env`, or reseed existing demo data.

Open http://localhost:3000 and use Ctrl+F5 after the update.

## Manual update alternative

Back up your existing project/data. Copy this release's `backend`, `frontend`, `scripts`, `docs`, `.github`, `compose.yaml`, `README.md` and `UPGRADE.md` into the **same original `laxora` directory**, replacing source files. Keep the original `.env` and `backups`. Then run from that original folder:

```powershell
docker compose up --build -d
```

Keeping the same project directory preserves the Compose project identity and existing volumes. Starting a copy under a different Compose project name can create an empty database instead.

## Role-specific pages

| Role | Register | Login | Workspace |
| --- | --- | --- | --- |
| Client | `/client/register` | `/client/login` | `/client/dashboard` |
| Lawyer | `/lawyer/register` | `/lawyer/login` | `/lawyer/dashboard` |
| Admin | `/admin/register` | `/admin/login` | `/admin/dashboard` |

All paths are under http://localhost:3000. Registration sends you to that role's login page. Logging in with the wrong role shows an explanatory message instead of granting different permissions. Each portal includes the supplied LAXORA logo and branded design.

Your existing demo accounts and password **LaxoraDemo12345** remain unchanged if you followed the earlier setup. There is no need to seed again.

## Register a new administrator

Existing admins: **User management → Invite an admin**. Enter the new admin's email, generate a code, and share it privately. The recipient uses `/admin/register` with that same email and code. Invitations expire after 48 hours and work only once. The interface does not send invitations by email automatically.

If you need an operator-generated invitation:

```powershell
docker compose exec api python -m app.manage invite-admin
```

Enter the new administrator's email and copy the displayed code into their registration page. Public admin registration without a valid invitation is blocked. Existing admin login needs no invitation.

## Client ↔ lawyer messaging

- Clients can select **Message lawyer** on a professional's profile or **Messages → New message**. Booking first is not required.
- Lawyers can reply in **Messages**, or start a conversation with a client who has booked an appointment with them.
- Messages are stored in PostgreSQL. The open thread refreshes every 4 seconds and the inbox every 6 seconds. Unread badges and sent/read indicators are included; this is polling, not WebSocket presence.
- Both participants can scroll back and load earlier messages. Conversations with blocked/deleted accounts are read-only.
- The existing appointment-specific conversation remains available under Consultations/Appointments.
- Admins cannot list/read/send direct or appointment messages; conversation previews are omitted from admin account details.

## Complete admin visibility

**User management → Full details** shows personal information (name, email, phone, city, address, bio, registration date), professional details, verification documents, appointment history and recorded activity. Lawyers/clients cannot call this endpoint. Password hashes, invitation secrets and session keys are never displayed. Users can complete optional fields in Account settings.

## Validation and limits

See `docs/VALIDATION.md`. Backend integration tests and production build were run, along with a data-preserving v1-to-v3 migration smoke test. Browser visual QA, actual Docker rebuilding and PostgreSQL execution were not available in the delivery environment. The PowerShell updater is supplied for Windows and has not been executed on a Windows host here.

## V3: landing, pictures and verification

The root page `/` is now the public landing page; lawyer discovery is at `/lawyers`. The original supplied logo is retained. All role workspaces have a header Logout button and a sidebar Logout option.

All roles: **Account settings → Your profile picture → Choose a photo**. Upload JPG/PNG/WebP up to 5 MB; the server decodes and re-encodes the image, strips metadata and stores it in the existing uploads volume. A lawyer’s picture appears on their public profile. Client/admin photos require owner or admin access.

Clients: **Verify profile**. Lawyers: **Verification**. Save the required identity/professional details, upload documents, resolve the checklist, then press **Submit for admin review**. Uploading alone saves a draft. See `docs/VERIFICATION.md` for fields and workflow.

Admins: **User management** includes every registered account immediately, with refresh on navigation and every 15 seconds while open. **Verification** refreshes every 15 seconds and on window focus. Pending submissions include clients and lawyers; drafts, rejected and verified applications have separate filters. Review the full application, download evidence and record a decision with notes. **User management → Full details → Verification** also shows application information and all files.

Existing verified lawyer badges remain unchanged by the migration. Legacy documents count toward the new checklist. Existing accounts must fill in missing fields when they next submit an application. Nothing automatically approves a newly registered account.
