# STORY-028. Register an account from iOS

- **Status:** In progress; one debug-only physical iPhone registration has
  succeeded against the hosted development API. Remaining acceptance checks
  are open; Release-build registration is future work, not an EPIC-004
  closeout requirement.
- **Epic:** [EPIC-004](../epics/EPIC-004-secure-content-authoring-and-access.md)
- **Priority:** Next identity milestone
- **Dependencies:** Account foundation in [STORY-019](STORY-019-build-user-account-and-author-grant-foundation.md);
  an agreed registration and passkey architecture.

## User story

As an iOS reader, I want to register an account with a passkey and contact
information, so that I can have a Discover Jesus account while
continuing to read published content without registering.

## Context

On 2026-11-30 the owner requested iOS-initiated registration, collecting name,
email, and mobile number. On 2026-12-02 the owner clarified that initial
registration will not verify contact ownership: a user enters the information
and creates an account without a one-time email or SMS code. A passkey remains
the account credential. Contact details must not be treated as verified
identity or as a recovery method. On 2026-12-03 the owner clarified that
multiple accounts could share all three details. On 2026-12-20 the owner
superseded that direction: a registration matching an existing profile on all
three must be rejected, and at least one must differ under the existing
normalization rules. Individual details need not be unique. A passkey
identifies its associated account.

Registration creates a standard account with no organization membership or
authoring privileges. Stronger validation when requesting elevated privileges
such as Studio access may be considered later; it is not part of this story.
The owner wants the iOS-created passkey usable in Studio where supported, but
the cross-client passkey design remains open. This new interface starts clean;
there is no requirement to migrate existing invited accounts or credentials.

The existing [ADR-0007](../../architecture/decisions/0007-content-studio-passkey-authentication.md)
records the earlier invitation-based implementation. The owner rejected
invitations as the target requirement. Proposed
[ADR-0008](../../architecture/decisions/0008-self-registration-and-shared-account-identity.md)
records the new direction. The backend API contract describes registration;
the separate shared OpenAPI contract is preserved under ADR-0005.

