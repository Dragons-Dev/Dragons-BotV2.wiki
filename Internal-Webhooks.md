# Internal - Webhooks Cog Reference

This cog manages the creation, caching, and queued delivery of embeds sent via Discord webhooks. It serves as an optimized delivery relay to bypass standard API rate limits.

* **Extension Source**: [extensions/internal/webhooks.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/internal/webhooks.py)
* **Cog Class**: `InternalHooks`

---

## Technical Flow & Queue System

The cog maintains an internal queue and cache to efficiently route webhook payloads:

* **Webhook Cache (`self.webhooks`)**: A nested dictionary storing resolved webhook objects by guild ID and channel ID to avoid repetitive API requests.
  ```python
  self.webhooks: dict[str, dict[str, discord.Webhook]]
  ```
* **Message Queue (`self.send_queue`)**: A list of tuples storing scheduled embeds and their webhook type targets:
  ```python
  self.send_queue: list[tuple[discord.Embed, WebhookType]]
  ```

---

## Webhook Retrieval Flow

The `get_or_fetch_webhook` method fetches and registers webhook endpoints dynamically:

```mermaid
graph TD
    A[Request webhook for Guild & Channel] --> B{Is webhook in cache?}
    B -- Yes --> C[Return cached webhook]
    B -- No --> D[Fetch channel webhooks from Discord API]
    D --> E{Does 'Bot_Name Webhook' exist?}
    E -- Yes --> F[Cache & return existing webhook]
    E -- No --> G[Create new 'Bot_Name Webhook' via API]
    G --> H[Cache & return new webhook]
```

---

## News Delivery Loop

The cog implements a periodic scheduler (`send_news`) to handle message delivery:

* **Interval**: `minutes=1`
* **Trigger**: Initiated by the `on_start_done` listener.
* **Batching Details**:
  1. Checks if the queue has pending items.
  2. Bins messages by their `WebhookType`.
  3. Caps transmission to **10 embeds per payload** (respecting Discord's embed payload limits) and updates the queue.
  4. For the `WebhookType.Tagesschau` type:
     * Pulls target channels configured in `SettingsEnum.TagesschauChannel` from the SQL database.
     * Dispatches payloads to each target channel using a customized avatar URL (`TAGESSCHAU_IMAGE`) and username override (`"Tagesschau"`).

---

## Event Listener

### `on_webhook_entry`
* **Event**: Custom listener for `"on_webhook_entry"`.
* **Payload**: List of `(discord.Embed, WebhookType)` tuples.
* **Action**: Extends the queue with new items and logs current queue size metrics.
