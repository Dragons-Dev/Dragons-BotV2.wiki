# Command Groups Cog Reference

This cog registers the parent slash command groups used by the bot's subcommands.

* **Extension Source**: [extensions/commandgroups.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/commandgroups.py)
* **Cog Class**: `CommandGroups`

---

## Registered Slash Groups

All registered slash groups are configured to be executed **strictly within Discord server guilds** (`contexts={discord.InteractionContextType.guild}`). They will not appear or operate in direct messages (DMs).

| Group Name | Command Name | Target Subcommands |
| :--- | :--- | :--- |
| **Moderation** | `/mod <subcommand>` | Moderation tasks: ban, kick, timeout, warn, and purge. |
| **Join to Create** | `/join2create <subcommand>` | Temporary voice channel configurations: lock, unlock, limit, etc. |
| **Events** | `/event <subcommand>` | Community event planning, registrations, and reminders. |
| **User** | `/user <subcommand>` | User profile lookup, statistics, and individual settings. |
