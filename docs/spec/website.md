# Website

### WEB-001: Browse, search and filter

The website offers the same browsing, search, filters and sorting as the apps: [APP-001](apps.md#app-001-latest-entries-first) to [APP-007](apps.md#app-007-sort-options).

**Acceptance criteria**

- Each of [APP-001](apps.md#app-001-latest-entries-first) to [APP-007](apps.md#app-007-sort-options) passes on the website.

### WEB-002: Open an entry’s link

Users can open any entry’s link from the results.

**Acceptance criteria**

- The user can open the link of any entry in the results.

### WEB-003: View an entry’s details

Users can view every field of an entry.

**Acceptance criteria**

- The user can see the title, description, tags, every source and issue it appeared in, first and last featured dates, and date added of any entry.
- The user can see when an entry appeared in more than one source.

### WEB-004: No stars or lists

The website has no stars or lists.

**Acceptance criteria**

- The website offers no way to star an entry or add it to a list.

### WEB-005: A web address for every entry

Every entry has its own web address that loads that entry.

**Acceptance criteria**

- Opening an entry’s web address shows that entry.
- The address stays the same for as long as the entry exists.

### WEB-006: A web address for every search

Every combination of search term, filters, match all or match any choice, and sort order has its own web address. Starred, Available offline and user-created lists are never part of the address, because they exist only on one device.

**Acceptance criteria**

- Opening the address of a search applies the same search term, filters, match all or match any choice, and sort order to the catalogue.
- The address never includes Starred, Available offline or user-created lists.

### WEB-007: Addresses of removed entries

Opening the web address of an entry that is no longer in the catalogue says so, and links to the original resource ([RET-004](retention.md#ret-004-records-of-removed-entries)).

**Acceptance criteria**

- Opening the address of a removed entry shows its title, a message that it is no longer in the catalogue, and its original link.

### WEB-008: Tag outgoing links

When a user opens a resource’s link from the website, the link carries a tracking parameter that names the product as the source.

**Acceptance criteria**

- Every resource link opened from the website includes the product’s tracking parameter.

### WEB-009: Privacy policy

The website has a privacy policy.

**Acceptance criteria**

- The website links to its privacy policy.

### WEB-010: Fault data

The website collects data about errors, so that problems with the product can be found and fixed. The privacy policy explains this.

**Acceptance criteria**

- Errors on the website are recorded.
- The privacy policy ([WEB-009](#web-009-privacy-policy)) describes the fault data collected.

### WEB-011: Usage statistics

The website records which entries are opened, which searches and filters are used, when entries and searches are shared, and when shared addresses are opened. This is on by default, cannot identify individual visitors, and the user can turn it off or back on at any time.

**Acceptance criteria**

- With usage statistics on, opening an entry, running a search, applying a filter, sharing, and opening a shared address on the website are each recorded.
- Usage statistics are on for a first-time visitor.
- No usage statistic identifies an individual visitor.
- The user can turn usage statistics off or back on at any time.
- With usage statistics off, none are recorded.
