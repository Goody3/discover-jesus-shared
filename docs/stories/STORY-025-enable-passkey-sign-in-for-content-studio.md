# STORY-025. Enable passkey sign-in for Content Studio

- **Status:** In progress; account-based Studio sign-in and Site Admin grant
  management have been exercised in development. Backend and Studio
  checkpoints have been merged to `dev`; shared documentation integration
  remains. Additional hosted security and recovery checks have been deferred
  for development closeout.
- **Decision date:** 2026-11-21
- **Epic:** [EPIC-004](../epics/EPIC-004-secure-content-authoring-and-access.md)
- **Priority:** Final feature milestone
- **Dependencies:** [STORY-019](STORY-019-build-user-account-and-author-grant-foundation.md),
  [STORY-020](STORY-020-restrict-swagger-to-development.md),
  [STORY-021](STORY-021-separate-public-page-discovery-from-authoring.md),
  [STORY-022](STORY-022-enforce-authoring-permissions-in-the-api.md),
  [STORY-023](STORY-023-apply-origin-and-request-limits.md), and
  [STORY-024](STORY-024-validate-content-before-storage.md) must be ready for
  epic closeout. Coordinate the hostname and authoring cutover with
  [STORY-026](STORY-026-deploy-shared-development-environment.md);
  completed deployment is not a prerequisite for starting implementation.

## User story

As a registered account holder with an authoring grant, I want to sign in to
Content Studio with my passkey, so that Studio access follows my account's
current privileges rather than an invitation.

## Acceptance criteria

1. The agreed architecture defines how a passkey identifies an account
   independently of email, how an iOS-created passkey can work in Studio where
   supported, credential lifecycle, recovery, and web sessions.
2. Any registered account with the required server-side authoring grant can
   sign in without an operator invitation. Passkey authentication alone does
   not grant authoring privileges. Credential revocation and recovery preserve
   the account ID, grants, and authorization boundaries. Multiple-passkey
   capability is optional for EPIC-004 closeout; existing support is not being
   removed. No passwords, email-code sign-in, or runtime development
   authentication bypasses are added.
3. Use server-validated, revocable web sessions with secure, HttpOnly
   cookies and CSRF protection for state-changing requests. Content Studio
   supports sign-out, session expiration, and distinct `401` and `403` UX.
4. Coordinate the protected API and web rollout. Anonymous access is
   limited to the intended reader surface and operational endpoints, not
   drafts or authoring data. iOS account registration is defined in
   [STORY-028](STORY-028-register-an-account-from-ios.md); this story covers
   the corresponding Studio access.

## Completion checks

- In a non-production HTTPS browser flow, verify sign-in for registered
  accounts, repeat sign-in, and sign-out; verify invitations are not required.
  Verify recovery and credential revocation with local tests. Hosted recovery,
  revocation, and additional credential registration are deferred or optional
  for EPIC-004 development closeout.
- Verify authoring authorization and existing-session revocation with local
  tests, alongside the documented hosted draft and publication observations.
  Additional hosted Publisher, CSRF, and existing-session revocation checks
  are deferred for EPIC-004 development closeout.
- Recheck anonymous published iOS reads and registration compatibility after
  enforcement. Final acceptance on a physical iPhone is tracked in
  [STORY-027](STORY-027-validate-deployed-system-on-physical-iphone.md).

## Previously accepted architecture (historical implementation baseline)

The invitation requirements below record the implementation baseline from
ADR-0007; they are not the target for this story. The owner has redirected
requirements to self-registered accounts, with account selection for shared
profile details and the iOS/Studio passkey design still open in proposed
ADR-0008.

- Studio: `https://studio-dev.onebreathpeople.com`; WebAuthn RP ID:
  `studio-dev.onebreathpeople.com`.
- API: `https://api-dev.onebreathpeople.com`; credentialed CORS is restricted
  to the exact Studio origin.
