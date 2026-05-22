# Moderation - Channel Exporter Cog Reference

This cog provides the `/mod export` slash command, enabling moderators to export a complete transcript of the current text channel as a single, styled HTML file for archiving purposes.

* **Extension Source**: [extensions/moderation/channel_exporter.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/moderation/channel_exporter.py)
* **Cog Class**: `ChannelExporter`

---

## Technical Flow & Export Generation

The command leverages the third-party `chat_exporter` library to generate channel logs:

```mermaid
graph TD
    A[Moderator triggers /mod export] --> B[Defer response ephemerally]
    B --> C[Call chat_exporter.export]
    C --> D[Wrap raw HTML transcript in StringIO buffer]
    D --> E[Construct File object with structured name]
    E --> F[Send transcript file ephemerally to moderator]
```

---

## Command Specifications

### `/mod export`
* **Permissions**: Restricted to staff (`@is_team()`).
* **Parameters**: None.
* **Behavior**:
  1. **Deferred Interface**: Defers the response ephemerally (`invisible=False, ephemeral=True`) to allow time for downloading and parsing channel messages.
  2. **Transcript Processing**: Generates a transcript of the active channel using `chat_exporter.export()` with `military_time=True` and `fancy_times=True`.
  3. **File Wrapper**: Packages the raw text string into a dynamic file upload wrapper (`io.StringIO`).
  4. **Output Naming Schema**: The file is sent ephemerally to the executing moderator, named according to the structure:
     `{YYYY-MM-DD}-{channel_name}-{moderator_username}.html`
