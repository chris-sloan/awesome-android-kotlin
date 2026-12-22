# Apps

These requirements apply to the Android, iOS and desktop apps.

## Browsing

### APP-001: Latest entries first

By default, entries are listed by last featured date, newest first.

**Acceptance criteria**

- On opening the app, entries are listed by last featured date, newest first.

## Search

### APP-002: Search every text field

Free-text search matches the title, description, tags and source name.

**Acceptance criteria**

- A search term that appears in only one of those fields returns the entry, for each field.

## Filters

### APP-003: Filter fields

Users can filter by tags, source, source issue number, first featured date, last featured date and date added.

**Acceptance criteria**

- Each filter limits results to entries with the chosen values.

### APP-004: Match all and match any

When filters are applied, results are shown as two sets: entries that match all the chosen filters, and entries that match any of them. The user can switch between the two.

**Acceptance criteria**

- Match all lists only entries that meet every chosen filter, across all filter types.
- Match any lists entries that meet at least one chosen filter, across all filter types.
- The user can switch between the two sets.

### APP-005: Ranking match any results

Match any results are ranked by how many of the chosen filters each entry matches, most first. Entries that match the same number are ordered by the chosen sort.

**Acceptance criteria**

- An entry matching more of the chosen filters appears above one matching fewer.
- Entries matching the same number of filters follow the chosen sort.

### APP-006: Search with filters

When the user searches and has filters applied, the search narrows both the match all and the match any results.

**Acceptance criteria**

- With a search term and filters applied, both result sets contain only entries that match the search term.

## Sorting

### APP-007: Sort options

Users can sort by:

- Last featured, newest first (default)
- Last featured, oldest first
- First featured, newest first
- First featured, oldest first
- Date added, newest first
- Date added, oldest first
- Title, A–Z

**Acceptance criteria**

- Each sort option orders results as named.
- With no sort chosen, results are sorted by last featured date, newest first.

## Entries

### APP-008: Open an entry’s link

Users can open any entry’s link straight from the results.

**Acceptance criteria**

- The user can open the link of any entry in the results.
- Opening a link does not require viewing the entry’s details first.

### APP-009: View an entry’s details

Users can view every field of an entry, including whether it is starred and which lists it is in.

**Acceptance criteria**

- The user can see the title, description, tags, every source and issue it appeared in, first and last featured dates, and date added of any entry.
- The user can star or unstar the entry and add it to or remove it from lists.
- The user can see whether the entry is starred and which lists it is in.
- The user can see when an entry appeared in more than one source.

### APP-010: Opening links

Links open in an in-app browser.

**Acceptance criteria**

- Opening a link keeps the user in the app.

## Stars and lists

Stars and lists are how users keep entries beyond the 6-month window (see [retention](retention.md)).

### APP-011: Star an entry

Users can star any entry.

**Acceptance criteria**

- The user can star and unstar any entry.

### APP-012: User-created lists

Users can create lists, give each a name, add any entry to them, and remove it again. An entry can be starred and in several lists at once.

**Acceptance criteria**

- The user can create a list with a name of their choice.
- The user can add an entry to more than one list, and star it as well.

### APP-013: Stars and lists as filters

