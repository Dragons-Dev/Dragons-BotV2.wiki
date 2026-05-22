# Moderation - Purge Messages Cog Reference

This cog provides the `/purge` slash command, enabling moderators to clear messages from text channels. It supports filtering deletes by a specific user or role, and handles both guild channels and direct messages (DMs).

* **Extension Source**: [extensions/moderation/purge_messages.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/moderation/purge_messages.py)
* **Cog Class**: `MessagePurge`

---

## Technical Flow & Execution Checks

```mermaid
graph TD
    A[Moderator triggers /purge] --> B{Is amount > 100?}
    B -- Yes --> C[Error: Limit exceeded - Cancel]
    B -- No --> D[Defer response ephemerally]
    
    D --> E{Is DM Channel?}
    E -- Yes --> F[Get history and delete bot's own messages]
    E -- No --> G{Check filter parameter 'which'}
    
    G -->|None| H[Purge all messages up to amount]
    G -->|discord.Role| I[Purge messages sent by members with that Role]
    G -->|discord.User| J[Purge messages sent by that User]
    
    F --> K[Send ephemeral follow-up with delete count]
    H --> K
    I --> K
    J --> K
```

---

## Command Specifications

### `/purge`
* **Permissions**: Restricted to staff (`@is_team()`).
* **Parameters**:
  * `amount` (int / Default: `100`, Min: `1`, Max: `100`): The number of messages to evaluate and delete.
  * `which` (discord.User / discord.Role / Optional): Filters the deletion target to a specific mentionable user or role.

### Channel Scoping & Filter Details

#### Guild Channel Execution
If run inside a server channel, the bot applies one of the following filters based on the `which` parameter:
* **No Filter**: Deletes any message up to the specified `amount`.
* **Role Filter**: Uses a lambda check `lambda message: which.id in [r.id for r in message.author.roles]` to purge only messages from authors holding the specified role.
* **User Filter**: Uses a lambda check `lambda message: message.author.id == which.id` to purge only messages from the target user.

#### DM Channel Execution
If run in DMs with the bot, the bot cannot run full bulk-deletions on user messages due to API restrictions. Instead, it retrieves up to `amount` messages from the DM history and deletes its own sent messages (`message.author == client.user`).
