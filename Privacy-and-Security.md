# Privacy, Data Handling and Security Boundaries

---

## The honest one-paragraph summary

Bucket is **content-only, not anonymous**. Its database stores every line it hears, with no username, author, chat ID or alias attached — that is a real, enforced schema property. But **the content itself is retained indefinitely and repeated back to everyone**, and people's names typed into a message are message content like any other. Bucket is privacy-first in its *data model*. It is not a confidentiality tool, and calling it "fully private" would be wrong.

> [!CAUTION]
> **Bucket will repeat what it is taught, to everyone, indefinitely.** If you run it on Telegram and Discord together, content typed in one community is recombined and said in the other. `/literal` is the only way to audit what it believes. A wipe is not reversible.

---

## What is stored

Everything lives in one SQLite file at `BUCKET_DB` (default `bucket.sqlite3` beside the code).

| Stored | Not stored |
|---|---|
| Message text, deduplicated, with a repeat count and a timestamp | Usernames or display names |
| Prompt→reply adjacency between stored lines | Message authors |
| n-gram transition counts | Channel, chat or server IDs |
| `subject / verb / object` factoid triples | Inventory givers |
| Recurring 2–4 word phrases | Any alias or identity-resolution map |
| Inventory items and their active flag | Platform account IDs of any kind |
| Optional embeddings of utterances and facts | Message IDs (except one Telegram update offset, see below) |
| `meta`: `seeded`, `chattiness`, `telegram_offset`, `fts_version`, `privacy_schema` | Attribution vectors of any kind |

You can verify the absence yourself — the full schema is a single `SCHEMA` constant in `bucket/db.py`, and `privacy_test.py` asserts the property.

> [!NOTE]
> **`telegram_offset` is a Telegram update sequence number, not a chat identifier.** It exists so a restart does not replay old messages.

### The legacy migration

Databases created by earlier, pre-release versions of this codebase did carry identity columns. `_migrate_privacy()` runs on every open and, if it finds an `author`/`chat` column on `utterances`, an `author` on `factoids`, a `giver` on `inventory`, or an `aliases` table, it **rebuilds those tables without the columns and drops `aliases` entirely**, then records `privacy_schema=1`.

This is a physical rebuild — `CREATE`, `INSERT … SELECT`, `DROP`, `RENAME` — not a nulling-out, so the old values are actually removed from the table. The alias table is dropped outright, because alias relationships were an identity-resolution feature that could expose a map of real names.

> [!NOTE]
> A rebuild removes data from the tables. It does not by itself guarantee the bytes are gone from the file's free pages. `prune_seed.py` runs `VACUUM`; the migration does not. If you are handing a database file to someone else, run `VACUUM` yourself, or better, do not hand over the database at all.

## What is kept only in memory

The surfaces need *some* notion of "which conversation is this" for pacing and short-term context. They use an opaque key — `tg:<chat_id>`, `dc:<channel_id>`, or `console`.

**That key never reaches SQLite.** It exists only as a dictionary key on the live `Bucket` object:

| Structure | Holds | Lost on restart |
|---|---|---|
| `_recent` | Last 3 turns per conversation, for context widening | yes |
| `_said` | Last `NO_REPEAT_WINDOW` lines per conversation, for repeat suppression | yes |
| `_last_utterance` | The last stored utterance id per conversation, for pair chaining | yes |
| `_last_spoke` | When it last spoke uninvited per conversation, for pacing | yes |

The adapters also **transiently inspect platform IDs** — to ignore messages from bots, to detect a reply to the bot, and to check the admin allowlist. None of those values are persisted.

## What leaves your machine

```mermaid
flowchart TD
    subgraph LOCAL["Your machine"]
        CORE["Bucket engine"]
        DB[("bucket.sqlite3")]
        OLL["Ollama<br/>localhost:11434"]
    end
    subgraph ALWAYS["Required by the platform you chose"]
        TGAPI["Telegram Bot API"]
        DCAPI["Discord Gateway"]
    end
    subgraph OPTIN["Opt-in only"]
        ANT["Anthropic API"]
    end

    TGAPI <-->|"messages in, replies out"| CORE
    DCAPI <-->|"messages in, replies out"| CORE
    CORE --> DB
    CORE -->|"BUCKET_EMBED_BACKEND=ollama<br/>on by default"| OLL
    CORE -->|"BUCKET_LLM_BACKEND=ollama"| OLL
    CORE -->|"BUCKET_LLM_BACKEND=anthropic<br/>OFF by default"| ANT
```

