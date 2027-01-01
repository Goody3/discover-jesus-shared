# STORY-030. Show pages in the reader frame on iPhone

- **Status:** Proposed
- **Epic:** [EPIC-005](../epics/EPIC-005-simple-visual-content-authoring.md)
- **Priority:** TBD
- **Dependencies:** An agreed way to identify the page behind each menu button.

## User story

As a **reader**, I want **every page to show where I am and a consistent menu**,
so that **I can move around without getting lost**.

## Context

The [content hierarchy proposal](../content-hierarchy.md) defines the frame:
breadcrumb navigation across the top, scrolling content and a bottom menu.

When this story was written, the iOS app opened on a flat list of page titles,
showed each page's rendered content above its raw JSON, and drew a navigation
bar only when a page's own content included one.

## Acceptance criteria

1. The app opens on the Home page, not on a list of all pages.
2. Every page shows a breadcrumb at the top. Choosing an earlier entry returns
   to that page.
3. Every page shows a bottom menu of Home, Discover, Grow and My Groups, with
   the current section highlighted.
4. Only the content between the breadcrumb and the menu scrolls.
5. For a reader who is not in a group, the My Groups button reads **Next** and
   opens a page about the importance of establishing community.
6. Readers do not see raw page JSON.

## Scope

### Included

- The frame and menu behavior in the iOS app.
- Until group membership exists, treating every reader as not in a group.

### Excluded

- Group membership, the list of a member's groups and group privacy.
- Storing a page's place in the hierarchy. The first version may build the
  breadcrumb from the pages the reader passed through.
- Android and web reader apps.

## Dependencies and constraints

- The pages behind Home, Discover, Grow and **Next** must be agreed and
  published. Identify them by page UUID, not by title.
- Any API or schema change needs its own agreement before implementation.

## Completion checks

- Automated tests for menu selection, the **Next** label and breadcrumb
  navigation.
- A check on a physical iPhone with published development content.
