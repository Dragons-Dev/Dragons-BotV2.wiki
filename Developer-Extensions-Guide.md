# Developer Guide: Creating Extensions (Cogs)

This guide walks you through creating new extensions (also known as Cogs) for the **Dragons-BotV2** discord bot, utilizing its command frameworks, database settings, and custom premium UI components.

---

## 1. Extension Boilerplate

All extensions are modular cogs placed inside subfolders under the `extensions/` directory (e.g., `extensions/fun/` or `extensions/moderation/`). 

An extension requires a class subclassing `commands.Cog` and a top-level `setup` function to register the cog with the client.

### Standard Boilerplate Structure

```python
import discord
from discord.ext import commands
from utils import Bot, CustomLogger

class MyNewExtension(commands.Cog):
    def __init__(self, client: Bot):
        self.client = client
        # CustomLogger logs events prefixed with the Cog's qualified name
        self.logger = CustomLogger(self.qualified_name, self.client.boot_time)

    @commands.Cog.listener("on_start_done")
    async def on_start_done(self):
        """Triggered automatically when the bot is ready and fully booted."""
        self.logger.info("MyNewExtension has initialized successfully!")

def setup(client: Bot):
    client.add_cog(MyNewExtension(client))
```

---

## 2. Command Registration

### Standard Slash Commands
Slash commands are registered using the `@commands.slash_command` decorator. Use `@discord.option` to define parameters with descriptions and types.

```python
@commands.slash_command(
    name="ping_member",
    description="Send a customized ping embed to a guild member."
)
@discord.option(
    "member",
    description="The member to send the message to",
    required=True,
    input_type=discord.Member
)
async def ping_member(self, ctx: discord.ApplicationContext, member: discord.Member):
    # Respond ephemerally to the caller
    await ctx.respond(f"Sending message to {member.mention}...", ephemeral=True)
    await member.send(f"You were pinged by {ctx.author.mention}!")
```

### Subcommands using Multicog
To group commands cleanly under a parent command group registered in `extensions/commandgroups.py`, use Pycord's `multicog` extension.

1. Import `multicog` as `pycog`:
   ```python
   from pycord import multicog as pycog
   ```
2. Decorate the subcommand with `@pycog.subcommand("parent_name")` directly above the slash command decorator:
   ```python
   # Registering under the 'user' command group: `/user stats`
   @pycog.subcommand("user")
   @commands.slash_command(
       name="stats",
       description="View your user stats."
   )
   async def user_stats(self, ctx: discord.ApplicationContext):
       await ctx.respond("Your stats go here...", ephemeral=True)
   ```

---

## 3. Persistent Guild Settings API

The bot maintains guild-specific configuration in its database (such as configured logging channels and moderator roles). Rather than querying tables manually, you access them through the database client interface `self.client.db`.

### Retrieving Settings
Use `self.client.db.get_setting(setting_enum, guild)` to fetch config. It returns a single `Settings` object, a list of them, or `None`.

```python
from utils import SettingsEnum

# Check if a Team Role is configured for the guild
team_role_setting = await self.client.db.get_setting(SettingsEnum.TeamRole, ctx.guild)

if team_role_setting:
    # Access the stored integer ID (e.g. role ID or channel ID)
    role_id = team_role_setting.value
    role = ctx.guild.get_role(role_id)
```

### Common Settings Enums (`SettingsEnum`)
Defined in [utils/enums.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/enums.py):

| Enum Key | Description |
| :--- | :--- |
| `SettingsEnum.TeamRole` | Role allowed to run moderator commands. |
| `SettingsEnum.VerifiedRole` | Role assigned to verified members. |
| `SettingsEnum.ModLogChannel` | Text channel where moderation actions are logged. |
| `SettingsEnum.FeedbackChannel` | Text channel where anonymous feedbacks are sent. |
| `SettingsEnum.VerificationChannel` | Text channel containing verification prompts. |

---

## 4. Designing Premium Interfaces (Views & Paginators)

To build modern, aesthetic Discord embeds and layouts, use the custom Pycord UI extension components located in [utils/views.py](file:///D:/Coding/PyCharm/Dragons-Dev/Dragons-BotV2/utils/views.py).

### Layout Components

* **`discord.ui.Container`**: A custom container representing a block of components or fields.
  * `add_text(content: str)`: Appends text displays to the container.
  * `add_section(*items, accessory)`: Adds text sections with top-right accessories like thumbnails or buttons.
  * `add_separator()`: Appends horizontal divider lines.
  * `add_row(*items)`: Appends action rows containing interactive buttons or select menus.
* **`discord.ui.DesignerView`**: The top-level view wrapper that renders a single `Container`.
* **`ContainerPaginator`**: A custom view subclassing `DesignerView` that automatically handles multi-container pages, adding pagination buttons ("First", "Previous", "Next", "Last", and a "Page X/Y" modal jump button) at the bottom.

### Single-Page Layout Example

```python
# Constructing a premium overview card using Container and DesignerView
container = discord.ui.Container(color=discord.Color.blurple())
container.add_section(
    discord.ui.TextDisplay(content=f"## Welcome to {ctx.guild.name}!"),
    accessory=discord.ui.Thumbnail(url=ctx.guild.icon.url if ctx.guild.icon else None)
)
container.add_separator()
container.add_text("Feel free to browse our text channels or join a voice channel!")

# Respond with the view wrapper
view = discord.ui.DesignerView(container)
await ctx.respond(view=view, ephemeral=True)
```

### Multi-Page Paginated Example

```python
from utils import ContainerPaginator

paginator = ContainerPaginator(author=ctx.author)

# Page 1
page_one = discord.ui.Container(color=discord.Color.brand_green())
page_one.add_text("## Page 1\nThis is the first page of our information dashboard.")
paginator.add_page(page_one)

# Page 2
page_two = discord.ui.Container(color=discord.Color.brand_green())
page_two.add_text("## Page 2\nHere is some secondary information.")
paginator.add_page(page_two)

# Send the paginator (be sure to call update_view() to initialize item lists)
await ctx.respond(view=paginator.update_view(), ephemeral=True)
```

> [!WARNING]
> **Container Component Limits**
> A single `Container` can hold up to 40 elements. When using `ContainerPaginator`, 6 component slots are reserved for the navigation buttons, meaning each individual page container is limited to a maximum of **34** elements. Exceeding this will raise a `ValueError`.
