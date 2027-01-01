# EPIC-005. Simple visual content authoring

- **Status:** In progress; first visual editing increment is local and unmerged.
- **Owner:** Platform owner
- **Vision alignment:** Help content creators serve the audiences described in
  [vision.md](../vision.md) without requiring software-development skills.
- **Dependencies:** The development authoring and publishing foundation in
  [EPIC-004](EPIC-004-secure-content-authoring-and-access.md).

## Need and opportunity

The platform owner wants content creation to feel approachable for people
accustomed to Facebook, Instagram, or YouTube, rather than defining the
technical structure of interactive pages. Authors need a clearer way to tell
a story, curate content, and place it in the appropriate community context.
Unlike a social-media feed, content can live in a hierarchy and have
relationships beyond a single fixed hierarchy.

The web repository describes a Content Studio that edits JSON properties and
configurations, with advanced page-section JSON and a preview of published
pages. That preview does not evaluate conditional actions or content requiring
runtime bindings. A visual editing experience and draft-preview fidelity have not yet been
verified for this epic. The owner requested a single visual editor alongside
an approximate phone-sized preview; the local read-only demo explores this
direction. The previously documented demonstration pages include
text, buttons, lists, scripture, and an image example; see the
[component catalog](../components/component-catalog-proposal.md). That
snapshot is not an exhaustive catalog of current or future content.

## Outcome

An author can create and update curated, interactive content through a simple,
visual workflow, place it in the appropriate context, understand what readers
are expected to see, and confidently publish without needing to understand
JSON or implementation terminology for common tasks.

## Design direction

Authoring is designed around the proposed
[content hierarchy](../content-hierarchy.md). Page content is shown inside a
frame with breadcrumb navigation across the top and a bottom menu of
**Home | Discover | Grow | My Groups**, where **My Groups** reads **Next** for
someone who is not in a group. Authors need to know where a page lives
as well as what it says.

Showing the frame on iPhone is proposed in
[STORY-030](../stories/STORY-030-show-pages-in-the-reader-frame-on-iphone.md).
Storing a page's place in the hierarchy, knowing which groups a person belongs
to and introducing posts or templates are not yet designed. Each needs its own
story, and any contract changes must be agreed first.

## Success criteria

The following are proposed outcomes to deliver iteratively:

- Authors can create and edit the agreed common content without writing JSON.
- Authors can inspect a visual representation of their changes before
  publishing, with any known differences from the reader experience made clear.
- Authors can place content in context and create appropriate relationships to
  other content without needing to understand underlying identifiers.
- The publishing workflow communicates draft, published, and error states in
  language understandable to a nontechnical author.
- Existing content and interactive behavior are preserved when an author edits
  and saves content supported by the new workflow.
- Representative nontechnical author tasks are verified end to end, including
  the agreed reader experience, before the epic is considered complete.

## Scope

### Included

- Iteratively simplifying Content Studio, beginning with visually creating and
  editing page content.
- A visual, WYSIWYG-like editing or preview experience appropriate to the
  agreed content types.
- Author-friendly ways to organize and relate content, including relationships
  beyond a simple hierarchy.
- Working toward content that can include embedded media, links to other
  content, and calendar events; availability and implementation of each must
  be established separately.
- Clear feedback about content and publishing status.
- Checking the agreed alignment between authored content and what readers see.

### Excluded

- A commitment to pixel-perfect rendering or a full design-tool replacement.
- Removing advanced editing, migrating existing content, or changing shared
  contracts without a separately agreed plan.
- Changes to unrelated authentication, authorization, or deployment behavior.

## Assumptions, dependencies, and risks

- **Assumptions:** Content Studio is the initial authoring surface. Existing
  publishing permissions and content contracts remain in effect unless a
  later story explicitly changes them.
- **Dependencies:** EPIC-004's development authoring foundation; related
  backend or reader changes must be identified when the workflow is designed.
- **Risks:** A web preview may differ from the iOS reader or omit interactive
  behavior. Editing only part of an existing document could accidentally lose
  unsupported content unless preservation is explicitly handled.

## Open questions

- What hierarchy and cross-content relationship workflows best help authors
  place content in the intended community context?
- Which media, link, and event capabilities already exist across authoring,
  backend, and reader clients, and which require new work?
- What should authors be able to edit directly in the visual experience, and
  which interactions may initially use simple forms or an advanced editor?
- How should draft preview handle reusable components, navigation, conditional
  content, and runtime bindings?
- What representative workflow and reader device should establish acceptable
  preview fidelity?

## Stories

Start with a small visual editing increment and use the results to shape
subsequent stories for media, relationships, and publishing.

| ID | Story | Status |
|---|---|---|
| STORY-029 | [Visually compose page text](../stories/STORY-029-visually-compose-page-text.md) | In progress |
| STORY-030 | [Show pages in the reader frame on iPhone](../stories/STORY-030-show-pages-in-the-reader-frame-on-iphone.md) | Proposed |
