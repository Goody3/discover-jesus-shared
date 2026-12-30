# STORY-020. Restrict Swagger to Development

- **Status:** Complete; [Goody3/discover-jesus-backend#16](https://github.com/Goody3/discover-jesus-backend/pull/16)
  merged to `dev`.
- **Epic:** [EPIC-004](../epics/EPIC-004-secure-content-authoring-and-access.md)
- **Priority:** Independent hardening
- **Dependencies:** None

## User story

As a platform maintainer, I want live API documentation served only in
Development, so that other environments do not expose Swagger.

## Acceptance criteria

1. Swagger UI and live OpenAPI JSON are available in Development and not
   served in Staging or Production. The health endpoint remains available.
2. The checked-in OpenAPI snapshot and generated-contract comparison remain
   available; CI checks the live document using a Development test host.

## Completion checks

- All 18 focused backend tests passed locally, including Swagger availability
  and snapshot parity. [Backend CI](https://github.com/Goody3/discover-jesus-backend/actions/runs/44449655006)
  passed both build-and-test and dependency-scan.
