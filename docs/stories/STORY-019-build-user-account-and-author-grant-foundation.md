# STORY-019. Build the user account and author grant foundation

- **Status:** Complete; [Goody3/discover-jesus-backend#15](https://github.com/Goody3/discover-jesus-backend/pull/15)
  merged to `dev` after passing CI, including disposable SQL Server validation.
- **Epic:** [EPIC-004](../epics/EPIC-004-secure-content-authoring-and-access.md)
- **Priority:** First identity milestone
- **Dependencies:** None

## User story

As a platform operator, I want to provision and manage Discover Jesus
accounts independently of sign-in, so that adding passkeys later does not
change users' identities or authoring grants.

## Acceptance criteria

1. SQL Server persists a stable application user ID and account status.
   The ID is independent of email, device, and credential. The account model
   can support multiple credentials per user without creating credential
   tables or choosing a WebAuthn implementation in this story.
2. A documented, trusted operator workflow provisions and disables accounts
   and grants or revokes `DraftEditor` and `Publisher`. Provisioning alone
   grants neither role, creates no session, and provides no login shortcut.
3. Lifecycle and grant changes are auditable by actor, target, action, and
   time. Audit records contain no credentials or session secrets.
4. No public registration, account-management HTTP interface, or temporary
   authentication method is exposed.

## Completion checks

- Verify migration and persistence against a disposable SQL Server database.
- Test provision, grant, revoke, disable, and audit behavior with fixtures,
  including an account with no grants.

## Implementation status

- The backend adds an additive EF Core migration, an account lifecycle
  service, and a separate operator CLI. The CLI uses an individually
  attributable SQL identity and does not add authentication or API routes.
- The local Release build, 44 database-independent tests (including the
  account lifecycle fixture and OpenAPI parity), and migration model check
  passed. The disposable SQL Server integration test runs in
  [backend CI](https://github.com/Goody3/discover-jesus-backend/actions/runs/44448877920);
  the build-and-test job and dependency scan both passed. The SQL Server
  test was not run locally. No shared database was changed.
