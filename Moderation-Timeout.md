# Moderation - Timeout Cog Reference

This cog provides the `/mod timeout` slash command to timeout (time-mute) a member. It features a duration choices parser, database infraction logging, DM alerts, and log relays.

* **Extension Source**: [extensions/moderation/timeout.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/moderation/timeout.py)
* **Cog Class**: `Timeout`

---

## Technical Flow & Execution Checks

```mermaid
graph TD
    A[Moderator triggers /mod timeout] --> B{Is target a bot?}
    B -- Yes --> C[Error: Cannot timeout bot - Cancel]
    B -- No --> D{Is target top_role >= bot top_role?}
    D -- Yes --> E[Error: Role too high - Cancel]
    D -- No --> F[Parse duration option string]
    
    F --> G[Execute timeout_for on Discord server]
    G --> H[Create Timeout Infraction in Database]
    H --> I[Retrieve Case ID from DB]
    I --> J[Send Ephemeral Success Embed to Moderator]
    J --> K[Attempt DM to member with details]
    K --> L{Is ModLogChannel configured?}
    L -- Yes --> M[Send Yellow Log Embed to channel]
    L -- No --> N[Stop]
    M --> N
```

---

## Command Specifications

### `/mod timeout`
* **Permissions**: Restricted to staff (`@is_team()`).
* **Parameters**:
  * `member` (discord.Member / Required): The target member to timeout.
  * `timeout_time` (str / Required): Choice options: `10s`, `30s`, `1m`, `5m`, `10m`, `30m`, `1h`, `2h`, `12h`, `1d`, `1w`, `2w`, `4w`.
  * `reason` (str / Required): The reason for the timeout.

### Duration Parsing
The command parses the `timeout_time` suffix to calculate a `timedelta` object:
* `s`: Seconds
* `m`: Minutes
* `h`: Hours
* `d`: Days
* `w`: Weeks (Special case: `4w` is clamped to `27 days, 23 hours, 59 minutes` to prevent exceeding Discord's strict 28-day timeout limitation).

### Behavior & Logic Details
1. **Safeguards**: Blocked if target is a bot or holds a role equal to or higher than the bot's highest role.
2. **Execution**: Issues `timeout_for` command to Discord.
3. **Database Logging**: Inserts an infraction of type `InfractionsEnum.Timeout` in the database.
4. **Case ID Retrieval**: Queries the user's warning/infraction history to fetch the newly created case ID.
5. **Member Notification**: Sends a yellow copy of the timeout embed to the member via DM with a custom `ButtonInfo` notification. Fails silently if the user's DMs are closed.
6. **Mod Logging**: Forwards a copy of the timeout embed to the server's configured `SettingsEnum.ModLogChannel`.
