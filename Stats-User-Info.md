# Stats - User Info Cog Reference

This cog provides the `/user info` slash command, allowing users to query basic guild profile details, activity statistics (voice time, messages, commands), and infraction history for themselves or another member.

* **Extension Source**: [extensions/stats/userinfo.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/stats/userinfo.py)
* **Cog Class**: `UserInfo`

---

## Technical Flow & Access Controls

```mermaid
graph TD
    A[User triggers /user info] --> B[Fetch member from Discord / Cache]
    B --> C[Generate DesignerView Container with avatar & user details]
    C --> D{Is Caller Authorized to see stats?}
    
    D -->|Yes| E[Query DB for voice_time, messages_sent, commands_used]
    E --> F[Query DB for Infractions list]
    F --> G[Add stats text block to Container]
    G --> H{Do infractions exist?}
    H -- Yes --> I[Add 'View Infractions' button to Container]
    H -- No --> J[Send DesignerView Embed ephemerally]
    I --> J
    
    D -->|No| J
```

### Access Control Rules for Server Statistics
Activity stats (voice time, messages, commands) and infractions are only rendered if the executing user meets at least one of these criteria:
1. The executing user is querying their own info (`ctx.author == target`).
2. The executing user holds the guild's configured administrator or manage guild permission.
3. The executing user holds the staff role configured via `SettingsEnum.TeamRole` in the database.

---

## User Details Displayed

### General Information (Always Visible)
* Mention and User ID.
* Top role (mentioned).
* Joined server date (formatted with Pycord's `format_dt(style='D')`).
* Account creation date (formatted with Pycord's `format_dt(style='D')`).

### Server Activity Statistics (Authorized Users Only)
* **Voice Time**: Formatted into a human-readable string via the `sec_to_readable` helper.
* **Messages Sent**: Total count of messages recorded.
* **Commands Used**: Total count of slash commands executed.
* **Infractions Count**: Total number of infraction cases.

---

## Infraction Viewer Panel: `InfractionButton`

If the target member has infractions in the guild, a **View Infraction** button (represented by the `InfractionButton` class) is added to the panel. 

When clicked, it queries the database and triggers the `_build_infraction_container` helper:
* **Single Infraction**: Renders a single-page red `DesignerView` embed showing details of the case.
* **Multiple Infractions**: Returns a paginated `ContainerPaginator` view grouping **5 infractions per page**.
* **Case Details Shown**: Case ID, Infraction Type (Ban, Warn, Timeout, etc.), Reason, and Date (formatted with `style='D'`).
