# Configuration Reference — Every Bucket Environment Variable

---

## How configuration is loaded

```mermaid
flowchart LR
    ENVFILE[".env beside the<br/>repository root"] -->|"os.environ.setdefault"| ENVIRON["Process environment"]
    REALENV["Variables already exported<br/>in your shell"] --> ENVIRON
    ENVIRON -->|"read once, at import time"| CFG["class Config<br/>bucket/config.py"]
    CFG --> APP["Every module<br/>imports the same instance"]
```

Four things follow from that diagram, and all four bite people:

1. **A real environment variable wins over `.env`.** `_load_dotenv()` uses `os.environ.setdefault`, so anything already exported in your shell is *not* overridden by the file. The comment in the source says so explicitly.
2. **Configuration is read exactly once, when `bucket.config` is first imported.** The values live in the body of `class Config`, which executes at import. Changing an environment variable after import has no effect. This is why every test script sets `os.environ[...]` *before* the `from bucket import ...` line.
3. **`.env` is looked for at the repository root**, computed as `Path(__file__).resolve().parent.parent` from `bucket/config.py`. Running a script from another directory does not move it.
4. **A malformed number silently falls back to the default.** `_get_int` and `_get_float` catch `ValueError` and return the default. `BUCKET_CHATTINESS=banana` gives you `0.18`, with no warning.

### `.env` file format

Parsed by hand, not by a library. Per line: blanks and lines beginning with `#` are skipped, lines without `=` are skipped, the key is everything before the first `=`, and the value is stripped of whitespace and then of one layer of matching single or double quotes.

There is no interpolation, no multi-line value, and no `export` keyword support.

---

## Identity

| Variable | Default | Valid values | If omitted |
|---|---|---|---|
| `BUCKET_NAME` | `bucket` | Any single word | Bucket answers to "bucket". **The value is lowercased** by `_get(...).lower()`. This name drives address detection, the inventory grammar, and salutation stripping. |
| `BUCKET_DB` | `<repo root>/bucket.sqlite3` | Any writable path | The database is created beside the code. Parent directories are created automatically. The instance lock file is always `<this path>.lock`. |

## Behaviour and pacing

| Variable | Default | Valid values | If omitted |
|---|---|---|---|
| `BUCKET_CHATTINESS` | `0.18` | Float `0`–`1` | Roughly an 18% chance of speaking uninvited, before the modifiers below. **This one is special:** a value set at runtime with `/chattiness` is written to the `meta` table and reloaded on the next start, overriding the environment. |
| `BUCKET_MIN_GAP` | `25.0` | Seconds | After an *uninvited* reply, Bucket stays silent in that conversation for 25 s. Being addressed directly is never rate limited. |
| `BUCKET_FOLLOWUP_WINDOW` | `150.0` | Seconds | For 150 s after it speaks, its chance is multiplied by the boost below. |
| `BUCKET_FOLLOWUP_BOOST` | `2.5` | Multiplier | Inside the follow-up window the effective chance is `CHATTINESS × 2.5`, capped at 1.0. |
| `BUCKET_INVENTORY_SIZE` | `12` | Integer | Taking a 13th item drops a random existing one to make room. |
| `BUCKET_OBSESSION_THRESHOLD` | `3` | Integer | A line repeated at Bucket 3+ times becomes eligible for the `obsession` strategy. |
| `BUCKET_NO_REPEAT_WINDOW` | `6` | Integer | The last 6 lines said in a conversation by anyone — Bucket included — are suppressed as replies. **`0` disables suppression**, and the code special-cases that value because `del list[:-0]` would otherwise trim nothing and grow forever. |
| `BUCKET_LEARN` | `1` | `0`, `false`, `no` are off; anything else is on | Bucket learns from message content. Set to `0` to freeze the corpus: it keeps talking, it stops absorbing. |
| `BUCKET_MAX_LEARN_WORDS` | `55` | Integer | Messages longer than 55 tokens are treated as pastes and are not learned at all. **Not present in `.env.example`.** |
| `BUCKET_MAX_REPLY_WORDS` | `40` | Integer | Every reply is truncated to 40 words after polish. **Not present in `.env.example`.** |
| `BUCKET_SEED` | `1` | `0`, `false`, `no` are off | The starter corpus loads once on a fresh database — 40 entries in `SEED_LINES`, 38 distinct after dedupe. Turning it off also marks the database as seeded, so `/wipe` will not reintroduce it. **Not present in `.env.example`.** |

### How the pacing numbers combine

```
addressed directly (DM, reply, or name in the text)  -> always replies
otherwise, and less than MIN_GAP since it last spoke -> never replies
otherwise, within FOLLOWUP_WINDOW of speaking        -> chance = CHATTINESS x FOLLOWUP_BOOST
otherwise                                            -> chance = CHATTINESS
```

