# Internal - Enabled Commands Cog Reference

This cog provides a toggle switch mechanism that enables server staff to selectively turn specific bot slash commands on or off for their guild. It hooks directly into the bot's execution pipeline using a global pre-command check.

* **Extension Source**: [extensions/internal/enabled_commands.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/internal/enabled_commands.py)
* **Cog Class**: `EnabledCommands`
* **Custom Exception**: `CommandDisabledError` (defined in [utils/classes.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/classes.py#L6))

---

## Technical Flow & Execution Check

The cog registers `command_enabled_check` using `self.client.add_check()`. This check is run before every slash command execution:

```mermaid
graph TD
    A[User triggers Command] --> B{Is Guild execution?}
    B -- No (DM) --> C[Allow execution]
    B -- Yes --> D[Query is_command_enabled in DB]
    D --> E{Is Command enabled?}
    E -- Yes --> F[Allow execution]
    E -- No --> G[Raise CommandDisabledError]
    G --> H[Internal Error Handler responds to user]
```

---

## Commands & UI Helpers

### Emojified Autocomplete: `autocomplete_commands`
* Lists all executable bot application commands (ignoring SlashCommandGroups and the `/toggle-command` command itself).
* Checks the database for the status of each command in the current guild.
* Prepends state emojis:
  * `🟢` indicates the command is currently **enabled**.
  * `🔴` indicates the command is currently **disabled**.

### `/toggle-command`
* **Permissions**: Restricted to staff (`@is_team()`).
* **Parameters**:
  * `command` (Autocomplete): Select the target slash command from the emojified list.
* **Behavior**:
  1. Extracts the raw command string by stripping the emoji prefix using the `strip_emoji` helper.
  2. Toggles the database configuration for the target command.
  3. Responds with the updated status ephemerally.
