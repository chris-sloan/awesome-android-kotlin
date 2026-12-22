# Data model

## Entries

### DAT-001: Entry fields

Each entry has:

- **Title**
- **Link**
- **Description:** the newsletter’s text describing the resource
- **Tags:** type, topic and platform
- **Sources:** each source and issue the entry appeared in, with that issue’s date
- **First featured:** see [DAT-004](#dat-004-first-and-last-featured)
- **Last featured:** see [DAT-004](#dat-004-first-and-last-featured)
- **Date added:** when the entry entered the catalogue

**Acceptance criteria**

- Every entry has all of these fields.

### DAT-002: One entry per link

Each link appears in the catalogue once, however many newsletter issues it appeared in.

**Acceptance criteria**

- A link that appeared in several issues produces one entry.

### DAT-003: Every source is recorded

Each entry records every source and issue it appeared in.

**Acceptance criteria**

- An entry that appeared in more than one issue lists each source and issue number.

### DAT-004: First and last featured

An entry’s first featured date is the date of the earliest issue it appeared in. Its last featured date is the date of the latest.

**Acceptance criteria**

- For an entry that appeared in several issues, first featured is the earliest issue’s date and last featured is the latest issue’s date.
- When an entry appears in a new issue, its last featured date changes to that issue’s date.

### DAT-005: When two links are the same

Two links count as the same once any redirects have been followed to the final page, and differences in tracking parameters, trailing slashes and `http` or `https` are ignored.

**Acceptance criteria**

- A link behind a newsletter’s tracking redirect and the same link without it produce one entry.
- Links that differ only in tracking parameters, a trailing slash, or `http` and `https` produce one entry.

## Tags

### DAT-006: Tagging rules

Every entry gets every tag that applies, with no limit on how many. An entry gets a topic tag when it substantially covers that tag’s definition. Type tags don’t exclude each other: a video that teaches gets both `#video` and `#tutorial`. Entries are only given tags listed in [DAT-007](#dat-007-type-tags), [DAT-008](#dat-008-topic-tags) and [DAT-009](#dat-009-platform-tags). New tags are added by updating those tables.

**Acceptance criteria**

- Each entry carries every type, topic and platform tag that applies to it.
- Each entry is tagged once, when it is first taken in, and keeps those tags.

### DAT-007: Type tags

| Tag | Definition |
| --- | --- |
| `#tutorial` | Article or post that teaches or explains something |
| `#library` | Code you add as a dependency |
| `#tool` | Standalone developer tool or CLI |
| `#plugin` | IDE or build plugin |
| `#video` | Video or podcast |
| `#news` | Announcement or industry news |
| `#release` | Official release of a library, tool or platform, with the version number in the title |

**Acceptance criteria**

- Every entry has at least one type tag from this table.

### DAT-008: Topic tags

| Tag | Definition |
| --- | --- |
| `#ai` | AI, LLM or agent use |
| `#architecture` | App structure and design patterns |
| `#bluetooth` | Bluetooth |
| `#compose` | Jetpack Compose and Compose Multiplatform |
| `#coroutines` | Kotlin coroutines |
| `#di` | Dependency injection |
| `#firebase` | Firebase |
| `#flow` | Kotlin Flow |
| `#gradle` | Gradle and build tooling |
| `#hilt` | Hilt |
| `#kotlin` | Kotlin language and compiler |
| `#kmp` | Kotlin Multiplatform |
| `#ktor` | Ktor |
| `#navigation` | In-app navigation |
| `#networking` | HTTP and network code |
| `#performance` | Speed, memory, startup |
| `#privacy` | User data and permissions |
| `#security` | Vulnerabilities and hardening |
| `#testing` | Automated testing |
| `#ui` | Visual design and UI components |
| `#xr` | Android XR |

**Acceptance criteria**

- Every topic tag on an entry is in this table.

### DAT-009: Platform tags

A platform tag names a platform the resource is written about. The platform tags are `#android`, `#ios`, `#desktop`, `#jvm` and `#web`.

**Acceptance criteria**

- Every platform tag on an entry is one of these.

## Sources

### DAT-010: Sources

A source is the newsletter an entry came from. The sources are:

| Source | Website |
| --- | --- |
| Kotlin Weekly | [kotlinweekly.net](https://kotlinweekly.net) |
| Android Weekly | [androidweekly.net](https://androidweekly.net) |

**Acceptance criteria**

- Every source recorded on an entry is in this table.
