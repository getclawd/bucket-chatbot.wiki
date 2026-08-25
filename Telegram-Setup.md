# Telegram Bot Setup

---

## 1. Create the bot

1. Message [@BotFather](https://t.me/BotFather) on Telegram and send `/newbot`.
2. Follow the prompts to pick a display name and a username.
3. Copy the token it gives you.

## 2. Configure

Put the token in `.env`:

```bash
BUCKET_TELEGRAM_TOKEN=123456:ABC-your-token-here
```

## 3. Disable privacy mode — this step is not optional for groups

Send BotFather `/setprivacy`, choose your bot, and select **Disable**.

> [!IMPORTANT]
> With privacy mode **enabled** (Telegram's default), a bot in a group only receives messages that name it, reply to it, or are commands. Bucket learns from ambient conversation, so with privacy mode on it will barely learn anything at all. Both `telegram_bot.py` and `.env.example` call this out explicitly.

This setting does not affect direct messages, where the bot always receives everything.

## 4. Set your admin IDs

```bash
BUCKET_ADMIN_IDS=123456789
```

Space- or comma-separated for several admins. These are **numeric Telegram user IDs**, not usernames. Any entry that is not all digits is silently dropped by the parser.

> [!WARNING]
> **If `BUCKET_ADMIN_IDS` is empty, `/forget`, `/chattiness` and `/wipe` are disabled for everyone.** This fail-closed behaviour was introduced in v1.0.1 and is enforced by `bucket.auth.is_admin`, which returns `False` for an empty allowlist. The bot prints a warning to stderr at startup when no admins are configured. Set this before putting the bot in a public group.

## 5. Run

```bash
python telegram_bot.py
```

Expected startup output:

```
telegram: published 7 commands (+3 admin)
bucket is awake as @your_bot_username
polish layer: off — disabled
chattiness: 0.18  |  learning: on
ctrl-c to stop
```

The `(+3 admin)` suffix only appears when `BUCKET_ADMIN_IDS` is non-empty.

## 6. Invite it and talk to it

Add the bot to a group, or message it directly. It replies:

- **always** in a direct message
- **always** when a message replies to one of its messages
- **always** when a message contains its name (`BUCKET_NAME`, default `bucket`) as a whole word, or `@its_username`
- **otherwise** on its own rhythm — see [Configuration](Configuration)

---

## What gets registered on your bot's profile

On every start, `register_ui()` publishes the command menu and profile text through the Bot API. This is cosmetic: if any of these calls fail, the error is printed to stderr and the bot starts anyway.

| API method | What it sets |
|---|---|
| `setMyCommands` (default scope) | The 7 public commands, visible to everyone |
| `setMyCommands` (per-admin chat scope) | The 10 admin commands, in each admin's private chat only |
| `setMyShortDescription` | A one-line description |
| `setMyDescription` | The longer "what I am" text shown before a chat starts |

Registering admin commands only into admin private chats keeps `/wipe` out of everyone else's autocomplete menu.

## What Bucket learns from a Telegram message

`message_text()` deliberately reads more than the `text` field, because a group chat is mostly not plain text:

| Source | Field read |
|---|---|
| Ordinary text | `message.text` |
| Photo, GIF, video captions | `message.caption` |
| Stickers | `message.sticker.emoji` |
| Polls | `message.poll.question` plus every option's text |
| Quoted text in a reply | `message.quote.text` |

All parts are joined with spaces and learned as one line.

## Message flow

```mermaid
flowchart TD
    POLL["getUpdates long poll<br/>45 s, offset persisted in meta"] --> UPD{"message or<br/>edited_message?"}
    UPD -->|"neither"| SKIP["Ignored"]
    UPD -->|"yes"| TXT["message_text: text, caption,<br/>sticker emoji, poll, quote"]
    TXT --> EMPTY{"Empty after join?"}
    EMPTY -->|"yes"| SKIP
    EMPTY -->|"no"| CMD{"Starts with a slash?"}
    CMD -->|"recognised command"| RUN["Run it, reply, stop"]
    CMD -->|"unrecognised"| CHAT
    CMD -->|"not a command"| CHAT["Bucket.handle"]
    CHAT --> LEARN["Learn from it"]
    LEARN --> SPEAK{"should_speak?"}
    SPEAK -->|"no"| DONE["Nothing sent"]
    SPEAK -->|"yes"| SEND["sendMessage, as a reply<br/>chunked at 4000 characters"]
```

Two details worth knowing:

- **An unrecognised `/command` falls through and is treated as ordinary chatter** — it gets learned from, and may get a reply. `handle_command` returns `False` and the handler continues. The same is true of `/stats@some_other_bot` in a group, which is correctly identified as not addressed to this bot.
- **The update offset is persisted** in the `meta` table under `telegram_offset`, so a restart does not replay old messages.

## Commands

See [Commands](Commands) for the full cross-surface table. On Telegram:

| Command | Access |
|---|---|
| `/help`, `/start` | everyone |
| `/stats` | everyone |
| `/literal <thing>` | everyone |
| `/who <thing>` | everyone |
| `/recall <text>` | everyone |
| `/inventory` | everyone |
| `/say <text>` | everyone |
| `/forget <thing>` | admin only |
| `/chattiness <0-1>` | admin only |
| `/wipe confirm` | admin only, two-step |

Non-admins attempting an admin command receive the single word `no`.

## Running only one instance

Telegram permits exactly one poller per bot token. A second one makes both fail with HTTP 409 forever, and neither makes progress. Bucket guards this two ways:

1. **An OS advisory lock** on `<database path>.lock`, taken at startup. A second process refuses to start and prints how to find the first.
2. **A 409 handler** in the poll loop that prints a plain explanation once, then waits 15 seconds between retries rather than fighting.

See [Troubleshooting](Troubleshooting).

---

## Known issues on this surface

| Issue | Effect | Tracking |
|---|---|---|
| Editing a message is handled like a new message | Editing an old message can trigger another reply, and an edited message beginning with a slash can execute a command | [#13](https://github.com/getclawd/bucket-chatbot/issues/13) |
| `message_reaction` is requested in `allowed_updates` but never handled | Reaction updates are fetched and discarded — harmless, but wasted | Verified in `telegram_bot.py`; no open issue found |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `No bot token found.` and exit 1 | `BUCKET_TELEGRAM_TOKEN` unset or empty | Set it in `.env` at the repository root |
| Bot is silent in a group but works in DMs | Privacy mode is enabled | BotFather → `/setprivacy` → **Disable**, then remove and re-add the bot to the group |
| Admin commands reply `no` | `BUCKET_ADMIN_IDS` empty, or your numeric ID is not in it | Add your numeric user ID and restart |
| `HTTP 409` repeating in the log | Another process is polling the same token | Stop the other process; see [Troubleshooting](Troubleshooting) |
| `Another Bucket is already running (pid N)` | The instance lock is held | Stop pid N, or point `BUCKET_DB` at a different database |
| `telegram: could not publish the command menu` | A `setMyCommands`/`setMyDescription` call failed | Cosmetic only — the bot is running. Usually a transient network error |
| It replies too often or too rarely | Pacing settings | Tune `BUCKET_CHATTINESS`, or use `/chattiness` live |
| It learns almost nothing in a group | Privacy mode, or `BUCKET_LEARN=0` | Check both |

## Related pages

[Discord-Setup](Discord-Setup) · [Running-Both-Platforms](Running-Both-Platforms) · [Commands](Commands) · [Configuration](Configuration) · [Privacy-and-Security](Privacy-and-Security) · [Troubleshooting](Troubleshooting)

## Source references

`telegram_bot.py` (`main`, `BucketBot.run`, `handle_update`, `handle_command`, `register_ui`, `message_text`, `TelegramClient`) · `bucket/auth.py` (`is_admin`) · `bucket/lock.py` · `bucket/config.py` (`TELEGRAM_TOKEN`, `ADMIN_IDS`) · `.env.example` · `access_test.py`
