# Installing Bucket from a Clean Checkout
---

## Requirements at a glance

| Requirement | Needed for | Verified source |
|---|---|---|
| **Python 3.10+** | Everything | CI matrix in `.github/workflows/tests.yml` tests 3.10, 3.11, 3.12, 3.13; README states "Needs Python 3.10+" |
| **`numpy`** | Semantic recall only | `requirements.txt`; `bucket/embed.py` disables embeddings if the import fails |
| **`discord.py`** | The Discord surface only | `requirements.txt`; `discord_bot.py` exits with a message if the import fails |
| **`anthropic`** | The Anthropic polish backend only | `requirements-optional.txt` |
| **Ollama** | Local embeddings and/or the local polish backend | External service, not a Python package |
| **SQLite with FTS5** | The faster lexical recall path | Compiled into most CPython builds; falls back automatically if absent |

> [!NOTE]
> **The engine, the Telegram client and the Ollama backends use only the Python standard library.** That is stated in the header of `requirements.txt` and holds in the code: `telegram_bot.py` talks to the Bot API with `urllib`, and `bucket/embed.py` and `bucket/llm.py` talk to Ollama with `urllib`. You can run Bucket on Telegram with nothing installed at all.

## 1. Clone

```bash
git clone https://github.com/getclawd/bucket-chatbot.git
```

```bash
cd bucket-chatbot
```

> [!IMPORTANT]
> `main` is the public-release line. `experimental-development` exists for unreleased features and the README explicitly states it "is not a supported release target". Clone `main` unless you know why you want otherwise.

## 2. Install dependencies

### Minimal — Telegram and console only

Nothing to install. Skip to [Configuration](Configuration).

### Recommended — everything except the Anthropic backend

```bash
python -m pip install -r requirements.txt
```

The pinned contents of `requirements.txt` at the baseline:

| Package | Pin | Condition |
|---|---|---|
| `numpy` | `2.5.1` | `python_version >= "3.12"` |
| `numpy` | `1.26.4` | `python_version < "3.12"` |
| `discord.py` | `2.7.1` | always |

The split NumPy pin is deliberate: the file's own comment records that NumPy 2.5 requires Python 3.12+, so the 3.10/3.11 line stays on the last release that supports it.

### Optional — the Anthropic polish backend

```bash
python -m pip install -r requirements-optional.txt
```

That file pins `anthropic==0.119.0`, and its comment says to install it "only when `BUCKET_LLM_BACKEND=anthropic` is enabled". See [LLM-Polish](LLM-Polish).

### Using a virtual environment

Recommended but not required. On Windows:

```bash
python -m venv .venv
```

```bash
.venv\Scripts\activate
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

`.gitignore` already excludes `.venv/` and `venv/`.

## 3. Optional — install Ollama for local semantic recall

Bucket's semantic memory calls a local [Ollama](https://ollama.com) server. The embedding backend and the local polish backend are optional and independent of each other.

```bash
ollama pull nomic-embed-text
```

The README records the download as roughly 274 MB. The default model name is `nomic-embed-text` (`BUCKET_EMBED_MODEL`) and the default endpoint is `http://localhost:11434` (`BUCKET_OLLAMA_URL`).

> [!NOTE]
> Ollama runs on your own machine. Enabling the embedding backend sends message text to that local process — it does not leave your machine unless you point `BUCKET_OLLAMA_URL` at a remote host. See [Privacy-and-Security](Privacy-and-Security).

## 4. Create your configuration

On Linux or macOS:

```bash
cp .env.example .env
```

On Windows:

```bash
copy .env.example .env
```

Then edit `.env`. Every variable, its verified default, and what happens when you omit it is documented on [Configuration](Configuration).

> [!WARNING]
> `.env` holds bot tokens. `.gitignore` excludes `.env` and `.env.*` while re-including `.env.example`, so Git will not commit it — but Git does not stop it from being swept into a ZIP archive. See [Privacy-and-Security](Privacy-and-Security).

## 5. Verify the install

Run the fastest end-to-end check. It uses a temporary database and needs no network:

