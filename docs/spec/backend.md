# Backend

## Notifications

### BE-001: Notify only when there is new data

The backend sends the new-data notification ([APP-023](apps.md#app-023-new-data-available)) only after a run that added new entries.

**Acceptance criteria**

- A run that adds new entries leads to a notification.
- A run that adds no new entries sends no notification.
