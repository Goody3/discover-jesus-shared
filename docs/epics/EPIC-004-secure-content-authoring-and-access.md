# EPIC-004. Secure content authoring and access

- **Status:** Complete for the approved development scope. Self-registration
  from a signed iOS Debug build,
  passkey sign-in, Site Admin grant management, publication, and the
  author-to-reader workflow on a physical iPhone have been observed in the
  deployed development environment. The owner confirmed reader rendering,
  operation with the Mac asleep, and UUID navigation. See
  [STORY-026](../stories/STORY-026-deploy-shared-development-environment.md)
  and [STORY-027](../stories/STORY-027-validate-deployed-system-on-physical-iphone.md)
  for evidence and limitations.
  The owner accepted the physical workflow. The
  backend, Studio, and iOS checkpoints were merged to `dev` after passing PR
  checks, and their post-merge `dev` CI runs passed:
  [backend #27](https://github.com/Goody3/discover-jesus-backend/pull/27),
  [Studio #14](https://github.com/Goody3/discover-jesus-web/pull/14), and
  [iOS #8](https://github.com/Goody3/discover-jesus-ios/pull/8).
  The separate shared OpenAPI contract is unchanged. The owner deferred the
  additional checks listed below. Release-build registration is future work;
  this closeout does not establish production readiness.
- **Focused confidence check:** On 2026-12-29, six local backend tests passed
  for authoring authorization and CSRF, Site Admin access, registration
  duplicate and expiry handling, author sign-in, and operator recovery.
  These test-host checks did not use SQL Server or verify hosted enforcement,
  recovery identity checks, or operational safeguards. The backend and Studio
  OpenAPI snapshots matched byte-for-byte. The separate shared OpenAPI contract
  is preserved under ADR-0005 and is not the backend API contract.
- **Owner:** TBD
- **Vision alignment:** Platform vision outcomes are not yet defined; see
  [vision.md](../vision.md). The vision's goal of serving multiple churches
  implies that authoring must be restricted to authorized people.
- **Dependencies:** [EPIC-002](EPIC-002-automated-quality-gates-and-test-foundations.md)
  and [EPIC-003](EPIC-003-contract-integrity-across-products.md), so security
  changes are tested and contract changes are tracked.

## Need and opportunity

The backend retrospective found no authentication or authorization on the
create, update, delete, draft, and publish endpoints, and no CORS policy, rate
limiting, or content payload validation. The web retrospective found no login
or token handling. This is the largest gap preventing production use.

## Outcome

Only authorized people can change content, while published content stays
readable by the clients that need it. Content payloads are validated before
they are stored. Discover Jesus owns the account and its permissions; a
passkey proves identity but does not confer authoring access.

## Success criteria

- SQL Server holds stable Discover Jesus user IDs, account status, and explicit
  authoring grants, independent of sign-in credentials. Provisioning,
  role changes, and disabling accounts are auditable.
- Authoring reads and writes require authentication and an appropriate
  policy. Account disablement and role revocation take effect for existing
  sessions.
- iOS can discover and read published content without signing in. Anonymous
  callers cannot access drafts, unpublished metadata, or authoring routes.
- People can register from a non-production iOS Debug build using a passkey
  and provide name, email, and mobile number. The owner made Release-build
  registration future work rather than an epic closeout requirement. Initial
  registration does not verify contact ownership and
  creates a standard account without organization membership or authoring
  privileges. Contact details are not identity or recovery proof. Accounts
  may share individual profile details; a passkey identifies its associated
  account. A match on all three details blocks registration until at least one
  differs under the agreed matching rules.
- CORS allows only approved web origins.
- Rate limiting and request size limits are in place.
- Content payloads are validated (lengths, allowed component types, binding and
  action shapes).
- Registered accounts with appropriate grants can sign in to Content Studio
  without invitation. The Studio handles sign-out, expired sessions, and
  distinct 401/403 responses. Authentication and recovery do not bypass
  authoring controls.
- Swagger UI is restricted outside development.
- The backend and Content Studio can be redeployed to a shared HTTPS
  development environment. The platform owner validates the complete
  author-to-reader workflow there using a signed build on a physical iPhone.

## Scope

### Included

- Backend authentication, authorization, CORS, rate limiting, and validation.
- Account and permission management, account-based Content Studio
  authentication, sessions, and recovery.
- iOS-initiated standard-account registration with a passkey and unverified
  contact details.
- Shared non-production hosting and physical-iPhone validation of the iOS
  read path.

### Excluded

- Church-level isolation and community features described in the vision.
- Temporary passwords, email-code sign-in, and development or simulator
  login bypasses. Test identities stay in test hosts and fixtures.
- Production hosting and public App Store release.

## Assumptions, dependencies, and risks

- **Decision:** One shared authoring workspace for now. Draft editing is
  separate from publishing, withdrawal, and deletion. Published content remains
  available without iOS registration.
- **Request-size verification:** For epic closeout, the owner does not require
  testing a valid hosted authoring payload at the 1 MiB boundary or identifying
  the layer enforcing the hosted request-size limit. Both remain unverified
  objectives; the observed boundary and its limitations are recorded in
  [STORY-023](../stories/STORY-023-apply-origin-and-request-limits.md).
- **Publish-denial verification:** Identifying whether the observed hosted
  DraftEditor publish `403` came from Publisher authorization or CSRF is an
  unverified objective, not an epic closeout requirement. Additional hosted
  Publisher-authorization and CSRF verification is deferred as described
  below; see
  [STORY-027](../stories/STORY-027-validate-deployed-system-on-physical-iphone.md).
- **Development closeout deferrals:** On 2026-12-29, the owner accepted the
  existing local tests and sampled hosted results for this development epic
  and deferred the following unverified work:
  - Hosted isolation of Publisher authorization and CSRF, cookie and session
    expiry checks, and existing-session behavior after grant revocation or
    account disablement.
  - Hosted credential-revocation and recovery exercises and the Site Admin
    bootstrap CLI.
  - Data Protection key-ring durability and isolation, and access controls and
    key management for the encrypted account-to-person record.
  - Signing in as both accounts in one test after registering two accounts
    with a shared profile detail. Local tests registered partial matches and
    separately tested account-bound sign-in, but did not exercise that pair.
  - Repeating a deployment of identical artifacts. The owner accepted the
    deployments and hosted checks already performed for development closeout.
    The Studio dependency patch merged later has not been deployed.
  - Seven moderate Studio dependency audit findings remain; the high-severity
    audit gate passed after the dependency update.

  These are follow-up work, not passing results or permission to remove
  protections. Loss of key material could interrupt registration or sessions.
  Do not revoke a sole passkey without a separately approved safe recovery
  plan; do not promise or attempt author recovery without independent
  identity proof. Development deployment backups were separately waived.
  These decisions do not establish production readiness.
- **Identity:** Accounts and permissions belong to Discover Jesus. Provisioning
  an account grants no authoring access. On 2026-12-29, the owner made
  multiple-passkey capability and a hosted second-passkey test optional for
  this epic's closeout; existing support is not being removed. Recovery and
  credential revocation must still preserve identity, grants, and authorization
  boundaries.
- **Grant-management direction:** The owner chose a passkey-authenticated
  Site Admin application role that can grant and revoke `DraftEditor` and
  `Publisher`, but cannot grant or revoke Site Admin. It is intended to reuse
  the application database connection without a separate SQL operator account.
  The backend and web checkpoints are deployed to development; a Site
  Admin passkey sign-in, account listing, temporary DraftEditor self-grant
  and revocation, and a Publisher grant, publication, and revocation were
  observed there. Recovery safeguards and other hosted authorization
  checks remain unverified and are deferred as above. See [ADR-0008](../../architecture/decisions/0008-self-registration-and-shared-account-identity.md)
  and [STORY-025](../stories/STORY-025-enable-passkey-sign-in-for-content-studio.md).
  The owner made the isolated Site Admin SQL integration test optional for
  epic closeout in the startup development environment; its absence is not
  evidence of a passing SQL test or of successful deployed access checks.
- **Registration direction:** The owner wants iOS self-registration with a
  passkey and name, email, and mobile details, but no one-time contact
  verification at signup. The initial account has no organization membership
  or authoring privileges. Stronger validation for elevated privileges is a
  future consideration. Accounts may share individual profile details, but
  registration must reject a match on all three, and
  a passkey identifies its associated account. Profile updates to help people
  distinguish accounts are a future capability. The new interface starts
  clean, without migration of existing invited accounts or credentials.
  Account-based Studio sign-in and iOS registration have been exercised in
  development. [ADR-0008](../../architecture/decisions/0008-self-registration-and-shared-account-identity.md)
  records the direction and remaining recovery and operational questions.
  See [STORY-028](../stories/STORY-028-register-an-account-from-ios.md).
- **Dependencies:** Before passkey implementation, record the HTTPS relying
  party ID and allowed origins, maintained WebAuthn implementation, enrollment
  and recovery rules, and session design in an architecture decision. The
  provider, domain, and development subdomains are recorded in ADR-0007 and
  ADR-0008. The owner accepted the deployed physical-iPhone workflow; epic
  integration remains open.
- **Risks:** Adding authentication is a breaking change for current local
  development workflows and for any consumer of write endpoints.

## Access boundary

| Surface | Required access |
|---|---|
| Published page discovery and localized published content | Anonymous; return only published content and reader-facing metadata |
| Authoring reads, including draft data, unpublished page metadata, and the reusable component library | Authenticated and authorized for authoring |
| Draft creation and editing | Draft-edit permission |
| Publication, withdrawal, deletion, and other changes that affect live content | Elevated permission |

Today iOS and Content Studio both use `GET /api/pages`, which returns published
and unpublished entries. Add a published-only discovery surface and migrate
iOS before protecting the existing management list. Preserve UUID navigation
and localized delivery. Verify that unpublished pages are excluded from both
anonymous discovery and direct content lookup.

Authorization must follow what an operation can change, not just its name or
HTTP method. Page management create/update currently accepts `IsPublished`;
that path must not let draft editors change publication state. Classify
existing inline component, binding, and action writes by whether they can
change live content before granting draft-edit access.

## Delivery order

The earlier implementation sequence is recorded below. Deferred verification
and operational work remain as described above.

1. Build the account and permission foundation (STORY-019). No login is
   delivered at this stage. Land the independent Swagger and published-reader
   work (STORY-020 and STORY-021).
2. Implement and test authoring policies without a runtime login shortcut
   (STORY-022). Complete request safeguards and content validation
   (STORY-023 and STORY-024).
3. Start hosting, hostname, and iOS signing preparation in parallel with
   feature work. Coordinate Content Studio passkeys and API enforcement
   (STORY-025) with the shared development deployment (STORY-026). Do not
   expose interim unprotected authoring.
4. Validate the deployed author-to-reader workflow on a physical iPhone
   (STORY-027) before closing the epic.

## Stories

| ID | Story | Status |
|---|---|---|
| STORY-019 | [Build the user account and author grant foundation](../stories/STORY-019-build-user-account-and-author-grant-foundation.md) | Complete; merged to backend `dev`, including passing SQL Server CI |
| STORY-020 | [Restrict Swagger to Development](../stories/STORY-020-restrict-swagger-to-development.md) | Complete |
| STORY-021 | [Separate public page discovery from authoring](../stories/STORY-021-separate-public-page-discovery-from-authoring.md) | Complete for development; physical-device acceptance substituted for interactive simulator smoke |
| STORY-022 | [Enforce authoring permissions in the API](../stories/STORY-022-enforce-authoring-permissions-in-the-api.md) | Complete for development; local tests and sampled hosted checks accepted; further hosted verification deferred |
| STORY-023 | [Apply origin and request limits](../stories/STORY-023-apply-origin-and-request-limits.md) | Complete; merged to backend `dev` with passing CI; deployed checks are sampled and have documented limitations |
| STORY-024 | [Validate content before storage](../stories/STORY-024-validate-content-before-storage.md) | Complete; backend, web, and shared tracking PRs merged; backend and web CI passed |
| STORY-025 | [Enable passkey sign-in for Content Studio](../stories/STORY-025-enable-passkey-sign-in-for-content-studio.md) | Complete for development; account-based sign-in and Site Admin workflows observed; additional hosted checks deferred |
| STORY-026 | [Deploy the shared development environment](../stories/STORY-026-deploy-shared-development-environment.md) | Complete for development; HTTPS deployments accepted; operational checks deferred |
| STORY-027 | [Validate the deployed system on a physical iPhone](../stories/STORY-027-validate-deployed-system-on-physical-iphone.md) | Complete for development; physical registration and author-to-reader workflow accepted |
| STORY-028 | [Register an account from iOS](../stories/STORY-028-register-an-account-from-ios.md) | Complete for development; paired-account sign-in test deferred; Release registration is future work |