Source: `bucket/core.py` → `Bucket.should_speak`. Only *uninvited* replies start the quiet period; a direct answer does not.

## LLM polish layer

Fully optional. See [LLM-Polish](LLM-Polish) for what it does and why the strict guard matters.

| Variable | Default | Valid values | If omitted |
|---|---|---|---|
| `BUCKET_LLM_BACKEND` | `none` | `none`, `anthropic`, `ollama` (also `off` and empty are treated as disabled) | No polish. The raw engine output is sent. An unrecognised value disables the layer with the reason `unknown backend '…'`. |
| `BUCKET_LLM_MODEL` | *(empty)* | Model identifier | **Anthropic:** falls back to `claude-opus-5`. **Ollama:** auto-detects and uses the *first* model reported by `/api/tags`. Naming a model Ollama does not have disables the layer with a reason listing what it does have. |
| `BUCKET_LLM_TIMEOUT` | `45.0` | Seconds | Generous on purpose — the source notes local reasoning models can take 10 s+ per line. |
| `BUCKET_LLM_POLISH_RATE` | `1.0` | Float `0`–`1` | Every reply is polished. `0.5` gives a mix of raw and smoothed lines. |
| `BUCKET_LLM_STRICT` | `1` | `0`, `false`, `no` are off | Any polished line introducing a content word the engine never said is discarded. **The `.env.example` comment is blunt about turning it off: "Setting this to 0 gives you an LLM chatbot, not Bucket."** |
| `BUCKET_OLLAMA_URL` | `http://localhost:11434` | Base URL | Shared by the polish backend *and* the embedding backend. |
| `ANTHROPIC_API_KEY` | *(unset)* | API key | Read by the `anthropic` SDK, **not** by Bucket's own config. The code constructs `anthropic.Anthropic(timeout=…)` with no explicit key and the comment says not to pass one, so the SDK resolves `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, or a CLI auth profile. |

> [!IMPORTANT]
> Enabling `BUCKET_LLM_BACKEND=anthropic` sends the raw reply text and the user's message to Anthropic's API. This is the one configuration that moves conversation content off your machine to a third party. See [Privacy-and-Security](Privacy-and-Security).

## Semantic memory

| Variable | Default | Valid values | If omitted |
|---|---|---|---|
| `BUCKET_EMBED_BACKEND` | `ollama` | `ollama`, `none` (also `off` and empty disable) | **On by default.** Bucket probes Ollama at startup with a 3-second timeout and, if it cannot reach it, silently falls back to word-based recall. |
| `BUCKET_EMBED_MODEL` | `nomic-embed-text` | Any Ollama embedding model | Ollama reports `nomic-embed-text:latest` for a `nomic-embed-text` pull; the probe matches on the part before the colon and then adopts the full tag. |
| `BUCKET_EMBED_TIMEOUT` | `30.0` | Seconds | Applies to embedding calls, not to the 3-second startup probe, which is hard-coded. |
| `BUCKET_SEMANTIC_WEIGHT` | `0.65` | Float `0`–`1`, clamped | 65% of the blended score comes from meaning, 35% from literal word overlap. Values outside `0`–`1` are clamped in `Brain._candidates`. |

> [!NOTE]
> Vector compatibility is decided **by dimension only** — `unvectorized()` re-embeds a row whose stored `dim` differs from the current model's. Two different models with the same dimension are treated as interchangeable. This is a known limitation tracked as [issue #10](https://github.com/getclawd/bucket-chatbot/issues/10).

## Lexical recall

| Variable | Default | Valid values | If omitted |
|---|---|---|---|
| `BUCKET_FTS` | `1` | `0`, `false`, `no` are off | SQLite FTS5 with BM25 ranking and porter stemming. Silently ignored if this SQLite build has no FTS5. Setting `0` reverts to the hand-rolled sqrt-IDF scan over `word_index`/`words`. |
| `BUCKET_RECALL_HALF_LIFE` | `0.0` | Days; `0` disables | **Recency decay is off by default.** With a positive value, a line twice that old scores a quarter as much. |
| `BUCKET_RECALL_OVERFETCH` | `3` | Integer ≥ 1 | Each retrieval source fetches `limit × 3` candidates before blending and reranking, because reranking can only reorder what retrieval found. |

The project measured the FTS5 swap rather than assuming it. `lexical_test.py` reports mean precision@3 of **0.667** for the IDF scan versus **0.889** for BM25 — a result reproduced during this wiki's QA pass. Most of that gain is porter stemming, not BM25 ranking.

## Blocked names

