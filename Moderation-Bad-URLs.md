# Moderation - Bad URLs Cog Reference

This cog automatically monitors messages for malicious links using the **Google Safe Browsing API v5**. When a malicious URL is identified, the bot automatically deletes the message, logs a warning infraction in the database, and reports the event to the mod logs channel.

* **Extension Source**: [extensions/moderation/bad_urls.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/moderation/bad_urls.py)
* **Cog Class**: `BadURL`

---

## Technical Flow & Google Safe Browsing API v5

The module connects directly to Google Safe Browsing API's v5 Protobuf search endpoint:

```mermaid
graph TD
    A[Message Received] --> B{Contains URL?}
    B -- No --> C[Ignore]
    B -- Yes --> D{Google API Key valid?}
    D -- No --> C
    D -- Yes --> E[Query Safe Browsing v5 Search Endpoint]
    
    E --> F{Read binary response}
    F -->|0 bytes / empty| G[Safe URL - Keep Message]
    F -->|Bytes returned| H[Malicious URL - Delete Message]
    
    H --> I[Create Warning Infraction in DB]
    I --> J[Send Log Embed to Mod Log Channel]
```

### Google Safe Browsing v5 API Search
* **Endpoint**: `https://safebrowsing.googleapis.com/v5/urls:search`
* **Method**: `GET`
* **Query Parameters**:
  * `key`: Google Developer API Key.
  * `urls`: List of URLs to check (maximum of 50 per check).
* **Response Verification**:
  * Status code must be `200`.
  * The response is parsed as raw binary (Protobuf format).
  * An empty body (`0` bytes) signifies no threats.
  * The presence of any bytes in the response signals that Google flagged a threat.
  * For compatibility, a mock dictionary is returned representing the `MALICIOUS` threat status:
    ```json
    {
      "threats": [
        {
          "threatType": "MALICIOUS",
          "description": "Google Safe Browsing v5 flagged this message."
        }
      ]
    }
    ```

---

## Automated Actions & Infraction Logging

When a link is flagged by the detector, the bot performs the following steps:

1. **Delete Message**: Immediately deletes the message from the channel.
2. **Database Infraction**: Logs an infraction of type `InfractionsEnum.Warn` with the reason `"Bad URL sent"`.
3. **Mod Log Event**: Sends a yellow warning embed to the configured `ModLogChannel` containing:
   * **User**: Author of the message (mentioned).
   * **Moderator**: The bot (mentioned).
   * **Reason**: `Sending a malicious link`.
   * **Date**: Dynamic timestamp formatted using Pycord's `format_dt`.
   * **Footer**: Contains the generated Database Case ID.
