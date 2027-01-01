# Content hierarchy and growth

- **Status:** Proposal, accepted by the platform owner as the design direction
  for [EPIC-005](epics/EPIC-005-simple-visual-content-authoring.md)
- **Last updated:** 2027-01-01
- **Implementation:** Not implemented. Figures are planning assumptions, not
  measurements.

## Question

The first version of Discover Jesus was built for one discipleship group: a
welcome page with a header image, four content buttons and a bottom menu with
Home and Community. It reached 20 distinct pages, nested three levels deep,
soon after it started. Can that approach serve a church with seven campuses,
men's, women's and couples' life groups, and topic-driven discipleship groups,
with groups of 5 to 20 people?

The goal of the platform is to introduce non-believers to Jesus and to
encourage discipleship and spiritual growth among those who follow him. See
[the platform vision](vision.md).

## Assessment

The simple front door can scale: a welcome page, a few large buttons and a
bottom bar. A single shared content tree behind it will not. A single
"Community" button cannot usefully lead to hundreds of groups, and each group
should not build its own copy of similar content.

## Proposed hierarchy

```text
Home  (bottom bar: Home | Discover | Grow | My Groups)
│
├── Discover Jesus            public, no sign-in, tightly curated
│   ├── Who is Jesus?
│   ├── His life, death and resurrection
│   ├── The good news
│   ├── Questions people ask
│   ├── Stories of changed lives
│   └── Talk to someone / next step
│
├── Grow                      one shared library for the whole church
│   ├── New to following Jesus
│   ├── Bible reading and prayer
│   ├── Topics (marriage, parenting, money, grief, anxiety)
│   └── Studies and series
│
├── My Groups                 the groups the member belongs to
│   └── Each group
│       ├── This week
│       ├── Current study     links into Grow
│       ├── Prayer            private to the group
│       ├── Calendar
│       └── About us
│                             shown as "Next" to anyone not in a group
│
└── My Church                 reached from Home
    ├── My campus (7): times, events, contacts
    ├── Ministries: Men, Women, Couples, Discipleship topics
    ├── Find a group: filter by campus, ministry, day
    └── Serve
```

## Page frame

Every page is shown inside the same frame:

- a header with breadcrumb navigation across the top;
- the page content, which scrolls; and
- the bottom menu: **Home | Discover | Grow | My Groups**.

A person can belong to several groups, and **My Groups** leads to all of them.
For someone who is not in a group, that button reads **Next** and opens content
about the importance of establishing community.

My Church is reached from Home, so Home stays highlighted on its pages.

## Estimated pages

Assumptions: about 1,000 users in 80 groups at six months, and 3,000 users in
250 groups once the site is stable (roughly 18 to 24 months).

| Area | 6 months | Stable |
|---|---|---|
| Discover, Grow and church-wide | 70 | 170 |
| 7 campuses | 40 | 70 |
| Ministry hubs | 30 | 60 |
| Groups | 480 (6 each) | 2,500 (10 each) |
| **Total** | **about 600** | **about 2,800** |

The margins are wide: perhaps half to one and a half times each total.

Two habits would change the numbers substantially:

- **Copying:** if each group builds 20 pages, as the first group did, 250
  groups means about 5,000 group pages.
- **A page per meeting:** 250 groups meeting 40 weeks a year adds about 10,000
  pages every year.

## Rules that keep it manageable

1. **Share, don't copy.** A study is written once and groups link to it.
2. **Separate pages from posts.** Pages are lasting content. Weekly notes,
   prayer requests and announcements are dated posts that archive themselves.
3. **Campus is a label, not a folder.** This avoids seven copies of each
   ministry.
4. **Start groups from a template** of about five pages.
5. **Give every page an owner** (church, campus, ministry or group), and review
   or archive stale pages.
6. **Keep the seeker path separate.** A non-believer should never have to sort
   through group material to find Jesus.

## Implications for authoring

A single flat list of pages will not work at this size. Authors should see only
the pages they are responsible for, with search, templates, "link to an
existing page" and a simple post option. These can be delivered in stages.

## Open questions

- How many people, groups and authors should the first church plan for?
- Does **My Groups** open a member's only group directly, or always list their
  groups?
- Is a signed-out visitor treated the same as someone not in a group? The
  current assumption is yes.
- Which group content is private, and who can see it?
- Who writes and maintains the community page behind **Next**?
- Which content needs review before it is published?
