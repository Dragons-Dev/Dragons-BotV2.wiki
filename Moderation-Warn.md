# Moderation - Warn Cog Reference

This cog provides the `/mod warn` slash command to warn a member. It integrates confirmation prompts, role hierarchy checks, database infraction logging, DM alerts, and log relays.

* **Extension Source**: [extensions/moderation/warn.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/moderation/warn.py)
* **Cog Class**: `Warn`

---

## Technical Flow & Execution Checks

```mermaid
graph TD
    A[Moderator triggers /mod warn] --> B{Is target in guild?}
    B -- Yes --> C{Is target top_role >= bot top_role?}
    C -- Yes --> D[Error: Role too high - Cancel]
    C -- No --> E[Send Ephemeral ButtonConfirm view]
    B -- No (AttributeError) --> E
    
    E --> F{Moderator Confirms?}
    F -- Cancel / Timeout --> G[Stop]
    F -- Confirm --> H[Create Warn Infraction in Database]
    H --> I[Attempt DM to member with details]
    I --> J{Is ModLogChannel configured?}
    J -- Yes --> K[Send Yellow Log Embed to channel]
    J -- No --> L[Continue]
    K --> M[Send Success Embed to moderator]
    L --> M
```

---

## Command Specifications

### `/mod warn`
* **Permissions**: Restricted to staff (`@is_team()`).
* **Parameters**:
  * `member` (discord.Member / discord.User / Required): The target user to warn.
  * `reason` (str / Required): The reason for the warning.

### Behavior & Logic Details
1. **Role Hierarchy Safeguard**: Checks if the target member is in the guild and if their highest role is equal to or higher than the bot's highest role. If so, it blocks the command.
2. **Interactive Confirmation**: Prompts the moderator with an ephemeral message `Do you really want to warn {member.mention}` containing a `ButtonConfirm` component.
3. **Database Logging**: Logs a case of type `InfractionsEnum.Warn` using `create_infraction`.
4. **Member Notification**: Sends a yellow copy of the warn embed to the member via DM with a custom `ButtonInfo` notification. Fails silently if DMs are disabled.
5. **Mod Logging**: Delivers a copy of the warn embed to the server's configured `SettingsEnum.ModLogChannel`.

---

## Error Handling

The command uses a specialized error handler `@warn.error`:
* **Fallback for Raw User IDs**: If `ApplicationCommandInvokeError` occurs (which happens if a moderator attempts to input a raw user ID rather than selecting a member object), the bot extracts the arguments from `ctx.selected_options`, fetches the user object using `get_or_fetch_user`, and invokes the warn method recursively.
* **Disabled States**: Gracefully handles `CommandDisabledError` by informing the user that the warn utility is disabled in the guild.
