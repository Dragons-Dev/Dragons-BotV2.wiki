# Automation - Join2Create Cog Reference

This cog manages temporary voice channels that are automatically spawned when members join a designated hub channel, and deleted when they are empty. It includes a persistent chat control panel called the **VoiceBoard** that lets channel owners manage permissions, capacity, and settings.

* **Extension Source**: [extensions/automation/join2create.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/automation/join2create.py)
* **Cog Class**: `Join2Create`
* **JSON Dependency**: `./assets/suffix.json`
* **UI Classes**: `VoiceBoard`, `InputModal`

---

## Suffix & Status Customization

Upon initialization, the cog reads `./assets/suffix.json`. This configuration determines:
1. **Suffix Name Options**: Used to generate random voice channel titles (e.g. `User's Lounge`).
2. **Grammar Flag (`s_flag`)**: Determines whether an `'s` suffix is grammatically appended to the creator's username.
3. **Status Text**: A list of random voice state status quotes assigned to the channel on creation.

---

## Automatic Channel Lifetime Cycle

### 1. Channel Spawning (`on_voice_state_update`)
Triggered when a member enters the target hub channel:
* Fetches the guild's [SettingsEnum.Join2CreateChannel](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/enums.py#L18).
* Configures permissions (`discord.PermissionOverwrite`):
  * **Verified Role** / **Default Role**: Grants connect, speak, stream, speak-activation, and message history permissions.
  * **Creator (Channel Owner)**: Grants move members, view channel, connect, send messages, and external applications permissions.
  * **Bot (Client)**: Full permissions (move members, manage channels, view channel).
  * **Server Boosters**: Permits move members.
* Generates a random name and custom channel voice status from `./assets/suffix.json`.
* Spawns the channel, adds it to the database table [join2create](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/orm_database/models.py#L43), moves the creator into it, and sends the **VoiceBoard** UI panel.

### 2. Channel Deletion
When a voice channel listed in the database is left empty (contains zero non-bot members):
* The channel is deleted from Discord.
* The matching row is removed from the database `join2create` table.

---

## UI Components & Controls

### VoiceBoard (Persistent View)
A dashboard interface posted in the temporary voice channel's text chat. Registered in `on_ready` as a persistent view.

| Button | Emoji | Action |
| :--- | :--- | :--- |
| **Set User Limit** | `🔢` | Opens limit input modal. |
| **Claim Ownership** | `👑` | Transfers ownership to the clicker if the original owner is no longer in the channel. |
| **Reset Permission** | `🔄` | Resets custom role/user permissions to default. |
| **Unban Roles** | `🎫` | Opens modal with list of banned server roles. |
| **Ban Roles** | `🚫` | Opens role selector to ban. |
| **Unban a user** | `💌` | Opens modal with list of banned users. |
| **Ban a user** | `🔨` | Opens user selector to ban and kick them from the channel. |
| **Change Bitrate** | `👾` | Opens bitrate select modal (8 kbps to server maximum). |

### InputModal (ui.Modal)
Processes configuration submissions. It enforces a security check to ensure only the recorded channel owner is making alterations.

* **Paging Logic**: In `Unban roles` and `Unban a user`, the modal fetches overwrites, filters for restrictions (`view_channel = False`), sorts options alphabetically, and sections them into `discord.ui.Select` dropdowns (max 25 selections per dropdown, up to 100 choices).
* **Ban Enforcement**: Banning a user sets their view/connect permissions to `False` and immediately attempts to disconnect/move them out of the channel if they are currently inside it.
* **Bitrate Selection**: Offers preset audio options: `8 kbps`, `16 kbps`, `32 kbps`, `64 kbps (Default)`, `96 kbps`, and premium slots (`128 kbps`, `256 kbps`, `384 kbps`) if unlocked by the server's boosting level.
