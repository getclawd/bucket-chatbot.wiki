# Running Telegram and Discord Together

---

## The command

```bash
python run_all.py
```

That is it. `run_all.py` starts whichever surfaces have tokens configured in `.env`:

| `BUCKET_TELEGRAM_TOKEN` | `BUCKET_DISCORD_TOKEN` | Result |
|---|---|---|
| set | set | Both surfaces, one shared memory |
| set | empty | Telegram only |
| empty | set | Discord only |
| empty | empty | Prints an error pointing at `.env.example`, exits 1 |

Expected startup output:

```
memory: off — disabled
polish: off — disabled
surfaces: telegram discord
```

The first two lines echo `Embedder.status()` and `Polisher.status()`, so this is also the quickest way to confirm whether your optional backends actually came up.

> [!CAUTION]
> **`run_all.py` is not a test runner.** The name suggests one, but it starts your bots. To run the test suite, see [Testing](Testing).

---

## Why one process

Two separate processes pointed at the same SQLite file would agree on what is *stored* and disagree on what can be *recalled*. Each would hold its own copy of the vector index in RAM, populated at startup, so neither would semantically recall anything the other learned until it was restarted.

```mermaid
flowchart TD
    subgraph GOOD["Supported: python run_all.py"]
        direction TB
        TG1["Telegram thread"] --> B1["One Bucket object<br/>one RLock, one vector index"]
        DC1["Discord event loop<br/>owns the main thread"] --> B1
        B1 --> DB1[("bucket.sqlite3")]
    end
    subgraph BAD["Not supported: two processes"]
        direction TB
        TG2["telegram_bot.py"] --> B2["Bucket A<br/>vector index A"]
        DC2["discord_bot.py"] --> B3["Bucket B<br/>vector index B"]
        B2 --> DB2[("bucket.sqlite3")]
        B3 --> DB2
        B2 -.->|"cannot see the other index"| B3
    end
```

The second arrangement is also blocked in practice: both entry points take the **same advisory lock** on `<database path>.lock`, so the second one refuses to start.

## How the threading works

```mermaid
sequenceDiagram
    participant Main as Main thread
    participant TG as Telegram thread
    participant Core as Bucket core
    participant DB as SQLite (WAL)

    Main->>Core: construct one Bucket
    Main->>TG: start daemon thread, long-polls getUpdates
    Main->>Main: discord.py client.run takes over the main thread
    TG->>Core: handle(text) — blocking
    Core->>Core: acquire RLock
    Core->>DB: read and write
    Core-->>TG: reply text
    Main->>Core: asyncio.to_thread(handle, text)
    Core->>Core: acquire RLock (waits if Telegram holds it)
    Core->>DB: read and write
    Core-->>Main: reply text
```

The rules, all verified in source:

- **One `Bucket` object is constructed in `main()`** and passed to both surfaces.
- **Discord owns the main thread**, because `discord.py` runs its own asyncio loop there. Telegram runs in a daemon thread named `telegram`.
- **`Bucket` holds a `threading.RLock`.** Everything touching the database or the vector index goes through it, so the two surfaces serialise cleanly.
- **Discord dispatches every blocking call through `asyncio.to_thread`**, so a slow embedding or LLM call never stalls the gateway.
- **SQLite is opened with `check_same_thread=False`**, `journal_mode=WAL` and `busy_timeout=5000`, so a second connection waits its turn instead of erroring.

`shared_memory_test.py` exercises exactly this: it proves a line taught through one surface is recallable from the other, and hammers one `Bucket` from two threads looking for races.

## Shared memory in practice

There is **one corpus**, not one per platform. A phrase your Discord server invents will come back out of the bot on Telegram, and vice versa.

```mermaid
flowchart LR
    A["Someone on Discord:<br/>a rock is a small quiet friend"] --> L["Learner"]
    L --> DB[("Shared corpus")]
    DB --> R["Brain"]
    R --> B["Later, on Telegram:<br/>a rock is a small quiet friend, obviously"]
```

> [!WARNING]
> **This is a privacy consequence, not just a feature.** Content typed in one community will be repeated to another. If your Telegram group and your Discord server are different sets of people, they are sharing a corpus. Run separate databases (`BUCKET_DB`) and separate processes if that is not what you want — see [Privacy-and-Security](Privacy-and-Security).

## Running genuinely separate bots

If you want two isolated corpora, give each its own database. The lock file is derived from `BUCKET_DB`, so different databases mean different locks and both processes can run:

```bash
BUCKET_DB=telegram.sqlite3 python telegram_bot.py
```

```bash
BUCKET_DB=discord.sqlite3 python discord_bot.py
```

Each will have its own vector index, its own factoids and its own inventory. They will not share anything.

## Conversation keys

Each surface tags conversations with an in-memory key: `tg:<chat_id>` for Telegram, `dc:<channel_id>` for Discord, `console` for the local REPL. These keys drive short-term context, pacing and repeat suppression.

> [!NOTE]
> **These keys never reach SQLite.** They exist only in the `_recent`, `_said`, `_last_utterance` and `_last_spoke` dictionaries on the live `Bucket` object and are lost on restart. The database has no chat or channel column. See [Privacy-and-Security](Privacy-and-Security).

A practical consequence: after a restart, Bucket may briefly repeat something it said just before the restart, because the no-repeat window was in memory only.

## Shutdown

`Ctrl-C` is handled. `run_all.py` catches `KeyboardInterrupt`, closes the database and releases the instance lock in a `finally` block, then prints:

```
bucket goes back in the cupboard.
```

The Telegram thread is a daemon, so it does not keep the process alive.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `No tokens configured.` and exit 1 | Neither token set | Set at least one in `.env` |
| `telegram: could not connect (…) — skipping` | `getMe` failed at startup | Bucket continues with Discord only. Check token and network |
| Only Discord starts, Telegram silent | Telegram thread died after startup | Check stderr for `[poll error]` lines; the loop retries with exponential backoff up to 60 s |
| `Another Bucket is already running (pid N)` | You already have `telegram_bot.py` or `discord_bot.py` running on the same database | Stop it, then use `run_all.py` instead of both |
| Repeated `HTTP 409` from Telegram | Another poller elsewhere is using the same bot token | See [Troubleshooting](Troubleshooting) |
| One platform recalls something the other taught only after a restart | You are running two processes, not `run_all.py` | Use `run_all.py` |
| Discord replies lag when the LLM is on | Expected under load; calls are off the loop but still serialised by the core lock | Lower `BUCKET_LLM_POLISH_RATE`, or use a faster model |

## Related pages

[Telegram-Setup](Telegram-Setup) · [Discord-Setup](Discord-Setup) · [Architecture](Architecture) · [Privacy-and-Security](Privacy-and-Security) · [Testing](Testing) · [Troubleshooting](Troubleshooting)

## Source references

`run_all.py` (`main`, `start_telegram`) · `bucket/core.py` (`Bucket.__init__` `_lock`, `handle`, `speak`) · `bucket/db.py` (`BucketDB.__init__` WAL and `busy_timeout`) · `bucket/lock.py` (`InstanceLock`) · `discord_bot.py` (`asyncio.to_thread` usage) · `shared_memory_test.py`