Starred, Available offline on Android and iOS ([SYN-002](offline-and-sync.md#syn-002-available-offline)), and each list the user creates, is a filter option that combines with other filters as in [APP-004](#app-004-match-all-and-match-any).

**Acceptance criteria**

- Starred, Available offline and every user-created list appear as filter options.
- They appear in the match all and match any results like any other filter.

### APP-014: No limits

There is no limit on the number of starred entries, lists, or entries in a list.

**Acceptance criteria**

- The app does not stop the user starring an entry, creating a list or adding an entry to a list because of a count limit.

### APP-015: Running out of storage

When the device runs out of storage, the app shows an error message that says which action failed and that storage is the cause.

**Acceptance criteria**

- When an action fails because the device is out of storage, the message says which action failed and that storage is the cause.

### APP-016: On the device only

Stars, lists and deleted entries are stored only on the device they were created on.

**Acceptance criteria**

- Starring an entry or changing a list on one device does not change any other device.

### APP-017: Removing the last star or list from an old entry

If the user removes the last star or list from an entry older than 6 months, the app warns that the entry will be deleted. If the user confirms, the entry moves to the deleted list.

**Acceptance criteria**

- Removing the last star or list from an entry older than 6 months shows a warning before anything changes.
- Confirming moves the entry to the deleted list; cancelling leaves it unchanged.

### APP-018: Deleted list

Users can view entries they deleted in the last 30 days and restore any of them.

**Acceptance criteria**

- An entry deleted under [APP-017](#app-017-removing-the-last-star-or-list-from-an-old-entry), [APP-019](#app-019-delete-a-kept-entry) or [APP-021](#app-021-delete-a-list) appears in the deleted list for 30 days.
- The user can restore an entry from the deleted list.
- Entries in the deleted list do not appear when browsing, searching or filtering.

### APP-019: Delete a kept entry

Users can delete an entry that is older than 6 months and kept by a star or list. The entry moves to the deleted list and keeps its stars and lists.

**Acceptance criteria**

- The delete action shows only on kept entries older than 6 months.
- Entries inside the 6-month window have no delete action.
- Restoring the entry brings back the stars and lists it had when it was deleted.

### APP-020: Restoring an entry with no star or list

Before an entry that is older than 6 months and has no star or list is restored, the user chooses its stars and lists, with Starred chosen by default.

**Acceptance criteria**

- The user chooses the entry’s stars and lists before it is restored.
- Starred is chosen by default.
- The entry is restored with the stars and lists the user chose.

### APP-021: Delete a list

Users can delete a list they created. Before deleting, the app warns how many entries will be deleted and how many more will lose this list.

**Acceptance criteria**

- Entries to be deleted are those older than 6 months that are not starred and are in no other list, including Available offline.
- The warning shows that number, and the number of other entries that will only lose this list.
- Confirming deletes the list and moves the entries to be deleted to the deleted list; cancelling changes nothing.

### APP-022: How lists look

Each list the user creates has a name, a colour, and either an emoji or an icon from a built-in set. The user can rename a list, change its colour, emoji or icon, and reorder lists at any time. Starred and Available offline are fixed: they cannot be renamed, changed or deleted.

**Acceptance criteria**

- Creating a list asks for a name, a colour, and an emoji or an icon.
- The user can change any of these on a list they created, and reorder their lists.
- Starred and Available offline offer no rename, edit or delete action.

## Notifications

### APP-023: New data available

When new data is available, the app notifies the user. The user opens the app to pull it.

**Acceptance criteria**

- When new entries become available, the user receives one notification saying new data can be pulled.
- Opening the app pulls the new data.

## Sharing

### APP-024: Share an entry

Users can share any entry as its web address ([WEB-005](website.md#web-005-a-web-address-for-every-entry)).

**Acceptance criteria**

- The user can share any entry, and what is shared is the entry’s web address.

### APP-025: Share a search

Users can share a search, with its filters, match all or match any choice, and sort order, as its web address ([WEB-006](website.md#web-006-a-web-address-for-every-search)).

**Acceptance criteria**

- The user can share the current search term, filters, match all or match any choice, and sort order, and what is shared is the search’s web address.
- Starred, Available offline and the user’s own lists are left out of what is shared.

### APP-026: Deep links to entries

Opening an entry’s web address on a device with the app installed opens that entry in the app.

**Acceptance criteria**

- With the app installed, opening an entry’s web address shows that entry in the app.
- Without the app installed, the address opens the entry on the website.

### APP-027: Deep links to entries no longer in the catalogue

If a deep link points to an entry that is no longer in the catalogue, the app opens it when the user has kept it on the device. Otherwise the app shows that the entry is no longer in the catalogue, with its original link ([RET-004](retention.md#ret-004-records-of-removed-entries)).

**Acceptance criteria**

- A deep link to an entry the user has kept opens that entry in the app.
- A deep link to an entry the user has not kept shows its title, a message that it is no longer in the catalogue, and its original link.

### APP-028: Deep links to searches

Opening a search’s web address on a device with the app installed opens that search in the app.

**Acceptance criteria**

- With the app installed, opening a search’s web address applies the same search term, filters, match all or match any choice, and sort order in the app.
- Without the app installed, the address opens the search on the website.

## Usage data

### APP-029: Tag outgoing links

When a user opens a resource’s link from the app, the link carries a tracking parameter that names the product as the source.

**Acceptance criteria**

- Every resource link opened from the app includes the product’s tracking parameter.

### APP-030: Privacy policy

The app has a privacy policy.

**Acceptance criteria**

- The app links to its privacy policy.

### APP-031: Fault data

The app collects data about crashes, errors and failed pulls, so that problems with the product can be found and fixed. The privacy policy explains this.

**Acceptance criteria**

- Crashes, errors and failed pulls in the app are recorded.
- The privacy policy ([APP-030](#app-030-privacy-policy)) describes the fault data collected.

### APP-032: Usage statistics

The app records which entries are opened, which searches and filters are used, when entries and searches are shared, and when shared addresses are opened in the app. This is on by default, cannot identify individual users, and the user can turn it off or back on at any time.

**Acceptance criteria**

- With usage statistics on, opening an entry, running a search, applying a filter, sharing, and opening a shared address in the app are each recorded.
- Usage statistics are on when the app is first installed.
- No usage statistic identifies an individual user.
- The user can turn usage statistics off or back on at any time.
- With usage statistics off, none are recorded.
