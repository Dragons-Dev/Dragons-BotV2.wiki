# Internal - Error Handler Cog Reference

This cog intercepts all errors thrown during slash command execution and provides clear, stylized feedback to the user. It functions as the bot's global central error boundary.

* **Extension Source**: [extensions/internal/error_handler.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/internal/error_handler.py)
* **Cog Class**: `ErrorHandler`

---

## Technical Flow & Exception Interception

The cog uses Pycord's `on_application_command_error` listener to catch errors.

```mermaid
graph TD
    A[Command Throws Exception] --> B{Command has local handler?}
    B -- Yes --> C[Ignore & let local handler manage it]
    B -- No --> D[Log warning with name & exception]
    D --> E{Match Exception Type}
    
    E -->|discord.CheckFailure| F[Send 'Check failure' Embed]
    E -->|CommandDisabledError| G[Send 'Command disabled' Embed]
    E -->|InsufficientPermission| H[Send 'Insufficient Permission' Embed]
    E -->|commands.NotOwner| I[Send 'You are not the owner' Embed]
    E -->|Other Exception| J[Reraise exception]
```

---

## Error Embed Format

All intercepted exceptions send an ephemeral message to the user containing a styled red embed produced by the helper function `error_embed`:

* **Color**: `discord.Color.brand_red()`
* **Footer**: `If you think this behavior is wrong please contact dtheicydragon on discord!`

### Handled Exceptions

| Exception Type | Embed Title | Description |
| :--- | :--- | :--- |
| `discord.CheckFailure` | `Check failure` | A validation check failed. Most likely you do not have the correct permission to execute `/{command_name}`. |
| `CommandDisabledError` | `Command disabled` | The command `/{command_name}` is disabled in this guild. |
| `InsufficientPermission` | `Insufficient Permission` | Displays the exception string detail. |
| `commands.NotOwner` | `You are not the owner` | Displays the exception string detail. |
