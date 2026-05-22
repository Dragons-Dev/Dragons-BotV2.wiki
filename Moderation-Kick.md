# Moderation - Kick Cog Reference

This cog provides the `/mod kick` slash command to kick a member from the guild. It integrates confirmation prompts, role hierarchy checks, database infraction logging, member DM alerts, and log relays.

* **Extension Source**: [extensions/moderation/kick.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/moderation/kick.py)
* **Cog Class**: `Kick`

---

## Technical Flow & Execution Checks

```mermaid
graph TD
    A[Moderator triggers /mod kick] --> B{Is target top_role >= bot top_role?}
    B -- Yes --> C[Error: Role too high - Cancel]
    B -- No --> D[Send Ephemeral ButtonConfirm view]
    
    D --> E{Moderator Confirms?}
    E -- Cancel / Timeout --> F[Stop]
    E -- Confirm --> G[Create Kick Infraction in Database]
    G --> H[Attempt DM to member with details]
    H --> I[Execute Kick on Discord server]
    I --> J{Is ModLogChannel configured?}
    J -- Yes --> K[Send Red Log Embed to channel]
    J -- No --> L[Continue]
    K --> M[Send Success Embed to moderator]
    L --> M
```

---

## Command Specifications

### `/mod kick`
* **Permissions**: Restricted to staff (`@is_team()`).
* **Parameters**:
  * `member` (discord.Member / Required): The target member to kick.
  * `reason` (str / Required): The reason for the kick.

### Behavior & Logic Details
1. **Role Hierarchy Safeguard**: Verifies that the bot's top role is strictly higher than the target member's top role before proceeding.
2. **Interactive Confirmation**: Sends an ephemeral message prompting the moderator for confirmation (`Do you really want to kick {member.mention}`) using the `ButtonConfirm` component.
3. **Database Logging**: Logs a case of type `InfractionsEnum.Kick` in the database.
4. **Member Notification**: Sends a red copy of the kick embed to the member via DM with a custom `ButtonInfo` notification. Fails silently if the user's DMs are closed.
5. **Mod Logging**: Forwards a copy of the kick embed to the server's configured `SettingsEnum.ModLogChannel`.

---

## Error Handling

The command uses a specialized error handler `@kick.error`:
* **Non-Member Error**: Catches `ApplicationCommandInvokeError` to send a clean ephemeral error message indicating `"This user is no member of this guild."`.
* **Disabled States**: Gracefully handles `CommandDisabledError` by informing the user that the kick utility is disabled in the guild.
