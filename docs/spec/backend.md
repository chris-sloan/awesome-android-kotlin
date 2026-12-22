# Backend

## Notifications

### BE-001: Notify only when there is new data

The backend sends the new-data notification ([APP-023](apps.md#app-023-new-data-available)) only after a run that added new entries.

**Acceptance criteria**

- A run that adds new entries leads to a notification.
- A run that adds no new entries sends no notification.

## Corrections

### BE-002: Updating the catalogue

An authorised user can update the catalogue at any time, including changing or removing any entry.

**Acceptance criteria**

- An authorised user can change any entry in the catalogue.
- An authorised user can remove any entry from the catalogue.