The iOS app has a debug-only registration form preview with required-field
checks. Its duplicate warning can be simulated or checked when requesting
passkey registration options from the development API at
`api-dev.onebreathpeople.com`; the request sends the entered
details to that API. The updated local preview requires editing after a
duplicate warning. The updated backend was deployed to development on
2026-12-27; the physical iPhone check subsequently blocked a full-match
registration. The old confirmation override has not been independently
tested against that deployment. The preview is not exposed in release builds.
A debug-only completion client
prepares a passkey response for identical in-memory retries. A debug-only mapper
constructs an Apple platform-passkey request from compatible options for
`onebreathpeople.com`; the preview now connects the returned options to the
native adapter and in-memory ceremony coordinator, which create a passkey and
submit or retry completion. One native end-to-end test succeeded on 2026-12-19,
as recorded below. The preview retains an ongoing ceremony when its screen is left
and cancels a pending options request. It prevents repeated starts while a
request is tracked and ignores a cancelled response after reopening; a cancelled
request may still be processed by the server. Four focused simulator
interruption tests passed on 2026-12-12. For an unconfirmed completion, it shows
the error and requires confirmation before starting over discards the in-memory
retry. Following the owner's choice, unexpected Apple passkey-creation errors
now lead to a warning that a passkey may have been created before the tester
can start over; explicit Apple cancellation remains retryable. Eighteen
focused simulator tests for the platform adapter, ceremony, and interruption
handling passed on 2026-12-12. The system-error callbacks were simulated; real
device behavior remains unverified. It does not recover after app termination,
app data loss, or challenge expiry. On 2026-12-12, 38 registration simulator
tests and a Release simulator build passed; cancellation is shown explicitly
as retryable. An unsigned Debug build for the physical iOS target also
succeeded, with a minimum iOS version of 27.2. These checks do not verify
signing, installation, associated-domain acceptance, or the native device flow.
Apple's documented
[`webcredentials` association](https://developer.apple.com/documentation/authenticationservices/supporting-passkeys)
is prepared for app bundle `com.onebreathpeople.discoverjesus`. On 2026-12-07,
the root site's deployed extensionless association URL returned HTTP 200 with
`application/json` and JSON matching the published file. This does not confirm
that Apple has fetched or accepted it on the device. A signed debug build was
installed on the paired iPhone; the development registration endpoint
previously returned 404 when checked. The hosted backend, database
migration, and native behavior,
algorithm compatibility, and native origin remain unverified. The iOS client
and backend have not yet been validated together against SQL Server.
On 2026-12-12, a read-only check from the development Mac found the paired
iPhone available, and the root association endpoint returned HTTP 200 with
`application/json` and a `webcredentials` entry matching the configured
project team and bundle identifier. Device-side association and installed
build signing were not checked. The development API's `/health` and root
both returned IIS HTTP 403 from that network; the cause and access from the
iPhone remain unverified. No access restrictions were changed.
An isolated backend worktree on branch `feature/story-028-registration` now
contains and tests the agreed duplicate-matching rules, an internal
storage-backed duplicate lookup, and a profile model with a local EF
migration. Profiles can store shared details and nullable contact-verification
timestamps. A duplicate-check endpoint and backend API contract have been
added locally; the endpoint is disabled by default and has a per-IP rate
limit. On 2026-12-09 the owner reported that the targeted
`SqlServerMigrationAllowsIdenticalUnverifiedProfiles` test passed against an
explicitly disposable SQL Server catalog. It applied the migration chain and
checked duplicate unverified profile storage and lookup; this is not an
application-database migration or end-to-end passkey validation.
Additional abuse-control review remains required.
The local backend worktree also accepts an explicitly configured WebAuthn
origin under its parent RP ID; it does not automatically trust sibling
subdomains. This configuration change has not been deployed or validated
with a native iOS passkey ceremony.
On 2026-12-12, a [third-party WebAuthn reference](https://www.corbado.com/blog/webauthn-origin-validation-native-apps)
reported that native iOS uses `https://` plus the relying-party ID as its
origin. If confirmed for this app, that implies `https://onebreathpeople.com`,
not the Studio origin `https://studio-dev.onebreathpeople.com`. To allow
separately configured browser and native origins, the local backend now
allows multiple explicit WebAuthn origins under the RP ID in Production while
requiring exactly one CORS origin also present in the WebAuthn list. Extra
WebAuthn origins are not automatically allowed by CORS. This change is not
deployed; actual native origin and device association remain unverified.
Each added WebAuthn origin grants ceremony trust and requires review.

The local backend now has disabled-by-default self-registration endpoints.
They check for a duplicate before issuing passkey options, bind the submitted
details in an encrypted client-held continuation, and create a grantless
account, unverified profile, and verified credential on completion. No reader
session is issued. The passkey ceremony tests use software-generated WebAuthn
attestations, not an iPhone. On 2026-12-10 the owner reported that an earlier
version of `SqlServerSelfRegistrationCreatesGrantlessAccountsAndSupportsRetry`
passed against the explicitly disposable SQL Server catalog. On 2026-12-22,
the owner reported that its revised version also passed. It checks
invalid-origin rejection, account/profile/passkey persistence, same-response
retry without duplicate records, rejection of full matches even with legacy
confirmation, and absence of authoring grants or sessions. On 2026-12-11 the
owner reported that
`SqlServerConcurrentCompletionAndFailedSaveRemainAtomic` passed against the
disposable catalog, covering one coordinated two-request race and one injected
save failure and retry. This does not exhaustively validate concurrency or
failure handling. On 2026-12-08, 37 focused
backend registration and configuration tests passed locally, including an
SQL translation check but no SQL Server connection. A completed ceremony can be
retried with the same continuation and verified credential before the
five-minute challenge expires; this returns the existing account without
creating another. Recovery after expiry or app data loss remains unresolved.
The updated local backend rechecks under SQL Server index range locks before
saving. On 2026-12-22, the owner reported that the revised concurrency and
rollback test passed against the disposable SQL Server catalog. It covers one
coordinated race and one injected failure, not every concurrent scenario.
Other profile writers must follow the same locking protocol to preserve the
rule. At that time, the previously hosted version permitted confirmed
duplicates and could race; the subsequent deployment and physical duplicate
check are recorded below. Expired challenge rows have no automatic cleanup.
Key management, retention, and abuse controls remain operational follow-ups;
native iOS registration was subsequently exercised.

The local registration service requires account and profile inserts and
updates to challenge `AccountId` and `OptionsJson`, which were not listed in
the earlier development API permission candidate in
[STORY-026](STORY-026-deploy-shared-development-environment.md). It also
reads profiles, challenges, and passkeys; inserts challenges, passkeys, and
audits; and updates challenge `ConsumedAt` and `Version`. This is a
source-level inventory, not proof of effective permissions or a complete grant
script. The reported disposable SQL tests did not verify these operations
under the hosted API identity. Review and test scoped permissions on an
approved disposable database before proposing changes to development; a
database-backed key ring would require separate permission review if adopted.
No database changes are authorized by this note.

On 2026-12-12 the owner relayed a provider response suggesting an
application-managed Data Protection key ring stored in a database and
encrypted with a certificate, with access restricted to the API. Microsoft
[documents these configuration options](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/configuration/overview?view=aspnetcore-10.0).
The provider did not confirm an app-pool-only folder or a migration guarantee
for the default key ring. Certificate installation and private-key access on
this shared plan, certificate backup and rotation, database permissions, and
recovery after a host move remain unverified. This is a proposed approach:
the backend has not configured the database key ring or certificate, and no
hosting or database change is authorized by this note.

In a subsequent response on 2026-12-12, the provider proposed a key-ring folder
outside the served site root, encrypted with a customer-supplied certificate.
The provider said isolation on shared hosting is account-level rather than
app-pool-only and that deployment and backup processes need folder access.
Their assertion that a file-loaded PFX is readable only by the app needs
clarification in light of that shared identity. Folder access, password
protection, backup, restore, and server-move behavior have not been verified.
The provider also said table-level database grants are unavailable on the
shared plan; this conflicts with both the earlier recorded object-level grant
checks in [STORY-026](STORY-026-deploy-shared-development-environment.md)
and [SQL Server documentation](https://learn.microsoft.com/en-us/sql/relational-databases/security/permissions-database-engine).
The provider's plan-specific restriction needs clarification; neither option is
approved or configured on the host.

The isolated local backend now supports a file key ring encrypted with a PFX,
with a stable application name and optional previous certificates. It requires
this configuration before self-registration can be enabled outside Development
or the test-only Testing environment. Local macOS tests exercised restart and
restore using separate in-process hosts and a copied ring, plus rotation with
old and new certificates. Paths are checked lexically against the content root;
symlink resolution, IIS serving boundaries, and host permissions require separate
verification. This configures Data Protection application-wide; changing an
existing ring or application name can invalidate authentication cookies and
other protected data. Windows/IIS certificate loading, real host backup and
restore, and server migration are unverified. No host configuration,
deployment, database change, or registration enablement was performed.

Do not remove an old decryption certificate merely because its Data Protection
keys have expired: [Microsoft documents](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/implementation/key-management?view=aspnetcore-10.0)
that expired keys can still decrypt data. Retain the necessary historical
certificates for protected data and restorable backups until their retirement
has been reviewed and tested. Microsoft documents
[`UnprotectKeysWithAnyCertificate`](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/configuration/overview?view=aspnetcore-10.0#unprotect-keys-with-any-certificate-unprotectkeyswithanycertificate)
for certificate rotation. The response does not establish a safe backup,
rotation, or restore procedure for this host.

On 2026-12-14, the read-only 34-check permission preflight ran against the
selected disposable database after its server, database, login, and database
user matched the selected profile. The login is the `reusabledb_migration`
disposable mirror identity documented in
[STORY-026](STORY-026-deploy-shared-development-environment.md); this does not
establish the hosted API's configured identity. Its only database role is
`db_datareader`, and no explicit grants were found on the registration tables.
All 25 `SELECT` checks passed; nine write checks were denied: `INSERT` on
`AuthorWebAuthnChallenges`, `AuthorAccounts`, `RegisteredAccountProfiles`,
`AuthorPasskeys`, and `AuthorAccountAudits`; and column-level `UPDATE` on
`AuthorWebAuthnChallenges.AccountId`, `ConsumedAt`, `OptionsJson`, and
`Version`. No permissions or data were changed. This check does not authorize
grants.

On 2026-12-14, the registration/profile-focused test subset in the isolated
local backend worktree passed 57 tests, excluding SQL Server integration
tests. The iOS registration-focused simulator suites passed 32 tests on an
iPhone 18 Pro simulator running iOS 27.2. These checks do not validate the
hosted API, SQL Server writes, or a physical-device passkey ceremony. No
database permissions were changed. Release builds also succeeded for the
backend with no warnings or errors and for the unsigned iOS simulator target;
signing and physical-device behavior remain unverified. An anonymous HTTPS
request to the development API's `/health` endpoint returned HTTP 200 from the
current network; registration-route deployment and device access remain
unverified. A source review also confirmed local rate limits of 10 requests per
minute for duplicate checks and 10 per minute for registration/authentication
requests. They partition on `Connection.RemoteIpAddress`; the value supplied
behind the host proxy and hosting topology remain unverified. If the address
is null, the local code places requests in a shared `unknown` partition; the
limiters are process-local, so a multi-instance deployment would have
per-instance caps. The local test suite verifies that duplicate checks return
429 after the limit and use a separate limiter from sign-in. The public
Apple App Site Association endpoint also returned HTTP 200 with
`application/json` and a matching `webcredentials` app entry. Apple/device
acceptance remains unverified. A static comparison found all three
registration paths and 35 referenced schemas identical in the shared and
isolated backend OpenAPI files; the iOS clients' routes and request fields
align with them. This does not establish that the hosted API has these routes.

On 2026-12-15, a read-only recheck against the selected disposable catalog
confirmed that all five registration tables exist and allow `SELECT`, while
table-level `INSERT`, `UPDATE`, and `CONTROL` checks return denied for the
connected migration identity. The identity is not `db_owner` and lacks
database `CONTROL` and `CREATE PROCEDURE`; no relevant explicit `INSERT`,
`UPDATE`, `ALTER`, `CONTROL`, or `CREATE PROCEDURE` permissions were found for
the identity, its database roles, or `public`. The column-specific permission
probes returned `NULL`, so the earlier 34-check preflight remains the evidence
for the four denied challenge-column updates. No grants, procedures, schema,
or data were changed. This does not determine the provider's plan restrictions
or the identity configured for the hosted API; an approved database owner or
provider-supported write path is still required.

After the owner reported assigning `db_datawriter`, a fresh connection to the
same disposable catalog as the migration identity still showed membership only
in `db_datareader`; `IS_ROLEMEMBER('db_datawriter')` returned `0`. `SELECT`
remained allowed and table-level `INSERT` and `UPDATE` remained denied on all
five registration tables. No writes were attempted. The reported assignment
is not effective for the principal and catalog checked; confirm the target
database and database user before retrying. This still does not establish the
hosted API's configured identity.

On a subsequent fresh connection on 2026-12-15, the same disposable catalog
was reached as `reusabledb_migration_writer`, a different database principal
with both `db_datareader` and `db_datawriter` membership. Read-only permission
checks returned allowed for `SELECT`, `INSERT`, and `UPDATE` on all five
registration tables, covering the required inserts and challenge updates for
this test identity. No registration writes were attempted. `db_datawriter`
also permits writes and deletes on other user tables; this result does not
establish the hosted API's configured identity or justify using that role
outside the disposable test catalog.

On 2026-12-15, the authorized SQL Server registration integration test command
was attempted but stopped before connecting because
`ConnectionStrings__DefaultConnection` is unset in the test process. Its
existing-catalog mode also requires a dedicated empty catalog and checks for
user objects before applying migrations; this catalog already contains the
registration schema. The test additionally requires `VIEW DEFINITION`,
application-lock, migration, and test-data permissions, which the
`db_datawriter` membership alone does not establish. No test writes were made.

On 2026-12-16, the focused in-process registration endpoint test
`SelfRegistrationCreatesGrantlessAccountsAndSupportsRetry` passed against the
EF Core InMemory provider. This validates the registration endpoint, grantless
account creation, and retry behavior in the local test host, but not SQL Server
persistence or the hosted API.

On 2026-12-16, the owner reported that the SQL Server test reached the server
but its temporary-database mode failed because `CREATE DATABASE` was denied in
`master`. With the owner's authorization, the dedicated disposable catalog was
reset using its database administrator; all 21 user tables and their data were
removed in a transaction. The post-reset check found no user objects. The
owner subsequently reported that
`SqlServerSelfRegistrationCreatesGrantlessAccountsAndSupportsRetry` passed
in existing-catalog mode (one test passed). This test applies migrations and
leaves its test schema and data in the disposable catalog. It does not validate
the hosted API, physical-iPhone flow, or registration writes under the
restricted writer identity.

On 2026-12-16, an authorized local registration-options probe succeeded:
the iOS options client, compiled for macOS with a minimal test details type
and its transport redirected to the local backend, accepted the returned
options and marked them compatible with the platform request. The backend
used the owner-supplied disposable database connection and was configured
with the parent relying-party ID. The probe submitted fictitious details and
created a registration challenge; it did not create an account or passkey.
This is not an iOS simulator or physical-device ceremony and does not validate
the hosted API, the native transport, or the database writer identity.

On 2026-12-16, preparation for a hosted iPhone test produced a local Release
publish from the isolated, uncommitted backend worktree. The output contains
the API assembly and an IIS ASP.NET Core handler, but is not an approved or
host-validated deployment artifact. A local SQL script was also generated for
the registration-profile migration following `AddAuthorPasskeyAuthentication`;
it was not executed. With owner approval, a read-only check of the development
database's migration history showed `AddAuthorPasskeyAuthentication` as the
latest applied migration and no entry for `AddRegisteredAccountProfiles`.
The profile table was not visible to the connected identity, which does not
prove it is absent. The paired iPhone was listed as available, but a
subsequent attempt to inspect its installed app failed to connect. Hosted
configuration, deployment, and the device ceremony remain unverified.

On 2026-12-17, the owner authorized applying the registration migration to the
development database without a confirmed current backup. The guarded
transaction ran using the development database administrator on `sql8010`;
the migration history, all seven profile columns, account primary key,
non-unique mobile index, and enabled, trusted account foreign key were
verified afterward. The new profile table contained zero rows. No API
deployment, permission grants, or hosted registration requests were made.
The hosted API identity, Data Protection configuration, and real-device
ceremony still require validation.

On 2026-12-17, a read-only check on the development database as the
`discoverjesus_migration` API-candidate identity found table-level `SELECT`
on all five registration tables and `INSERT` on challenges, passkeys, and
account audits. `INSERT` on accounts and profiles was denied. Column-level
`UPDATE` on challenge `ConsumedAt` and `Version` was allowed, while
`AccountId` and `OptionsJson` was denied. These are permission checks, not
write tests; no permissions or data were changed. The actual hosted API's
configured identity is still unverified.

On 2026-12-18, the owner reported that the hosted API uses
`discoverjesus_migration` and authorized four additional development
permissions. A guarded transaction granted `INSERT` on `AuthorAccounts` and
`RegisteredAccountProfiles`, and column-level `UPDATE` on challenge
`AccountId` and `OptionsJson`. Effective-permission checks under database-user
impersonation confirmed all four, as well as the previously allowed updates
to `ConsumedAt` and `Version`. No registration write or hosted API test was
performed; the configured login was not independently inspected.

On 2026-12-18, a fresh local Release publish of the registration backend
succeeded, and its API assembly hash matched the earlier local publish. The
source worktree remains uncommitted; this does not establish that the complete
publish contents are identical or ready for deployment. The public Apple
association endpoint returned HTTP 200 with JSON containing the configured
team and bundle identifier. The paired iPhone was listed as available, but a
read-only query for the installed app initially failed with a connection reset.
A subsequent query found the DiscoverJesus developer app installed on the
connected iPhone. The owner reported that its registration preview showed a
duplicate-account warning with simulation enabled and fictitious details.
This did not test a real registration or passkey ceremony. Device association
and the installed build's exact source revision remain unverified.

The owner created a local password-protected development PFX and an empty
hosting-account folder while preparing Data Protection configuration. The
PFX file's existence and restrictive local permissions were checked; its
password and contents were not inspected. The owner asked the hosting
provider to confirm a non-public folder, API read/write access, its absolute
Windows path, and backup and server-move behavior. On 2026-12-18, the provider
reported that only the API development site can access the named folder. The
reply did not explicitly confirm that the folder cannot be served over HTTP,
that the API can both read and write it, or how it is backed up and moved.
In a subsequent response, the provider said data can be retrieved from the
folder over HTTP and HTTPS, then said HTTP and HTTPS would only be available
via the API. The owner subsequently reported confirming that no website can
access the folder and that access is through the API. The owner went through
the File Manager upload process with a harmless test file, but could not
confirm it was saved because File Manager cannot list the folder. The owner
subsequently reported completing the PFX upload process. Neither the file's
presence nor the API's filesystem read/write permissions have been verified.

On 2026-12-18, the owner authorized development API configuration and
deployment, including the parent relying-party ID change. The owner reported
adding the four Data Protection settings, the native WebAuthn origin, and
the registration switch to the API pool, and changing the relying-party ID.
A Windows-targeted Release package from the uncommitted registration worktree
was uploaded and extracted with API-dev stopped; it omitted `web.config`.
The owner reported removing the archive, confirming the existing `web.config`
and application executable, and starting the site. A subsequent `/health`
request returned IIS HTTP 500.30: the application failed to start. The
cause, PFX loading, key-ring writes, and registration remain unverified.
On 2026-12-19 `/health` still returned HTTP 500. The owner supplied IIS
request logs, which did not contain the application startup exception.
Temporary stdout logging produced an exception while importing the PFX:
`CryptographicException: The system cannot find the file specified`.
The stack trace reached `ImportPfx` after loading file data, so it does not
establish that the PFX path itself is absent. The local code requests
`EphemeralKeySet` on Windows. The owner reported that the pool has Load User
Profile enabled during troubleshooting; its previous value is unknown.
Afterward `/health` still returned HTTP 500; a fresh stdout log reported
`CryptographicException: The profile for the user is a temporary profile`
during PFX import. The owner disabled stdout logging after each capture.
An IIS filter was added to the logs folder; requests for a harmless test file
returned 404 on two checked paths, not proof about all routes. The owner reported deleting both diagnostic logs and the test file.
The cause and key-ring writes remain unverified.

On 2026-12-19, the provider reported updating the pool user. Afterward
`/health` returned HTTP 200, indicating the application started with the PFX
configuration. A GET to the registration-options route returned 405, an
unauthenticated authoring request returned 401, and Swagger returned 404.
The owner approved one registration-options request with fictitious details.
It returned HTTP 200 with a valid challenge ID, continuation, expected RP ID,
passkey challenge and user ID, ES256 support, and `none` attestation. The
request created a temporary database challenge but no account or passkey;
the continuation was not logged. This does not independently establish
durable key-ring writes or validate a native registration ceremony. The
provider did not specify the identity or filesystem-permission changes.

On 2026-12-19, the owner approved and reported completing a physical iPhone
registration using fictitious details. A read-only development-database check
matched the displayed account ID prefix and test email and mobile: one active
account and unverified profile, one active passkey, one consumed registration
challenge, and one credential-registration audit existed, with no author
grants or sessions. The test confirms one native creation and server
completion, not sign-in, durable key-ring recovery, or release readiness.
The owner subsequently re-entered the test profile with simulation disabled
and reported that the hosted duplicate warning appeared and its edit action
returned to the form. Intentional duplicate completion and partial-match
behavior were not tested on the hosted iPhone in this check.

On 2026-12-20, local backend registration tests and focused iOS simulator
registration tests passed after changing the local duplicate rule. The
generated backend OpenAPI matches its checked-in snapshot. On 2026-12-22, the
owner reported that the revised SQL Server completion/retry and
concurrency/rollback tests passed against the disposable catalog. The change
was not yet deployed or validated on the physical iPhone at that time.
On 2026-12-27, backend revision `b54d704` was deployed to the development API
and the hosted self-registration options route returned HTTP 200 with RP ID
`onebreathpeople.com`. The probe used fictitious details and created a challenge
without an account or passkey. It did not complete registration or validate a
physical iPhone.
Later that day, a build based on iOS revision
`4cf237dbeb51716733427b6517d70dd3ceaa1f02` with uncommitted changes was
installed on an iPhone 15 Pro running iOS 27.2.1. A real passkey registration
completed against the development API and was confirmed in SQL with an active
account, unverified profile, active passkey, no authoring grant, and no active
session. The full-match duplicate check blocked a repeated registration and
editing one detail allowed a partial-match registration to continue.
On 2026-12-27, that account received a supervised `DraftEditor` grant and
Safari on the same iPhone created an active hosted Studio session.

On 2026-12-29, the iOS registration working tree included the published-reader
changes and passed its published-reader and navigation contract fixture check;
that check does not validate registration. Its original branch does not include
the locally recorded `origin/dev` as an ancestor, and the upstream changes
overlap the original uncommitted working tree. With owner approval, a separate
local `feature/epic-004-ios-integration` worktree was prepared from that
`origin/dev`, retaining the original worktree and omitting its unrelated
`.DS_Store` change. The integration files were compared against the original
working tree. The complete iOS 27.2 simulator suite in the integration
worktree passed 54 tests with no failures or skips; the build produced Swift
isolation warnings. With separate owner approval, those integration changes
were saved in checkpoint commit `e371694`, merged in
[iOS #8](https://github.com/Goody3/discover-jesus-ios/pull/8).

On 2026-12-29, the owner deferred verification of Data Protection key-ring
durability and isolation for development epic closeout. This remains
unverified follow-up work; key loss could interrupt registration or sessions.
The owner also deferred a single test that registers two accounts sharing a
profile detail and signs in as each. Local tests registered partial matches and
separately exercised account-bound sign-in, but did not test that pair.

## Acceptance criteria

1. A reader can continue to discover and read published content without an
   account.
2. An iOS user can register in a non-production Debug build using a passkey
   and provide a name, email address, and mobile number. Initial registration
   sends no one-time verification codes and does not verify ownership of either
   contact channel. On 2026-12-29, the owner made Release-build registration
   future work rather than a requirement for EPIC-004 closeout.
3. The server persists a stable application account linked to the registered
   passkey. Contact details are recorded as unverified and are not accepted as
   proof of identity or account-recovery factors. Registration creates no
   organization membership and grants no draft-editing, publishing, or Studio
   access. Accounts may share individual details, but not all three under the
   agreed matching rules at registration. Each registered passkey is associated with its own account, and
   successful passkey authentication identifies that account without requiring
   unique profile details.
4. The flow handles invalid or interrupted passkey registration according to
   the agreed design, without exposing secrets or granting privileges.
5. The backend API contract and iOS client remain consistent, and the resulting
   registration flow is validated on a physical iPhone. The separate shared
   OpenAPI contract remains unchanged.
6. Before completing registration, if the entered name, email address, and
   mobile number match an existing account, the user sees a duplicate warning
   and registration is rejected. The user must edit at least one detail.
   Matching only some details does not trigger this duplicate warning. Compare name and email
   without regard to case or surrounding whitespace; ignore spaces,
   parentheses, dashes, and periods in mobile numbers, without assuming a
   country code.

## Scope

### Included

- Designing and implementing the iOS registration and necessary backend
  account support.
- Preserving anonymous reading and existing authoring authorization.

### Excluded

- Self-service authoring or publishing grants.
- Implementing the later recovery, Studio access, and privilege-management
  experiences.
- Profile updates to make accounts more distinguishable; the owner wants
  this capability in the future, but it is not required for registration.
- Migrating existing invited accounts or credentials.

## Dependencies and open questions

- Design account selection and sign-in when accounts have identical displayed
  details, while authenticating each account by its associated passkey.
- Design controls to limit account-enumeration and privacy risks in the
  duplicate-warning flow. The owner accepts the residual
  account-existence disclosure with abuse controls.
- Design account recovery; unverified contact details cannot be used for it.
  Decide whether recovery needs a separate story before this account type is
  released.
- Design the shared passkey across iOS and Studio using the owner-selected
  `onebreathpeople.com` parent relying-party direction in both environments,
  including associated-domain, origin, platform support, and guidance when
  development and production credentials appear in the same picker.
- Agree on secure storage, retention, privacy, abuse controls, and rate limits
  for account creation.
- Decide whether additional verification is required to request or receive
  elevated privileges. This remains a future consideration, not a requirement
  of initial registration.
- Design the owner-selected Site Admin workflow for managing authoring
  privileges, including bootstrap and safeguards; see
  [ADR-0008](../../architecture/decisions/0008-self-registration-and-shared-account-identity.md).

## Completion checks

- Test successful registration and invalid, expired, repeated, and interrupted
  passkey registration attempts, including denial of authoring privileges.
- Test separate accounts sharing individual details and account-bound sign-in.
  A combined test that signs in as both accounts is deferred for development
  closeout and remains unverified.
- Test that a normalized full match is rejected at both start and completion,
  including simultaneous attempts and legacy confirmation, and partial matches
  can register. Verify editing remains available.
- Verify anonymous published reads and existing authoring protections remain
  intact.
- Validate the agreed API contract and perform the registration flow on a
  physical iPhone against the non-production environment.
