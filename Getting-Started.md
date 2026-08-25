# Getting Started with Bucket

---

## 1. Clone and run

```bash
git clone https://github.com/getclawd/bucket-chatbot.git
```

```bash
cd bucket-chatbot
```

```bash
python console.py
```

That is the whole install for local use. No `pip install` is required for the console: `numpy` and `discord.py` are only needed for semantic recall and the Discord surface respectively (see [Installation](Installation)).

## 2. What you should see

`console.py` prints a banner, then the status of the optional layers, then a prompt:

```
  ___
 |   |   b u c k e t
 |   |   type /help for commands, /quit to leave
 \___/

polish layer: off — disabled
database: C:\path\to\bucket-chatbot\bucket.sqlite3

you>
```

`polish layer: off — disabled` is correct and expected — `BUCKET_LLM_BACKEND` defaults to `none`. See [LLM-Polish](LLM-Polish) if you want to turn it on.

If `BUCKET_EMBED_BACKEND` is left at its default of `ollama` and you do not have Ollama running, you may see a short pause on startup while it probes, then it silently falls back to word-based recall. That is a supported configuration, not an error. To skip the probe entirely, set `BUCKET_EMBED_BACKEND=none`.

> [!NOTE]
> On first run a starter corpus is loaded so the bot is not mute: 40 entries in `SEED_LINES`, which dedupe to the 38 stored utterances you will see in `/stats`. It is scaffolding, not personality, and real conversation displaces it quickly. See `bucket/seed.py` and [Learning-and-Memory](Learning-and-Memory).

## 3. Teach it something

Everything you type that is not a `/command` is both **learned from** and **replied to**.

```
you> a rock is a small quiet friend
you> a rock is a small quiet friend
you> gives bucket a rock
```

Now inspect what it took from that:

```
you> /literal a rock
```

Verified output from a fresh database after exactly those three lines:

```
a rock:
  is a small quiet friend  (x2)
mentioned in:
  a rock is a small quiet friend
  gives bucket a rock
  a rock is a are you doing
```

Three things happened there, and they are three different subsystems:

1. **Factoid extraction** parsed `a rock is a small quiet friend` into the triple `(a rock, is, a small quiet friend)` and counted it twice because you said it twice.
2. **Inventory parsing** recognised `gives bucket a rock` as a directional event and took the rock.
3. The third "mentioned in" line is **Bucket's own reply** being stored back into the corpus — this is the feedback loop that lets a phrase snowball into an obsession.

Check the inventory:

```
you> /inventory
i am carrying: rock
```

## 4. See what it knows

```
you> /stats
```

Verified output on a freshly seeded database with embeddings and polish disabled:

```
utterances: 38
pairs: 37
factoids: 7
transitions: 413
vocabulary: 91
inventory: 0
vectors: 0
phrases: 35
memory: off — disabled
polish: off — disabled
chattiness: 0.18
learning: on
```

Each of those counters is a table in `bucket.sqlite3`. [Architecture](Architecture) explains what each one is for.

## 5. See *why* it said something

`/recall` is the single most useful debugging command in the project. It shows you exactly what the memory retrieved for a query, and how strongly, using the same code path the replies use.

```
you> /recall rock
```

## 6. Start over if you like

```
you> /wipe
wipe everything? [y/N] y
```

> [!CAUTION]
> `/wipe` destroys the entire corpus and cannot be undone. On a fresh install that costs you nothing. On a bot that has been running in a group for months, it is irreversible — back up `bucket.sqlite3` first.

---

## Where to go next

| Next step | Page |
|---|---|
| Install dependencies for semantic recall or Discord | [Installation](Installation) |
| Change how it behaves | [Configuration](Configuration) |
| Put it in a Telegram group | [Telegram-Setup](Telegram-Setup) |
| Put it in a Discord server | [Discord-Setup](Discord-Setup) |
| Full command reference for all three surfaces | [Commands](Commands) |
| Understand the reply strategies | [Response-Generation](Response-Generation) |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `SyntaxError` on startup | Python older than 3.10 — the code uses `X \| None` annotations evaluated at definition time | Upgrade to Python 3.10+ ([Installation](Installation)) |
| Long pause before the prompt appears | Embedder probing Ollama at `http://localhost:11434` with a 3-second timeout | Set `BUCKET_EMBED_BACKEND=none`, or start Ollama |
| `memory: off — ollama unreachable…` in `/stats` | Expected when Ollama is not running | Harmless. See [Learning-and-Memory](Learning-and-Memory) |
| It replies with seed filler constantly | The starter corpus is still most of the database | Keep talking to it, or see `prune_seed.py` in [Development](Development) |
| `/who` reports "no such command" | `/who` is not implemented in the console — only on Telegram and Discord | See [Commands](Commands) |

## Source references

| Detail | Source |
|---|---|
| Console banner, prompt, command list | `console.py` → `BANNER`, `HELP`, `main()` |
| Seed corpus contents and load-once flag | `bucket/seed.py` → `SEED_LINES`, `load_seed()` |
| `/stats` counters | `bucket/db.py` → `BucketDB.stats()`; `bucket/core.py` → `Bucket.cmd_stats()` |
| `/literal` output shape | `bucket/core.py` → `Bucket.cmd_literal()` |
| Inventory event grammar | `bucket/learn.py` → `parse_inventory_event()` |
