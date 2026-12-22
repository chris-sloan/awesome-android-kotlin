# Backend

## Notifications

### BE-001: Notify only when there is new data

The new-data notification ([APP-023](apps.md#app-023-new-data-available)) is sent at a set notification time, not when entries arrive. At that time, the backend sends one notification if any new entries were added to the catalogue since the last notification, from any source.

**Acceptance criteria**

- If new entries were added since the last notification, one notification is sent at the next notification time, however many sources or retries added them.
- If no new entries were added since the last notification, no notification is sent.

## Corrections

### BE-002: Updating the catalogue

An authorised user can update the catalogue at any time, including changing or removing any entry.

**Acceptance criteria**

- An authorised user can change any entry in the catalogue.
- An authorised user can remove any entry from the catalogue.
