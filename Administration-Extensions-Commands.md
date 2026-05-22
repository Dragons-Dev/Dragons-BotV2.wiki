# Administration - Extensions Commands Cog Reference

This cog allows the bot owners to dynamically toggle (activate/deactivate) bot extension cogs. These changes write to `./assets/disabled.json` and require a bot reboot/restart to apply.

* **Extension Source**: [extensions/administration/extensions_commands.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/administration/extensions_commands.py)
* **Cog Class**: `ExtensionsCommands`

---

## Extension Blacklist
Certain folders and files are hardcoded as protected and cannot be disabled:
* `extensions_commands` (this cog itself)
* `internal` (core operations/error-handling components)
* `__pycache__` (compiled python files)

---

## Autocomplete Helper Functions

To make extension selection easy, the cog uses Pycord autocompletion helpers:

### 1. `folder(ctx: discord.AutocompleteContext) -> list[str]`
Scans the `./extensions` directory for directories. It automatically filters out blacklisted directories and returns an alphabetically sorted list of extension folder categories.

### 2. `extension(ctx: discord.AutocompleteContext) -> list[str]`
Reads the selected `folder` input parameter first, lists all files in `./extensions/<folder>`, strips the `.py` suffix, filters out blacklist items, and returns the available modules as options.

---

## Commands

> [!NOTE]
> All commands listed below are restricted to bot owners (`@commands.is_owner()`) and are invoked ephemerally.

### `/activate_extension`
Marks a deactivated extension to load during the next boot phase.
* **Options**:
  * `folder` (Autocomplete): Select the target extension folder.
  * `extension` (Autocomplete): Select the target python extension module.
* **Behavior**: Reads the JSON database in `./assets/disabled.json`, verifies the path key, sets its value to `True`, writes back to the file, and logs the activation.

### `/deactivate_extension`
Marks an active extension to prevent it from loading on next boot.
* **Options**:
  * `folder` (Autocomplete): Select the target extension folder.
  * `extension` (Autocomplete): Select the target python extension module.
* **Behavior**: Reads `./assets/disabled.json`, locates the module key, sets its value to `False`, writes back to the file, and logs the deactivation.
