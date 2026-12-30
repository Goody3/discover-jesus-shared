# STORY-022. Enforce authoring permissions in the API

- **Status:** Complete for the approved development scope; route policies, CSRF enforcement, editorial audit,
  and test-host identity checks are merged to backend `dev` in
  [discover-jesus-backend#22](https://github.com/Goody3/discover-jesus-backend/pull/22).
  The WebAuthn CI configuration and account-scoped lifecycle assertions were
  fixed in [discover-jesus-backend#25](https://github.com/Goody3/discover-jesus-backend/pull/25);
  backend build/test and dependency-scan CI now pass. The boundary has been
  deployed to development. Further hosted verification remains unverified
  and is deferred as recorded in EPIC-004.
- **Epic:** [EPIC-004](../epics/EPIC-004-secure-content-authoring-and-access.md)
- **Priority:** Before passkey cutover
- **Dependencies:** [STORY-019](STORY-019-build-user-account-and-author-grant-foundation.md)

## User story

As a platform operator, I want the API to enforce authoring grants so that
editing drafts cannot change live content.

## Acceptance criteria

1. Maintain a route-to-policy inventory covering all authoring reads and
   writes, including inline components, bindings, actions, and the reusable
   library. Draft editors can read authoring data and edit drafts.
   Publishers can also publish, withdraw, delete, and make live changes.
2. No draft-only operation can set publication state or change live content.
   In particular, account for the `IsPublished` field on page management
   writes rather than assigning policy by HTTP method alone.
3. Missing or invalid authentication returns `401`; an authenticated active
   user without the required grant receives `403`. Revocation and disablement
   take effect for existing sessions as well as future sign-ins.
4. Record the authenticated actor for publication, withdrawal, and deletion.
   Reflect the policy boundary in the backend API contract.

## Completion checks

- Verify the access matrix using test-host identities only. No synthetic
  identity can authenticate against a running application.
- Apply enforcement in the shared environment with
  [STORY-025](STORY-025-enable-passkey-sign-in-for-content-studio.md), after
  iOS has moved to published discovery. Until then, do not claim the running
  authoring surface is protected by the new policies.

## Route-to-policy inventory

This inventory records the enforced access boundary in the backend `dev`
implementation. The route and permission checks are covered by test-host
identities; hosted checks of the deployed boundary remain incomplete.
“Author” means an active account with `DraftEditor` or `Publisher`;
Publisher includes draft-edit access. Anonymous routes are explicitly marked
`.AllowAnonymous()`.

| Route | Current effect | Required access |
|---|---|---|
| `GET /health` | Health status only | Anonymous |
| `GET /api/content/pages?locale=…` | Published page discovery | Anonymous |
| `GET /api/content/pages/{pageId}?locale=…` | Published localized page content | Anonymous |
| `GET /api/pages/` | Management page list, including unpublished state | Author |
| `GET /api/pages/by-public-id/{pageId}` | Page details and inline components | Author |
| `GET /api/pages/{pageId}/components` | Inline component list | Author |
| `GET /api/components/{id}` | Inline component, bindings, and actions | Author |
| `GET /api/components/{componentId}/bindings` | Inline bindings | Author |
| `GET /api/bindings/{id}` | Inline binding | Author |
| `GET /api/components/{componentId}/actions` | Inline actions | Author |
| `GET /api/actions/{id}` | Inline action | Author |
| `POST /api/content/pages/{pageId}/draft/from-published` | Start a locale draft | Author |
| `GET /api/content/pages/{pageId}/draft?locale=…` | Read a locale draft | Author |
| `PUT /api/content/pages/{pageId}/draft?locale=…` | Create or replace a locale draft | Author |
| `GET /api/reusable-components` | Reusable library metadata | Author |
| `GET /api/reusable-components/{componentId}?locale=…` | Published reusable component revision | Author |
| `GET /api/reusable-components/{componentId}/draft?locale=…` | Reusable component draft | Author |
| `POST /api/reusable-components` | Create a definition and initial draft | Author |
| `PUT /api/reusable-components/{componentId}` | Rename a reusable definition | Author |
| `PUT /api/reusable-components/{componentId}/draft?locale=…` | Create or replace a component draft | Author |
| `POST /api/content/pages/{pageId}/publish?locale=…` | Publish a page revision | Publisher |
| `POST /api/reusable-components/{componentId}/publish?locale=…` | Publish a component revision | Publisher |
| `POST /api/reusable-components/{componentId}/withdraw` | Withdraw a reusable component | Publisher |
| `DELETE /api/reusable-components/{componentId}` | Delete a reusable definition | Publisher |
| `POST /api/pages/` | Create page; request can set `IsPublished` | Publisher |
| `PUT /api/pages/{id}` | Change slug/title/publication state | Publisher |
| `DELETE /api/pages/{id}` | Delete a page | Publisher |
| `POST /api/pages/{pageId}/components` | Add an inline component | Publisher |
| `PUT /api/components/{id}` | Change an inline component | Publisher |
| `DELETE /api/components/{id}` | Delete an inline component | Publisher |
| `POST /api/components/{componentId}/bindings` | Add an inline binding | Publisher |
| `PUT /api/bindings/{id}` | Change an inline binding | Publisher |
| `DELETE /api/bindings/{id}` | Delete an inline binding | Publisher |
| `POST /api/components/{componentId}/actions` | Add an inline action | Publisher |
| `PUT /api/actions/{id}` | Change an inline action | Publisher |
| `DELETE /api/actions/{id}` | Delete an inline action | Publisher |

### Enforcement invariants to implement and test

- Page-management create/update is Publisher-only while the request can set
  `IsPublished`; do not infer draft-only access from the HTTP verb.
- Inline component, binding, and action writes are Publisher-only because
  they modify the current page-owned graph, not the locale draft/revision
  workflow. Draft editing is confined to the versioned draft routes above.
- Resolve the authenticated stable account ID against SQL Server and its
  current enabled state and grants on every authorized request (or an
  equivalently fresh mechanism), so revocation and disablement affect existing
  sessions. Never trust a role snapshot in a long-lived session alone.
- The existing `AuthorAccountAudit` records account lifecycle only. Publishing,
  withdrawal, and content deletion need an attributable editorial audit record;
  the current page and reusable revision models do not record an actor.
- Tests may provide identities only through a test-host authentication handler.
  Do not add a credential, header, or environment-variable bypass to the
  running application.
