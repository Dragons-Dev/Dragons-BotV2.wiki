# Fun - Event Reminder Cog Reference

This cog manages community event registrations, RSVP invitations, and automated reminder alerts. Users can schedule events, invite guests, RSVP with customized alerts, and receive DM updates.

* **Extension Source**: [extensions/fun/event_reminder.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/fun/event_reminder.py)
* **Cog Class**: `EventReminder`
* **Subcommands Parent**: `/event` (registered via `pycord.multicog`)
* **Database Tables**: `Events`, `Confirmation` (details in [Database Schema](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2.wiki.git/Database-Schema.md))

---

## Invite Modes & Workflow

Events are categorized by an `InviteMode` enum:
1. **`OPEN`**: Any user can request an invite and receive access immediately.
2. **`INVITE_ONLY`**: External users can request to join, which sends a DM approval form to the host.
3. **`CLOSED`**: Closed to new guests; only the host can invite others.

---

## Modals & UI Components

### 1. `ParticipationView` (View)
Sent in user DMs with invitation cards. Displays:
* **Accept** (Green Button): Triggers `InviteReminderSelectModal`.
* **Reject** (Red Button): Updates database status to `False` and deletes scheduled reminders.

### 2. `InviteReminderSelectModal` (DesignerModal)
Fired when a user accepts an invitation. Displays a dropdown populated with reminder options:
* `1 Min` (60s)
* `10 Min` (600s)
* `1 Std` (3600s)
* `1 Tag` (86400s)

*Note: The modal filters out times that are no longer in the future relative to the current local time.*

### 3. `InviteRequestView` (View)
Sent to the event host when a member requests access to an `INVITE_ONLY` event. Allows the host to approve (sending the guest an invitation embed) or deny the request.

---

## Subcommands

> [!NOTE]
> All subcommands listed below belong to the `/event` slash command group.

### `/event create`
Spawns the `EventCreateModal` layout to initialize a new event:
* **Inputs**: Event Name, Date (`TT.MM.JJJJ`), Time (`HH:MM`), Guests (Multi-select user search, max 25), and Invite Mode.
* **Flow**: Computes timestamps in `config.SERVER_TZ`, saves the event, creates pending confirmation entries, and sends DMs to all guests.

### `/event invite`
Spawns the `EventInviteModal` to add extra members.
* **Scope**: Host-only restriction.
* **Flow**: Select a future event owned by the host and select up to 25 users.

### `/event request_invite`
Allows non-guests to join or request to join a future event.
* **Flow**: Opens `EventRequestInviteModal` displaying active public events. Requests are automatically approved or routed to the host based on the invite mode.

### `/event edit`
Spawns `EventEditModal` to update event details (Name, Date, Time, Mode).
* **Flow**: Modifies the event database row. If the date or time is shifted, resets all existing RSVP confirmations and sends new invitation cards to invitees.

### `/event delete`
Spawns `EventDeleteModal`.
* **Verification**: Requires typing `"DELETE"` and an optional cancellation reason.
* **Flow**: Drops rows from `Events` and `Confirmation`, and sends cancellation notices with the reason to all invitees.

---

## Background Loop: `reminder_loop`
Runs every 30 seconds to manage countdowns:
* Computes remaining seconds (`delta`) for each future event.
* Fetches guest reminders from the `Confirmation` database table.
* **Alert Trigger**: If `delta <= reminder_offset`, removes that offset from the guest's pending queue, saves the change, and sends a DM reminder (e.g. `"Starts in 10 minutes"`).
* **Expiry**: If the offset is `0` (starts now), sends the final DM alert and deletes the event from the database.
