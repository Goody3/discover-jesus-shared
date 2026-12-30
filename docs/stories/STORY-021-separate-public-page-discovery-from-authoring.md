# STORY-021. Separate public page discovery from authoring

- **Status:** Complete for development; [backend PR](https://github.com/Goody3/discover-jesus-backend/pull/18)
  and [iOS PR](https://github.com/Goody3/discover-jesus-ios/pull/7) merged to
  their respective `dev` branches. The owner accepted the physical-device
  workflow in [STORY-027](STORY-027-validate-deployed-system-on-physical-iphone.md)
  instead of the interactive simulator smoke test.
- **Epic:** [EPIC-004](../epics/EPIC-004-secure-content-authoring-and-access.md)
- **Priority:** Before the authoring cutover
- **Dependencies:** None

## User story

As an iOS reader, I want to discover and navigate published pages without
signing in or seeing unpublished entries.

## Acceptance criteria

1. The backend exposes anonymous discovery that returns only published
   entries and reader-facing metadata, including the UUID needed for
   navigation. Direct localized content reads do not return unpublished
   content, even when the caller knows the UUID.
2. iOS uses reader discovery rather than the management list and preserves
   UUID navigation and localized delivery without signing in.
3. Content Studio retains its distinct management list. Its protection is
   delivered by the coordinated authoring cutover, not by treating
   management reads as public.
4. Backend OpenAPI and affected client contract fixtures document the
   reader surface. Coordinate backend availability before switching iOS.

## Completion checks

- Test published and unpublished discovery and direct reads with fixtures.
- Smoke-test login-free discovery, localized rendering, and UUID
  navigation in the iOS simulator.

## Reader contract

`GET /api/content/pages?locale=en-US` requires a locale and lists only pages
whose publication flag is set and that have a published revision for that
locale, using the same locale normalization as the detail route. It returns
`publicId`, `slug`, and `title`, ordered by slug; no matches return an empty
array. Discovery does not expand or validate the page body. iOS uses the same
locale for discovery and details and does not fall back to `GET /api/pages`.
Content Studio keeps using the management list; STORY-022 adds its access
controls.

## Verification and release order

- Local: 40 focused backend tests passed, including live OpenAPI parity.
  The iPhone 17 simulator passed all 13 app unit and fixture tests. The
  reader fixtures also validated against the candidate backend OpenAPI.
- Backend: [CI](https://github.com/Goody3/discover-jesus-backend/actions/runs/44522977484)
  passed SQL Server integration tests and the dependency scan. A read-only
  smoke test against the local API returned 12 `en-US` summaries and verified
  the localized `testpage01` to `testpage02` UUID link over anonymous HTTP.
- iOS: pinned the backend contract to the merged `dev` revision and passed
  the pinned contract check, including 17 negative probes. All 13 simulator
  unit and fixture tests passed again. [iOS CI](https://github.com/Goody3/discover-jesus-ios/actions/runs/44523889966)
  passed its build/unit-test and dependency-scan jobs. Per owner direction,
  interactive simulator validation is deferred to the deployed physical-device
  acceptance in STORY-027; it was not performed here.
