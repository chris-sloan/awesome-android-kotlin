# Offline and sync

### SYN-001: Offline first

Each app keeps a full copy of the catalogue on the device. Browsing, search, filters, sorting, stars and lists all work without a network connection.

**Acceptance criteria**

- With no network connection, the user can browse, search, filter and sort the catalogue as last pulled.
- With no network connection, the user can star entries and change lists.

### SYN-002: Available offline

The Android and iOS apps have a built-in list, Available offline. When an entry is added to it, the app saves a copy of the entry’s page on the device. Opening that entry’s link with no network connection shows the saved copy. Available offline is a list like Starred: it keeps entries ([RET-001](retention.md#ret-001-starred-and-listed-entries-are-kept)), is a filter ([APP-013](apps.md#app-013-stars-and-lists-as-filters)), and cannot be renamed or deleted ([APP-022](apps.md#app-022-how-lists-look)).

**Acceptance criteria**

- Adding an entry to Available offline saves a copy of its page on the device.
- With no network connection, opening the link of an entry in Available offline shows the saved copy.
- The desktop app has no Available offline list.

### SYN-003: Opening a link offline

If the user opens the link of an entry that is not in Available offline while there is no network connection, the app tells them the page needs a connection. On Android and iOS it also offers to add the entry to Available offline.

**Acceptance criteria**

- With no network connection, opening the link of an entry not in Available offline shows that the page needs a connection.
- On Android and iOS, the user is offered the option to add the entry to Available offline.
- On desktop, no such option is offered.

### SYN-004: Saving for offline while offline

On Android and iOS, if the user tries to add an entry to Available offline with no network connection, the app tells them it cannot be saved yet and that they will be reminded. When a connection returns, the app reminds them with a local notification, and the entry is added only if they confirm.

**Acceptance criteria**

- Trying to add an entry to Available offline with no connection does not add it, and tells the user it cannot be saved yet.
- When a connection returns, the user receives a local notification reminding them of the entry they tried to save.
- The entry is added to Available offline, and its page saved, only after the user confirms.

### SYN-005: First open

The first time the app is opened, it downloads the whole current catalogue. The app ships with no catalogue data. If there is no network connection on first open, the app tells the user it needs one to get started.

**Acceptance criteria**

- On first open with a connection, the app downloads the whole catalogue before showing it.
- On first open with no connection, the app shows that a connection is needed to get started.

### SYN-006: Each pull matches the catalogue

Each pull makes the device's copy match the backend's catalogue. New entries are added, changed entries are updated, and entries removed from the catalogue are removed from the device unless the user has kept them ([RET-001](retention.md#ret-001-starred-and-listed-entries-are-kept)).

**Acceptance criteria**

- After a pull, every entry in the backend's catalogue is on the device, with the same fields.
- After a pull, an entry removed from the catalogue is gone from the device unless it is starred or in a list.

### SYN-007: Pulling by hand

As well as pulling when the app is opened ([APP-023](apps.md#app-023-new-data-available)), users can start a pull at any time.

**Acceptance criteria**

- With a connection, the user can start a pull while the app is open, and it behaves as in [SYN-006](#syn-006-each-pull-matches-the-catalogue).

### SYN-008: Complete downloads only

The device's copy of the catalogue is only updated once a download has completed. A download that fails or is interrupted leaves the device's copy unchanged.

**Acceptance criteria**

- A pull that is interrupted part way leaves the device's catalogue exactly as it was before the pull.
- The device's catalogue changes only after the whole download has arrived.

### SYN-009: Failed pulls

When a pull fails, the app tells the user, whether the pull started when the app opened or the user started it.

**Acceptance criteria**

- A failed pull started by the user shows that the pull failed.
- A failed pull started when the app opened shows that the pull failed.