- Use pinned stable `Fido2` and `Fido2.AspNet` version `4.3.3`; require user
  verification and discoverable credentials, without attestation metadata
  verification for this invited-author flow.
- Only an existing enabled, granted account may enroll through a one-time,
  24-hour operator invitation. Recovery is operator-assisted and revokes lost
  credentials before re-enrollment. No password, self-service, or email-code
  sign-in is allowed.
- Use revocable server-side sessions with an eight-hour absolute and 30-minute
  idle expiry, secure host-only HttpOnly cookies, and session-bound CSRF tokens.
  Recheck current account status and grants on protected requests.
- Upgrade the backend, tools, tests, EF Core tooling, and CI to .NET 10 before
  adding authentication. The upgrade is merged to backend `dev` and validated
  in CI; it is not deployed.

## Implementation progress

On 2026-12-22, a local backend integration test registered a software
credential through self-registration and used it for username-less sign-in
from a second configured origin under the same test relying party. The test
verified that an authoring grant is required, a mismatched user handle is
rejected, a granted draft editor gets a session but cannot publish, and
revoking the grant ends access to the existing session. The test applies and
revokes the grant through the same account service used by the operator tool,
and verifies the corresponding audit records. No invitation was used. A focused
Studio test also checks that sign-in forwards the shared relying-party ID
without starting an invitation or registration ceremony. On 2026-12-22, the
owner reported that a SQL-backed version of the backend test passed against a
disposable catalog using real session authentication and simulated credentials.
The expanded test also passed against the disposable catalog: it added a second
passkey, rejected removal of the last passkey, revoked the original credential
and its session, and signed in with the second credential under the same
account and grant.
These local checks did not validate actual iOS-to-browser passkey availability
or the hosted workflow. Invitation endpoints and Studio UI remain in the
existing baseline.

On 2026-12-27, Safari on a physical iPhone completed passkey sign-in in the
deployed Studio after that build was configured with the exact development API
origin. SQL showed an active hosted session for the supervised account with a
`DraftEditor` grant. The owner reported 403 responses during save and publish
attempts; the exact endpoints and cause were not established. The locale
draft-content workflow was left untested. This does not yet prove draft
creation or publisher behavior.

On 2026-12-29, the owner reported signing in from a Safari Private Window on a
Mac by scanning a QR code and approving the passkey on the iPhone. The
owner also reported saving and reloading a locale draft as `DraftEditor` and
receiving a 403 on a publish attempt. Anonymous checks did not expose the draft;
details and limitations are recorded in STORY-027. The cause of the 403 and
remaining hosted authorization and credential-lifecycle checks remain open.

On 2026-12-29, the owner chose a passkey-authenticated Site Admin role
to grant and revoke `DraftEditor` and `Publisher` without a separate SQL
operator login. Site Admin cannot grant or revoke Site Admin. Hosted validation
is partial, as described below; bootstrap recovery and audit attribution
limitations remain open.
The owner chose a one-time, audited bootstrap using the existing development
database administrator. Site Admins will select accounts from a list showing
name and full account ID, without email or mobile number, and may manage their
own `DraftEditor` and `Publisher` grants. Identity must still be confirmed
independently. The owner subsequently confirmed a different initial account;
exceptional bootstrap recovery remains open.
The owner selected a narrowly scoped database procedure for grant changes;
the required permission on the existing API login was subsequently verified.

On 2026-12-29, a rollback-only SQL Server test on the disposable database
temporarily created the proposed Site Admin table, grant procedure, and a
restricted test principal. The principal could execute the procedure without
direct grant-table inserts, audit-table updates, or Site Admin inserts.
Grant, revoke, no-op, non-admin denial, invalid-role denial, disabled-account
denial, self-grant, and application-account audit attribution checks passed.
A subsequent read-only check found no test table, procedure, migration record,
or open transaction; no principal with test, probe, or Site Admin in its name
was found. This does not verify the actual API login, bootstrap implementation,
C# database call, or deployed workflow. The procedure trusts the application
to supply the authenticated Site Admin account ID; its audit attribution is
not independent proof of the caller's application identity.

