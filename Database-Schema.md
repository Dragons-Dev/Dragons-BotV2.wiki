# Database Schema Reference

This page documents the data models and database structure utilized by Dragons-BotV2. The bot relies on two database layers:
1. **Persistent Relational DB**: Managed using SQLAlchemy ORM (SQLite).
2. **Short-Term Storage (STS)**: Managed using `aiosqlite` for feed caches and ephemeral data.

---

## 1. Short-Term Storage (STS)
Managed via [ShortTermStorage](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/database.py#L23). Ephemeral storage tracks news items and articles to prevent duplicate notifications.

### Table: `tagesschau`
Stores parsed Tagesschau RSS feed entry details. Cleared periodically by the STS cleanup loop.

| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | `TEXT` | Unique feed entry/article identifier. |
| `updated` | `DATETIME` | Timestamp of when the article was last updated. |
| `expires` | `DATETIME` | Expiration timestamp after which the entry can be deleted. |

---

## 2. Persistent Database (SQLAlchemy models)
Defined in [models.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/orm_database/models.py). The async helper operations are handled via the [ORMDataBase](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/orm_database/database.py#L33) class.

```mermaid
erDiagram
    Events ||--o{ Confirmation : "has invitations"
    
    Settings {
        string setting PK
        int value PK
        int guild PK
    }
    
    Infractions {
        int case_id PK
        int user_id
        string infraction
        string reason
        datetime date
        int guild
    }
    
    Join2Create {
        int channel PK
        int owner_id
        boolean locked
        boolean ghosted
    }
    
    Modmail {
        int user_id
        int guild_id
        string uuid PK
        boolean anon
    }
    
    UserStats {
        int id PK
        int user_id
        int guild_id
        string stat_type
        int value
        date day
    }
    
    BotStatus {
        int id PK
        string status
        int activity_type
        string activity_name
        boolean is_active
    }
    
    EnabledCommands {
        int guild_id PK
        string command_name PK
        boolean enabled
    }
    
    Events {
        string id PK
        int host
        string name
        datetime time
        string mode
    }
    
    Confirmation {
        string event_id PK, FK
        int user_id PK
        boolean confirmation
        string reminders
    }
```

### Table: `settings`
Guild-specific configuration settings (e.g. channel and role bindings).

* **Model Class**: `Settings`
* **Primary Keys**: Composite of `(setting, value, guild)`

| Column | SQLAlchemy Type | Description |
| :--- | :--- | :--- |
| `setting` | `String` | Setting key (must map to a value in `SettingsEnum` like `"Team Role"`, `"Mod Log Channel"`). |
| `value` | `Integer` | Resolved ID (e.g. Discord channel or role snowflake). |
| `guild` | `Integer` | Discord guild snowflake. |

---

### Table: `infractions`
Logged actions such as Warns, Kicks, Bans, and Timeouts.

* **Model Class**: `Infractions`
* **Primary Key**: `case_id` (Auto-incrementing)

| Column | SQLAlchemy Type | Description |
| :--- | :--- | :--- |
| `case_id` | `Integer` | Auto-incremented unique ID. |
| `user_id` | `Integer` | Discord user snowflake of the target member. |
| `infraction` | `String` | Type of infraction (`Timeout`, `Kick`, `Ban`, `Warn`). |
| `reason` | `String` | Reason text provided by the moderator. |
| `date` | `DateTime` | Timestamp of when the infraction occurred. |
| `guild` | `Integer` | Discord guild snowflake where the infraction occurred. |

---

### Table: `join2create`
Active voice channels created through the join-to-create voice hub.

* **Model Class**: `Join2Create`
* **Primary Key**: `channel`

| Column | SQLAlchemy Type | Description |
| :--- | :--- | :--- |
| `channel` | `Integer` | Discord voice channel snowflake. |
| `owner_id` | `Integer` | Discord user snowflake of the voice channel owner. |
| `locked` | `Boolean` | True if the channel is locked to prevent non-permitted members from joining. |
| `ghosted` | `Boolean` | True if the channel has been hidden from default view permissions. |

---

### Table: `modmail`
Active Modmail sessions mapping user DMs to specific server threads.

* **Model Class**: `Modmail`
* **Primary Key**: `uuid`

| Column | SQLAlchemy Type | Description |
| :--- | :--- | :--- |
| `user_id` | `Integer` | Discord user snowflake of the client contacting modmail. |
| `guild_id` | `Integer` | Target guild snowflake. |
| `uuid` | `String` | Unique transaction UUID for the modmail thread. |
| `anon` | `Boolean` | True if messages are forwarded anonymously. |

---

### Table: `userstats`
Tracks daily statistics for active members (e.g., messages sent, command usage, voice duration).

* **Model Class**: `UserStats`
* **Primary Key**: `id` (Auto-incrementing)
* **Constraints**: Unique composite of `(user_id, guild_id, stat_type, day)`

| Column | SQLAlchemy Type | Description |
| :--- | :--- | :--- |
| `id` | `Integer` | Auto-incremented identifier. |
| `user_id` | `BigInteger` | Discord user snowflake. |
| `guild_id` | `BigInteger` | Discord guild snowflake. |
| `stat_type` | `String` | Type of activity (`MessagesSent`, `CommandsUsed`, `VoiceTime`). |
| `value` | `Integer` | Aggregated count for the day. |
| `day` | `Date` | Date tracking interval (defaults to `date.today`). |

---

### Table: `botstatus`
Status templates rotating on the bot's rich presence configuration.

* **Model Class**: `BotStatus`
* **Primary Key**: `id` (Auto-incrementing)

| Column | SQLAlchemy Type | Description |
| :--- | :--- | :--- |
| `id` | `Integer` | Unique identifier. |
| `status` | `String` | Status string (e.g. `online`, `idle`, `dnd`). |
| `activity_type` | `Integer` | Activity type enum index (e.g. Playing, Listening, Watching). |
| `activity_name` | `String` | Text content of the custom status activity. |
| `is_active` | `Boolean` | Currently active template indicator. |

---

### Table: `enabledcommands`
Guild-specific feature overrides to selectively disable/enable commands.

* **Model Class**: `EnabledCommands`
* **Primary Keys**: Composite of `(guild_id, command_name)`

| Column | SQLAlchemy Type | Description |
| :--- | :--- | :--- |
| `guild_id` | `Integer` | Discord guild snowflake. |
| `command_name` | `String` | Name of the slash/application command. |
| `enabled` | `Boolean` | Enabled status flag. |

---

### Table: `Events`
Details for planned community event reminders.

* **Model Class**: `Events`
* **Primary Key**: `id`

| Column | SQLAlchemy Type | Description |
| :--- | :--- | :--- |
| `id` | `String` | Composite unique ID generated as `host_id + boot_timestamp`. |
| `host` | `Integer` | Discord user snowflake of the event creator. |
| `name` | `String` | Name of the planned event. |
| `time` | `DateTime` | Targeted time scheduled for the event (timezone aware). |
| `mode` | `String` | Privacy mode of the event (`open`, `closed`, `invite`). |

---

### Table: `Confirmation`
Tracks individual guest RSVPs and reminders for registered `Events`.

* **Model Class**: `ConfirmationDB`
* **Primary Keys**: Composite of `(event_id, user_id)`

| Column | SQLAlchemy Type | Description |
| :--- | :--- | :--- |
| `event_id` | `String` | Target event identifier (foreign key to `Events.id`). |
| `user_id` | `Integer` | Invited user snowflake. |
| `confirmation` | `Boolean` | Guest response: `True` (Accept), `False` (Decline), `None` (Pending). |
| `reminders` | `String` | Comma-separated list of minutes prior to event to alert user (e.g. `"0,15,30"`). |
