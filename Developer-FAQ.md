# Developer FAQ & Reference

This page compiles custom events, client configurations, tips, and common reference patterns for developers working on the **Dragons-BotV2** project.

---

## 🔔 Custom Event Dispatchers

The bot utilizes several custom event dispatches to coordinate startup and background queues. You can listen to these using standard Pycord listeners (e.g., `@commands.Cog.listener()`).

### `on_start_done`
* **Trigger Condition**: Dispatched once after the initial Discord client `on_ready` event.
* **Why it exists**: Pycord's built-in `wait_until_ready` dispatches too early, before the database setup process is fully completed. Background tasks and loaders that require SQL databases should listen to `on_start_done` instead of `on_ready`.

### `on_webhook_entry`
* **Trigger Condition**: Dispatched dynamically by event emitters (e.g., RSS Tagesschau news loops) to queue embeds.
* **Parameters**:
  * `entries`: `list[tuple[discord.Embed, WebhookType]]`
* **Behavior**: Intercepted by the `InternalHooks` webhook manager to batch send embeds and throttle rate limits.

---

## ⚡ Extended Bot Client Attributes

The bot's client inherits from a custom `Bot` class (defined in [utils/classes.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/classes.py)) and exposes several global attributes:

| Attribute | Type | Description |
| :--- | :--- | :--- |
| `client.version` | `str` | Current semantic version string of the bot. |
| `client.boot_time` | `datetime` | Bot process startup timestamp (used for uptime calculation). |
| `client.db` | `Database` | SQLAlchemy helper class for persistent SQL settings/infractions. |
| `client.sts` | `ShortTermStorage` | Direct wrapper for caching ephemeral items (e.g., RSS tagesschau entries). |
<!--
### 🔮 Future `client.cache` / State Properties
If adding custom caches or global variables in the future, you should attach them directly to the `client` class constructor:
```python
# Proposed client cache extension pattern
class Bot(commands.Bot):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # Add your custom cache dictionaries here
        self.cache = {
            "custom_guild_rules": {},
            "active_filters": {}
        }
```

---

## 💡 Tips & Tricks

### 1. Restricted Staff Commands
Always use the custom `@is_team()` decorator check for administrative and moderation commands. This automatically checks the database configuration `SettingsEnum.TeamRole` for permissions:
```python
from utils import is_team

@commands.slash_command(name="my_staff_command")
@is_team()
async def my_staff_command(self, ctx):
    await ctx.respond("Authorized!", ephemeral=True)
```

### 2. Maximum Timeout Duration
Discord restricts timeout durations to a maximum of 28 days. When designing custom timeouts, ensure you clamp durations appropriately (the bot clamps `4w` inputs to `timedelta(days=27, hours=23, minutes=59)`).

### 3. File Transfer Limits
When forwarding attachments (e.g., inside Modmail or feedback relays), verify that the attachment size is strictly **under 10MB** (`attachment.size < 10000000`) before invoking Discord's API.
-->