| Destination | What is sent | Default | Notes |
|---|---|---|---|
| **Telegram** | Incoming messages and outgoing replies | On if you set a token | Unavoidable for a Telegram bot. Telegram already has these messages |
| **Discord** | Incoming messages and outgoing replies | On if you set a token | Same |
| **Ollama** (`BUCKET_OLLAMA_URL`) | Message text to embed; raw reply plus user message when polishing | **Embeddings on by default** | Defaults to `localhost`. It does not leave the machine **unless you point this at a remote host** |
| **Anthropic API** | The raw engine line **and the user's message text**, per polished reply | **Off** | The only default-off third party. Requires `BUCKET_LLM_BACKEND=anthropic` and the `anthropic` package |

> [!IMPORTANT]
> **`BUCKET_EMBED_BACKEND` defaults to `ollama`, which means embedding is on by default.** That is a local call in the default configuration, but it is a network call to whatever `BUCKET_OLLAMA_URL` points at. Set `BUCKET_EMBED_BACKEND=none` if you want a process that makes no outbound calls except to the chat platform itself.

## Blocked names

Any corpus drawn from a real community contains handles belonging to people who never agreed to be quoted by a bot in a different room. `bucket/blocklist.py` addresses that specific problem — and only that one.

`BUCKET_BLOCKED_NAMES` is the **only** place blocked handles are configured. `DEFAULT_BLOCKED` ships empty on purpose: which handles matter is a fact about your corpus, and hardcoding a list would also publish the exact names the feature exists to keep unpublished.

Three enforcement points, because any one alone leaks:

```mermaid
flowchart LR
    IN["Incoming message"] --> L{"Contains a<br/>blocked name?"}
    L -->|"yes"| STORED["Stored so /recall and /literal<br/>can still show it — but never<br/>learned from: no chain, no phrases,<br/>no factoids, no pairs, no items"]
    L -->|"no"| LEARNED["Learned normally"]
    CAND["Candidate reply"] --> R{"Contains a<br/>blocked name?"}
    R -->|"yes"| REJECT["Rejected outright.<br/>No fallback to this line"]
    R -->|"no"| OK["Eligible"]
    CMD["/literal, /recall output"] --> D["redact: name replaced<br/>with [redacted]"]
```

The reply guard is **not** redundant with the learning guard: a name already in the corpus can be repeated by a present-day message, and because the database keeps no provenance, matching has to be on the message text itself.

**Matching is whole-token and case-insensitive**, on a tokenizer that keeps underscores and digits so `oldname_7` survives as one token. `pengu` is blocked; `penguin` is not. Substring matching would silently eat innocent words.

> [!WARNING]
> **Adding a name is not retroactive.** It stops new learning and stops the name being said or displayed, but the chain edges, phrases and factoids already built from earlier lines survive. Run `python scrub_legacy.py --apply` to purge those.

### Known redaction gap

`Bucket.cmd_who` does **not** call `redact()`, unlike `cmd_literal` and `cmd_recall`. A blocked name occupying the subject position of a fact can therefore be printed by `/who`. Found by reading the code for this wiki; no corresponding open issue in the public tracker at the baseline. See [Accuracy-Notes](Accuracy-Notes).

## Deleting things

