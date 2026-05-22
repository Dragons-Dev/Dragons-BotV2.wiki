# Developer Utilities & UI Components

This page documents the bot's custom utilities, decorators, logging handlers, and custom Discord UI elements.

---

## 1. Version Comparison & Helpers
Defined in [utils/utils.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/utils.py).

### Class: `VersionInfo`
Handles parsing and comparison logic for version strings.

* **Attributes**:
  * `mayor` (`int`): Major release number.
  * `minor` (`int`): Minor release number.
  * `patch` (`int`): Patch number.
  * `release_level` (`str`): Release tag/suffix (e.g. `rc1`, `beta`).
* **Key Methods**:
  * `from_str(cls, other: str) -> VersionInfo`: Classmethod that parses standard strings (e.g. `"v2.1.0rc1"` or `"1.0.4"`) into structured `VersionInfo` instances. Strips leading `v` and splits by `.`.
  * **Comparison Operators**: Fully implements equality (`==`), inequality (`!=`), less than (`<`), less-or-equal (`<=`), greater than (`>`), and greater-or-equal (`>=`) magic methods.

### Function: `sec_to_readable`
Converts durations from seconds to a human-readable string.
* **Signature**: `sec_to_readable(time: int | float) -> str`
* **Output Format**: 
  * If hours $> 0$: `"2h 15m 30s"`
  * If hours $= 0$: `"15m 30s"`

---

## 2. Guild Checks & Permissions
Defined in [utils/checks.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/checks.py).

### Decorator: `@is_team()`
Restricts command usage to staff members.
1. Checks if the command is executed in a Direct Message (DM) channel. If so, permits execution (`True`).
2. Queries the persistent database for the guild's [SettingsEnum.TeamRole](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/enums.py#L13).
3. **If role is set**: Verifies if the command execution author possesses that role. Raises `PermissionError` if the role does not exist on the server.
4. **If role is NOT set**: Falls back to checking if the author has `administrator` or `manage_guild` server permissions. Raises `InsufficientPermission` if they lack these privileges.

---

## 3. Logger System
Defined in [utils/logger.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/logger.py).

### Class: `CustomLogger`
Extends Python's `logging.Logger` to manage stdout prints and rotating log files.
* **Format Structure**:
  `{levelname[0]} | [{asctime}] | [{name}] | [{module}:{lineno}] | {message}`
* **Rotating Handler**: Writes log files matching the bot boot stamp inside `logs/` (e.g., `logs/2026-05-22_23+00.log`).
* **Garbage Collection (`rem_log`)**: Keeps only the most recent 7 log files. Deletes older logs from the directory whenever a new logger instance is constructed.
* **Colorized Console**: Custom formatter maps levels to Colorama terminal colors (Info $\rightarrow$ Green, Warning $\rightarrow$ Yellow, Error $\rightarrow$ Red, Critical $\rightarrow$ Bright Red, Debug $\rightarrow$ White).

---

## 4. UI Components & Layouts
Defined in [utils/views.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/views.py).

### Class: `ButtonInfo(discord.ui.View)`
A simple, non-interactive red button used to showcase static alerts or status messages.
* **Timeout**: Infinite (`0`).
* **Validation**: Restricts text input length to a maximum of 80 characters.

### Class: `ButtonConfirm(discord.ui.View)`
A prompt view with "Confirm" (green) and "Cancel" (red) options.
* **Timeout**: 120 seconds (disables controls upon timeout).
* **Callbacks**:
  * `Confirm`: Sets `.value = True`, disables the buttons, changes styling to blurple, and updates the prompt.
  * `Cancel`: Sets `.value = False`, sends a customizable ephemeral red embed response, disables buttons, and updates the prompt.

### Class: `ContainerPaginator(discord.ui.DesignerView)`
An experimental, premium layout paginator that displays multiple `discord.ui.Container` objects.
* **Attributes**:
  * `author`: Specific user permitted to interact with page controls (if `None`, anyone can paginate).
  * `pages`: List of `discord.ui.Container` widgets representing single page layouts.
* **Limits**: Restricts each container page to a maximum component count of 40 (leaving buffer space for navigation buttons) to prevent Discord API validation failures.
* **Navigation Action Row**: Appends 5 controls to the bottom if there is more than 1 page:
  * **First** (`PaginationButton`): Returns to index `0`.
  * **Previous** (`PaginationButton`): Returns to `current_page - 1`.
  * **Page Select** (`PageSelectButton`): Opens a `PageSelectModal` prompt letting the user key in a page index (1-based index) to jump directly to it.
  * **Next** (`PaginationButton`): Advances to `current_page + 1`.
  * **Last** (`PaginationButton`): Advances to the final page index.
