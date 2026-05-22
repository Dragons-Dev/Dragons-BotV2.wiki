# Internal - STS Clear Cog Reference

This cog handles the automated garbage collection and cleanup of expired entries within the bot's Short-Term Storage (STS) SQLite database.

* **Extension Source**: [extensions/internal/sts_clear.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/internal/sts_clear.py)
* **Cog Class**: `STSClear`

---

## Technical Flow & Loops

The cog utilizes Pycord's background tasks to perform periodic database house-cleaning.

```mermaid
graph TD
    A[Bot triggers on_start_done] --> B[Start delete_expired loop]
    B --> C{Every 1 Hour}
    C --> D[Retrieve all Tagesschau entries from STS]
    D --> E[Loop through entries]
    E --> F{Is 'expires' < datetime.now()?}
    F -- Yes --> G[Delete entry by ID from STS]
    F -- No --> H[Keep entry]
```

### Background Task: `delete_expired`
* **Trigger Interval**: `hours=1` (Hourly)
* **Start Condition**: Triggered when the bot finishes startup processes, hooking into the custom `on_start_done` listener.
* **Mechanism**:
  1. Queries all current Tagesschau feed tracking rows via `self.client.sts.get_tagesschau_rows()`.
  2. Compares the expiration timestamp (`expires`) of each row with the current system time (`datetime.now()`).
  3. Deletes any expired rows via `self.client.sts.delete_tagesschau_id(row["id"])`.