| Variable | Default | Valid values | If omitted |
|---|---|---|---|
| `BUCKET_BLOCKED_NAMES` | *(empty)* | Comma- or space-separated handles | No names are suppressed. `DEFAULT_BLOCKED` in `bucket/blocklist.py` **ships empty on purpose**, so this variable is the only place blocked handles are configured. |

Matching is whole-token and case-insensitive, on a tokenizer that keeps underscores and digits so `oldname_7` survives as one token. `pengu` is blocked; `penguin` is not. Pick whole handles, not common words — blocking a pronoun makes much of your corpus unsayable.

> [!WARNING]
> Adding a name here stops it entering the chain, phrases and factoids **from now on**, and stops it being said or displayed. It does not retroactively clean a corpus. Run `python scrub_legacy.py --apply` for that. See [Privacy-and-Security](Privacy-and-Security).

## Telegram

| Variable | Default | Valid values | If omitted |
|---|---|---|---|
| `BUCKET_TELEGRAM_TOKEN` | *(empty)* | BotFather token | `telegram_bot.py` prints setup instructions and exits with status 1. `run_all.py` simply does not start the Telegram surface. |
| `BUCKET_ADMIN_IDS` | *(empty)* | Numeric Telegram user IDs, space- or comma-separated | **`/forget`, `/chattiness` and `/wipe` are disabled for everyone.** This is fail-closed by design, added in v1.0.1. A startup warning is printed to stderr. |

Only tokens passing `str.isdigit()` are parsed, so any non-numeric entry is silently dropped rather than raising. See [Telegram-Setup](Telegram-Setup).

## Discord

| Variable | Default | Valid values | If omitted |
|---|---|---|---|
| `BUCKET_DISCORD_TOKEN` | *(empty)* | Bot token | `discord_bot.py` prints setup instructions and exits with status 1. `run_all.py` does not start the Discord surface. |
| `BUCKET_DISCORD_ADMIN_IDS` | *(empty)* | Numeric Discord user IDs | **`!forget`, `!chattiness` and `!wipe` are disabled for everyone.** Discord IDs are a separate namespace from Telegram's — you must set both lists. |

See [Discord-Setup](Discord-Setup).

---

## Settings that exist in code but not in `.env.example`

Three real settings are missing from the shipped example file. They work, they are documented above, and the omission is recorded in [Accuracy-Notes](Accuracy-Notes):

- `BUCKET_MAX_LEARN_WORDS` (default `55`)
- `BUCKET_MAX_REPLY_WORDS` (default `40`)
- `BUCKET_SEED` (default `1`)

`BUCKET_MAX_LEARN_WORDS` and `BUCKET_MAX_REPLY_WORDS` *are* described in the README's "Keeping the corpus clean" section; `BUCKET_SEED` is described in `bucket/seed.py` and used by several test scripts and by the CI workflow.

## Turning the chaos down

Levers that need no code changes, in increasing order of severity:

- `BUCKET_CHATTINESS=0` — only speaks when spoken to
- `BUCKET_LLM_STRICT=1` — keep it on; it is what stops the bot becoming a generic assistant
- `/literal <thing>` — audit what it believes before deciding
- `/forget <thing>` — surgical removal of one subject's facts
- `BUCKET_LEARN=0` — freeze the database entirely
- `/wipe confirm` — start over, irreversibly

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| A setting in `.env` appears to be ignored | The same variable is exported in your shell, and real environment wins | `unset` it, or change it in the shell instead |
| A numeric setting reverts to its default | The value failed `int()`/`float()` and was silently discarded | Check for stray quotes, units, or a trailing comment on the same line |
| Changing `.env` mid-run does nothing | Config is read once at import | Restart the process |
| `/chattiness` value survives an env change | Runtime chattiness is persisted in the `meta` table and reloaded at start | Set it again with `/chattiness`, or clear the `chattiness` row |
| `.env` not found | Config looks beside the repository root only | Put `.env` next to `README.md`, not next to the script you launched |
| Admin commands answer `no` | The relevant admin ID list is empty or does not include you | Set `BUCKET_ADMIN_IDS` / `BUCKET_DISCORD_ADMIN_IDS` and restart |

## Related pages

[Installation](Installation) · [Commands](Commands) · [Learning-and-Memory](Learning-and-Memory) · [LLM-Polish](LLM-Polish) · [Privacy-and-Security](Privacy-and-Security) · [Accuracy-Notes](Accuracy-Notes)

## Source references

`bucket/config.py` (`class Config`, `_load_dotenv`, `_get`, `_get_int`, `_get_float`) · `.env.example` · `bucket/core.py` (`should_speak`, `cmd_chattiness`, `_note_said`) · `bucket/brain.py` (`_candidates`, `_rerank`) · `bucket/db.py` (`_init_fts`, `lexical_search`) · `bucket/blocklist.py` · `bucket/auth.py` · `lexical_test.py`
