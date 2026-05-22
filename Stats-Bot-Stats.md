# Stats - Bot Stats Cog Reference

This cog handles tracking and aggregation of active bot and user statistics. It logs command invocations, messages sent, and voice duration across servers, using an in-memory cache before committing entries periodically to the database.

* **Extension Source**: [extensions/stats/botstats.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/stats/botstats.py)
* **Cog Class**: `BotStats`

---

## Architecture & Data Flow

```mermaid
graph TD
    A[Bot Startup] --> B[on_start_done Listener]
    B --> C[Cache all connected non-deafened voice users]
    
    subgraph Periodic Background Tasks
        D[avg_ping Loop - Every 1m] --> E[Track rolling latency]
        F[save_voice_to_db Loop - Every 5m] --> G[Write cached voice times to Database]
    end
    
    subgraph Discord Event Listeners
        H[on_application_command] --> I[Increment CommandsUsed statistic]
        J[on_message] --> K[Increment MessagesSent statistic]
        L[on_voice_state_update] --> M[Manage voice cache states]
    end
```

---

## Cached Objects & Data Structures

### `TimedUser`
A helper class representing a user currently active in a voice channel:
* **Properties**: `user` (discord.Member), `guild` (discord.Guild), and `time` (time since tracking started).
* **Representation**: Computes active duration via `(datetime.now() - self.time).total_seconds()`.

### Voice Time Cache (`self.voice_time_cache`)
Tracks users in voice channels to avoid constant database writes.
```python
# Structure: { guild_id: { user_id: TimedUser } }
self.voice_time_cache: dict[str, dict[str, TimedUser]]
```

---

## Listeners & Task Mechanisms

### Startup Discovery: `on_start_done`
Runs once the bot finishes logging in. It checks all voice channels in all guilds and adds all currently connected, undeafened members to the voice cache to begin tracking immediately.

### Message & Command Logging
* **`on_message`**: Increments the database statistic `StatTypeEnum.MessagesSent` by `1` for any non-bot message in a guild.
* **`on_application_command`**: Increments `StatTypeEnum.CommandsUsed` by `1` for any slash command invocation.

### Voice State Transitions: `on_voice_state_update`
Tracks when users mute, deafen, or move channels:
* **Joining Voice**: Adds the member to `self.voice_time_cache`.
* **Leaving Voice**: Commits their elapsed voice seconds to the database via `_update_voice_seconds` and removes them from the cache.
* **Deafening**: Commits accumulated voice seconds and stops active tracking (we do not count voice time while a user is deafened).
* **Undeafening**: Adds the member back to the cache to resume tracking.
* **Server Swapping**: Commits voice stats to the previous guild and registers a new tracking session on the destination guild.

### DB Synchronization: `save_voice_to_db`
* **Interval**: Runs every **5 minutes**.
* **Behavior**: Iterates over all cached users, calculates their active voice duration, writes it to the database using `_update_voice_seconds(update=True)`, and resets their session timers in the cache to allow continuous tracking.

---

## Latency Monitoring

### `avg_ping`
* **Interval**: Runs every **1 minute**.
* **Behavior**: Appends `self.client.latency` to `self.pings` (maintaining a maximum of the 10 most recent measurements).
* **Retrieval Method (`avg_latency`)**: Returns the average latency value in milliseconds.
