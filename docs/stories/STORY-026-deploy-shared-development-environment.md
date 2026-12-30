# STORY-026. Deploy the shared development environment

- **Status:** Complete for the approved development scope; operational
  checks remain unverified and are deferred as recorded in EPIC-004. The
  initial protected backend and passkey-enabled Content Studio were merged to
  their `dev` branches with passing CI; the later Site Admin changes merged in
  [backend #27](https://github.com/Goody3/discover-jesus-backend/pull/27)
  and [Studio #14](https://github.com/Goody3/discover-jesus-web/pull/14).
  The owner reports
  placeholder sites are set up and SSL is confirmed for both development
  hostnames. An external HTTPS check succeeded for each on 2026-11-24 UTC. A
  non-production SQL Server database is available at
  `sql8010.site4now.net`, database `db_9b2441_discoverjesus`; the owner
  confirms the hostnames map to separate sites, the API site supports .NET 10,
  and the database uses SQL Server 2022. The control panel lists a separate
  migration user assigned to the database. Read-only checks confirmed its
  `db_ddladmin`, `db_datareader`, and `db_datawriter` roles and basic migration
  permissions. To conserve the user quota, the owner chose to explore
  repurposing that login for the API with reduced permissions and using the
  database administrator for migrations. The candidate API permissions have
  been applied and metadata-checked using the development API login, but
  hosted workflows have been partially tested as recorded below. An individually attributable
  SQL account-operator identity was not established. The owner now prefers
  an application-level Site Admin workflow instead. The two authoring
  migrations have been applied to development
  and independently spot checked as recorded below. Rollout access,
  configuration isolation, full restore validation,
  and the deployment procedure still need verification. No DNS changes have
  been made by the assistant.
- **Deployment pause:** On 2026-12-27, backend PR
  [discover-jesus-backend#26](https://github.com/Goody3/discover-jesus-backend/pull/26)
  was merged to `dev` after passing build/test and dependency-scan CI. Release
  backend and web artifacts built successfully. Deployment was paused before
  hosted upload because no restorable development backup was available and the
  owner declined the $24 annual paid backup purchase. Studio WebDeploy was
  temporarily enabled for deployment preparation and then disabled again.
- **Development deployment:** On 2026-12-27, the owner confirmed backups were
  not required for this single-developer development environment and authorized
  deployment. Backend revision `b54d704` and Studio revision `d566628` were
  published to `api-dev` and `studio-dev`. `/health` returned HTTP 200,
  database-backed published discovery returned HTTP 200, Swagger returned 404,
  and anonymous `/api/pages/` returned 401. The Studio homepage and its JavaScript
  and CSS assets returned HTTP 200. The development SQL migration history already
  contained all seven migrations, including registered profiles and passkeys;
  EF reported no pending model changes, so no database migration was applied.
  Hosted passkey sign-in options and self-registration options returned HTTP 200.
  A fictitious self-registration options probe created a challenge only; it did
  not create an account or passkey.
- **Studio API base correction:** The initial deployed Studio build sent API
  requests to `studio-dev` and exposed a session-check 404. It was rebuilt with
  `VITE_API_BASE_URL=https://api-dev.onebreathpeople.com` and redeployed.
  Reloaded sign-in then reached the API and returned unauthenticated HTTP 401;
  Safari on the physical iPhone completed passkey sign-in. CORS preflight from
  the exact Studio origin allowed the API origin and credentialed requests.
- **Transfer security:** The owner reports that the previously exposed
  deployment credential was rotated and that SFTP or FTPS is available.
  The new credential and secure transfer path have not been independently
  verified; no credential is recorded here.
- **Site Admin database migration:** With owner approval, the Site Admin
  migration and an object-level `EXECUTE` grant to the existing API database
  user were applied together in a guarded transaction on development. The
  migration SQL was transcribed from the generated script. A fresh connection
  confirmed the migration record, table, trusted foreign key and audit check,
  procedure, no open transaction, and no Site Admin accounts. The stored
  procedure definition's SHA-256 matched the generated script. Under API-user
  impersonation, SELECT on the new table and EXECUTE on the procedure were
  effective; direct insert/delete on Site Admin and author-grant tables and
  audit update/delete were not. A no-change procedure call as a non-admin
  returned the expected denial. This does not verify a successful grant,
  bootstrap, or deployed application workflow. No SQL user was created.
- **Initial Site Admin:** The owner supplied and confirmed the intended
  account after being told it had no authoring grants, unlike the account
  used in the earlier DraftEditor test. With separate approval, a guarded
  serializable SQL transaction using the existing database administrator
  established that account as the first Site Admin and recorded an audit
  entry. A fresh connection confirmed one administrator, the selected
  account, the audit entry, no authoring grants for that account, and no open
  transaction. The bootstrap CLI was not used or validated against the host;
  hosted CLI bootstrap and exceptional recovery remain unverified.
- **Site Admin deployment and hosted check:** The development API DLL and
  OpenAPI snapshot were replaced with the prepared build from backend checkpoint
  `ce5a3ac`; downloads of both matched the prepared files byte-for-byte. The
  existing API `web.config` was retained; `/health` returned 200 and anonymous
  access to `/api/site-admin/accounts` returned 401. The Studio build from web
  checkpoint `b10f02e` was deployed with the development API origin, adding its
  hashed assets before replacing `index.html`. The served index and both assets
  matched the prepared files by SHA-256; existing assets, `web.config`, and
  `.well-known` were not replaced.

  On 2026-12-29, the owner accepted the deployments and hosted checks already
  performed for development closeout without repeating a same-artifact
  redeployment. The later Studio dependency patch merged to `dev` has not been
  deployed to the development site.

  The owner signed in with the bootstrapped account's passkey; Studio showed
  `SiteAdmin` and the account list. A temporary self-grant and revocation of
  `DraftEditor` each produced an access-updated message and refreshed the
  displayed session roles. The account returned to Site Admin-only access.
  A temporary Publisher grant to the supervised DraftEditor was then observed,
  and that account published the existing `en` test draft. The grant was
  subsequently revoked with owner approval; the account returned to
  DraftEditor-only access. After signing in again, Studio showed DraftEditor
  without Account access, and a direct request to
  `GET /api/site-admin/accounts` returned `403` in Safari's network inspector.
  Other non-admin grant-management operations and recovery remain unverified.
- **Hosted read and origin recheck:** On 2026-12-29 UTC, anonymous HTTPS
  requests returned `200` for `/health` and published discovery with `en-US`,
  `401` for `/api/pages/` and `/api/site-admin/accounts`, and `404` for
  `/swagger` and `/swagger/v1/swagger.json`. Published discovery returned 12
  entries whose fields and UUIDs matched the checked-in summary contract; an
  anonymous published-content request for one returned `200` and its draft
  request returned `401`. A `GET` preflight for the Site Admin account-list
  endpoint returned the exact Studio origin and credential permission for the
  approved Studio origin. A preflight with `https://example.com` returned no
  CORS allow-origin or allow-credentials header. These are sampled checks, not
  verification of all pages or routes, the complete CORS configuration,
  request limits, or authenticated authorization.
- **Request-size closeout decision:** The owner does not require testing a valid
  hosted authoring payload at the 1 MiB boundary or identifying the layer that
  enforces the hosted size limit for EPIC-004 closeout. Both remain unverified
  objectives; the limited size and rate-limit evidence is in
  [STORY-023](STORY-023-apply-origin-and-request-limits.md).
- **Registration update:** On 2026-12-17, the owner authorized and the
  assistant applied the registration-profile migration to the development
  database without a confirmed current backup. The migration history and
  profile table structure were checked; see
  [STORY-028](STORY-028-register-an-account-from-ios.md). Registration
  deployment and hosted validation remain open.
- **Epic:** [EPIC-004](../epics/EPIC-004-secure-content-authoring-and-access.md)
- **Priority:** Start hosting and hostname setup early
- **Dependencies:** No feature prerequisite for provisioning. Coordinate
  the protected authoring rollout with
  [STORY-025](STORY-025-enable-passkey-sign-in-for-content-studio.md).

## User story

As a platform maintainer, I want a repeatable, hosted development environment
so that I can validate Content Studio and the backend without running either
on my Mac.

## Acceptance criteria

1. Use the existing myASP.NET `W1050-US` hosting plan and available
   non-production SQL Server database. Use
   `https://studio-dev.onebreathpeople.com` for Content Studio and
   `https://api-dev.onebreathpeople.com` for the backend. The platform owner
   confirmed DNS control. This origin selection is recorded in
   [ADR-0007](../../architecture/decisions/0007-content-studio-passkey-authentication.md).
2. Deploy the backend and Content Studio at the development origin. Use
   non-production SQL Server data and designated test author accounts.
   Keep configuration and secrets out of source control, and do not expose
   SQL Server through the public application endpoints.
3. Keep any interim deployment with unprotected authoring private. Do not
   expose the shared environment to testers until the intended reader and
   authoring policies are active. Hosted configuration does not expose
   Swagger or enable any development authentication bypass.
4. Document how to deploy and redeploy known revisions, apply database
   migrations to the intended environment, check service health, and
   recover from a failed deployment. No production deployment is in scope.

## Planning notes

- myASP.NET's current documentation lists .NET hosting, SQL Server, Web Deploy
  and GitHub Actions deployment guidance, and managed Let's Encrypt
  certificates. The owner confirms the hostnames map to separate sites and
  that the API site supports .NET 10.
- The merged backend `dev` branch targets .NET 10. The owner reports SQL
  Server 2022; hosted configuration, forwarded-proxy behavior, and database
  target and permissions have not yet been verified.
- Before exposing the shared environment, verify that both development
  hostnames map to the intended sites, identify the non-production SQL Server
  target and migration permissions, and arrange secrets through the provider's
  secure configuration mechanism. Keep the environment private until
  anonymous-reader and protected-author access checks pass.
- On 2026-11-24 UTC, HTTPS requests to both development hostnames returned
  HTTP 200 with successful certificate validation. Both presented the same
  SSL.com-issued certificate, valid until 2027-06-10 01:37 UTC, with names
  `api-dev.onebreathpeople.com`, `studio-dev.onebreathpeople.com`, and
  `api.onebreathpeople.com`. These checks establish reachability and certificate
  coverage from this machine, not the intended site mappings or deployed app
  behavior. The owner will manage certificate renewal; because the certificate
  also covers `api.onebreathpeople.com`, coordinate changes and renewal
  accordingly. myASP.NET's
  [managed Let's Encrypt guidance](https://www.myasp.net/support/kb/a1885/do-you-support-lets-encrypt-free-ssl-tls-certificates-in-shared-hosting.aspx)
  describes automatic renewal for its managed Let's Encrypt certificates; it
  does not establish how the observed SSL.com certificate is renewed.

## Deployment preparation (not yet verified on the host)

The following is a preflight and proposed sequence, not authorization to
deploy. Application details were checked against backend `dev` revision
[`98b9311`](https://github.com/Goody3/discover-jesus-backend/tree/98b931108ae39ec24c2b2ae8378ddc81e70fb3a8)
and web `dev` revision
[`d566628`](https://github.com/Goody3/discover-jesus-web/tree/d56662805923bd0d91c02a52f2e828d25986d91d).
Select and record reviewed revisions again before deployment; `dev` may move.

### Provider and database preflight

- The owner confirms the two hostnames map to separate sites and the API site
  supports .NET 10. Confirm the effective API runtime configuration and
  Studio static-file handling. The provider's
  [ASP.NET Core hosting overview](https://www.myasp.net/asp.net_core_hosting)
  advertises .NET 10 and deployment through Web Deploy, FTP, or GitHub.
- Confirm how the sites can be kept private during rollout and testing, and
  how the operator will restrict or open access after the security checks.
  HTTPS alone is not an access restriction. The owner has deferred work on
  temporary public-access restriction. No deployment has been authorized;
  revisit the rollout access plan before deployment and do not expose an
  unprotected authoring deployment or invite testers before checks pass.
  On 2026-11-25 UTC, the API site's control panel showed an IP Deny list with
  no entries and a dynamic restriction tab. An allowlist or other private
  rollout mechanism was not established by this inspection. Provider guidance
  for [IIS IP restrictions](https://www.myasp.net/support/kb/a2127/how-to-set-iis-restrictions-prevent-wordpress-be-hacked-by-login-and-xmlrpc_php.aspx)
  describes an allowlist for a different use case; whether it can protect
  both whole sites on this plan, including through the real proxy, remains to
  be tested before relying on it. The owner selected investigation of an
  allowlist. Check approved IPv4/IPv6 paths, proxy behavior, independent
  allowed and denied networks, and a rollback method; do not enable trust in
  client-supplied forwarding headers or assume that a deployment preserves
  site-level configuration.
  A temporary API-placeholder test on 2026-11-25 UTC used an IIS `ipSecurity`
  allowlist: the approved Wi-Fi network received HTTP 200, and the owner
  reported HTTP 403 over cellular after confirming it had been reachable.
  The temporary file was removed; the file manager showed only the original
  placeholder, Wi-Fi returned HTTP 200, and the owner confirmed cellular
  access was restored. Studio remained reachable during the test. This checks
  those network paths on the API placeholder only, not the deployed API,
  Studio, all possible proxy paths, or spoofed headers. The sites are not
  currently restricted by this test.
  A separate temporary Studio-placeholder test on 2026-11-25 UTC used the
  same IIS allowlist. Wi-Fi received HTTP 200; the owner confirmed cellular
  access before the test and reported HTTP 403 while the restriction was in
  place. After removal, the file manager showed only the original placeholder,
  Wi-Fi returned HTTP 200, and the owner confirmed cellular access was
  restored. The API remained reachable during the Studio test. This does not
  establish protection for deployed artifacts or all network and proxy paths.
  On 2026-11-26, a read-only inspection of the API site's IP Deny panel showed
  an empty deny list. Its dynamic restriction tab had the rate-based rule
  enabled at 500 requests per 60,000 milliseconds and the concurrent-request
  rule disabled. This is not an approved-network allowlist; the inspection does
  not establish a private rollout gate. The Studio site's current IP Deny
  settings were not inspected.
- Identify the non-production SQL Server and database, engine version, network
  access, TLS certificate validation, migration permissions, and a tested backup
  and restore path. Confirm the target is distinct from any future production
  database. Keep the application and individually attributable account-operator
  identities separate, and verify their required permissions. The proposed
  quota-saving approach uses the database administrator only for reviewed
  migrations and repurposes the existing migration login for the API after
  removing broad write and schema privileges; do not expose the API before
  its restricted configuration and hosted workflows are verified.
- The separate SQL operator identity above describes the existing CLI
  approach. The owner chose application-level Site Admin grant management
  using the existing application connection; its partial implementation and
  validation are described above. Independent SQL audit attribution remains
  unresolved.
- The owner reports that additional MSSQL users can have selected roles and
  permissions, subject to the plan's user quota. These users are intended for
  applications and scripts and cannot connect through SSMS. The
  `AuthorAccounts` CLI is a separate application and does not itself require
  SSMS, but its connection, network access, required permissions, and
  individually attributable SQL `ORIGINAL_LOGIN()` audit identity must be
  verified before relying on an additional user. Confirm the quota supports
  the required identities; do not assume permissions are already granted.
- On 2026-12-29, a read-only check using the existing development database
  administrator found `db_owner` membership, effective `CREATE PROCEDURE`
  and database `CONTROL`, and the existing API database principal. This supports
  investigating the owner-selected stored-procedure approach without a new SQL
  login. It does not prove that creating the procedure, granting `EXECUTE`, or
  running the future workflow will succeed. No permissions were changed.
- A subsequent read-only development check found the same seven existing
  migrations and no Site Admin table, procedure, or migration record. Under
  database-user impersonation, `discoverjesus_migration` had read access to
  the existing account, profile, and grant tables and belonged to
  `db_datareader`, but not `db_datawriter`. It lacked direct grant-table
  insert and delete and schema-wide execute. It could insert account audit
  records, but could not update or delete them. The new table and procedure
  do not yet exist, so their effective permissions and the procedure execution
  remain unverified. No permissions or database data were changed.
- The control panel showed 2 of 5 additional SQL users in use. The owner
  chose to proceed without creating another development database user. No
  operator account was created; an individually attributable operator
  identity and its permissions remain unresolved before account provisioning
  and passkey enrollment can be validated.
- On 2026-11-24, read-only checks connected as `discoverjesus_migration` to
  the development database and confirmed its SQL Server 2022 version, the
  three migration roles without `db_owner`, `db_securityadmin`, or
  `db_accessadmin`, CREATE TABLE and ALTER on `dbo`, and SELECT and INSERT on
  the migration history table. Its history matched the four-migration baseline
  observed on the restored disposable database before testing. At that time,
  the account and passkey migrations had not been applied to development.
- On 2026-11-24, a read-only check of the existing database administrator
  confirmed `db_owner` membership and effective ALTER on `db_ddladmin` and
  `db_datawriter`, plus CONTROL on `dbo` and CREATE TABLE. The hosting user
  manager did not show a role-edit control. SQL role changes and narrowly
  At that time, scoped API grants had not been applied to the development login.
- On 2026-11-27, a read-only administrator check confirmed that the development
  user still directly belongs to `db_ddladmin`, `db_datareader`, and
  `db_datawriter`, with no direct object or column permissions. The migration
  history still contained the same four baseline migrations. This did not
  establish all effective permissions or authorize changes; at that time the
  candidate passkey grants depended on the pending migrations.
- On 2026-11-29 UTC, after the development migrations, a read-only
  administrator inspection again found direct membership in `db_ddladmin`,
  `db_datareader`, and `db_datawriter` for `discoverjesus_migration`, plus
  a database `CONNECT` grant and no direct object or column grants. This
  inspection did not establish all inherited or effective permissions and did
  not change them. At that point the account was unsuitable for API deployment.
- On 2026-11-29 UTC, the owner accepted retaining `db_datareader` for
  development despite its database-wide read access, to prepare the tested
  candidate permissions. This did not approve applying them. A read-only
  administrator check found all 18 targeted tables and 11 targeted update
  columns. A commented review-only list was checked against the documented
  candidate; the later rollback-only rehearsal is recorded below. A persistent
  transaction, recovery plan and post-change verification require separate
  review and approval.
- On 2026-11-29 UTC, the owner approved a rollback-only development permission
  rehearsal for `discoverjesus_migration`, with writers stopped. The rehearsal
  temporarily applied the candidate grants in a guarded transaction, checked
  selected allowed and prohibited permissions under user impersonation, and
  reported rollback. A fresh administrator connection independently confirmed
  the original three role memberships and only the direct `CONNECT` grant.
  The positive permission checks passed, but the negative checks treated
  unknown (`NULL`) results like denials, so they do not independently prove
  every expected denial. No application workflow was run. This rehearsal did
  not approve or apply a persistent permission change.
- The owner subsequently approved one corrected rollback-only rehearsal with
  fail-closed handling for unknown permission results. This does not approve
  a persistent permission change. The corrected rehearsal passed 68 selected
  positive and 10 selected negative effective-permission checks plus role
  checks, and reported rollback. A fresh administrator connection confirmed
  restoration of the original three roles and only the direct `CONNECT` grant.
  These are permission metadata checks under impersonation, not an API workflow
  test or proof of least privilege.
- On 2026-11-29 UTC, the owner separately approved applying the same candidate
  permissions permanently to `discoverjesus_migration` on development, with
  writers stopped through verification. Reversing a committed change and
  restoring the former broad roles requires separate approval. The guarded
  transaction passed the corrected role and effective-permission checks and
  reported commit. A fresh administrator connection verified that
  `db_datareader` was the only direct role and that all 50 direct permissions
  exactly matched `CONNECT` and the candidate object and column grants. This
  does not verify every inherited permission, application workflows, or least
  privilege.
- A subsequent read-only connection using the actual
  `discoverjesus_migration` login reached the intended development target with
  `dbo` as its default schema. It reported `db_datareader` membership without
  `db_datawriter` or `db_ddladmin`, and all 78 selected effective-permission
  checks passed with no unknown results. It read the same representative
  content counts: 13 pages, 24 components, and 24 reusable components.
  These checks do not exercise API writes, passkey workflows, or the hosted
  application's connection settings; the saved connection's TLS configuration
  was not independently inspected.
- On 2026-11-24, a disposable-database transaction temporarily removed the
  mirror login's `db_ddladmin` and `db_datawriter` roles, retained
  `db_datareader`, and applied candidate grants. All 26 selected effective
  permission checks matched expectations, including content writes and audit
  inserts, and denial of grant writes, audit changes, and schema changes. The
  transaction was rolled back; the mirror login's three original roles and
  absence of direct object grants were verified afterward. This checks SQL
  permission metadata under user impersonation, not real API workflows or all
  possible privileges. `db_datareader` still permits database-wide reads.
  Candidate grants, based on the cited backend revision, were:
  - INSERT, UPDATE, DELETE on `Pages`, `Components`, `Bindings`, `Actions`,
    `ReusableComponents`, `ReusableComponentDrafts`,
    `ReusableComponentRevisions`, `ReusableComponentRevisionLineages`,
    `PageContentDrafts`, `PageContentRevisions`, and `PageComponentReferences`.
  - UPDATE `AuthorAccounts.Version`; INSERT into `AuthorAccountAudits` and
    `EditorialAuditRecords`.
  - UPDATE `AuthorPasskeyInvitations.ConsumedAt` and `.Version`; INSERT into
    `AuthorPasskeys`, `AuthorWebAuthnChallenges`, and `AuthorWebSessions`.
  - UPDATE `AuthorPasskeys.SignatureCounter`, `.LastUsedAt`, and `.RevokedAt`;
    `AuthorWebAuthnChallenges.ConsumedAt` and `.Version`; and
    `AuthorWebSessions.CsrfTokenHash`, `.LastActivityAt`, and `.RevokedAt`.
  Validate real API and passkey workflows with these grants on the disposable
  database before applying them to development. Future schema or application
  changes may require revisiting the grants.
- The local STORY-028 self-registration implementation requires additional
  account and profile inserts and updates challenge `AccountId` and
  `OptionsJson`, none of which were listed in that earlier candidate. On
  2026-12-18 the owner authorized these four development permissions, which
  were granted and checked under user impersonation; see
  [STORY-028](STORY-028-register-an-account-from-ios.md). The owner reports
  that the API uses this login, but its configuration was not independently
  inspected and hosted registration workflows remain unverified.
- On 2026-11-24, the owner ran a locally hosted API smoke test against the
  disposable database and reported one passing test. With the candidate grants
  temporarily applied, SQL user impersonation and test authentication, it
  created, published, and deleted a synthetic page and checked the two
  corresponding editorial audit records. The test reported successful rollback
  and removal of its account, page, and audit records. A separate read-only
  check confirmed the original three mirror-user roles, no direct object
  grants, and no test pages. SQL Server identity values may have advanced.
  The first attempt failed during test-host configuration before any API
  request; after correcting the runner configuration, the test passed. This
  smoke test does not validate the actual API login, passkey authentication,
  other content workflows, or the full security boundary; do not treat the
  candidate grants as deployment-ready.
- On 2026-11-24, the owner reported a second passing local API smoke test
  against the disposable database. It seeded a synthetic account, passkey
  record, and session as administrator, then impersonated the restricted SQL
  user with `db_datareader` and only the candidate challenge INSERT and session
  column UPDATE grants needed for this test. The actual session-authentication
  handler authenticated the synthetic session; the API created a sign-in
  challenge, refreshed the session CSRF token, and signed out. The test
  reported its transaction rolled back and its synthetic rows removed.
  Separate read-only checks confirmed the three original mirror-user roles,
  no direct object grants, and no passkey with the test's synthetic name.
  This does not validate a real passkey ceremony, API SQL-login credentials,
  invitation handling, or other candidate permissions.
- On 2026-11-24, the owner reported a passing invitation-options API smoke
  test against the disposable database. It seeded a synthetic account, grant,
  and invitation as administrator, then impersonated the restricted SQL user
  with `db_datareader` and the candidate challenge INSERT grant. The API
  rejected an invalid token and returned registration options for the valid
  token; the test checked that exactly one challenge was linked to the account
  and invitation and that the invitation remained unconsumed. The test
  reported rollback and removal of its synthetic rows. A separate read-only
  check confirmed the original mirror-user roles and no direct object grants.
  This does not complete enrollment or validate invitation consumption,
  passkey verification, or the API SQL login.
- On 2026-11-24, the owner reported a passing invitation-enrollment API smoke
  test on the disposable database. A synthetic software authenticator passed
  the backend's FIDO2 registration verification with `none` attestation.
  Using SQL user impersonation, `db_datareader`, and the candidate grants needed
  for enrollment, the API consumed the invitation and challenge, created a
  passkey, session, and account audit, and rejected a replay. The test reported
  rollback and removal of its synthetic rows. A separate read-only check
  confirmed the original mirror-user roles, no direct object grants, and no
  passkey with the test's synthetic name. SQL identity counters may have
  advanced. An in-memory run of the same synthetic ceremony also passed.
  This does not verify physical user presence or user verification, a signed
  passkey sign-in, a physical iPhone, the actual API SQL login, or other
  candidate permissions.
- On 2026-11-24, the owner reported a passing signed passkey sign-in API
  smoke test on the disposable database. An administrator seeded a synthetic
  account and public credential, then the API ran under SQL user impersonation
  with `db_datareader` and the candidate grants needed for sign-in. The API
  rejected an assertion signed by a different key, accepted a correctly signed
  software assertion, updated the credential counter and last-used time,
  consumed the challenge, created a session, and rejected a replay. The test
  reported rollback and removal of its synthetic rows. A separate read-only
  check confirmed the original mirror-user roles, no direct object grants, and
  no passkey with the test's synthetic name. The same test also passed with an
  in-memory database. This does not validate physical user presence or user
  verification, an iPhone, the actual API SQL login, or other candidate
  permissions.
- On 2026-11-24, the owner reported a passing passkey-revocation API smoke test
  on the disposable database. An administrator seeded a synthetic account,
  two passkey records, and one session for each; the API used the real session
  handler under SQL user impersonation with `db_datareader` and the candidate
  grants needed for revocation. Revoking one passkey invalidated its session,
  updated the account version, and wrote an account audit while the other
  session remained usable. The API rejected revocation of the last active
  passkey. The test reported rollback and removal of its synthetic rows. A
  separate read-only check confirmed the original mirror-user roles, no direct
  object grants, and no passkeys with the test's synthetic name. The same test
  also passed in memory; SQL identity counters may have advanced. This does
  not validate a physical authenticator or the actual API SQL login.
- On 2026-11-24, owner-approved rollback-only SQL tests exercised the full
  candidate grant set under mirror-user impersonation. SQL Server denied all
  nine attempted operations: inserting, updating, or deleting an author grant;
  disabling an author account; updating or deleting either account or editorial
  audit records; and creating a table. An initial combined test encountered a
  transaction-state error, so the checks were rerun in separate transactions.
  The retry initially misclassified the account-disablement denial because it
  returned column-permission error 230 rather than object-permission error 229;
  a separate retry confirmed that UPDATE on `DisabledAt` was denied. A fresh
  connection confirmed the original mirror-user roles, no direct object
  grants, no named test audit rows or tables, and no open transaction. Identity
  counters may have advanced. These checks do not prove every possible
  privilege boundary or validate the API's actual SQL login.
- On 2026-11-24, the owner reported a passing page-content smoke test using the
  actual `reusabledb_migration` SQL login on the disposable database. With
  owner approval, the candidate grants were committed temporarily so the
  API's own SQL transactions could run. The test connected with certificate
  validation, checked the login and selected effective permissions, then used
  test authentication to create a synthetic page, save an empty-sections
  draft, publish and read it, start a draft from the published version, and
  delete the page. Cleanup removed the test records and restored the original
  roles and grants. An independent read-only check confirmed the original
  roles, no direct object grants, and no test account, grant, audit, or page
  rows. Identity counters may have advanced. This validates the disposable
  mirror login and this limited content path, not the development login,
  component references, real passkey authentication, or the full grant set.
- The owner reports that an existing database can be restored via **Databases
  > MSSQL > Restore** using a compatible `.bak` file uploaded through the
  control panel (up to 2 GB) or one already on the account. Larger files can
  be uploaded to the account's `/db` folder and selected for restore; monitor
  the work queue. Confirm a secure transfer method if uploading files. This
  guidance alone does not establish a complete recovery procedure; verify
  backup integrity, storage permissions, and recovery before relying on it.
  Restoring an existing database can overwrite data and requires explicit
  approval after assessing data loss.
- The provider's [MSSQL backup instructions](https://www.myasp.net/support/kb/a2022/how-can-i-backup-mssql-database-from-hosting-control-panel.aspx)
  describe queuing a backup from the database panel and placing the result in
  `\www\db\`. Its [restore instructions](https://www.myasp.net/support/kb/a2048/how-can-i-restore-mssql-database-to-your-server.aspx)
  describe selecting a backup to restore to a separate database. These are
  published instructions, not verification of the current account's controls,
  backup integrity, storage permissions, retention, or recoverability.
- On 2026-11-27, a read-only control-panel inspection showed Backup and Restore
  controls for the development database. Its File Manager opened `/db` and
  listed an existing 6.6 MB development-named `.bak` file, modified
  November 24 according to the panel. Its contents and storage access
  controls were not checked.
  No backup or restore was initiated during this inspection.
- The provider's [file-permission guidance](https://www.myasp.net/support/kb/a2173/how-to-change-file-permission-from-control-panel.aspx)
  says the control-panel permission button is disabled and permissions are
  managed server-side. This does not establish the effective permissions or
  web accessibility of the account's backup folder; provider verification is
  not available. The owner chose to proceed assuming the provider isolates
  these folders, based on prior experience; this assumption is not verified.
- The owner reports creating the most recent development backup on 2026-11-24,
  restoring it to the separate reusable database
  `db_9b2441_fottoldisposabledb` on `sql8011.site4now.net`, and manually
  confirming it was working. A later work-queue inspection showed the
  November 24 backup file restored successfully to that disposable target.
  The control panel identifies that target as SQL
  Server 2022 and lists the separate `reusabledb_migration` user; the owner
  reports assigning the same migration roles. Read-only checks on 2026-11-24
  confirmed the login maps to that database user, the three migration roles
  are effective without `db_owner`, and the user has CREATE TABLE, ALTER on
  `dbo`, and SELECT and INSERT on the migration history table. The restored
  history initially contained the first four backend migrations through revision
  lineage. With owner approval, the account and passkey migrations generated
  from the cited backend sources were applied to the disposable database using
  the mirror login, in separate transactions with target guards. Both history
  entries and all eight new tables, their secondary indexes, foreign keys, and
  trusted check constraints were observed afterward. The full restored contents
  have not been independently checked, and this is not a test of the
  development server's own migration identity.
- On 2026-11-27, with owner approval, a fresh development database backup was
  requested. Work queue item `4037109` reported success, and File Manager
  listed `/db/db_9b2441_discoverjesus_11_27_2026_15.bak` at 6.6 MB. With
  separate owner approval, restore queue item `4037117` reported success for
  that file and the disposable database. Read-only SQL checks connected to
  `db_9b2441_fottoldisposabledb` on `sql8011`, found the expected four baseline
  migration entries, and counted 13 pages, 24 components, and 24 reusable
  components. Those counts matched a subsequent read-only check on development
  `db_9b2441_discoverjesus` on `sql8010`. These spot checks do not establish
  complete data or structural integrity, or validate restoration to the
  development target. No development migration was initiated.
- On 2026-11-29 UTC, the owner confirmed development database writers were
  stopped and approved a fresh development-only backup. Work queue item
  `4040521` reported success and named
  `/db/db_9b2441_discoverjesus_11_28_2026_18.bak` as the destination. The
  provider panel displayed November 28 local time. With separate owner
  approval, restore job `4040529` was queued for that backup to the
  disposable database only; the provider reported success. The owner
  subsequently reported that a target-guarded read-only spot check returned
  the four expected baseline migration IDs and counts of 13 pages,
  24 components, and 24 reusable components. The server/database output and
  exit status were not provided. These spot checks do not establish complete
  data or structural integrity or validate restoration to development.
- On 2026-11-29 UTC, the owner ran the read-only development guard and
  reported its pass marker; an exit code was not provided. The guard checks
  selected prerequisites, not the complete schema or concurrent writers.
- Later on 2026-11-29 UTC, the owner confirmed writers had remained stopped
  since the backup and could remain stopped through migration and
  verification. A repeated read-only guard attempt first failed to log in;
  the owner reported the pass marker and exit status 0 on retry. No
  development migration was run.
- On 2026-11-29 UTC, the owner approved applying the two reviewed migrations
  once to development using the candidate checksum recorded below, with
  writers stopped. Approval was given after noting the separate transaction
  commits and the limitations of the disposable restore spot check; any
  development restore requires separate approval. The owner reported exit
  status 1 but did not provide the preceding migration-command output; the
  execution and database state are unknown. Stop without retrying or running
  `Down` and inspect the database read-only. The first read-only inspection
  attempt failed SQL authentication and established no connection.
- With the owner's selection of the saved development profile, a subsequent
  read-only connection confirmed `sql8010`, the development database and
  administrator login. It found exactly the four baseline migration entries
  and none of the eight proposed author tables. This is a point-in-time
  inspection, not a complete schema comparison or an explanation of the
  reported exit status. The owner was unsure whether the migration command
  had been run, but confirmed no migration command remained running.
  An equivalent read-only guard subsequently passed through the saved
  administrator connection. Do not retry without a newly reviewed plan and
  new approval.
- On 2026-11-29 UTC, after the renewed guard and wrapper checks, the owner
  confirmed writers would remain stopped through verification and approved
  one new attempt using the wrapper described below. The owner reported that
  the preceding wrapper checksum command failed to parse its input and that
  neither the sqlcmd-start marker nor a password prompt appeared. The wrapper
  was therefore not observed to start. A local repetition of the checksum
  command succeeded; the reason for the owner's parsing error is unknown.
- After separate local checks confirmed both wrapper and candidate checksums,
  the owner approved starting the wrapper directly once. The wrapper checks
  the candidate checksum before connecting; its own checksum was checked
  separately rather than by the direct invocation. The owner reported the
  final completion marker and `SQLCMD_EXIT_STATUS: 0`.
- A fresh read-only administrator connection to development found the exact
  six expected migration IDs, all eight author tables and their primary keys,
  the 13 expected secondary indexes, and the 10 foreign keys and three check
  constraints. Index key columns and uniqueness, foreign-key endpoints, and
  check expressions matched the reviewed SQL; indexes were enabled and foreign
  keys and check constraints were enabled and trusted. Counts remained 13
  pages, 24 components, and 24 reusable components. These checks are not a
  full table-column or content-integrity comparison. No application deployment
  or operator-account provisioning is implied.
- Confirm a provider-supported way to supply protected runtime settings that
  will not be overwritten on redeploy or exposed through the site, source
  control, logs, or CI output. Confirm who can read or change them. Do not send
  connection strings, publish profiles, passwords, or invitation tokens in
  chat or commit them. The owner reports that Windows hosting exposes
  application-pool environment variables under **Advanced Tools > Pool
  Manager > Actions > Environment Variables**, and that all sites assigned to
  a pool share its variables. The owner says variables will be shared across
  sites and need unique names. Unique names prevent name collisions but do not
  restrict another site in the same pool from reading values. The merged API
  reads the generic configuration keys listed below. A backend
  worktree implements an optional `DISCOVER_JESUS_API__` prefix; it is not yet
  merged or deployed. Confirm pool assignments, access controls,
  configuration persistence and isolation before storing secrets; separate
  sites do not necessarily imply separate pools.
- The owner relayed an AI Support response confirming that sites assigned to
  the same pool can access its environment variables. The response could not
  verify control-panel or provider-staff access, encryption at rest, inclusion
  in backups or logs, configurable permissions, or a supported secret-storage
  option for this hosting plan. It advised obtaining provider support
  confirmation before storing credentials in environment variables.
- On 2026-11-28, the owner relayed a follow-up provider support response:
  dedicated-pool environment variables are supported for connection strings,
  values are masked rather than readable back in the control panel, and they
  are stored in plaintext rather than encrypted. Support states every site in
  the pool can read them and recommends keeping the API alone in its pool,
  avoiding logs and error output, checking startup configuration, and ensuring
  failing requests do not echo the connection string. Support also states that
  files within the account, including `appsettings.json`, are covered by
  account file isolation. These are provider statements, not independent
  verification of access controls. Provider-staff access, backups and logs,
  effective isolation, and real API secret-handling remain unverified. The
  owner accepted plaintext storage in the API-only pool for development.
  This decision does not authorize configuring a credential; reconfirm pool
  membership and obtain separate approval before doing so. Verify API startup
  configuration and check that failing requests and logs do not expose secrets.
- On 2026-11-28, the API pool's environment-variable list showed no items.
  The panel says keys and values are case-insensitive but gives an example
  only for keys. Whether it preserves the exact case of a supplied value at
  runtime remains unverified; the earlier lowercase marker does not establish
  mixed-case preservation. Resolve this before relying on a case-sensitive
  credential in a pool variable. The provider's AI support could not clarify
  the wording and offered a contact form; no new support ticket was submitted
  for this question.
- A non-secret case-preservation probe was prepared locally on 2026-11-28.
  Local checks distinguished the exact mixed-case and punctuation marker from
  missing, case-altered, and punctuation-altered values; its response does
  not expose the variable value. Its package includes the existing private
  IP restriction. With owner approval, the API pool marker was added; the
  panel reported success and listed its name with the value masked. The owner
  approved stopping API-dev, uploading and extracting the probe package, and
  deleting the uploaded ZIP. The specific extraction job reported success,
  and the panel subsequently listed the probe folder, test `web.config`, and
  original `index.html` but not the ZIP. The hosted `web.config` matched the
  reviewed package byte-for-byte, including the approved default-deny
  restriction; the temporary download was removed. The probe folder listed
  the five expected files, but their contents were not independently compared.
  After the owner approved starting API-dev, the probe returned HTTP 200,
  `Configuration case probe: exact`, and `Cache-Control: no-store`; Studio
  also returned HTTP 200. This confirms preservation of the tested marker,
  not every possible password or connection string. The owner then approved
  stopping API-dev for cleanup, and the panel confirmed it stopped. With
  separate owner approval, the temporary probe folder was deleted; the panel
  reported success and listed only `index.html` and the test `web.config`.
  With separate owner approval, the test `web.config` was deleted; the panel
  reported success and listed only `index.html`. The probe's IP restriction
  was removed with that configuration. With separate owner approval, API-dev
  was started; the panel reported it active, its original placeholder returned
  HTTP 200, and Studio returned HTTP 200. With separate owner approval, the
  non-secret marker was deleted; the panel reported success and subsequently
  showed no environment variables in the API pool.
- On 2026-11-28, a local Production-mode run of the previously built backend
  at `98b9311` used a synthetic connection string pointing to an unavailable
  loopback port. `/health` returned 200, and a database-dependent reader
  request returned 500. The synthetic password marker appeared in neither
  the response nor captured process output. This checks one connection-failure
  path only: it does not prove a successful database connection, complete log
  sanitization, IIS behavior, or handling of real hosted secrets. No real
  credential was used or hosted configuration changed.
- A disposable .NET 10 probe on `api-dev` read a non-secret marker from its
  application pool. Version 1 returned HTTP 200 with the marker present before
  and after a site stop/start. After a separate version 2 deployment, the
  hosted configuration matched the approved package and the probe returned
  HTTP 200 with the marker present; both versions sent `Cache-Control:
  no-store`. The uploaded archives were removed before starting the site.
  After testing, the probe folder, test `web.config`, and pool marker were
  removed; the original placeholder was preserved. The restored API placeholder
  and Studio site returned HTTP 200. The test restriction was removed with
  `web.config`, so the API placeholder no longer has that test restriction.
  These checks do not establish a pool recycle, secret-reader access controls,
  pool isolation, denied-client enforcement, alternate bindings, IPv6 or proxy
  behavior, or the real API's configuration and deployment behavior.
- On 2026-11-25 UTC, the hosting control panel showed one application pool
  containing 17 websites, including `api-dev` and `studio-dev`. The `api-dev`
  pool-assignment dialog showed no other available pool. A create-pool dialog
  offered a 256-1024 MB allocation. The owner subsequently created a new
  pool and moved both development sites to it. A refreshed panel showed only
  `api-dev` and `studio-dev` in that 64-bit, 1024 MB pool, with the other 15
  websites remaining in the original pool. External HTTPS requests to both
  development hostnames still returned HTTP 200 after the move; these are
  reachability checks, not application or isolation tests. Permissions,
  configuration persistence, and actual isolation remain unverified. The two
  development sites still share pool variables. The panel advises out-of-process
  hosting for multiple ASP.NET Core applications sharing a pool; verify the
  chosen hosting model before deployment. Do not put API secrets in shared
  pool variables without an acceptable, verified isolation decision.
- A later read-only pool-manager inspection on 2026-11-25 UTC showed two pools
  and 2048 MB of 3072 MB allocated. The create-pool dialog offered 256-1024 MB
  for another pool. With owner approval, a new 64-bit, 1024 MB pool was
  created for a future Studio move. The panel reported success and, after
  refresh, showed three pools, 3072 MB of 3072 MB allocated, and no sites
  assigned to the new pool.
- On 2026-11-26, with owner approval, the Studio-dev move was submitted to the
  new pool. The work queue first showed it running, then reported an error:
  `Timed out waiting for icacls (busy/unknown response)`. After that error,
  Pool Manager listed API-dev in `daleng-DiscoverJesusDev` and Studio-dev in
  the new `daleng-001F1E` pool. HTTPS requests to both placeholder roots
  returned HTTP 200 after the job error. The pool assignment display therefore
  reflected the intended separation, but the queue error left the file-system
  permission result unresolved at that time; the panel warns sites sharing a
  physical path should use the same pool. The provider's later response is
  recorded below. No secrets were configured; cost remains unverified.
- On 2026-11-26, the owner reported that the AI Support inquiry about this
  pool-move timeout resulted in a submitted helpdesk ticket. The owner provided
  the listing `3736969 | Priority 2 | Live Chat Request 417666 | Nov 26, 2026
  at 12:53 AM` and subsequently supplied the provider's response. Support says
  it manually completed the Studio-dev move, superseding queue item 4029850;
  added read/write pool permissions for the separate Studio-dev and API-dev
  folders; and confirmed that the sites use different physical paths, so their
  separate pools are supported. Support says no operator repair or retry is
  needed. This resolves the move/ACL question per the provider; direct
  filesystem ACL inspection has not been performed. Pool Manager's separate
  assignments and HTTP 200 responses remain panel/reachability observations,
  not independent proof of ACL correctness or runtime isolation.
- On 2026-11-28, a read-only Pool Manager inspection again showed `api-dev`
  as the sole listed site in `daleng-DiscoverJesusDev` and `studio-dev` as the
  sole listed site in `daleng-001F1E`. This is a point-in-time panel
  observation, not independent proof of isolation. No pool settings or
  credentials were changed.
- Determine the actual trusted proxy topology and client-IP behavior. The
  backend rate limits by the remote address; its startup code does not
  explicitly configure forwarded headers. Verify whether the host integration
  supplies trustworthy client addresses or all visitors share a proxy address.
  Do not blindly trust client-supplied forwarding headers.
- The provider's [GitHub Actions guidance](https://www.myasp.net/support/kb/a2275/how-to-use-github-actions-to-auto-publish-your-website-file-to-our-server_.aspx)
  presents Web Deploy as an option for ASP.NET Core. Its example uses an
  automatic push trigger and permits untrusted server certificates; neither
  should be copied as-is. Confirm a manually approved deployment method with
  validated transport certificates, secret storage, and site-specific
  destinations before selecting or implementing automation. The owner reports
  that Windows Web Deploy uses a generated, rotatable password and GitHub
  Actions repository secrets for its credentials. This does not establish that
  a workflow or secrets have been configured or verified for these sites.
- The owner selected investigation of manually approved GitHub Actions with
  Web Deploy and reports that it is enabled for the API site. On 2026-11-25
  UTC, an unauthenticated HTTPS request to the hosting server's Web Deploy
  handler returned 401 with certificate validation enabled. This establishes
  reachability of that handler from the development machine, not the correct
  site-specific endpoint, credential validity, GitHub runner connectivity,
  or permission to deploy.
- On 2026-11-25 UTC, an owner-approved stop/start test stopped only the API
  placeholder using the site-specific control. The control panel showed it
  stopped, an HTTPS request to its root returned 404, the API file manager
  still listed the placeholder, and Studio returned 200. After restarting the
  API site, its root returned 200. This does not establish that uploading or
  Web Deploy works while stopped, that other paths or bindings are unavailable,
  or that either site's allowlist survives deployment. Those must be verified
  before relying on site stop as a private deployment gate.
- In a separate owner-approved test on 2026-11-25 UTC, the API placeholder was
  stopped and a harmless test file was uploaded from the Mac using the hosting
  control panel. The file manager listed it, a request to its path returned
  404 while the site was stopped, and Studio returned 200. The test file was
  removed, the file manager again showed only the original placeholder, and
  after restarting the API its root returned 200 and the test path returned
  404. This validates a single small file upload, not a complete application
  deployment, file contents, alternate bindings, allowlist persistence, or
  provider Web Deploy.
- In a further owner-approved test on 2026-11-25 UTC, a 936-byte harmless ZIP
  was uploaded from the Mac through the control panel while the API placeholder
  was stopped. The queued unzip job reported success, and the file manager
  showed the expected test folder and both root and nested text files. Requests
  to the archive and both extracted files returned 404 while stopped; Studio
  returned 200. The archive and test folder were removed, leaving only the
  original placeholder. After restarting, both API and Studio roots returned
  200. This does not verify file contents or integrity, large packages, repeat
  deployments, alternate bindings, deployed application privacy, or allowlist
  persistence.
- On 2026-11-25 UTC, an owner-approved disposable .NET 10 application was
  uploaded and extracted through the control panel with API-dev stopped. The
  unzip job reported success; the hosted configuration contained the
  out-of-process ASP.NET Core handler and a default-deny IP restriction. The
  uploaded ZIP was removed before starting the site. The Mac received the
  application's distinctive response over HTTPS, and the owner reported a 403
  over cellular with Wi-Fi off; Studio returned 200. The test application and
  configuration were removed while API-dev was stopped, leaving the original
  placeholder. After restart, both site roots returned 200. This test does not
  establish protection for alternate bindings, proxy paths, IPv6, the real API,
  or subsequent deployments. The owner also confirmed the placeholder was
  reachable again over cellular.
- In an owner-approved repeat-deployment test starting on 2026-11-25 UTC,
  two versions of a disposable .NET 10 application were uploaded and extracted
  through the control panel with API-dev stopped for each deployment. The
  first extraction job (queue ID 4017886) remained pending for several minutes
  and succeeded by the next day; the second succeeded within about a minute.
  Each version returned its distinctive response to the Mac, and the owner
  reported a 403 over cellular with Wi-Fi off for each. The second response
  confirms the application binary was replaced. Both ZIPs were removed before
  their respective site starts; the test application and configuration were
  removed while API-dev was stopped. After restart, both placeholder roots
  returned 200, and the owner confirmed the API placeholder was reachable over
  cellular. The local test workspace, including the private address and ZIPs,
  was also removed.
  The configuration files in both packages were equivalent, so the test does
  not independently establish whether the provider replaced or retained
  `web.config`. It does not establish predictable extraction times, protection
  for alternate bindings, IPv6 or proxy paths, or behavior of the real API,
  Web Deploy or future deployments.
- Proposed fail-closed deployment: prepare the approved restriction in each
  final artifact, including the API SDK-generated `web.config`, before upload.
  Keep the affected site stopped during synchronization, verify the deployed
  configuration before starting it, then check allowed and denied networks.
  Keep the site stopped on failure; never publish an unrestricted
  configuration and add the restriction afterward. Store network addresses
  outside the repository and avoid exposing them in build logs. Prepared
  configuration files and archives containing addresses require restricted
  handling and must not be left downloadable from the site. This
  sequence is not yet validated: verify stop coverage, authenticated Web Deploy
  while stopped, configuration contents and persistence across a repeat
  deployment, and secure operator recovery before adopting it.

### Application configuration

The merged API requires `ConnectionStrings:DefaultConnection`,
`WebAuthn:RPID`, and `WebAuthn:Origins` to start outside Development. Use the
ASP.NET Core `Production` environment for the hosted development deployment;
this is an application configuration environment, not a production release.
Its exact-origin validation requires a single matching CORS and WebAuthn
origin. In providers using .NET's environment-variable configuration, the
corresponding settings are:

| Setting | Intended value |
|---|---|
| `ASPNETCORE_ENVIRONMENT` | `Production` |
| `ConnectionStrings__DefaultConnection` | Securely supplied connection to the verified non-production database |
| `WebAuthn__RPID` | `studio-dev.onebreathpeople.com` |
| `WebAuthn__RPName` | Optional display name; defaults to `Discover Jesus Content Studio` |
| `WebAuthn__Origins__0` | `https://studio-dev.onebreathpeople.com` |
| `Cors__AllowedOrigins__0` | `https://studio-dev.onebreathpeople.com` |

On 2026-11-29, with owner approval, the provider reported adding
`WebAuthn__RPID`, `WebAuthn__Origins__0`, `Cors__AllowedOrigins__0`, and
`ASPNETCORE_ENVIRONMENT` to the `daleng-DiscoverJesusDev` pool, with separate
approval for each setting. The intended values were entered as shown above;
the panel masks the saved values. The panel showed `api-dev` as the pool's
only site. The real API has not been deployed, so runtime application of
these settings remains unverified.

On 2026-11-29, the owner reported privately adding
`ConnectionStrings__DefaultConnection` to the same pool and receiving the
panel's success confirmation. Its saved value and hosted database connectivity
have not been independently verified. The provider reports that pool variables
are stored in plaintext.

Origins must be exact, with no trailing slash. Confirm which environment setting
the host actually applies and verify that no other configuration source adds
origins. `Development` exposes Swagger and must not be used on this host.

The pending backend prefix change permits the same application settings with
`DISCOVER_JESUS_API__` added to each name, for example
`DISCOVER_JESUS_API__ConnectionStrings__DefaultConnection` and
`DISCOVER_JESUS_API__Cors__AllowedOrigins__0`. Prefixed settings override
unprefixed settings, but origin arrays may include entries from multiple
providers and must still satisfy Production's validation. The prefix does not
control the host environment and is not secret isolation. Do not configure
these prefixed names on the host until the change is reviewed and deployed.
Local tests of the pending backend change passed for prefixed and unprefixed
configuration, credentialed CORS, invalid Production origins, and OpenAPI and
API safeguards (30 tests); hosted and CI validation remain.

The web application is a static Vite build. Build with Node 22, the checked-in
lockfile and `VITE_API_BASE_URL=https://api-dev.onebreathpeople.com`; publish
the resulting `dist` contents to the Studio site, not the source tree. The API
URL is embedded at build time and is not a secret. The Vite development proxy
does not configure the hosted site. Confirm the provider's static-file/default
document handling and that the Studio does not expose build or secret files.

On 2026-11-24 UTC, local Release publishing of the backend and a Studio build
with the intended API origin both succeeded from clean worktrees whose tracked
files matched the cited revisions. The Studio output contained that origin;
the backend output contained an IIS `web.config`. The Studio build used Node
24 rather than the repository's specified Node 22, and the backend publish was
produced on macOS and included a macOS apphost. These were build checks, not
Windows deployment-ready artifacts or host tests. Build the final artifacts
for the verified host with the project's specified toolchain and repeat
validation before deployment.

On 2026-11-25 UTC, another local Release publish from the recorded backend
sources generated an API `web.config` containing the ASP.NET Core handler and
an `inprocess` hosting model, but no IP restriction. Replacing it with the
placeholder-test configuration would remove the handler. Any deployment
restriction must preserve the generated handler and be checked against the
chosen hosting model; the combined configuration has not been tested on IIS.
On 2026-11-25 UTC, a local, example-only combined configuration was checked
against a fresh Release publish: its XML parsed, retained the generated
handler and `aspNetCore` settings, and added a default-deny `ipSecurity`
section with a documentation-only address. This was a structural check only;
it did not choose the final hosting model, verify a real allowlist, or test
the configuration on IIS. Do not deploy the example.

A later local packaging pass used the isolated backend and web `dev` worktrees.
The API published successfully for `win-x64` as a framework-dependent .NET 10
application. Its SDK-generated IIS configuration retained the ASP.NET Core
handler and in-process hosting settings; the local publish output was augmented
with `ipSecurity allowUnlisted="false"` and no allowed addresses. The Studio
production build succeeded with `VITE_API_BASE_URL` set to the development API
origin, and that origin was found in the generated JavaScript. The build used
Node 24.22.1 because Node 22 was not installed in the detected local version
managers; `.nvmrc` still specifies Node 22, so a final build with the specified
toolchain remains outstanding. The local `dist` output received a root
`web.config` with the same empty, default-deny IP restriction. Both XML files
parsed, and the API handler was verified as preserved. At this stage the
local outputs denied all clients and were not ready to upload. No host files
or settings were changed,
and IIS enforcement, proxy/IPv6 paths, configuration persistence, and
deployment behavior remain unverified. The API publish also contains
`api/openapi.json`; the API only registers Swagger middleware in Development,
but hosted accessibility of that file has not been tested.

On 2026-11-27, the owner supplied one approved IPv4 address in a private local
file. Its permissions were restricted and its format validated without recording
the address here. The two local IIS configurations were updated to clear
inherited address entries, allow that address, and deny unlisted clients; XML
structure and preservation of the API handler and process settings were
checked. The resulting local configurations contain the address and are
restricted to the current user. This does not verify that IIS sees the expected
client address or that the restrictions work on the host.

On 2026-11-27, a temporary official macOS ARM64 Node 22.23.5 runtime was
downloaded into the session workspace and checked against the official SHA-256
listing. Using that runtime and the existing dependencies previously installed
from the lockfile with Node 24, a Studio build succeeded in a separate private
output directory. The generated JavaScript included the intended development
API origin. The local IIS restriction was copied to that output and
structurally revalidated against the private allowlist; the configuration file
and output directory were restricted to the current user. This is a local
build check, not an IIS or hosted access test. These outputs remain preliminary
and must not be uploaded; select the final revisions and regenerate and
revalidate their artifacts and restrictions, then complete the other deployment
prerequisites and approvals first.

On 2026-11-29, the owner selected backend `98b9311` and web `d566628`
for local packaging. Both clean worktrees matched their remote `dev` heads
at that time. A fresh framework-dependent `win-x64` API publish and a Node
22.23.5 Studio build succeeded; the Studio build reused the previously
installed dependencies. The Studio output contains the intended API URL.
Both local outputs received the previously approved single-address,
default-deny restriction, and structural checks confirmed matching rules
and preservation of the API handler and hosting attributes. The output
directories and configuration files are restricted to the current user.
Separate local ZIPs were subsequently created with the output contents at
their roots. Their entries and checksums were verified against the local
outputs, and the ZIP files are restricted to the current user. The ZIPs
contain the private network restriction and must not remain downloadable
from either site. This is not a hosted enforcement or deployment test;
do not upload or deploy these outputs without completing the remaining
preflight and obtaining specific approvals.

On 2026-11-29, the owner confirmed the machine was on the same approved
test network and approved stopping only the API-dev placeholder. The panel
reported the stop complete and showed `Stopped`; the API root returned HTTP
404 and the Studio root returned HTTP 200. This does not verify the current
external address or stop coverage for other bindings. No application was
uploaded or started at that point.

The owner subsequently approved uploading the API ZIP and extracting it to
`/api-dev`. The panel reported the upload complete and listed the archive in
that folder. Extraction was submitted as work queue item `4042698`; its
latest observed status was `Success`. This is not a verification of the
complete extracted contents. The file manager showed the extracted root
`web.config`; its whitespace-normalized editor text matched the local
configuration's length and two non-cryptographic fingerprints. Inspection
confirmed the default-deny rule, a single allow rule, and the API handler and
hosting attributes. This does not establish hosted enforcement or verify all
extracted files. The API remains stopped.
The owner approved deleting the uploaded ZIP; the panel reported one item
deleted and a refreshed search no longer listed the archive. Startup requires
separate approval. Hosted restriction enforcement remains unverified.

The owner then approved starting API-dev only. The panel reported the start
complete and showed `Active`. From the current network, `/health` returned
HTTP 200 with the expected healthy response. An unauthenticated request to
`/api/pages/` returned HTTP 401; the anonymous, database-backed published
pages endpoint returned HTTP 200 with an array for `en-US`. This confirms that
the hosted application could perform that read, but does not independently
identify the connected database or validate write permissions. The current
external address remains unverified. The owner subsequently reported HTTP
403 from a non-approved-network test of `/health`. This does not establish
restriction coverage for other paths, bindings, proxy routes, or IPv6.

The Studio-dev file manager showed `/studio-dev` contained only its existing
`index.html`. The owner approved stopping Studio-dev; the panel reported
success and showed `Stopped`. Its root returned HTTP 404 while API `/health`
returned HTTP 200. The owner then approved uploading the Studio ZIP; the file
manager listed it alongside the placeholder. The owner subsequently
approved extraction and replacement of the placeholder. Work queue item
`4042754` reported `Success` for extracting the Studio ZIP to `/studio-dev`.
The extracted root `web.config` matched the local configuration's
whitespace-normalized length and two non-cryptographic fingerprints. This
does not verify all extracted files or hosted enforcement. The owner then
approved deleting the uploaded ZIP; a refreshed search no longer listed the
archive. The owner separately approved starting Studio-dev; the panel
reported success and showed `Active`. From the current network, the Studio
root returned HTTP 200 and its HTML SHA-256 matched the approved local
`index.html`; API `/health` also returned HTTP 200. This does not verify
Studio assets, browser behavior, or API integration. The owner subsequently
reported HTTP 403 for the Studio root from a non-approved network. This
does not establish restriction coverage for other paths, bindings, proxy
routes, or IPv6.

From the current network, the served Studio JavaScript and CSS entry assets
also matched the approved local build by SHA-256. The deployed Studio
rendered its passkey sign-in screen in the browser. A direct API preflight
using the Studio origin returned HTTP 204 with the matching allowed origin
and credentials headers; an unauthenticated pages request returned HTTP 401
with those headers. A preflight using `https://example.com` returned HTTP 204
without CORS allow headers. These direct requests do not establish an
authenticated browser-to-API workflow or validate other origins and routes.

### Proposed rollout and recovery

1. After approvals and preflight, record the exact backend and web commits,
   artifact versions, intended site destinations, database target, backup
   identifier, and deployment operator in a restricted operational record.
   Keep both sites private while performing the rollout and checks.
2. Take and verify a restorable database backup. Review the migrations and
   generate an idempotent SQL script from the selected backend revision using
   its pinned EF tooling; review it against the current migration history and
   have an authorized migration identity apply it to the verified target.
   The API does not automatically apply migrations on startup. Reconcile
   migration history and failures before retrying; do not assume every schema
   change or partial execution is reversible.
3. Build and publish the selected .NET 10 backend and the configured static
   Studio artifact. Deploy each to its confirmed site using the reviewed
   provider procedure, preserving protected settings. Record the artifacts so
   the same revisions can be redeployed. The exact commands, deployment
   destination and provider-specific steps remain to be verified.
4. Configure the separate trusted-operator connection and permissions described
   in the backend README. Only after migration and explicit approval, provision
   designated test accounts and grants, issue invitations, and deliver tokens
   out of band. Invitation output is sensitive; do not capture it in CI logs.
5. If a deployment or check fails, keep access restricted, preserve diagnostic
   evidence without secrets, and restore the last known-good application
   artifacts and configuration if compatible with the current schema. A
   binary rollback does not roll back database changes. If schema or data
   recovery is necessary, stop writes and use the verified backup/restore
   procedure after assessing data loss and obtaining approval. Revalidate
   access policies, database connectivity, and both sites before reopening.

#### Proposed guarded migration and recovery procedure

This is the preparation checklist used for the development migration recorded
above, not authorization for another execution. The standalone reviewed
migration SQL is not guarded against the wrong database. The candidate's
baseline guard will reject the now-migrated development database.

1. Select the backend commit and review its generated migration SQL. Confirm
   the intended target is `db_9b2441_discoverjesus` on
   `sql8010.site4now.net`, not the disposable database. Record the operator,
   selected revision, script checksum, and backup identifier without secrets.
   Keep both sites private and arrange a maintenance window with all database
   writers stopped; confirm the backup covers the state to be migrated. Take
   and test a newer backup if intervening changes make the existing one
   unsuitable. Obtain separate approval for any backup or restore.
2. Before any schema change, use the authorized development administrator
   connection with validated TLS. In the **same connection** that executes the
   SQL, fail closed unless the database and server identities match the
   approved target, the default schema is `dbo`, the exact four expected
   migration IDs are present and no other history entries exist, the proposed
   table and constraint names do not collide, and required migration
   permissions are effective. Missing metadata, failed checks, or an unexpected
   result must stop execution. These checks do not replace a full schema
   comparison or protect against concurrent writers.
3. Use a runner that handles `GO`, stops on the first SQL error, returns a
   failure status, and does not reconnect between the guards and migration.
   The installed `sqlcmd` advertises `-b` for aborting on error; separate
   synthetic tests and disposable and development migration runs are recorded
   below. Test positive
   and negative guard cases, including wrong target and unexpected history,
   and a failure before a later batch on the disposable target before relying
   on the runner. Obtain separate approval for any test that changes data or
   schema. Do not pass passwords in command arguments, source files, or logs.
4. Only after those checks and explicit migration approval, run the reviewed
   script once. On success, independently verify both new history entries,
   all eight tables, expected indexes and foreign keys, and enabled, trusted
   check constraints. Keep writers stopped until the outcome is understood.
   The two migration transactions can commit independently.
5. On error, timeout, or lost connection, stop: do not automatically rerun or
   execute `Down`. Preserve sanitized diagnostics and inspect history and
   actual schema using a fresh read-only connection; the first migration may
   already have committed. Decide whether a reviewed forward fix or backup
   recovery is appropriate. A restore overwrites the target and loses writes
   since the backup; assess that loss and obtain separate explicit approval.
   If approved, select the verified backup and intended development target
   in the provider's restore workflow, monitor the queue, then independently
   verify connectivity, migration history, representative content, and
   relevant access settings. The November 27 backup was restored and spot
   checked on the disposable server, not restored to development; a complete
   recovery on development remains unverified. A newer backup was subsequently
   restored to the disposable target and spot checked as recorded above.

For preparation, EF Core tooling `10.0.15` generated an idempotent script
locally from the passkey CI-fix worktree with a placeholder connection string
and no database connection. Its migration sources and startup code match the
backend revision cited above, and the script included
`20261121174439_AddAuthorPasskeyAuthentication`. This checks script generation
only; the script was not applied or tested against the hosted target. Before
deployment, regenerate it from the selected revision, provide any required
design-time configuration securely, and review the resulting SQL:

```sh
dotnet tool restore
dotnet ef migrations script --idempotent --configuration Release --output "$MIGRATION_SCRIPT_PATH"
```

The two pending migration source files match the locally available backend
`origin/dev` revision cited above. Their `Up` methods create eight author,
passkey, session, and audit tables and their constraints and indexes; the
second also replaces a check constraint created by the first. Their `Down`
methods drop the new tables and can destroy data added after migration. This
source inspection does not replace review of regenerated SQL or confirmation
of the final deployment revision and target.

On 2026-11-27, a local Release build of the clean `98b9311` worktree succeeded
without dependency restore, and EF tooling generated a restricted local review
copy covering the two pending migrations after the four-migration baseline.
The SQL creates the eight tables and indexes described above, updates the
audit check constraint, and records the two migration IDs. Each migration has
its own transaction and `GO` batch: the first may commit even if the second
fails. The idempotency checks use migration history; the script does not check
the database identity, baseline, or actual schema. No database was contacted
for generation and the script was not applied. Reconfirm the final revision,
target and history, backup, permissions, and approved execution and recovery
procedure before use.

On 2026-11-28, a local review-only file was assembled from the development
guard and the reviewed migration SQL, separated into `GO` batches. It begins
with an intentionally failing batch and must not be executed; that batch is
not a safety mechanism if a client continues after errors. Local checks
compared the assembled components with their input files and confirmed both
migration transaction boundaries. The reviewed backend worktree was clean
at `98b9311`. This is not a tested or approved migration runner, and no
database was contacted during assembly.

On 2026-11-29 UTC, a development-targeted candidate was assembled locally
from the same guard and migration inputs as the disposable runner. The
disposable runner matched those inputs after substituting its target and
completion marker and removing the migration file's UTF-8 byte-order mark.
The candidate was separately compared with its intended inputs; it contains
two independently committed migration transactions. Its SHA-256 is
`7a9fdc3e28558f96b7f8d3c9e53a9878a59ee7d2beee9e37da4102899d7378c2`.
The backend remote `dev` ref and clean review worktree both pointed to
`98b931108ae39ec24c2b2ae8378ddc81e70fb3a8` at this check. The subsequent
approved execution and independent spot checks are recorded above. Do not
rerun this candidate against the migrated database.

For the subsequent attempt, a local shell wrapper was prepared to check the
candidate checksum, invoke the same TLS-enabled `sqlcmd` runner, and report
its exit status in one command. Its SHA-256 is
`4a55833c374dc872d10fd287081fcbd6f8041d7c214df44578151b05c5ea7daf`.
Shell syntax and checksum-failure, mocked SQL success, and mocked SQL failure
paths were checked locally; the owner later used it for the development
migration reported above. It does not change the separate transaction
boundaries or recovery limits.

On 2026-11-27, read-only remote ref checks found backend `dev` at
`98b931108ae39ec24c2b2ae8378ddc81e70fb3a8` and web `dev` at
`d56662805923bd0d91c02a52f2e828d25986d91d`. The backend review worktree was
clean and its HEAD matched that backend ref. These are point-in-time
observations, not a final deployment selection or authorization to deploy.

On 2026-11-27, a read-only development-database administrator check found the
same four migration-history entries, no `dbo` objects or synonyms matching
the eight proposed table names, and no `dbo` objects matching the proposed
constraint names. The connection's default schema was `dbo`; it had effective
CREATE TABLE and ALTER on that schema. These are point-in-time checks, not a
full schema comparison or proof that migration execution will succeed.

On 2026-11-27, a read-only guard was prepared separately from the migration
SQL. An equivalent SQL batch passed on the development administrator
connection and rejected the disposable administrator connection for an
unexpected target, login, or default schema. Isolated negative checks also
rejected a deliberately incorrect expected history and an existing `dbo`
object name. A local comparison found all 29 distinct table and constraint
names from the review script in the guard's collision list. These tests did
not execute the guard from its file, test every rejection path, or join the
guard and migrations into one runner. No migration or database write was
performed.

Two read-only `sqlcmd` test inputs were prepared for the disposable database:
a two-batch session-continuity control and an intentional-error test with a
later-batch marker. The control's target check and first SELECT passed via
the database tool before the `sqlcmd` attempts described below. These inputs
contain no migration SQL and do not test transaction cleanup.
The owner's first `sqlcmd` control attempt failed before connecting because
ODBC Driver 17 could not load OpenSSL 1.0 or 1.1. OpenSSL 1.1 libraries are
present locally; adding their directory to the command's library path got
past that error, but certificate validation then failed because the issuer
could not be found. A retry using the Mac system CA bundle produced the same
validation error; no attempt established a `sqlcmd` connection. A separate
credential-free TLS 1.2 inspection of `sql8011.site4now.net` saw a
`*.site4now.net` leaf issued by `SSL.com TLS Issuing RSA CA R1`, but the
server-sent chain contained only the leaf. The issuer certificate was not
found in either inspected local CA bundle. This inspection did not validate
the chain; no certificate-validation bypass was used for a SQL connection.
On 2026-11-28, the public issuing certificate was obtained from SSL.com's
repository and verified with OpenSSL against the matching certificate in the
macOS system-root keychain. The root was not found in `/etc/ssl/cert.pem`.
A subsequent credential-free TLS 1.2 handshake verified the disposable SQL
server's leaf certificate and hostname using those certificates. A separate
session-local certificate bundle was prepared for a `sqlcmd` test. With that
bundle and encryption requested, an initial control attempt reached a login
failure rather than the earlier certificate error. The same login connected
through the saved disposable administrator profile. On retry, the owner
reported both control markers with the same session ID, demonstrating session
continuity, and subsequently reported exit status 0. The owner then reported
the intentional-error test's pre-error marker, error 51090, and exit status 1;
the shared output did not contain the later-batch marker. These checks do not
test transaction cleanup. A separate credential-free TLS 1.2 handshake
verified the development server's leaf certificate and hostname with the same
bundle. The owner subsequently ran the guard file through `sqlcmd` against
development with encryption requested and reported its pass message and exit
status 0. This is a point-in-time read-only check, not a full schema
comparison or authorization to run migrations. No system trust settings
were changed.

On 2026-11-28, the owner approved a transaction-cleanup test limited to the
disposable database: create a uniquely named probe table, insert a marker in
a transaction, force an error, and check from a new connection that the
marker rolled back. Conditional cleanup is limited to that probe table after
a successful check; unexpected results require stopping for inspection. This
approval does not cover migrations or changes to development.
The owner reported the marker-inserted result, intentional error 51102, and
exit status 1; the later-batch marker was absent from the shared output.
A subsequent read-only check from a new connection found the probe table
empty and returned exit status 0. The guarded cleanup reported removal and
exit status 0. An independent read-only check with database metadata visibility
found no remaining probe object. This tests one error-and-disconnect path,
not every failure mode or the actual migration runner.

On 2026-11-28, a read-only copy of the development guard adapted to the
disposable server, database, and administrator passed through `sqlcmd`,
continued to a later-batch marker, and exited 0. No migration SQL was
included. A second read-only variant with a deliberately incorrect expected
migration ID rejected the history with error 51003 and exit status 1; the
shared output did not contain its later-batch marker. The unmodified
development guard run against the disposable administrator connection
rejected the target, login, or default schema check with error 51000 and
exit status 1; its later-batch marker was also absent from the shared output.
The grouped check does not identify which mismatch caused rejection. These
tests did not execute the guard together with migration SQL.

On 2026-11-28, the owner approved applying the two reviewed migrations to the
disposable database and confirmed its other writers were stopped for the test
and verification. A fresh read-only check found the expected disposable
server, database and administrator, `dbo` default schema, owner membership,
four expected baseline history entries, and no existing proposed table names.
A local runner was assembled from the reviewed inputs, changing only the guard
target to the disposable server and adding a final marker. Its input hashes,
guard substitutions, migration contents and batch boundaries were checked.
The owner reported the final migration marker; the shared output did not
include a process exit status. Independent read-only checks on the disposable
database found six history entries including both new migrations, all eight
author tables and primary keys, the 13 expected named indexes with their
expected uniqueness and enabled status, and the 10 named foreign keys and
three named check constraints enabled and trusted. These checks do not compare
every table-column definition. A further read-only comparison found the
expected primary-key and index key columns, foreign-key endpoints, and check
constraint expressions in the reviewed SQL. This is not a full schema
comparison. That approval did not cover development; the disposable database
was later restored from the newer backup as recorded above.
The owner also reported a possible terminal exposure of the disposable
administrator password. Treat that credential as potentially exposed pending
rotation, which the owner deferred; no credential is recorded here.

Run these commands from the backend repository root; the script path is an
operator-selected location outside the repository, supplied in
`MIGRATION_SCRIPT_PATH`. Securely dispose of the review copy according to the
operator's process after it is no longer needed.

### Hosted verification after SSL and deployment

- Independently verify DNS, certificate hostname coverage, validity, HTTPS
  bindings and renewal for both sites. Verify the API reports
  `GET /health` as healthy, but do not treat it as a database health check:
  it does not query SQL Server. Use the published-page discovery request as a
  separate database-backed check; an empty result may be valid for an empty
  database.
- Verify `GET /swagger` and `/swagger/v1/swagger.json` are unavailable; anonymous
  management requests such as `GET /api/pages/` return `401`, while published
  discovery and content reads work as intended. Check the full
  [route-policy inventory](STORY-022-enforce-authoring-permissions-in-the-api.md#route-to-policy-inventory).
- Confirm the exact Studio origin receives credentialed CORS responses and an
  unapproved origin does not. In a real browser, verify the host-only secure
  session cookie, CSRF enforcement, enrollment, sign-in, sign-out, expiry,
  and recovery. Testing additional passkeys is optional for EPIC-004 closeout;
  credential revocation and recovery remain required behaviors. Confirm
  `DraftEditor` cannot publish, `Publisher` can, and grant revocation or account
  disablement affects an existing session. Observe rate limiting through the
  real proxy. On 2026-12-29, the owner deferred additional hosted Publisher
  authorization, CSRF, cookie/session expiry, existing-session revocation,
  credential-revocation, and recovery checks for EPIC-004 development
  closeout. They remain unverified follow-up work; see EPIC-004.
- Validate the author-to-reader workflow on a physical iPhone per
  [STORY-027](STORY-027-validate-deployed-system-on-physical-iphone.md).
  Repeating deployment of identical artifacts is deferred for development
  closeout. Do not expose the environment to testers until the intended reader
  and protected-author checks pass.

## Completion checks

- Record the backend and Studio deployment process and verify HTTPS access
  from outside the development machine. The owner accepted the deployments
  already performed without a same-artifact redeployment.
- Confirm the deployed versions, intended SQL Server target, and test
  account setup. Verify Swagger is unavailable and anonymous access is
  limited to the intended surfaces.
