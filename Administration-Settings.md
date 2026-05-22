# Administration - Settings Cog Reference

This cog provides guild administrators and team members with interface commands to bind Discord roles and channels to bot configurations in the database.

* **Extension Source**: [extensions/administration/settings.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/administration/settings.py)
* **Cog Class**: `SettingsCog`

---

## Setting Enums
All available setting keys are defined in [SettingsEnum](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/enums.py#L4). By convention:
* Keys ending with `"Role"` expect a server role snowflake.
* Keys ending with `"Channel"` expect a server channel snowflake.

---

## Autocomplete Helpers

### `setting_choices`
Populates command auto-completion options with all settings listed in `SettingsEnum`.

### `value_choices`
Populates target options based on the selected setting name:
* If the setting ends with `"Role"`, lists matching guild roles.
* If the setting ends with `"Channel"`, lists matching guild channels.
* Both lists prepended with a `"❌ Remove Setting ❌"` option to clear the config.

---

## Commands

### `/setting`
Sets or deletes a configuration for the guild.
* **Permissions**: Restricted to bot team members or members with `administrator` privileges.
* **Parameters**:
  * `setting` (Autocomplete): Select the database setting key.
  * `value` (Autocomplete): Select the role, channel, or the delete option.
* **Behavior**:
  * **Delete Option**: If `"❌ Remove Setting ❌"` is chosen, the entry is dropped from the database settings table.
  * **Bind Option**: Matches the role/channel name to get its Snowflake ID, upserts the record via `update_setting()`, and sends an ephemeral confirmation.

### `/settings_show`
Displays all currently configured database settings for the guild.
* **Permissions**: Restricted to bot team members (`@is_team()`).
* **Behavior**: Fetches each setting key in `SettingsEnum`, resolves the IDs to active Discord mentions (e.g., `<@&ROLE_ID>` or `<#CHANNEL_ID>`), and renders them inside a dark orange embed sent ephemerally.
