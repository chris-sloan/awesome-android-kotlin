# Retention

In this spec, **removed** means an entry has left the catalogue, **deleted** means a user deleted it on their device, and **erased** means it is gone from the device for good.

## User-led retention

### RET-001: Starred and listed entries are kept

An entry that is starred, in Available offline, or in any user-created list stays on the device after it falls outside the 6-month window.

**Acceptance criteria**

- An entry older than 6 months that is starred or in a list is still on the device and still visible to the user.
- An entry older than 6 months with no star and no list is not kept.

### RET-002: Deleted entries are kept for 30 days

An entry the user deletes under [APP-017](apps.md#app-017-removing-the-last-star-or-list-from-an-old-entry), [APP-019](apps.md#app-019-delete-a-kept-entry) or [APP-021](apps.md#app-021-delete-a-list) is marked as deleted, not erased. It is erased from the device 30 days later unless the user restores it.

**Acceptance criteria**

- A deleted entry stays on the device, marked as deleted, for 30 days.
- After 30 days without being restored, the entry is erased from the device.

## Catalogue retention

### RET-003: The 6-month window

Every Monday, before that week’s new issues are taken in ([ING-002](ingestion.md#ing-002-weekly-check)), entries whose last featured date is more than 6 months old are removed from the catalogue.

**Acceptance criteria**

- After Monday’s run, no entry in the catalogue has a last featured date more than 6 months old.
- Old entries are removed before that Monday’s new issues are taken in.

### RET-004: Records of removed entries

When an entry is removed from the catalogue, the backend keeps a record of its title and original link, and never erases it.

**Acceptance criteria**

- After an entry leaves the catalogue, its title and original link can still be looked up by its web address, however long ago it left.

### RET-005: Returning entries

If a link that was removed from the catalogue is featured again, it returns as the same entry, with the same web address ([RET-004](#ret-004-records-of-removed-entries)). On a device where the user kept it, it is the same entry as the kept copy.

**Acceptance criteria**

- A returning entry has the same web address it had before it was removed.
- On a device where the user kept the entry, it appears once, not twice.
