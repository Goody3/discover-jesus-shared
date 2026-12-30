# 0008. Self-registration and shared account identity

- **Status:** Proposed
- **Date:** 2026-12-02
- **Decision owners:** Platform owner
- **Related decisions:** [ADR-0007](0007-content-studio-passkey-authentication.md)

## Context

Development progress and the owner's closeout deferrals are recorded in
[EPIC-004](../../docs/epics/EPIC-004-secure-content-authoring-and-access.md).
Account-based Studio sign-in, iOS registration, and the Site Admin grant
workflow have been exercised in the hosted development environment. The
decision's earlier design notes below are not evidence that all recovery and
operational safeguards have been verified.

The previously accepted [ADR-0007](0007-content-studio-passkey-authentication.md)
requires operator invitations for first Content Studio enrollment. An earlier
draft of STORY-028 also assumed email uniqueness. The owner has redirected the
target: users register from iOS, and Studio uses the same account after it
receives the required privileges. Registration collects name, email, and
mobile number, but sends no one-time contact-verification code. An account
begins without organization membership or authoring privileges.

The owner requires distinct accounts to be possible for people sharing
individual profile details, but no new registration may match an existing
profile on all three details. At least one must differ under the matching rules
below. The [backend OpenAPI contract](https://github.com/Goody3/discover-jesus-backend/blob/ce5a3ac/api/openapi.json)
describes registration and Site Admin endpoints as well as invitation
endpoints. The separate shared OpenAPI contract is preserved under ADR-0005.

## Decision direction

The following are owner-directed requirements for the new target:

- New accounts are self-registered from iOS; Content Studio does not require
  an operator invitation for an already registered user to sign in.
- Studio authorization remains separate from authentication: a standard
  account gets no authoring or publishing privileges until those are granted.
- On 2026-12-29, the owner chose a future passkey-authenticated Site Admin
  application role for granting and revoking `DraftEditor` and `Publisher`
  access. A Site Admin cannot grant or revoke Site Admin access. The intent is
  to use the application's existing database connection rather than require
  a separate SQL login for each operator. The role and workflow have been
  exercised in development; the corresponding checkpoints have merged to `dev`.
- The owner chose a one-time bootstrap of the first Site Admin using the
  existing development database administrator, with an audit record. Normal
  authoring-grant changes will be made through Studio after bootstrap. The
  selected initial development account was bootstrapped with a guarded
  database transaction. The bootstrap CLI and exceptional recovery remain
  unverified.
- The owner chose a Site Admin-only account list showing name and full account
  ID, not email or mobile number, to select accounts for grant management.
  Names and contact details are not proof of identity. A Site Admin may grant
  or revoke their own `DraftEditor` and `Publisher` roles as well as those of
  other accounts; each actual change must be audited.
- The owner chose a narrowly scoped database procedure for application-driven
  grant changes rather than general API write access to grant and audit tables.
  The procedure and `EXECUTE` permission were applied in development and
  checked under API-user impersonation.
- Each account has a stable, distinct application identity. Multiple accounts
  may share a name, email address, or mobile number, but registration rejects
  a match on all three.
  Contact details are not verified during initial registration and do not
  establish identity.
- A passkey is associated with its own account, not shared between accounts.
  A successful passkey authentication is sufficient to identify that account
  without requiring a separately unique name or contact detail.
- Reject registration when name, email, and mobile match an existing profile;
  the user must edit at least one of those details to continue.
- The owner wants an iOS-created passkey usable in Studio where supported.
- On 2026-12-29, the owner made multiple-passkey capability and a hosted
  second-passkey test optional for EPIC-004 closeout. Existing support is not
  being removed; credential revocation and recovery must still preserve account
  identity, grants, and authorization boundaries.
- The owner selected `onebreathpeople.com` as the shared parent relying-party
  direction for iOS and Studio in both development and production. The owner
  intends a separate development API and database and chose to share the
  relying-party ID despite passkeys for both environments potentially appearing
  together in a device's account picker. A passkey registered in one database
  does not automatically create an account in the other. Allowed origins must
  remain explicitly configured. Apple associated-domain and origin
  configuration still require design and verification.
- The owner accepts the account-existence disclosure inherent in the
  unauthenticated duplicate warning, with abuse controls. Rate limiting and
  other controls can reduce, but cannot eliminate, that disclosure.
- For the duplicate warning, compare name and email without regard to case or
  surrounding whitespace; ignore spaces, parentheses, dashes, and periods in
  phone numbers without assuming a country code. All three details must match.
- This is a new interface and starts with clean accounts; migration of existing
  invited accounts and credentials is not required.
- For initial development authors, the owner chose supervised in-person
  registration: a trusted operator observes the registration and records the
  displayed account ID as the account to consider for an authoring grant.
  The operator must independently establish the person's identity and approve
  the role, and keep the account-to-person link in the restricted, encrypted
  local record; an account ID or unverified contact details alone are not proof.
  This does not establish a production verification process.
- For an initial development author who has lost every passkey, the owner
  selected operator-assisted recovery after verifying the person against a
  prior account-to-person record in restricted, encrypted local storage. The
  owner selected a macOS Disk Utility encrypted disk image for this record.
  The image was created and a previously saved Keychain credential was removed,
  so reopening now requires a password. No real records have been added.
  An operator who personally knows the
  claimant verifies them in person against that record. Deny recovery when the
  link cannot be independently established. Access controls, backup, and key
  management are not yet established.
  The existing recovery invitation mechanism is limited to enabled accounts
  with authoring grants; ordinary reader-account and production recovery
  remain unresolved.
- On 2026-12-29, the owner deferred hosted credential-revocation and recovery
  exercises, key-ring durability and isolation, and verification of access
  controls and key management for the encrypted record from development epic
  closeout. These remain unverified follow-up work. Do not revoke a sole
  passkey without a separately approved safe recovery plan or promise or
  attempt author recovery without independent identity proof.

The implementation design remains proposed. In particular, account discovery
and sign-in must distinguish accounts without depending on email uniqueness.

## Alternatives considered

- **Keep invitation-only Studio enrollment:** Rejected as the target because
  the owner wants Studio access to use a self-registered account with separately
  granted privileges.
- **Allow all three details to match:** Superseded by the owner's requirement
  to block matching registrations. Individual details need not be unique.

## Consequences

- Update STORY-025 and STORY-028 around self-registration and authorization by
  account grants, while retaining the merged invitation-based implementation
  as historical/current implementation evidence until replaced.
- Design the sign-in and account-selection experience when account details
  overlap, including indistinguishable displayed names. A stable account ID
  and passkey-to-account association must not be conflated with profile details.
- Design duplicate matching and its warning to limit account-enumeration and
  privacy risks. Do not claim that
  abuse controls eliminate account-existence disclosure.
- A future profile-update capability should let people make their account
  information more distinguishable; it is not required for initial registration.
- Revisit the current Studio-only WebAuthn relying-party ID and determine how
  an iOS-created passkey can be used by Studio where supported.
- Revise the OpenAPI contract, backend registration/authentication endpoints,
  database constraints, operator tooling, and web/iOS clients after the
  account-identity design is agreed.
- Design recovery without relying on unverified email or mobile details.
- Design the Site Admin authorization boundary, narrowly scoped database
  access, application-account audit attribution, and protected grant-management
  interface. The first Site Admin was bootstrapped in development; the
  bootstrap CLI and exceptional recovery remain unverified.

## Open questions

- What account-selection and passkey sign-in experience helps people choose
  the intended account when displayed details are identical?
- How should duplicate checks limit account-enumeration and privacy risks?
- How will future profile updates make accounts easier to distinguish?
- What associated-domain and exact origin configuration supports native iOS
  and Studio in each environment, and how should users be guided when passkeys
  from both appear in the same picker?
- What recovery method is safe for reader accounts and production when
  registration did not verify contact channels?
- Which access controls, backup, and key management will protect the
  development account-to-person record?
- How will operators verify people and manage authoring grants outside the
  supervised initial-development process?
- How will the chosen first-Site-Admin bootstrap be safeguarded and how will
  Site Admin recovery work? How will the application safely perform and audit
  grant changes using its database login?
- Which authoring grants authorize Studio access, and how are those grants
  requested, reviewed, and revoked?
