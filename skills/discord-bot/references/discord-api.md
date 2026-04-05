# Discord API & Platform Reference

## Table of Contents

1. [Developer Portal Setup](#1-developer-portal-setup)
2. [OAuth2 & Bot Invite](#2-oauth2--bot-invite)
3. [API Concepts](#3-api-concepts)
4. [Rate Limits](#4-rate-limits)
5. [Message Limits](#5-message-limits)
6. [Slash Command Limits](#6-slash-command-limits)

---

## 1. Developer Portal Setup

### Create Application & Bot
1. https://discord.com/developers/applications -> New Application
2. Bot tab -> Add Bot
3. Copy token (shown only once)
4. Enable privileged intents as needed:
   - Presence Intent
   - Server Members Intent
   - Message Content Intent

### Required Permissions (typical bot)
- Send Messages
- Embed Links
- Attach Files
- Read Message History
- Use External Emojis
- Add Reactions
- Manage Messages (for moderation)
- Manage Roles (for role assignment)

---

## 2. OAuth2 & Bot Invite

### Invite URL Format
```
https://discord.com/api/oauth2/authorize?client_id=APP_ID&permissions=PERM_INT&scope=bot%20applications.commands
```

### Scopes
- `bot` - Bot user presence
- `applications.commands` - Slash commands (required for app_commands)

### Permission Integer Calculator
Use Developer Portal -> OAuth2 -> URL Generator to compute permission integer.

---

## 3. API Concepts

### Snowflakes
All Discord IDs are snowflakes (64-bit integers encoding timestamp + worker + process + increment).

```python
# Extract creation time from snowflake
import datetime
DISCORD_EPOCH = 1420070400000
timestamp_ms = (snowflake >> 22) + DISCORD_EPOCH
created_at = datetime.datetime.fromtimestamp(timestamp_ms / 1000, tz=datetime.timezone.utc)
```

### Gateway vs REST
- **Gateway (WebSocket)**: Real-time events (messages, presence, voice). discord.py manages this.
- **REST API**: CRUD operations (send message, ban user, create channel). discord.py wraps these.

### Caching
discord.py caches objects received via Gateway. If cache misses, fetch from REST:
```python
# Cached (may return None if not in cache)
member = guild.get_member(user_id)

# REST fetch (always hits API)
member = await guild.fetch_member(user_id)
```

---

## 4. Rate Limits

### Global
- 50 requests/second per bot

### Per-Route Examples
| Route | Limit |
|-------|-------|
| Send message | 5/5s per channel |
| Edit message | 5/5s per channel |
| Delete message | 5/1s per channel |
| Bulk delete | 1/1s per channel |
| Add reaction | 1/0.25s per channel |
| Ban user | 5/5s per guild |
| Edit member | 10/10s per guild |

discord.py handles rate limits automatically with built-in retry logic.

---

## 5. Message Limits

| Attribute | Limit |
|-----------|-------|
| Content length | 2000 characters |
| Embeds per message | 10 |
| Embed total size | 6000 characters |
| Embed title | 256 characters |
| Embed description | 4096 characters |
| Embed fields | 25 |
| Embed field name | 256 characters |
| Embed field value | 1024 characters |
| Embed footer text | 2048 characters |
| Embed author name | 256 characters |
| Files per message | 10 |
| File size (free) | 25 MB |
| File size (boost lv2) | 50 MB |
| File size (boost lv3) | 100 MB |
| Components (Action Rows) | 5 per message |
| Buttons per Action Row | 5 |
| Select options | 25 |

---

## 6. Slash Command Limits

| Resource | Limit |
|----------|-------|
| Global commands | 100 per app |
| Guild commands | 100 per app per guild |
| Command name | 1-32 characters, lowercase |
| Command description | 1-100 characters |
| Options per command | 25 |
| Option name | 1-32 characters |
| Option description | 1-100 characters |
| Choices per option | 25 |
| Subcommand groups | 1 nesting level |
| Autocomplete results | 25 |

### Command Sync Propagation
- **Global commands**: Up to 1 hour
- **Guild commands**: Instant
- **Recommended**: Use guild sync during development, global for production
