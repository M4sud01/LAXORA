# V4 delivery validation

The update modifies the user-provided project. The original supplied logo and existing auth, booking, management and messaging modules are retained.

## Executed

- Backend integration suite: **13 passed, 1 skipped**. Coverage includes auth/role/CSRF, booking workflow, legacy file privacy, admin management, invitations, direct messages/replies/read receipts, pagination and full account access.
- New cases cover registration visibility and admin notifications; valid/invalid profile pictures for all roles, private client/admin photos, public lawyer photos, removal and logout; complete client submission/review/version conflict; document ownership; full lawyer checklist with required higher-court evidence; rejection/resubmission/approval and invalidation after document changes.
- Next.js production build and TypeScript checking passed, generating the landing page, discovery page and all nine role routes.
- Alembic 003 upgrade from the existing v2 SQLite fixture retained **8 users, 6 lawyers, 126 slots**. Existing admin password/login still worked, avatar fields were available, and the new admin verification endpoint responded successfully. The v2 fixture was previously upgraded from v1 with its old data retained.
- PostgreSQL migration SQL compiled offline through revision 003; current OpenAPI generated.
- ZIP excludes dependencies, local databases, secrets, uploads and caches; per-source SHA-256 checksums included.

## Not executed here

- Docker build/Compose startup, live PostgreSQL migration/query execution, or real PostgreSQL concurrency. The booking concurrency test is skipped without a disposable TEST_DATABASE_URL; supplied CI runs PostgreSQL.
- Browser visual QA, real mobile/cross-browser journeys or accessibility conformance measurements.
- Windows execution of the supplied PowerShell updater (source reviewed only).

Run the local acceptance walkthrough in VERIFICATION.md after upgrading. Existing verified demonstration badges remain fictional demo fixtures, not evidence of real professional checks.

## V4 regression coverage

Same-browser client/lawyer/admin logins in one cookie jar: role-aware authenticated identity, distinct sender names/roles, reciprocal sent/received ownership, admin direct-message listing/reading denied, admin appointment-message reading/sending denied, no conversation previews in admin account detail, admin logout preserving client/lawyer sessions, and stale same-role account-switch send denied without inserting a message. Production build and TypeScript passed after team/vision and messaging changes. Existing tests now assert admin message denial rather than read-only access.

Browser visual inspection and a local Docker rebuild were not run for V4 in this environment. The user successfully ran V3 Docker images previously. V4 uses the same database schema and retains all existing accounts/messages/documents.
