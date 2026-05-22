# Moderation - Modmail Cog Reference

This cog implements a Modmail ticketing system that bridges direct messages (DMs) between users and server moderation teams. Moderation staff communicate inside dedicated Discord thread channels, while users communicate by directly messaging the bot.

* **Extension Source**: [extensions/moderation/modmail.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/moderation/modmail.py)
* **Cog Class**: `ModMail`

> [!WARNING]
> **Scheduled Rewrite**
> The bot's console prints a setup warning indicating that this Modmail cog is scheduled to be rewritten in a future version. For details, refer to GitHub Issue #123.

---

## Technical Flow & Message Routing

```mermaid
graph TD
    subgraph DM to Bot (User -> Guild)
        A[User sends DM] --> B{Has active session in DB?}
        B -- No --> C[Reply: Run /modmail create]
        B -- Yes --> D[Check attachment size < 10MB]
        D -- No --> E[Send error message & halt]
        D -- Yes --> F[Get ModmailChannel from DB settings]
        F --> G{Is channel set up?}
        G -- No --> H[Send configuration error to user]
        G -- Yes --> I{Does active thread exist?}
        I -- Yes --> J[Post message embed & attachments inside thread]
        I -- No --> K[Create new Thread for User]
        K --> J
    end
    
    subgraph Thread Message (Guild -> User)
        L[Staff posts in Modmail Thread] --> M{Is Thread Name 'Thread for ...'?}
        M -- No --> N[Ignore]
        M -- Yes --> O{Is thread inside ModmailChannel?}
        O -- No --> N
        O -- Yes --> P{Is Thread Anonymous?}
        P -- Yes --> Q[Scrape thread history for UUID footer -> Resolve User ID]
        P -- No --> R[Scrape thread history for Member ID footer -> Resolve User ID]
        Q --> S[Send Staff Embed to User DM]
        R --> S
    end
```

---

## Session Initialization & Commands

The commands are registered under the `/modmail` slash command group and configured to work in guild channels, bot DMs, and private channels.

### `/modmail create`
* **Parameters**:
  * `anonymous` (bool / Default: `False`): If enabled, masks the user's username and avatar.
* **Behavior**:
  * **Already in Session**: If the user has an open ticket, the bot returns an `EndModmailView` button showing the active guild name, allowing them to stop the current ticket.
  * **Initiating from Guild**: Starts a session targeted at that specific guild and instructs the user to check their DMs.
  * **Initiating from DM**: Lists mutual guilds in a dropdown (`GuildSelectDropdown` inside a `GuildSelectView`) for the user to select.
  * **Session Registration**: Stores a record mapping the user to the target guild along with a randomly generated session UUID and the anonymity status.

### `/modmail end`
* **Behavior**:
  * Checks if the user is in an active session.
  * Sends an ephemeral `ButtonConfirm` prompt to verify closing.
  * On confirmation, deletes the DB session record.
  * Locates the active thread inside the guild's configured `ModmailChannel` and posts a closure alert (e.g. `"{Name} has closed the conversation!"`).
  * Locks the thread (`locked=True`) to prevent further staff responses.

---

## UI Components & Helper Functions

### Anonymity & Avatar Generation
When a user runs an anonymous modmail, the bot hides their username behind `Anon#{first_7_digits_of_UUID}`. It maps the UUID to a default Discord avatar color using `_first_int(uuid)`:
* It reads numbers from the UUID. If the first digit is `> 5`, it divides by 2 to yield a number between `0` and `5`.
* Resolves the avatar URL: `https://cdn.discordapp.com/embed/avatars/{number}.png`.

### Message Embed Formatter (`_to_embed`)
Converts raw DM messages into a stylized dark magenta embed:
* **Anonymous Mode**: Displays masked user info, avatar, and writes `UUID: {uuid}` in the footer.
* **Standard Mode**: Displays the user's name, display avatar, a discord.id pre-filled link, and writes `Member ID: {id}` in the footer.

### Database Settings Dependency
This module requires `SettingsEnum.ModmailChannel` to be configured for the guild. If the channel is deleted or misconfigured, it alerts the server owner via DM.
