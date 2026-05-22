# Automation - Tagesschau News Cog Reference

This cog runs a background loop to query, parse, cache, and dispatch the Tagesschau news feed to the community.

* **Extension Source**: [extensions/automation/tagesschau_news.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/automation/tagesschau_news.py)
* **Cog Class**: `TagesschauFeed`
* **Feed Endpoint**: `https://www.tagesschau.de/infoservices/alle-meldungen-100~rss2.xml`
* **Short-Term Storage Table**: `tagesschau` (defined in [ShortTermStorage](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/database.py#L40))

---

## Technical Architecture

The module utilizes an event-driven flow to query and broadcast news without duplicate announcements:

```mermaid
sequenceDiagram
    participant TS as Tagesschau RSS
    participant Cog as TagesschauFeed Cog
    participant STS as Short-Term Storage (SQLite)
    participant Webhooks as Webhooks Cog (Internal)
    
    loop Every 90 seconds
        Cog->>TS: GET RSS XML Feed
        TS-->>Cog: XML Data
        Note over Cog: Parse entries via BeautifulSoup & Feedparser
        
        loop For each parsed entry
            Cog->>STS: Query entry UUID
            alt UUID not found
                STS-->>Cog: None
                Cog->>STS: Insert UUID, updated time, expiry (5 days)
                Cog->>Cog: Generate Embed
            else UUID found but updated time changed
                STS-->>Cog: Old record
                Cog->>STS: Delete old UUID
                Cog->>STS: Insert new UUID, new updated time, expiry (5 days)
                Cog->>Cog: Generate Embed
            else UUID found and updated time matches
                STS-->>Cog: Matching record
                Note over Cog: Skip entry
            end
        end
        
        Note over Cog: Filter out "Liveblog" items
        Cog->>Webhooks: dispatch("webhook_entry", new_entries)
    end
```

---

## News Processing Details

### Parsing: `parse_tagesschau_feed(entry: dict) -> dict`
Leverages `feedparser` and `bs4.BeautifulSoup` to normalize data:
* Extracts HTML from the `content:encoded` block.
* Unescapes HTML entities.
* Locates the first `<img>` element's `src` attribute.
* Slices the final 36 characters of the feed entry ID to use as a unique UUID.

### Dispatching Events
Once the news check completes, the cog dispatches the custom event `webhook_entry` alongside a list of tuples containing:
1. The configured `discord.Embed` payload.
2. The enum target: `WebhookType.Tagesschau`.

The actual message transmission is processed asynchronously by the [Webhooks](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/internal/webhooks.py) cog to respect Discord rate limits.
