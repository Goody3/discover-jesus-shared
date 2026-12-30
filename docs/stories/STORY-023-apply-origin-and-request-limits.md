# STORY-023. Apply origin and request limits

- **Status:** Complete; merged to backend `dev` in
  [discover-jesus-backend#19](https://github.com/Goody3/discover-jesus-backend/pull/19), with
  backend CI checks passing. A limited hosted CORS check is recorded in
  [STORY-026](STORY-026-deploy-shared-development-environment.md); hosted
  request-limit verification remains open.
- **Epic:** [EPIC-004](../epics/EPIC-004-secure-content-authoring-and-access.md)
- **Priority:** Before passkey cutover
- **Dependencies:** Passkey origin decisions are needed for final cutover
  settings; general API safeguards can be implemented independently.

## User story

As a platform operator, I want approved browser origins and bounded API
requests so that clients can use the service without exposing it to
unnecessary cross-origin access or resource consumption.

## Acceptance criteria

1. Cross-origin browser access is denied by default and enabled only for
   explicitly approved origins where needed. Same-origin Studio use and
   native iOS reads continue to work. CORS is not an authorization control.
2. Define and document request-size and rate-limit policies appropriate to
   published reads and authoring. Oversized requests return `413`; requests
   that exceed the rate limit return `429`.
3. The final passkey cutover covers enrollment, sign-in, and recovery
   endpoints with appropriate request limits; browser origin settings align
   with the approved session and WebAuthn design.

## Completion checks

- Test allowed and disallowed origins and request boundaries. Verify
  ordinary reads and representative authoring payloads continue to work.
- For EPIC-004 closeout, the owner does not require a hosted valid-authoring
  payload test at the 1 MiB boundary or identification of the layer enforcing
  the hosted request-size limit. Both remain unverified objectives.

## Agreed policy

- **CORS:** Read exact origins from `Cors:AllowedOrigins`; an empty list is
  the default and denies cross-origin browser access. Do not automatically
  allow localhost. Same-origin Studio use and native clients remain unaffected.
- **Request body:** 1 MiB maximum. Content images remain URL/asset references,
  not uploaded request bodies.
- **Rate limits:** Fixed windows, keyed by direct remote IP: 120 requests per
  minute on published-page reads and 30 requests per minute on authoring
  routes. Health is not rate-limited.
- **Proxies:** Do not trust forwarded IP headers by default. A deployment must
  configure only its actual trusted proxies before limits can represent
  individual clients behind a reverse proxy.
- Passkey enrollment, sign-in, and recovery endpoints must receive their own
  reviewed limits when implemented in STORY-025.

Local verification: 52 backend tests not requiring SQL Server passed, including CORS,
per-policy rate-limit, exact 1 MiB request, and OpenAPI parity tests. A
Kestrel smoke test allowed the configured Studio preflight, accepted a
1 MiB request body, and returned `413` for a body one byte larger. These local
checks do not establish hosted request-limit behavior. PR checks
`build-and-test` and `dependency-scan` both passed.

On 2026-12-29, an owner-approved hosted rate-limit probe stopped after its
first deliberately invalid duplicate-check request returned `503`, rather
than the expected `400`. The probe stopped without observing `429`. A later
invalid request returned `503` with the endpoint's duplicate-check-unavailable
problem title. With separate owner approval, a bounded retry returned nine
`503` responses followed by `429`. This is evidence of throttling for that
request path, but does not independently identify the throttling layer or
verify proxy partitioning, other routes, or request-size limits. The hosted
duplicate-check configuration was not inspected. Immediately afterward,
`/health` and `en-US` published discovery each returned `200`.

In a separate owner-approved size probe against the same path, an invalid
synthetic JSON body of exactly 1,048,576 bytes returned `503`, while the same
body with one trailing byte added returned `413`. This verifies the observed
hosted boundary for those requests, not which hosting layer enforced it or
acceptance of a valid authoring payload at the limit.
