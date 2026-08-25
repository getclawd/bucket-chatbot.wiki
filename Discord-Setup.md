# Discord Bot Setup

```bash
python -m pip install -r requirements.txt
```

`requirements.txt` pins `discord.py==2.7.1`.

---

## 1. Create the application and bot

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications) and click **New Application**.
2. Open **Bot** → **Reset Token**, and copy the token.
3. Open **Bot** → **Privileged Gateway Intents** and enable **MESSAGE CONTENT INTENT**.

> [!IMPORTANT]
> **The message content intent is mandatory.** `BucketDiscordClient.__init__` sets `intents.message_content = True`. Without the portal toggle to match, Discord delivers empty message bodies, Bucket learns nothing, and it will look broken rather than erroring. Both `discord_bot.py` and `.env.example` state this.

## 2. Invite it to your server

**OAuth2** → **URL Generator**:

- **Scopes:** `bot`
- **Bot Permissions:** `Send Messages`, `Read Message History`

Open the generated URL and pick a server. Those are exactly the two permissions the setup instructions in `discord_bot.py` list.

## 3. Configure

```bash
BUCKET_DISCORD_TOKEN=your-discord-bot-token
BUCKET_DISCORD_ADMIN_IDS=123456789012345678
```

> [!WARNING]
> **Discord user IDs are a different namespace from Telegram's.** Setting `BUCKET_ADMIN_IDS` does nothing for Discord. If `BUCKET_DISCORD_ADMIN_IDS` is empty, `!forget`, `!chattiness` and `!wipe` are disabled for everyone — the same fail-closed policy, enforced by the same `bucket.auth.is_admin` helper. A warning is printed on connect.

To get your numeric ID, enable Developer Mode in Discord's settings, then right-click your name and choose Copy User ID.

## 4. Run

```bash
python discord_bot.py
```

Expected output on success:

```
discord: connected as YourBot#1234 (123456789012345678)
```

If no admins are configured, a warning follows it on stderr.

---

## How it decides to reply

Bucket always replies when:

- the channel is a DM (`discord.DMChannel`)
- the message **@mentions** the bot
- the message is a **reply** to one of the bot's messages
- the message text contains the bot's name (`BUCKET_NAME`, default `bucket`) as a whole word

Otherwise it uses the same pacing rules as every other surface — see [Configuration](Configuration).

Messages from **any** bot, including itself, are ignored outright (`message.author.bot`).

## What Bucket learns from a Discord message

`message_text()` reads three sources:

| Source | Field |
|---|---|
| Ordinary text | `message.content` |
| Stickers | each sticker's `name` |
| Embeds | each embed's `title` and `description`, truncated to 400 characters each |

> [!NOTE]
> Discord expands posted links into embeds with a title and description, so **link embeds are how Bucket picks up vocabulary from pages people share.** If you do not want that, the only lever at the baseline is `BUCKET_LEARN=0`, which disables all learning. There is no per-source learning switch.

## Message flow

```mermaid
flowchart TD
    MSG["on_message"] --> BOT{"Author is a bot?"}
    BOT -->|"yes"| DROP["Ignored"]
    BOT -->|"no"| TXT["message_text: content,<br/>sticker names, embed title and description"]
    TXT --> EMPTY{"Empty?"}
    EMPTY -->|"yes"| DROP
    EMPTY -->|"no"| PFX{"Starts with ! or / ?"}
    PFX -->|"recognised command"| RUN["Run it off the event loop"]
    PFX -->|"unrecognised"| CHAT
    PFX -->|"no prefix"| CHAT["asyncio.to_thread<br/>Bucket.handle"]
    CHAT --> REPLY{"Reply produced?"}
    REPLY -->|"no"| DONE["Nothing sent"]
    REPLY -->|"yes"| SEND["channel.send, as a reply<br/>chunked at 1900 characters"]
    EDIT["on_message_edit"] --> LEARNONLY["Bucket.learn_only<br/>learns, never replies"]
```

Two things this diagram is showing on purpose:

- **Everything blocking runs off the event loop.** SQLite, embedding calls and LLM calls are dispatched through `asyncio.to_thread`, so a slow model does not stall the gateway connection.
- **Edits are handled differently from Telegram's.** Discord edits go to `learn_only()`, which absorbs the text without considering a reply and without running commands. That is the safer behaviour of the two surfaces.

## Commands

Discord accepts **either `!` or `/` as a prefix** (`PREFIXES = ("!", "/")`). The documented style is `!`.

| Command | Access |
|---|---|
| `!help`, `!start`, `!bucket` | everyone |
| `!stats` | everyone |
| `!literal <thing>` | everyone |
| `!who <thing>` | everyone |
| `!recall <text>` | everyone |
| `!inventory` | everyone |
| `!say <text>` | everyone |
| `!forget <thing>` | admin only |
| `!chattiness <0-1>` | admin only |
| `!wipe confirm` | admin only, two-step |

Non-admins attempting an admin command receive `no`.

> [!NOTE]
> These are **prefix commands, not Discord slash commands.** Bucket does not register application commands with Discord, so typing `/stats` will not autocomplete in the Discord UI — it is simply parsed as text by the bot. See [Commands](Commands).

## Message length

Discord's hard limit is 2000 characters; Bucket chunks at 1900 (`MAX_MESSAGE`). Only the first chunk is sent as a reply to the triggering message. A failed send logs `discord: send failed: …` to stderr and stops sending the remaining chunks rather than raising.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `discord.py is not installed. run: pip install discord.py` | Missing dependency | `python -m pip install -r requirements.txt` |
| `No Discord token found.` and exit 1 | `BUCKET_DISCORD_TOKEN` unset | Set it in `.env` |
| Bot connects but never learns or replies | **MESSAGE CONTENT INTENT is off** | Enable it in the Developer Portal, then restart the bot |
| `PrivilegedIntentsRequired` on startup | Same cause, surfaced as an exception by `discord.py` | Same fix |
| Bot is in the server but cannot post | Missing `Send Messages` in that channel | Fix channel permissions, or re-invite with the documented scopes |
| Admin commands reply `no` | `BUCKET_DISCORD_ADMIN_IDS` empty or missing your ID | Add your numeric Discord user ID and restart |
| It replies to another bot | It should not — bot authors are filtered | Verify the other account is flagged as a bot by Discord |
| `Another Bucket is already running` | Instance lock held by another process using the same database | See [Troubleshooting](Troubleshooting) |
| Long replies arrive split in two | Expected — 1900-character chunking | None needed |

## Related pages

[Telegram-Setup](Telegram-Setup) · [Running-Both-Platforms](Running-Both-Platforms) · [Commands](Commands) · [Configuration](Configuration) · [Privacy-and-Security](Privacy-and-Security) · [Troubleshooting](Troubleshooting)

## Source references

`discord_bot.py` (`main`, `build_client`, `BucketDiscordClient`, `on_message`, `on_message_edit`, `handle_command`, `message_text`, `send`, `PREFIXES`, `MAX_MESSAGE`) · `bucket/auth.py` (`is_admin`) · `bucket/core.py` (`learn_only`) · `bucket/config.py` (`DISCORD_TOKEN`, `DISCORD_ADMIN_IDS`) · `requirements.txt` · `.env.example`