```bash
python smoke_test.py
```

To run the whole suite the way CI does, see [Testing](Testing).

> [!CAUTION]
> **`run_all.py` is not a test runner.** Despite the name, it starts the Telegram and Discord surfaces together in one process. Running it with tokens configured will put your bot online.

## 6. First run

```bash
python console.py
```

See [Getting-Started](Getting-Started) for what to expect.

---

## What degrades, and how

Every optional piece fails soft. Verified in code:

| Missing piece | Behaviour | Where enforced |
|---|---|---|
| `numpy` not installed | `Embedder.available` stays `False` with reason `numpy not installed (pip install numpy)`; recall falls back to lexical only | `bucket/embed.py` → `Embedder.__init__` |
| Ollama not running | Reason becomes `ollama unreachable at <url>: …`; recall falls back to lexical only | `bucket/embed.py` → `Embedder._probe` |
| Embedding model not pulled | Reason becomes `model '…' not pulled (ollama pull …)` | `bucket/embed.py` → `Embedder._probe` |
| `discord.py` not installed | `discord_bot.py` prints an install hint and exits with status 1 | `discord_bot.py` → `main()` |
| `anthropic` not installed | Polish layer reports `anthropic package not installed`, stays off, raw engine output is used | `bucket/llm.py` → `Polisher._init_anthropic` |
| SQLite built without FTS5 | `BucketDB._init_fts()` returns `False`; lexical recall uses the hand-rolled IDF scan | `bucket/db.py` → `_init_fts`, `lexical_search` |
| LLM call fails or times out | The exception is swallowed and the raw engine line is returned | `bucket/llm.py` → `Polisher.polish` |

**Nothing in that table stops the bot from replying.** That is the design.

## Platform notes

| Platform | Note |
|---|---|
| **Windows** | The single-instance lock uses `msvcrt.locking`; the lock-conflict message prints PowerShell commands for finding the other process. Verified in `bucket/lock.py`. |
| **Linux / macOS** | The same lock uses `fcntl.flock`. Same file: `<database path>.lock`. |
| **Any platform with neither** | `InstanceLock.acquire()` returns `True` rather than blocking startup — the guard is skipped, not enforced. |

## Verified environment

The maintainers of this wiki executed all 15 test scripts from a clean copy of the baseline tree on **Python 3.14.6, NumPy 2.5.1, discord.py 2.7.1, SQLite 3.50.4 (FTS5 present)**, on Windows 11, with `BUCKET_EMBED_BACKEND=none` and `BUCKET_LLM_BACKEND=none`. All 15 passed. Python 3.14 is outside the project's own CI matrix, so treat that as an additional data point rather than a supported target. Details in [QA](QA).

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `SyntaxError` in a type hint | Python older than 3.10 | Install Python 3.10+ |
| `ModuleNotFoundError: No module named 'bucket'` | Running a script from outside the repository root | `cd` into the clone; the scripts import the local `bucket/` package |
| `ModuleNotFoundError: No module named 'discord'` | `discord.py` not installed | `python -m pip install -r requirements.txt` |
| NumPy wheel fails to build on 3.10/3.11 | Pip resolved the 3.12+ pin | Use the provided `requirements.txt`, which pins per Python version |
| Startup hangs ~3 s every time | Ollama probe timing out | Set `BUCKET_EMBED_BACKEND=none` |
| `Another Bucket is already running` | The advisory lock is held by another process | See [Troubleshooting](Troubleshooting) |

## Related pages

[Configuration](Configuration) · [Getting-Started](Getting-Started) · [Telegram-Setup](Telegram-Setup) · [Discord-Setup](Discord-Setup) · [Testing](Testing) · [Troubleshooting](Troubleshooting)

## Source references

`requirements.txt` · `requirements-optional.txt` · `.github/workflows/tests.yml` · `bucket/embed.py` · `bucket/llm.py` · `bucket/db.py` (`_init_fts`) · `bucket/lock.py` · `discord_bot.py` (`main`) · `.gitignore`
