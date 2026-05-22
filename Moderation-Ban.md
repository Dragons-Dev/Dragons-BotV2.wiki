# Moderation - Ban Cog Reference

This cog provides the `/mod ban` slash command, enabling moderators to ban members from the guild. It handles confirmation prompts, role hierarchy checks, database infraction logging, DM notifications, and webhook log relays.

* **Extension Source**: [extensions/moderation/ban.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/moderation/ban.py)
* **Cog Class**: `Ban`

---

## Technical Flow & Execution Checks

```mermaid
graph TD
    A[Moderator triggers /mod ban] --> B{Is target in guild?}
    B -- Yes --> C{Is target top_role >= bot top_role?}
    C -- Yes --> D[Error: Role too high - Cancel]
    C -- No --> E[Send Ephemeral ButtonConfirm view]
    B -- No (AttributeError) --> E
    
    E --> F{Moderator Confirms?}
    F -- Cancel / Timeout --> G[Stop]
    F -- Confirm --> H[Create Ban Infraction in Database]
    H --> I[Attempt DM to member with details]
    I --> J[Execute Ban on Discord server]
    J --> K{Is ModLogChannel configured?}
    K -- Yes --> L[Send Red Log Embed to channel]
    K -- No --> M[Continue]
    L --> N[Send Success Embed to moderator]
    M --> N
```

---

## Command Specifications

### `/mod ban`
* **Permissions**: Restricted to staff (`@is_team()`).
* **Parameters**:
  * `member` (discord.Member / Required): The target member to ban.
  * `reason` (str / Required): The reason for the ban.

### Behavior & Logic details
1. **Role Hierarchy Safeguard**: Checks if the target member is in the guild and if their highest role is equal to or higher than the bot's highest role. If so, it blocks the command.
2. **Interactive Confirmation**: Prompts the moderator with an ephemeral message `Do you really want to ban {member.mention}` containing a `ButtonConfirm` component.
3. **Database Logging**: Logs a case of type `InfractionsEnum.Ban` using `create_infraction`.
4. **Member Notification**: Sends a red copy of the ban embed to the member via DM with a custom `ButtonInfo` notification. Fails silently if the user's DMs are disabled.
5. **Mod Logging**: Delivers a copy of the ban embed to the server's configured `SettingsEnum.ModLogChannel`.

---

## Error Handling

The command uses a specialized error handler `@ban.error`:
* **Fallback for Raw User IDs**: If `ApplicationCommandInvokeError` occurs (which happens if a moderator attempts to input a raw user ID rather than selecting a member object), the bot extracts the arguments from `ctx.selected_options`, fetches the user object using `get_or_fetch_user`, and invokes the ban method recursively.
* **Disabled States**: Gracefully handles `CommandDisabledError` by informing the user that the ban utility is turned off in the guild.