| Tool | Removes | Leaves behind |
|---|---|---|
| `/forget <subject>` | Factoids for that subject | **Utterances, chain edges, phrases, vectors — Bucket can still say it** ([issue #12](https://github.com/getclawd/bucket-chatbot/issues/12)) |
| `scrub_legacy.py --apply` | Chain edges, phrases and factoids containing a blocked name; re-mines phrases from what is left | Utterances, deliberately — the corpus flavour stays, only the names stop coming out |
| `clean_corpus.py --apply` | Utterances that look like machine output, plus their word index, vectors and pairs | Their n-gram transitions ([Accuracy-Notes](Accuracy-Notes)) |
| `prune_seed.py --apply` | The seed corpus across five tables, including unwinding its chain edges; runs `VACUUM` | Nothing of the seed |
| `/wipe confirm` | Every table | Reloads the seed unless `BUCKET_SEED=0`. **Irreversible** |
| Delete the `.sqlite3` file | Everything | Also any `-wal`, `-shm` and `.bak` files sitting next to it |

`scrub_legacy.py` **verifies rather than assumes**: after applying, it recounts blocked names in the chain, phrases and factoids and exits non-zero if any remain.

---

## Security boundaries

### Administrative access

Fail-closed since v1.0.1, enforced in one seven-line helper:

- An **empty allowlist denies everyone**. `is_admin` requires `isinstance(user_id, int)` and membership.
- Telegram and Discord IDs are **separate namespaces**; both lists must be set.
- Both surfaces warn on stderr at startup when no admins are configured.
- Denied users receive `no`.
- `access_test.py` is a regression test for exactly this.

> [!WARNING]
> **The console has no authorization at all.** `/forget` and `/wipe` run for whoever has the terminal. That is a deliberate local-operator boundary — but it means shell access to the host equals full destructive access to the corpus, as does read access to the `.sqlite3` file.

### Single-instance guard

An OS advisory lock on `<database path>.lock` (`msvcrt.locking` on Windows, `fcntl.flock` on POSIX). It prevents two processes corrupting each other's state and prevents the Telegram HTTP 409 deadlock. It is **not** a security control, and on a platform with neither primitive available it is skipped rather than enforced.

### What is not implemented

Stated plainly so nobody assumes otherwise:

- **No encryption at rest.** The corpus is a plain SQLite file.
- **No authentication on the database.** Filesystem permissions are the only control.
- **No rate limiting per user**, only global pacing.
- **No audit log** of who ran an admin command.
- **No `SECURITY.md` and no published vulnerability-disclosure policy** at the baseline.
- **No per-source or per-channel learning controls.** Learning is global: `BUCKET_LEARN` is on or off.
- **No provenance tracking**, which is also why some deletions cannot be targeted. Proposed upstream in [issue #15](https://github.com/getclawd/bucket-chatbot/issues/15).

### Input handling

- **SQL:** all queries use parameter binding. The few dynamically built statements interpolate only generated `?` placeholder lists and, in one `stats()` helper, hardcoded table names — never user text.
- **FTS5:** free-form input is sanitized into an OR-joined, phrase-quoted MATCH expression, and a malformed MATCH degrades to the non-FTS path rather than raising.
- **Regex:** the bot's own name is `re.escape`d wherever it is interpolated into a pattern.
- **Telegram:** unrecognised `/commands` fall through to ordinary chat handling, so a typo becomes corpus content. **Edited messages are handled like new messages, so an edit can trigger a reply or execute a command** — [issue #13](https://github.com/getclawd/bucket-chatbot/issues/13).
- **Discord:** edits go to `learn_only()`, which cannot execute commands. Messages from bots are ignored.

---

## Before you share a folder

> [!CAUTION]
> `.gitignore` keeps `.env`, `*.sqlite3*`, `*.bak`, `*.lock`, `__pycache__/` and `.venv/` out of **commits**. Git does not stop any of them entering a **ZIP archive** of the folder.

Before sharing an archive, confirm it contains no:

- [ ] `.env` or `.env.*` backups
- [ ] `bucket.sqlite3`, `-wal`, `-shm`, or `.bak` files
- [ ] `.lock` files
- [ ] `__pycache__/` or `.venv/`
- [ ] editor or agent settings directories

A fresh clone starts with the privacy-first schema and no corpus.

## Operating a public bot responsibly

- Set `BUCKET_ADMIN_IDS` and `BUCKET_DISCORD_ADMIN_IDS` **before** inviting the bot anywhere.
- Tell the room it learns. People behave differently when they know.
- Audit with `/literal` and `/recall` regularly.
- Set `BUCKET_BLOCKED_NAMES` for anyone who asks not to be quoted, then run `scrub_legacy.py --apply`.
- Back up `bucket.sqlite3` before any destructive operation.
- Consider separate databases per community rather than one shared corpus.
- It runs on your token, so its output is yours, and the platform's terms of service apply to it exactly as to anything else you run there.

## Reporting a security issue

There is **no `SECURITY.md` and no documented disclosure process** in the repository at the baseline. In its absence, the only channels that demonstrably exist are the [issue tracker](https://github.com/getclawd/bucket-chatbot/issues) — public, so unsuitable for an unpatched vulnerability — and contacting the repository owner directly through GitHub. See [CONTRIBUTING](CONTRIBUTING).

## Related pages

[Configuration](Configuration) · [Architecture](Architecture) · [Commands](Commands) · [LLM-Polish](LLM-Polish) · [Development](Development) · [Roadmap](Roadmap) · [Accuracy-Notes](Accuracy-Notes)

## Source references

`bucket/db.py` (`SCHEMA`, `_migrate_privacy`, `wipe`, `forget`) · `bucket/blocklist.py` · `bucket/core.py` (`redact`, `cmd_who`, `_note_turn`, `_note_said`) · `bucket/learn.py` (blocked-name guard in `ingest`) · `bucket/brain.py` (`BLOCKED.blocks` in `respond`, `_safe_last_resort`) · `bucket/auth.py` · `bucket/lock.py` · `bucket/llm.py` (`_call_anthropic`) · `bucket/embed.py` · `scrub_legacy.py` · `clean_corpus.py` · `prune_seed.py` · `privacy_test.py` · `blocklist_test.py` · `access_test.py` · `.gitignore` · README "Privacy and public release"
