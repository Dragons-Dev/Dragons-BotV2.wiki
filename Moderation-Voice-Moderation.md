# Moderation - Voice Moderation Cog Reference

This cog provides an interactive dashboard interface to moderate users within voice channels. Users can claim a voice channel and manage voice states (mute/deafen) of other members inside that channel using an ephemeral paginated menu.

* **Extension Source**: [extensions/moderation/in_voice_moderation.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/moderation/in_voice_moderation.py)
* **Cog Class**: `InVoiceModeration`

---

## State Management

The cog holds active claims and menus in memory:
* **Active Claims (`self.claimed`)**: A dictionary mapping Voice Channel IDs to the `discord.User`/`discord.Member` who currently holds the moderation claim.
  ```python
  self.claimed: dict[int, discord.Member]
  ```
* **Active Menu Messages (`self.requested_message`)**: A dictionary mapping Voice Channel IDs to their active ephemeral moderation interaction response objects to allow cleanup of outdated messages.
  ```python
  self.requested_message: dict[int, discord.Interaction]
  ```

---

## Voice Moderation View & UI Components

### Custom Buttons
* **`Mute`**: Toggles a member's guild mute status.
  * **Muted**: Displays `🙊` (Red button).
  * **Unmuted**: Displays `🐵` (Green button).
* **`Deaf`**: Toggles a member's guild deafen status.
  * **Deafened**: Displays `🙉` (Red button).
  * **Undeafened**: Displays `🐵` (Green button).

### Pagination Builder: `_build_mute_view`
* Generates a `ContainerPaginator` listing all current members in the voice channel.
* Displays **5 users per page**.
* For each user, creates a `discord.ui.ActionRow` containing:
  1. A gray disabled button showing the user's display name.
  2. The custom `Mute` toggle button.
  3. The custom `Deaf` toggle button.

---

## Commands

All slash commands are registered under the `/voicemod` command group (with `independent=True` registration).

### `/voicemod claim`
* **Description**: Claims the current voice channel for moderation.
* **Checks**:
  * Must be run inside a voice channel.
  * Channel must not already be claimed.
  * Executing user must be physically present inside the voice channel.

### `/voicemod unclaim`
* **Description**: Relinquishes moderation rights for the current voice channel.
* **Checks**:
  * Must be run inside a voice channel.
  * Executing user must be either the current claim owner, the creator/owner of the temporary channel (resolved from the database via `get_temp_voice`), or a guild administrator.
* **Behavior**:
  1. Deletes the claim record.
  2. Deletes the existing moderation menu message.
  3. Resets (unmutes & undeafens) all non-bot members remaining in the voice channel.

### `/voicemod moderate`
* **Description**: Launches the ephemeral interactive voice moderation dashboard.
* **Checks**:
  * Must be run inside a voice channel.
  * Channel must be claimed.
  * Executing user must be the claim owner or a guild administrator.
* **Behavior**: Cleans up any previously rendered moderation dashboards, generates a fresh paginated dashboard of channel members, and sends it ephemerally to the moderator.

---

## Voice State Event Listener

### `on_voice_state_update`
This listener monitors user movements to ensure clean moderation boundaries:

```mermaid
graph TD
    A[Voice State Update] --> B{Did member switch channels?}
    B -- No --> C[Ignore]
    B -- Yes --> D{Did member join a channel?}
    
    D -- Yes --> E[Remove any server-applied mute & deafen from member]
    
    D --> F{Did member leave a claimed channel?}
    F -- Yes --> G{Was member the claim owner?}
    G -- Yes --> H[Delete claim record]
    H --> I[Delete active moderation menu message]
    I --> J[Unmute & undeafen all remaining channel members]
    G -- No --> K[Do nothing]
    F -- No --> K
```
