# STORY-027. Validate the deployed system on a physical iPhone

- **Status:** Complete for development; the owner accepted the physical iPhone
  workflow subject to the deferrals recorded in EPIC-004.
- **Epic:** [EPIC-004](../epics/EPIC-004-secure-content-authoring-and-access.md)
- **Priority:** Epic completion gate
- **Dependencies:** [STORY-021](STORY-021-separate-public-page-discovery-from-authoring.md),
  [STORY-025](STORY-025-enable-passkey-sign-in-for-content-studio.md), and
  [STORY-026](STORY-026-deploy-shared-development-environment.md).
  Signing and device setup can start independently.

## User story

As a platform owner, I want to install a signed iOS build and validate the
author-to-reader workflow against the hosted development environment.

## Acceptance criteria

1. Install a signed, non-production build on a physical iPhone using a
   documented path. An Xcode-installed build is sufficient for a single
   tester; TestFlight is optional, not a completion requirement.
2. On the iPhone, the installed build uses the hosted HTTPS backend without
   the Mac running, a local proxy, or iOS sign-in.
3. In the deployed Content Studio, a `DraftEditor` signed in with a passkey
   can save a draft but cannot publish it. Before publication, anonymous
   discovery and a direct content read do not reveal the draft.
4. A `Publisher` signed in with a passkey can publish the change. The
   physical iPhone can discover and render the published change in the
   selected locale, and UUID navigation still works without sign-in.
5. Record the deployed backend and Studio revisions, iOS build, device
   and OS version, and manual acceptance results. Production rollout and
   native iOS sign-in remain out of scope.

## Completion checks

- Run the complete workflow against the same deployed development
  environment with designated test accounts and content.
- Have the platform owner confirm the manual results before closing
  EPIC-004. Simulator results alone do not satisfy this story.

## Physical acceptance progress

On 2026-12-27, iOS revision `4cf237dbeb51716733427b6517d70dd3ceaa1f02` was
built with uncommitted changes as a Debug app and installed on a paired iPhone
15 Pro running iOS 27.2.1. Registration used the hosted development API;
the reader path and operation without the Mac running were not established.
The user completed a real passkey registration using
fictitious details. Read-only SQL verification confirmed an active account,
one unverified profile, one active passkey, no authoring grants, and no active
session. The same device rejected a normalized full match with a duplicate
warning and allowed registration to continue after changing one detail.

This completes the physical registration portion of STORY-027. On 2026-12-27,
the registered account was granted `DraftEditor` access under the supervised
development process and Safari on the iPhone created an active hosted session.
A session/role check confirmed the grant. The legacy editor and publisher
controls remained to be distinguished from the locale draft workflow at that
time.

On 2026-12-29, the owner reported signing in to Studio on a Mac in a Safari
Private Window by scanning a QR code and approving the passkey on the iPhone.
This confirms the reported cross-device sign-in flow, not the remaining
authoring or reader acceptance criteria.

On 2026-12-29, the owner reported that the Studio session showed `DraftEditor`.
For TestPage06 and locale `en`, the owner confirmed that no draft existed,
started a draft from published content, saved a text test marker, and reloaded
it successfully. Anonymous discovery and the direct published-content read did
not include the marker; the published revision remained version 1 with no
sections. An anonymous draft read returned 401. With the owner's approval, a
Studio publish attempt returned 403; the specific cause of that response was
not independently established. The published revision and anonymous discovery
remained unchanged afterward.

The owner later approved a temporary Publisher grant to the supervised test
account and publication of the `en` draft. Studio reported revision 2, and
anonymous discovery and the published-content endpoint returned the test page
and marker. The owner reported that the installed iPhone app could not connect
when loading pages. The registration build's source uses localhost for reader
requests; this is a likely explanation, not an independently inspected property
of the installed binary. The separate reader-configuration worktree was not an
ancestor of the registration build source.

The published-reader change and reader URL configuration were integrated into
the iOS registration working tree without committing. All 54 simulator tests
and contract validation passed. A signed Debug build with the hosted
reader URL was installed on the iPhone; the owner confirmed the page list and
TestPage06 opened. The reader requests `en-US`, a distinct locale from `en`.
The Publisher session published the test marker to `en-US`; the public API
subsequently returned revision 3 with the marker and the three existing
sections. The owner confirmed the marker displayed in the iPhone app and that
the page reloaded with the Mac asleep. The owner also confirmed that the
`Community` button on TestPage05 navigated to TestPage06 and displayed the
marker. That published button targets TestPage06 by UUID. The temporary
Publisher grant was then revoked and the account returned to DraftEditor-only
access. A later Studio observation showed published `en-US` revision 5; its
content was not rechecked.

On 2026-12-29, Studio loaded the existing TestPage06 `en` draft under the
DraftEditor session and subsequently showed a saved-draft notification. With
owner approval, one publish attempt returned `403` for the publish request in
Safari's network inspector; the public `en` version remained 2. The response
body was not inspected, so this does not establish whether the response came
from publisher authorization or CSRF enforcement. The owner decided that
identifying the cause of this observed `403` is an unverified objective, not a
closeout requirement. On 2026-12-29, the owner deferred additional hosted
Publisher authorization and CSRF verification, along with the other security
and recovery checks listed in EPIC-004. They remain unverified follow-up work.

On 2026-12-29, the owner accepted the recorded physical registration,
publication, reader, Mac-asleep, and UUID-navigation results for development
closeout, subject to the deferrals in EPIC-004.
