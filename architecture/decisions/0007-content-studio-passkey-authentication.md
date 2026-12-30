# 0007. Content Studio passkey authentication

- **Status:** Superseded by proposed [ADR-0008](0008-self-registration-and-shared-account-identity.md)
- **Date:** 2026-11-21
- **Decision owners:** Platform owner
- **Related decisions:** None

This record preserves the previously accepted invitation-based design. Its
enrollment requirements are no longer the target; see proposed ADR-0008.

## Context

EPIC-004 needs authenticated authoring without reader sign-in, while preserving
the public iOS read path. STORY-025 requires a stable HTTPS relying-party ID,
an implementation choice, controlled enrollment and recovery, and revocable
sessions before the authentication work begins.

The platform owner confirmed the existing myASP.NET `W1050-US` hosting plan,
an available non-production SQL Server database, DNS control for
`onebreathpeople.com`, and a preference for separate Studio and API subdomains.
No hosting or DNS configuration has been changed.

The backend and its tools targeted .NET 8 when this decision was made.
Microsoft ended .NET 8 servicing on 2026-11-10. The platform owner approved
upgrading to .NET 10 before passkey implementation. The upgrade is merged to
backend `dev` and validated in CI; it has not been deployed.

## Decision

- Use `https://studio-dev.onebreathpeople.com` for Content Studio and set the
  WebAuthn relying-party ID to the exact host `studio-dev.onebreathpeople.com`.
  The backend API origin is `https://api-dev.onebreathpeople.com`. Configure
  credentialed CORS for the exact Studio origin only.
- Use the stable `Fido2` and `Fido2.AspNet` NuGet packages at version `4.3.3`
  with the .NET 10 backend. Require user verification and discoverable
  credentials, and use no attestation verification or metadata repository for
  this invited-author flow. Keep the package version pinned and covered by
  dependency scanning.
- Enrollment is limited to an existing enabled account with an authoring
  grant. A trusted operator issues a one-time invitation token with a 24-hour
  expiry; the operator delivers it out of band. No self-registration,
  password sign-in, or email-code sign-in is added.
- An operator verifies recovery outside the application, revokes lost
  credentials, and issues a new enrollment invitation. Accounts may have
  multiple passkeys; an individual credential can be revoked without changing
  the account ID or grants.
- Store opaque, high-entropy web sessions server-side, persist only a
  cryptographic hash of the session secret, and use an eight-hour absolute and
  30-minute idle expiry. Rotate the session on sign-in. The cookie is host-only
  (`__Host-`), `Secure`, `HttpOnly`, `SameSite=Lax`, and `Path=/`. Require a
  session-bound CSRF token for state-changing requests.
- Resolve the account's enabled state and current grants from SQL Server for
  every protected request. Draft-edit routes require `DraftEditor` or
  `Publisher`; publication, withdrawal, deletion, and other live-content
  operations require `Publisher`. Keep published-reader and health routes
  anonymous. Audit protected editorial changes against the authenticated
  account.
- Apply explicit, separately reviewed request limits to enrollment, sign-in,
  and recovery endpoints. Do not expose the shared development environment
  until the protected authoring policies are active.

## Alternatives considered

- **Keep .NET 8:** Rejected because it is out of support and no longer receives
  security fixes. Upgrade the backend and its tools/tests to .NET 10 before
  adding authentication.
- **Use the .NET 5.0 preview line:** Rejected in favor of the stable 4.3.3
  package line compatible with the backend's .NET 10 target.
- **Use one shared origin or a parent-domain relying-party ID:** Rejected.
  Separate origins match the selected hosting layout; the exact Studio host
  limits credential scope to the development Studio.
- **Allow self-service enrollment or email recovery codes:** Rejected because
  identity provisioning and authoring grants remain operator-controlled.

## Consequences

- Content Studio must send credentialed API requests from the exact approved
  origin and include CSRF tokens on state-changing requests.
- The backend needs durable invitation, passkey credential, session, and
  editorial-audit storage. Authentication and authorization remain enforced
  by the backend, not by the web client.
- The myASP.NET hosting plan, database, DNS records, HTTPS certificates, and
  remote browser behavior must be verified in STORY-026. This decision does
  not authorize deployment, DNS changes, account provisioning, or spending.
- STORY-027 still requires physical-iPhone validation of anonymous published
  reads after the protected authoring rollout.

## Open questions

None for the authentication architecture. Hosting setup and deployment
verification remain tracked by STORY-026.

## References

- [STORY-025](../../docs/stories/STORY-025-enable-passkey-sign-in-for-content-studio.md)
- [STORY-026](../../docs/stories/STORY-026-deploy-shared-development-environment.md)
- [Microsoft .NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- [Fido2 4.3.3 on NuGet](https://www.nuget.org/packages/Fido2/4.3.3)
- [Fido2.AspNet 4.3.3 on NuGet](https://www.nuget.org/packages/Fido2.AspNet/4.3.3)
- [Fido2 security advisory: validated signing certificate](https://github.com/passwordless-lib/fido2-net-lib/security/advisories/GHSA-gw6g-q29j-3jvp)
- [myASP.NET hosting plans](https://www.myasp.net/hosting_plans)
- [myASP.NET GitHub Actions deployment guidance](https://www.myasp.net/support/kb/a2275/how-to-use-github-actions-to-auto-publish-your-website-file-to-our-server_.aspx)
- [myASP.NET managed Let's Encrypt guidance](https://www.myasp.net/support/kb/a1885/do-you-support-lets-encrypt-free-ssl-tls-certificates-in-shared-hosting.aspx)
