# Stats - About Cog Reference

This cog defines the `/about` slash command, designed to present version details and details about the bot itself using a styled `DesignerView` container.

* **Extension Source**: [extensions/stats/about.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/extensions/stats/about.py)
* **Cog Class**: `About`
* **UI Class**: `AboutView` (inherits from `discord.ui.DesignerView`)

---

## Current Implementation & Refactoring Status

> [!NOTE]
> **Active Refactoring State**
> The `about.py` file is currently in a partially completed/unstaged refactoring state. The `AboutView` layout is partially defined, and the `/about` command logic is stubbed out.

### UI Structure: `AboutView`
Inherits from Pycord's custom `discord.ui.DesignerView`.
* Initializes with a `discord.ui.Container` containing:
  * Header: `## About {bot_name}` (resolving to `bot.user.global_name` or `"me"`).
  * Text Block: `Bot Version: {bot.version} {}` (Note: contains an empty format bracket syntax stub).
  * Text Block: `Pycord Version: {discord.__version__}`
* Displays the container via `self.add_item(container)`.

### Slash Command: `/about`
* **Description**: "About this bot"
* **Status**: The command is registered, but the response handler is currently an empty `ctx.respond()` invocation.
