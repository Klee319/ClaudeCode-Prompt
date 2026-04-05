# discord.py v2.x API Reference

*Target: discord.py 2.4+ / Python 3.9+*

## Table of Contents

1. [Bot Setup & Intents](#1-bot-setup--intents)
2. [Cogs & Extensions](#2-cogs--extensions)
3. [Slash Commands (app_commands)](#3-slash-commands)
4. [UI Components](#4-ui-components)
5. [Events System](#5-events-system)
6. [Permissions & Checks](#6-permissions--checks)
7. [Embeds & Formatting](#7-embeds--formatting)
8. [Error Handling](#8-error-handling)
9. [Database Integration](#9-database-integration)
10. [Tasks & Background Loops](#10-tasks--background-loops)
11. [Production Patterns](#11-production-patterns)
12. [Common Pitfalls](#12-common-pitfalls)

---

## 1. Bot Setup & Intents

### Minimal Bot

```python
import discord
from discord.ext import commands

intents = discord.Intents.default()
intents.message_content = True  # Privileged: enable in Developer Portal

bot = commands.Bot(command_prefix="!", intents=intents)

@bot.event
async def on_ready():
    print(f"Logged in as {bot.user} (ID: {bot.user.id})")

bot.run("TOKEN")
```

### Async Setup (recommended for production)

```python
import asyncio
import discord
from discord.ext import commands

async def main():
    intents = discord.Intents.default()
    intents.message_content = True

    async with commands.Bot(command_prefix="!", intents=intents) as bot:
        await bot.load_extension("cogs.moderation")
        await bot.start("TOKEN")

asyncio.run(main())
```

### Intents Reference

| Intent | Privileged | Enables |
|--------|-----------|---------|
| `message_content` | Yes | Reading message content in guild messages |
| `members` | Yes | Member join/leave/update events, member cache |
| `presences` | Yes | Status/activity updates |
| `guilds` | No | Guild/channel/role CRUD events |
| `guild_messages` | No | Message events in guilds |
| `dm_messages` | No | Message events in DMs |
| `guild_reactions` | No | Reaction add/remove in guilds |
| `voice_states` | No | Voice channel join/leave/move |

---

## 2. Cogs & Extensions

### Cog Structure

```python
# cogs/moderation.py
import discord
from discord.ext import commands
from discord import app_commands

class Moderation(commands.Cog):
    def __init__(self, bot: commands.Bot):
        self.bot = bot

    @commands.command()
    @commands.has_permissions(ban_members=True)
    async def ban(self, ctx: commands.Context, member: discord.Member, *, reason: str = "No reason"):
        await member.ban(reason=reason)
        await ctx.send(f"Banned {member.mention}.")

    @app_commands.command(name="kick", description="Kick a member")
    @app_commands.checks.has_permissions(kick_members=True)
    async def kick(self, interaction: discord.Interaction, member: discord.Member, reason: str = "No reason"):
        await member.kick(reason=reason)
        await interaction.response.send_message(f"Kicked {member.mention}.")

    @commands.hybrid_command(name="warn", description="Warn a member")
    async def warn(self, ctx: commands.Context, member: discord.Member, *, reason: str = "No reason"):
        await ctx.send(f"Warned {member.mention}: {reason}")

    @commands.Cog.listener()
    async def on_member_join(self, member: discord.Member):
        channel = member.guild.system_channel
        if channel:
            await channel.send(f"Welcome {member.mention}!")

async def setup(bot: commands.Bot):
    await bot.add_cog(Moderation(bot))
```

### Extension Loading

```python
EXTENSIONS = ["cogs.moderation", "cogs.fun", "cogs.utility"]

async def main():
    async with commands.Bot(command_prefix="!", intents=intents) as bot:
        for ext in EXTENSIONS:
            await bot.load_extension(ext)
        await bot.start("TOKEN")

# Hot reload
@bot.command()
@commands.is_owner()
async def reload(ctx, extension: str):
    await bot.reload_extension(f"cogs.{extension}")
    await ctx.send(f"Reloaded `{extension}`.")
```

---

## 3. Slash Commands

### Basic

```python
@bot.tree.command(name="ping", description="Check latency")
async def ping(interaction: discord.Interaction):
    await interaction.response.send_message(f"Pong! {round(bot.latency * 1000)}ms")
```

### Syncing

```python
# Global sync (propagates in up to 1 hour)
await bot.tree.sync()

# Guild sync (instant, for development)
guild = discord.Object(id=123456789)
bot.tree.copy_global_to(guild=guild)
await bot.tree.sync(guild=guild)
```

Sync once on deployment, not on every `on_ready`.

### Choices

```python
@bot.tree.command(name="color", description="Pick a color")
@app_commands.choices(color=[
    app_commands.Choice(name="Red", value="red"),
    app_commands.Choice(name="Blue", value="blue"),
])
async def color(interaction: discord.Interaction, color: app_commands.Choice[str]):
    await interaction.response.send_message(f"You picked {color.name}")
```

### Autocomplete

```python
async def fruit_autocomplete(interaction: discord.Interaction, current: str) -> list[app_commands.Choice[str]]:
    fruits = ["Apple", "Banana", "Cherry"]
    return [
        app_commands.Choice(name=f, value=f)
        for f in fruits if current.lower() in f.lower()
    ][:25]

@bot.tree.command(name="fruit", description="Pick a fruit")
@app_commands.autocomplete(fruit=fruit_autocomplete)
async def fruit(interaction: discord.Interaction, fruit: str):
    await interaction.response.send_message(f"You chose {fruit}")
```

### Parameter Types

```python
@bot.tree.command(name="example", description="Typed params")
@app_commands.describe(user="Target user", count="Amount (1-100)")
async def example(
    interaction: discord.Interaction,
    user: discord.Member,
    count: app_commands.Range[int, 1, 100],
    channel: discord.TextChannel | None = None,
):
    await interaction.response.send_message(f"{user}, count={count}")
```

### Subcommand Groups

```python
group = app_commands.Group(name="settings", description="Bot settings")

@group.command(name="view", description="View settings")
async def settings_view(interaction: discord.Interaction):
    await interaction.response.send_message("Settings: ...")

@group.command(name="set", description="Change setting")
async def settings_set(interaction: discord.Interaction, key: str, value: str):
    await interaction.response.send_message(f"Set {key}={value}")

bot.tree.add_command(group)
```

### Context Menu Commands

```python
@bot.tree.context_menu(name="User Info")
async def user_info(interaction: discord.Interaction, member: discord.Member):
    embed = discord.Embed(title=member.display_name)
    embed.add_field(name="Joined", value=member.joined_at.strftime("%Y-%m-%d"))
    await interaction.response.send_message(embed=embed, ephemeral=True)
```

---

## 4. UI Components

### Buttons

```python
class ConfirmView(discord.ui.View):
    def __init__(self, *, timeout: float = 60.0):
        super().__init__(timeout=timeout)
        self.result: bool | None = None

    @discord.ui.button(label="Confirm", style=discord.ButtonStyle.green)
    async def confirm(self, interaction: discord.Interaction, button: discord.ui.Button):
        self.result = True
        self.stop()
        await interaction.response.edit_message(content="Confirmed!", view=None)

    @discord.ui.button(label="Cancel", style=discord.ButtonStyle.red)
    async def cancel(self, interaction: discord.Interaction, button: discord.ui.Button):
        self.result = False
        self.stop()
        await interaction.response.edit_message(content="Cancelled.", view=None)

view = ConfirmView()
await ctx.send("Are you sure?", view=view)
await view.wait()
```

Styles: `primary` (blurple), `secondary` (grey), `success` (green), `danger` (red), `link` (URL).

### Select Menus

```python
class RoleSelect(discord.ui.View):
    @discord.ui.select(
        placeholder="Choose roles...",
        min_values=1, max_values=3,
        options=[
            discord.SelectOption(label="Gamer", value="gamer", emoji="🎮"),
            discord.SelectOption(label="Artist", value="artist", emoji="🎨"),
        ],
    )
    async def select_callback(self, interaction: discord.Interaction, select: discord.ui.Select):
        await interaction.response.send_message(f"Selected: {', '.join(select.values)}", ephemeral=True)
```

Other types: `UserSelect`, `RoleSelect`, `MentionableSelect`, `ChannelSelect`.

### Modals

```python
class FeedbackModal(discord.ui.Modal, title="Feedback"):
    name = discord.ui.TextInput(label="Name", max_length=100)
    feedback = discord.ui.TextInput(label="Feedback", style=discord.TextStyle.long, max_length=1000)

    async def on_submit(self, interaction: discord.Interaction):
        await interaction.response.send_message(f"Thanks {self.name.value}!", ephemeral=True)

@bot.tree.command(name="feedback", description="Submit feedback")
async def feedback(interaction: discord.Interaction):
    await interaction.response.send_modal(FeedbackModal())
```

### Persistent Views (survive restarts)

```python
class PersistentView(discord.ui.View):
    def __init__(self):
        super().__init__(timeout=None)

    @discord.ui.button(label="Click", style=discord.ButtonStyle.primary, custom_id="persistent:click")
    async def click(self, interaction: discord.Interaction, button: discord.ui.Button):
        await interaction.response.send_message("Clicked!", ephemeral=True)

# Register BEFORE bot.start()
bot.add_view(PersistentView())
```

---

## 5. Events System

### Common Events

```python
@bot.event
async def on_ready(): ...

@bot.event
async def on_message(message: discord.Message):
    if message.author.bot:
        return
    await bot.process_commands(message)  # REQUIRED if overriding on_message

@bot.event
async def on_member_join(member: discord.Member): ...
async def on_member_remove(member: discord.Member): ...
async def on_message_delete(message: discord.Message): ...
async def on_message_edit(before: discord.Message, after: discord.Message): ...
async def on_reaction_add(reaction: discord.Reaction, user: discord.User | discord.Member): ...
async def on_voice_state_update(member: discord.Member, before: discord.VoiceState, after: discord.VoiceState): ...
```

### @listen vs @event

`@event` replaces the default handler (one only). `@listen` adds an additional handler (can have many).

### wait_for

```python
def check(m): return m.author == ctx.author and m.channel == ctx.channel
try:
    msg = await bot.wait_for("message", check=check, timeout=30.0)
except asyncio.TimeoutError:
    await ctx.send("Timed out.")
```

---

## 6. Permissions & Checks

### Prefix Commands

```python
@commands.has_permissions(manage_messages=True)
@commands.bot_has_permissions(manage_roles=True)
@commands.is_owner()
```

### Slash Commands

```python
@app_commands.checks.has_permissions(ban_members=True)
@app_commands.checks.bot_has_permissions(ban_members=True)
@app_commands.checks.cooldown(rate=1, per=10.0, key=lambda i: (i.guild_id, i.user.id))
```

### Custom Checks

```python
def is_guild_owner():
    def predicate(interaction: discord.Interaction) -> bool:
        return interaction.guild is not None and interaction.guild.owner_id == interaction.user.id
    return app_commands.check(predicate)
```

### Channel Permissions

```python
overwrite = discord.PermissionOverwrite(read_messages=True, send_messages=False)
await channel.set_permissions(role, overwrite=overwrite)
```

---

## 7. Embeds & Formatting

### Embed

```python
embed = discord.Embed(title="Title", description="Desc", color=discord.Color.blue(), timestamp=discord.utils.utcnow())
embed.set_author(name="Author", icon_url="url")
embed.set_thumbnail(url="url")
embed.set_image(url="url")
embed.set_footer(text="Footer")
embed.add_field(name="Field", value="Value", inline=True)
await ctx.send(embed=embed)
```

### File Attachments

```python
file = discord.File("image.png", filename="image.png")
embed.set_image(url="attachment://image.png")
await ctx.send(embed=embed, file=file)
```

### Discord Formatting

```python
f"<@{user_id}>"       # User mention
f"<#{channel_id}>"    # Channel mention
f"<@&{role_id}>"      # Role mention
f"<t:{int(ts)}:R>"    # Relative time
f"<t:{int(ts)}:F>"    # Full datetime
```

---

## 8. Error Handling

### Global Prefix Error Handler

```python
@bot.event
async def on_command_error(ctx: commands.Context, error: commands.CommandError):
    if isinstance(error, commands.CommandNotFound):
        return
    if isinstance(error, commands.MissingRequiredArgument):
        await ctx.send(f"Missing: `{error.param.name}`")
    elif isinstance(error, commands.MissingPermissions):
        await ctx.send(f"Need: {', '.join(error.missing_permissions)}")
    elif isinstance(error, commands.CommandOnCooldown):
        await ctx.send(f"Cooldown: {error.retry_after:.1f}s")
    else:
        import traceback
        traceback.print_exception(type(error), error, error.__traceback__)
```

### Global Slash Error Handler

```python
@bot.tree.error
async def on_app_command_error(interaction: discord.Interaction, error: app_commands.AppCommandError):
    msg = "An error occurred."
    if isinstance(error, app_commands.MissingPermissions):
        msg = f"Missing: {', '.join(error.missing_permissions)}"
    elif isinstance(error, app_commands.CommandOnCooldown):
        msg = f"Cooldown: {error.retry_after:.1f}s"

    if interaction.response.is_done():
        await interaction.followup.send(msg, ephemeral=True)
    else:
        await interaction.response.send_message(msg, ephemeral=True)
```

### Interaction Response Timing

| Scenario | Limit | Method |
|----------|-------|--------|
| Initial response | 3s | `interaction.response.send_message()` |
| Deferred | 3s defer, 15min followup | `defer()` then `followup.send()` |
| Modal | 3s | `interaction.response.send_modal()` |
| Follow-ups | 15min | `interaction.followup.send()` |

---

## 9. Database Integration

### aiosqlite

```python
import aiosqlite

class Database:
    def __init__(self, path: str):
        self._path = path
        self._db: aiosqlite.Connection | None = None

    async def connect(self):
        self._db = await aiosqlite.connect(self._path)
        self._db.row_factory = aiosqlite.Row
        await self._db.execute("PRAGMA journal_mode=WAL")

    async def close(self):
        if self._db:
            await self._db.close()

    async def execute(self, sql: str, params: tuple = ()):
        async with self._db.execute(sql, params) as cursor:
            await self._db.commit()
            return cursor
```

### asyncpg (PostgreSQL)

```python
import asyncpg

pool = await asyncpg.create_pool(dsn, min_size=2, max_size=10)
row = await pool.fetchval("SELECT count(*) FROM users WHERE guild_id = $1", guild_id)
```

---

## 10. Tasks & Background Loops

```python
from discord.ext import tasks

class BackgroundCog(commands.Cog):
    def __init__(self, bot: commands.Bot):
        self.bot = bot
        self.status_loop.start()

    def cog_unload(self):
        self.status_loop.cancel()

    @tasks.loop(minutes=5)
    async def status_loop(self):
        await self.bot.change_presence(
            activity=discord.Activity(type=discord.ActivityType.watching, name=f"{len(self.bot.guilds)} servers")
        )

    @status_loop.before_loop
    async def before_status(self):
        await self.bot.wait_until_ready()
```

---

## 11. Production Patterns

### Token Management

```python
import os
from dotenv import load_dotenv

load_dotenv()
TOKEN = os.getenv("DISCORD_TOKEN")
if not TOKEN:
    raise RuntimeError("DISCORD_TOKEN not set")
```

### Logging

```python
import logging
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)-8s %(name)s: %(message)s")
logging.getLogger("discord.http").setLevel(logging.WARNING)
logging.getLogger("discord.gateway").setLevel(logging.WARNING)
```

### Sharding (2500+ guilds)

```python
bot = commands.AutoShardedBot(command_prefix="!", intents=intents)
```

---

## 12. Common Pitfalls

1. **Forgetting `await bot.process_commands(message)`** in `on_message` -- prefix commands stop working
2. **Not deferring** long operations -- interaction fails after 3 seconds
3. **Syncing on every `on_ready`** -- hits rate limits; sync only on deploy
4. **Missing intents** in Developer Portal -- events never fire
5. **Ephemeral follow-ups need ephemeral defer** -- `defer(ephemeral=True)`
6. **Modal must be initial response** -- cannot send after deferring
7. **`interaction.response` is one-time** -- use `followup` after first response
