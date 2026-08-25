# Bucket — Self-Hosted Learning Chatbot for Telegram and Discord

**Bucket is a privacy-first, self-hosted Python chatbot that learns to talk by absorbing the conversations happening around it.** It runs on Telegram, on Discord, or on both at once out of a single shared memory, and it stores everything it learns in one local SQLite file on your own machine. There is no account, no hosted service, and no attribution metadata in its database.

It is a modern rebuild of Bucket, a learning chatbot that became notorious in 2008 — see [History](History) for what is actually documented about that, and what is not.

> [!NOTE]
> This wiki documents **tag `v1.0.1`** (commit `8df4965`) of [getclawd/bucket-chatbot](https://github.com/getclawd/bucket-chatbot). Every default, command and code path on these pages was read out of that source tree. See [Accuracy-Notes](Accuracy-Notes) for the exact baseline and for the places where the repository's own prose and its code disagree.

---

## What makes it different from an LLM chatbot

An LLM chatbot generates an answer. Bucket does not generate answers — **it recombines things people actually typed near it.**

```
Every word Bucket emits came from a message someone sent it.
```

That constraint is enforced in code, not by convention:

- The reply engine (`bucket/brain.py`) only ever selects, splices and trims stored text. It has no generative model of its own beyond an n-gram chain built from your corpus.
- The optional LLM layer (`bucket/llm.py`) is a **re-voicer**, not a writer. When `BUCKET_LLM_STRICT=1` (the default), any polished line containing a content word the engine never said is discarded and the raw line is used instead.

The result is a bot that is *semi*-coherent by construction: on-topic material in the wrong shape, delivered with total confidence.

| | Ordinary LLM chatbot | Bucket |
|---|---|---|
| Source of words | Model weights | Your group's own messages |
| Memory | Context window / vector store of documents | SQLite corpus that grows forever |
| Runs offline | Rarely | Yes — the engine and both chat clients are pure standard library |
| Sends your chat to a third party | Usually | Only if you opt in to an LLM or embedding backend |
| Gets funnier the more you use it | No | That is the entire design goal |

---

## Start here

| If you want to… | Go to |
|---|---|
| Talk to it locally in five minutes | [Getting-Started](Getting-Started) |
| Install it properly from a clean checkout | [Installation](Installation) |
| Understand every environment variable | [Configuration](Configuration) |
| Put it in a Telegram group | [Telegram-Setup](Telegram-Setup) |
| Put it in a Discord server | [Discord-Setup](Discord-Setup) |
| Run both platforms on one memory | [Running-Both-Platforms](Running-Both-Platforms) |
| Look up a command | [Commands](Commands) |
| Understand how it works inside | [Architecture](Architecture) |
| Know exactly what it stores | [Privacy-and-Security](Privacy-and-Security) |
| Fix something that is broken | [Troubleshooting](Troubleshooting) |

---

## How it fits together

```mermaid
flowchart TD
    TG["Telegram surface<br/>telegram_bot.py"] --> CORE
    DC["Discord surface<br/>discord_bot.py"] --> CORE
    CON["Local console<br/>console.py"] --> CORE
    CORE["Bucket core<br/>bucket/core.py"] --> LEARN["Learner<br/>bucket/learn.py"]
    LEARN --> DB[("SQLite corpus<br/>bucket.sqlite3")]
    CORE --> BRAIN["Brain — reply strategies<br/>bucket/brain.py"]
    DB --> BRAIN
    BRAIN --> POLISH{"Polish layer enabled?<br/>bucket/llm.py"}
    POLISH -->|"no — the default"| OUT["Reply"]
    POLISH -->|"yes"| GUARD{"Invented a word?"}
    GUARD -->|"yes — discard"| OUT
    GUARD -->|"no — keep"| OUT
    OUT --> DB
```

Every surface is deliberately thin. They translate a platform message into text, hand it to one shared `Bucket` object, and send back whatever comes out. All learning, recall, generation and policy lives in the `bucket/` package. See [Architecture](Architecture) for the detailed version.

---

## The short feature list

- **Learns from message content** with no topic filter — see [Learning-and-Memory](Learning-and-Memory)
- **SQLite storage** with WAL mode, safe for two surfaces in one process
- **Hybrid recall**: SQLite FTS5/BM25 lexical search blended with optional embedding-based semantic search
- **Order-2 Markov generation** with an order-1 backoff table
- **Factoid extraction** — turns `X is Y` sentences into queryable triples
- **Phrase mining** — learns your group's recurring 2–4 word verbal tics
- **Ten weighted reply strategies** — see [Response-Generation](Response-Generation)
- **A role-play inventory** it can be handed things for, and can put things down
- **Optional LLM polish** via Anthropic or Ollama, guarded against invention — see [LLM-Polish](LLM-Polish)
- **Blocked-name suppression** enforced at learning, reply and display time
- **15 standalone test scripts**, all runnable without a network — see [Testing](Testing)

---

## Who this is for

Python developers and self-hosting enthusiasts who want a Discord bot or Telegram bot that is genuinely *theirs*: one process, one file of state, no vendor. It is also a compact, readable reference implementation of a Markov chatbot with semantic recall, if that is what you came for.

It is **not** an assistant. It will not answer your questions correctly, and it is not trying to.

> [!WARNING]
> Bucket repeats what it is taught, to everyone, indefinitely. Read [Privacy-and-Security](Privacy-and-Security) before putting it in a group with people who have not agreed to that.

---

## Source references

| Claim on this page | Where it lives in the repository |
|---|---|
| Surfaces are thin, core holds the logic | `bucket/core.py`, `telegram_bot.py`, `discord_bot.py` |
| The engine never invents words | `bucket/brain.py` module docstring; `Brain.respond` |
| Strict polish guard | `bucket/llm.py` → `Polisher.invented_words`, `Polisher.polish` |
| Storage layout | `bucket/db.py` → `SCHEMA` |
| Defaults quoted anywhere in this wiki | `bucket/config.py` → `class Config` |