Local backend work adds the Site Admin session role, account listing, grant
endpoints, and bootstrap command. The bootstrap also checks for a prior
bootstrap audit, even if the administrator row was removed. Focused in-memory
and HTTP tests, OpenAPI contract tests, and an API build pass. A SQL Server
integration test was added; bootstrap concurrency and the deployed workflow
were initially unverified. The deployed backend checkpoint is
`ce5a3ac`; subsequent test-configuration and documentation changes are saved
in commit `5d60efb`. Both were merged in
[backend #27](https://github.com/Goody3/discover-jesus-backend/pull/27).
A read-only check
found that the disposable administrator lacks permission to create a database
on the host. A separate empty catalog is required for the opt-in
existing-catalog test mode.
The owner decided that running this isolated SQL integration test is optional
for EPIC-004 in the startup development environment. On 2026-12-29, 16 local
empty-catalog configuration checks passed without connecting to SQL Server.
The first PR CI run subsequently executed the isolated SQL test but failed an
audit-actor assertion because SQL returned an uppercase GUID. Commit
`2fe1444` compares GUID values; backend CI then passed, including the SQL
integration suite and dependency scan.
Neither test establishes the hosted database identity or deployed grant
workflow. The Site Admin migration and procedure
permission were subsequently applied and spot-checked in development. The
owner selected and confirmed the initial account, and a guarded SQL
transaction established and audited its Site Admin access; see STORY-026.
The bootstrap CLI remains unverified.

The local web worktree implements account listing and authoring-grant controls,
including Site Admin-only sessions and refreshing roles after self-changes. Its
API contract is pinned to that local backend commit. The web tests, lint,
type-check, build, and contract check pass. The web work is in local checkpoint
commit `b10f02e`, merged in
[Studio #14](https://github.com/Goody3/discover-jesus-web/pull/14).

The prepared API and Studio builds were deployed to development. The owner
signed in using the bootstrapped Site Admin passkey and the Studio displayed
the account list. A temporary `DraftEditor` self-grant and revocation each
succeeded in the hosted UI, including session role refresh; the original
Site Admin-only access was restored. A Publisher grant to the supervised test
account was observed, and that account published the saved development draft.
The temporary Publisher grant was subsequently revoked, restoring the
account's DraftEditor-only access. A subsequent signed-in DraftEditor request
to the hosted Site Admin account-list endpoint returned `403`, and Studio did
not show Account access. Other grant-management denial checks, recovery, and
independent audit attribution remain unverified. See STORY-026 for deployment
evidence and remaining checks.

With owner approval, an attempt to add a second passkey to the DraftEditor
account returned "The authenticator was previously registered". Studio still
showed one active passkey. The deployed backend build's source requests that
existing credentials be excluded when registering another; the selected
authenticator and exact cause of the message were not independently
established. The owner reported no alternative authenticator available.
On 2026-12-29, the owner made multiple-passkey capability and the hosted
second-passkey test optional for epic closeout. Credential revocation and
recovery requirements remain; the failed attempt does not verify either.

Another owner-approved DraftEditor publish attempt returned `403` in the
hosted browser and did not change the public version. Its response body was
not inspected, so publisher authorization and CSRF enforcement have not been
distinguished; see STORY-027. The owner decided that identifying the cause of
that observed `403` is an unverified objective, not a closeout requirement.
On 2026-12-29, the owner also deferred additional hosted Publisher authorization
and CSRF verification for development closeout. Neither is thereby verified.

On 2026-12-29, the owner reported signing out of Studio and signing back in
with the DraftEditor passkey. Studio was observed at its sign-in screen and
then displaying the DraftEditor role; the saved TestPage06 `en` draft reloaded
with the same test text. In a subsequent owner-reported sign-out and sign-in,
a read-only database check found that the matching account's sole active
session before the cycle was marked revoked afterward and that a newer active
session existed for the same account. This verifies server-side revocation for
that observed sign-out cycle, not old-cookie replay or session invalidation
after an account or grant is revoked.

For initial development authors, the owner selected supervised in-person
registration: a trusted operator observes registration and records its
displayed account ID before considering an authoring grant. The operator must
independently establish the person's identity and approve the role. For a
development author who loses all passkeys, the owner selected operator-assisted
recovery only after an operator who personally knows the person verifies them
in person against a prior account-to-person record in restricted, encrypted
local storage; otherwise recovery must be denied. The owner selected a macOS
Disk Utility encrypted disk image. It was created and a saved Keychain
credential was removed so reopening requires a password; no real records have
been added. Access controls, backup, and key management still need to be
established. This does not resolve production
verification or reader-account recovery. A local in-memory test
passed for the operator recovery mechanism, and the owner reported that its
SQL-backed version passed against the disposable catalog on 2026-12-22. These
tests do not verify the operator's identity checks or record handling.

On 2026-12-29, the owner deferred hosted credential-revocation and recovery
exercises, the Site Admin bootstrap CLI, and verification of access controls
and key management for the encrypted identity record. They remain follow-up
work. Do not revoke the sole passkey without a separately approved safe
recovery plan, or promise or attempt author recovery without independent
identity proof.

The current invitation-based backend implementation merged to `dev` in
[discover-jesus-backend#22](https://github.com/Goody3/discover-jesus-backend/pull/22).
It includes durable invitation, passkey, challenge, session, and editorial-audit
storage; passkey ceremony endpoints; server-side sessions and CSRF enforcement;
author/publisher route policies; operator invitation and recovery commands;
and test-host-only identities. The Release build passes with no warnings, all
64 tests that do not require SQL Server pass (including OpenAPI contract tests),
EF Core reports no pending model changes, and NuGet reports no vulnerable API
or test packages. The SQL Server CI initially found missing WebAuthn RP settings in the `Testing`
job and assertions in the account lifecycle test that were not isolated from
seeded data. Both were fixed in
[discover-jesus-backend#25](https://github.com/Goody3/discover-jesus-backend/pull/25),
which is merged; backend build/test and dependency-scan CI pass.

The current invitation-based web PR
[discover-jesus-web#13](https://github.com/Goody3/discover-jesus-web/pull/13)
implements passkey sign-in, invitation enrollment, session gating and
expiration, sign-out, and passkey registration/revocation.
The API client includes credentials and CSRF headers for mutations and
distinguishes expired sessions (`401`) from forbidden authoring (`403`). Its
47 tests pass; type-checking, lint, formatting, production build, and pinned API
contract checks also pass. The web contract is pinned to backend revision
`5722e2d077b50ef1201c12135bfa166ca9616ada`. The separate shared OpenAPI
contract is not the backend contract.

The backend implementation merged to `dev` in
[discover-jesus-backend#22](https://github.com/Goody3/discover-jesus-backend/pull/22);
the WebAuthn CI configuration and account-scoped integration-test fixes merged
in [discover-jesus-backend#25](https://github.com/Goody3/discover-jesus-backend/pull/25).
Backend build/test and dependency-scan CI pass. The Content Studio
implementation merged to web `dev` in
[discover-jesus-web#13](https://github.com/Goody3/discover-jesus-web/pull/13);
its build/test and dependency-audit CI checks pass. Baseline SQL Server tests
are validated in CI. Automated
browser tests do not replace hosted HTTPS verification of actual passkey
ceremonies, recovery, grant revocation, or author/publisher behavior. The
deployed development environment is documented in STORY-026. Hosted
verification of the current invitation-based implementation remains
incomplete. The separate local self-registration worktree has the
account-based sign-in test described above. The owner reported successful
cross-device sign-in using an iPhone passkey; coordinated contracts and the
remaining hosted checks are open. Physical-iPhone acceptance remains in
STORY-027.
