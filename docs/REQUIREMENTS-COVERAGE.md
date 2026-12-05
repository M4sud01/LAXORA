# Requirements coverage

Source: the user-supplied `requirements.pdf`. Implemented means code and UI are present; it does not imply every platform/environment has been tested.

| ID | Requirement | Implementation |
| --- | --- | --- |
| FR-01 | Role registration | Client/lawyer signup; administrator registration through protected operator CLI |
| FR-02 | Login | Email/password, hashed credentials, JWT cookie |
| FR-03 | Role-based access | API role dependencies and separate client/lawyer/admin navigation |
| FR-04 | Profile management | Personal info and password settings |
| FR-05 | Lawyer search | Practice area, jurisdiction, location, experience and name filters |
| FR-06 | Profile viewing | Full profile modal with photo URL, biography, education and verification |
| FR-07 | Consultation request | Pending appointment with legal issue, selected date and contact |
| FR-08 | Booking | Future availability slots and unique active reservation constraint |
| FR-09 | History | Appointment list with pending/approved/completed/rejected/cancelled tabs |
| FR-10 | Professional profile | Auto-created on lawyer signup, then professional form |
| FR-11 | Profile update | Editable form; changes trigger re-verification |
| FR-12 | Credential upload | Private bar license, certificate and identity files |
| FR-13 | Consultation management | Request list, approve/reject, participant conversation |
| FR-14 | Appointment management | Schedules, approval/rejection, future-slot reschedule |
| FR-15 | Admin dashboard | Platform totals and recent activity |
| FR-16 | Manual lawyer creation | Admin form creates user and professional record |
| FR-17 | Verification | Protected file review, approve/reject, badge and decision note |
| FR-18 | User management | List, update name/phone, block/unblock, soft-remove |
| FR-19 | Practice areas | Add, rename, delete unused categories |
| FR-20 | Notifications | New request, appointment state/reschedule, verification and message notifications |
| FR-21 | Communication | Appointment-linked messages with ownership enforcement |
| FR-22 | Reports | Totals, statuses, activity log and CSV export |

## Non-functional requirements

| IDs | Measures provided | Qualification |
| --- | --- | --- |
| NFR-01–03 | API timing counters, query filters/indexes, PostgreSQL transactions | 2–3 second SLA/concurrent load not benchmarked; large-scale search requires tuning |
| NFR-04–07 | Argon2 hashing (not reversible password encryption), HttpOnly JWT, role/ownership checks, private document storage | Public launch still needs HTTPS, operational controls and malware scanning |
| NFR-08–10 | Responsive layouts, role navigation, loading/error/empty states | Actual browser/device visual acceptance not performed here |
| NFR-11–12 | FK/unique constraints, validation, safe errors and closed-state guards | Integration tests exercise core paths |
| NFR-13 | Backup script for DB and uploaded files | Schedule and off-host retention must be configured by operator |
| NFR-14–15 | Persistent volumes, health checks, restart policy and restore script | No uptime guarantee or disaster-recovery drill performed |
| NFR-16–17 | Separated web/API/DB and appointment-linked extension points | Multiple replicas need shared rate-limit/metrics and shared object storage |
| NFR-18–20 | Separate auth/models/schemas/operator modules, typed UI and generated OpenAPI | Initial implementation; larger teams may split handler/UI modules further |
| NFR-21–22 | Standards-based responsive frontend, Docker cross-platform instructions | Chrome/Firefox/Edge/Safari and OS matrix not executed |
| NFR-23–24 | Transactions, unique active slot reservation and row-locked transitions | PostgreSQL concurrency test supplied, not executed in delivery environment |
| NFR-25 | Health route, admin process counters, recent audit activity | In-process metrics reset on restart; external monitoring is an operations task |


## Requested V2 enhancements

| Request | Implementation |
| --- | --- |
| Better UI/UX and CSS | Navy/champagne/ivory responsive refresh, workspace identity, card hierarchy, improved forms/tables, readable message layouts |
| Separate registration/login | Nine dedicated role/action routes including dashboards; invite-only admin signup |
| Logo/branding | Original logo retained in sidebar and every authentication portal |
| 3D pictures | Two generated, locally bundled legal and communication illustrations |
| Admin sees client/lawyer details | Authorized complete account modal with personal/professional data, documents, appointment history (private messages excluded) |
| Client/lawyer messaging | Persistent direct inbox, mutual replies, read/unread state, paginated history and polling; earlier appointment chats retained |
| Preserve existing running project | Additive migration 002, upgrade instructions and backup-first Windows updater |

## V3 requested updates

| Request | Implementation |
| --- | --- |
| Landing with details, slogan, supplied picture and animation | Root landing, original logo, role cards, features, steps, FAQ, responsive CSS and reduced-motion support |
| Logout for all roles | Header and sidebar buttons; session revocation endpoint |
| Profile photo for all roles | Authenticated upload/remove, decoded/re-encoded private storage, settings and avatars |
| New users visible to admins | Existing registration stores User; management polling, signup notifications, full detail view |
| Client/lawyer verification queue | Explicit draft/save/upload/submit flow, role-aware checklist, admin filters/review and notification |
| Lawyer verification information | Bar enrollment, association, courts, chamber, degree, university, dates and supporting documents; see VERIFICATION.md |

## V4 updates

- Message identity: role-isolated sessions, expected-user guard, actual sender name/role, own messages right and partner messages left.
- Admin privacy: all chat entry points removed; direct and appointment message APIs deny administrator access; no previews in account details.
- Team: five supplied portraits in user-provided order, 3+2 desktop grid, names/roles/university/department and provided GitHub link, 3/3 team roles with 5 unique contributors.
- Vision: separate landing section, all supplied text, CSS depth/animation and existing 3D justice illustration, reduced-motion support.
