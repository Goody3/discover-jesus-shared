# STORY-029. Visually compose page text

- **Status:** In progress; initial implementation and automated checks are
  local and unmerged.
- **Epic:** [EPIC-005](../epics/EPIC-005-simple-visual-content-authoring.md)
- **Priority:** First visual authoring increment
- **Dependencies:** Existing page draft authoring from EPIC-004.

## User story

As a nontechnical content author, I want to add and edit text in a page draft
without writing JSON, so that I can begin composing a story visually.

## Context

Content Studio currently exposes page sections in an advanced JSON editor.
This first increment adds a simple text-oriented view of draft sections while
retaining the existing editor and draft lifecycle. Existing documents may
contain references, interactive nodes, and additional fields that the new
view does not edit; those must not be discarded.

## Acceptance criteria

1. An author can add a text section and edit its text without entering JSON.
2. The draft view displays the text as it is edited and identifies other
   sections without implying that they are editable text.
3. Saving and reloading the draft preserves authored text, section order, and
   all existing unedited sections and properties.
4. The existing advanced editor, draft-from-published safeguard, save and
   publish permissions, and error handling remain available.
5. The interface makes clear that the draft view is not a verified match for
   the reader app and does not claim unsupported interactions are previewed.
6. Unsaved changes must be saved before the page can be published.

## Scope

### Included

- Visual text composition for page drafts in Content Studio.
- Focused tests for authoring, preservation, and existing safeguards.

### Excluded

- Visual editing of media, links, reusable components, or calendar events.
- A complete WYSIWYG renderer, publishing redesign, and shared contract changes.
- Changing existing page content or deploying to a shared environment.

## Dependencies and constraints

- Preserve the existing backend draft request shape and advanced editing path.
- If existing sections cannot be safely interpreted, expose an error instead
  of replacing or silently dropping their content.

## Completion checks

- The initial web implementation passed 28 focused tests, type-checking,
  linting, formatting, and a production build. These tests use a mocked API;
  no hosted or iPhone validation has been performed.
- A local browser check with mock content verified that edited text appears in
  the draft view and unsaved changes disable publishing. Owner usability review
  remains open.
- A separate local-only demo reads published English pages from the development
  API and keeps edits in memory; it does not save or publish. Live reads,
  blocked draft access and writes, and edit retention across page switches
  and loss on refresh were checked. It shows expanded published content, not
  authoring drafts, and does not establish iOS preview fidelity.
- Following owner feedback, the demo now explores a single rich-text editor
  with heading levels 1-3, text sizes, lists, and editable image, scripture,
  and page-button blocks beside an approximate, scrollable phone preview.
  A page button can also create a named blank page that exists only in the
  browser tab, to explore linking to content that is not yet written.
  Unsupported content is identified with a placeholder. This demo is separate
  from the draft editor and cannot save its edits.
- The preview now follows the EPIC-005 page frame from the proposed
  [content hierarchy](../content-hierarchy.md): a breadcrumb header and a Home,
  Discover, Grow and My Groups menu, with Next in place of My Groups for a
  reader who is not in a group. A page's place is a demo-only choice held
  in memory; published pages do not record it.
- Readable published test pages were used to check headings, lists, scripture,
  and image controls. TestPage07 and TestPage11 returned HTTP 422 because their
  published navigation destinations were unavailable for the locale, so the
  full dataset and navigation-group structure could not be verified. Page
  buttons are based on documented examples, not those unavailable responses.
- A fresh dependency audit reports two high and seven moderate findings in the
  existing dependency tree; the high-severity audit gate currently fails.
- Review the authoring experience and complete the repository integration
  before considering the story complete.
