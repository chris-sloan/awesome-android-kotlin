# Ingestion

## Getting issues

### ING-001: Issues come from RSS feeds

The backend gets each source’s newsletter issues from that source’s RSS feed.

**Acceptance criteria**

- New issues of every source in [DAT-010](data-model.md#dat-010-sources) are read from its RSS feed.

### ING-002: Weekly check

The backend checks the feeds every Monday.

**Acceptance criteria**

- The feeds are checked once every Monday.
- An issue published on the Sunday before is in the catalogue once Monday’s check, or one of its retries ([ING-008](#ing-008-retries-and-alerts)), succeeds.

### ING-003: Only items under 6 months old

Each check looks at every item in the feed that is under 6 months old. An item whose link is not in the catalogue is added. An item whose link is already in the catalogue is not added again; its entry's sources and last featured date are updated instead ([ING-006](#ing-006-every-item-becomes-an-entry)).

**Acceptance criteria**

- No item more than 6 months old is taken in.
- An item under 6 months old that is missing from the catalogue is added, even if it was missing from the feed at an earlier check.
- An item already in the catalogue does not create a second entry.

### ING-004: First run

The first run takes in every issue in each feed that falls within the 6-month window. Nothing is taken from anywhere but the feeds, so the catalogue may hold less than six months at first.

**Acceptance criteria**

- After the first run, every issue in each feed from the last six months is in the catalogue.
- No issue comes from a source other than its RSS feed.

## What goes in

### ING-005: Coding resources only

Sponsored items, job listings and events are not taken in.

**Acceptance criteria**

- No sponsored item, job listing or event from an issue becomes an entry.

### ING-006: Every item becomes an entry

Every item in an issue becomes an entry in the catalogue, apart from those left out by [ING-005](#ing-005-coding-resources-only). An item whose link is already in the catalogue is added to that entry’s sources instead ([DAT-002](data-model.md#dat-002-one-entry-per-link)).

**Acceptance criteria**

- Each item in an issue, other than those left out by [ING-005](#ing-005-coding-resources-only), is in the catalogue after the issue is taken in.
- Items are not merged or grouped, except where two share the same link.

## Publishing

### ING-007: Fully automatic

Ingestion runs without human review. An AI model tags each entry using the tag definitions in [DAT-006](data-model.md#dat-006-tagging-rules) to [DAT-009](data-model.md#dat-009-platform-tags), and new entries go live as soon as they are taken in.

**Acceptance criteria**

- New entries appear in the catalogue without anyone approving them.
- Every new entry is tagged according to [DAT-006](data-model.md#dat-006-tagging-rules) to [DAT-009](data-model.md#dat-009-platform-tags).

## Failures

### ING-008: Retries and alerts

If a check fails, it is retried up to 3 times, 3 hours apart. If it is still failing after the third retry, the project owner is alerted by email.

**Acceptance criteria**

- A failed check is retried 3 hours later, up to 3 times.
- A check that succeeds on a retry sends no alert.
- A check that still fails after the third retry sends the project owner an email alert.
