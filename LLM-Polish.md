# The Optional LLM Polish Layer

---

## What it is, in one line

**The engine decides *what* Bucket says. This layer only decides how it comes out of its mouth.**

It re-voices raw engine output without adding meaning, knowledge or coherence. It is off by default (`BUCKET_LLM_BACKEND=none`), and if it fails, times out, refuses, or is unconfigured, the raw engine line is returned unchanged. **The bot never depends on it.**

```mermaid
flowchart TD
    RAW["Raw engine reply<br/>the the bucket is a container for things you did not want"] --> ON{"Backend configured<br/>and available?"}
    ON -->|"no"| PASS["Send raw"]
    ON -->|"yes"| RATE{"random > POLISH_RATE?"}
    RATE -->|"yes"| PASS
    RATE -->|"no"| CALL["Call Anthropic or Ollama"]
    CALL --> FAIL{"Exception or timeout?"}
    FAIL -->|"yes"| PASS
    FAIL -->|"no"| CLEAN["_clean: strip think tags, arrows,<br/>preamble, quotes — keep one line"]
    CLEAN --> SANE{"Empty, or over 400 chars?"}
    SANE -->|"yes"| REJ["rejected++, send raw"]
    SANE -->|"no"| STRICT{"LLM_STRICT on?"}
    STRICT -->|"no"| USE["Send polished"]
    STRICT -->|"yes"| INV{"Any invented content word?"}
    INV -->|"yes"| REJ
    INV -->|"no"| USE
```

Note that **every path leads to a valid reply.** There is no branch where a failing LLM mutes the bot.

## The invention guard

This is the load-bearing part of the design. Without it, a language model asked to tidy a line will quietly start *answering the user*, and Bucket becomes a generic assistant wearing a costume.

`invented_words(raw, out)` returns the content words in the polished output that were not in the raw line. If that list is non-empty and `BUCKET_LLM_STRICT=1`, the polished line is discarded.

Comparison is deliberately forgiving in three ways, so it rejects *invention* rather than *rewording*:

| Allowance | Why |
|---|---|
| **Contractions expanded on both sides** | `i'm` → `i am` should not count as inventing "am" |
| **Crude suffix stemming** | `carry` and `carrying` are one word. Suffixes stripped: `ings`, `ing`, `edly`, `ed`, `ies`, `es`, `s`, `ly`, only when at least 3 characters remain |
| **A `FUNCTION_WORDS` allowlist** | Grammatical glue the model may legitimately add while rearranging — the standard stopword set plus `am`, `will`, `would`, `could`, `about`, `into`, `than`, `there`, `here`, `now`, `still`, `again`, `all`, `any`, `some`, `every`, `more`, `most`, `up`, `down`, `out`, `off`, `over`, `under`, `back`, `away` and contraction fragments |

Single-character words are also ignored.

### The example the prompt itself uses

```
raw:  the the bucket is a container for things you did not want to talk about
good: the bucket is a container for things you did not want to talk about
BAD:  i think a bucket is a vessel used for holding unwanted items
```

The bad one fails because `think`, `vessel`, `used`, `holding`, `unwanted` and `items` were invented. As the system prompt puts it, that is the only mistake that matters.

`polish_test.py` covers this guard with a table of raw/candidate pairs and the expected verdict.

> [!WARNING]
> **`BUCKET_LLM_STRICT=0` changes what the project is.** `.env.example` states it plainly: "Setting this to 0 gives you an LLM chatbot, not Bucket." There is no middle setting; use `BUCKET_LLM_POLISH_RATE` if you want a mix of raw and smoothed lines instead.

### A known limitation of the guard

The check is **vocabulary-based, not meaning-based.** A model can reorder or delete words to reverse a claim's polarity or modality — dropping a `not`, or turning `might` into `will` — without introducing any new word, and the guard will pass it. This is tracked upstream as [issue #9](https://github.com/getclawd/bucket-chatbot/issues/9), which is open at the baseline.

---

## Backends

### `none` — the default

Nothing is called. `/stats` reports `polish: off — disabled`.

### `ollama` — local, private

```bash
BUCKET_LLM_BACKEND=ollama
BUCKET_LLM_MODEL=llama3.1:8b
BUCKET_OLLAMA_URL=http://localhost:11434
```

- On startup it queries `/api/tags`. If Ollama is unreachable, or has no models pulled, the layer stays off with a reason visible in `/stats`.
- **If `BUCKET_LLM_MODEL` is empty it auto-detects** — whatever model Ollama lists first is used, on the grounds that what is already on the machine beats a hardcoded default.
- Naming a model Ollama does not have disables the layer with a reason listing what it does have.

> [!TIP]
> **Prefer a non-reasoning model.** `.env.example` recommends `llama3.1:8b`, `qwen2.5:7b` or `gemma3:4b`, and notes reasoning models are slow here and break character more often.

Two implementation details worth knowing:

- Calls go to `/api/chat`, **not** `/api/generate`. On reasoning models (qwen3, deepseek-r1) `generate` ignores the `think` field and burns the whole token budget on a `<think>` block, returning empty every time.
- The request sets `"think": false`. Older Ollama builds reject that field outright, so a `HTTPError` triggers one retry with the field removed.

### `anthropic` — hosted

```bash
BUCKET_LLM_BACKEND=anthropic
```

```bash
python -m pip install -r requirements-optional.txt
```

- Requires the `anthropic` package (pinned at `0.119.0`). Without it, the layer stays off with `anthropic package not installed`.
- **The model defaults to `claude-opus-5`** when `BUCKET_LLM_MODEL` is empty.
- **The API key is never read by Bucket's own config.** The client is constructed as `anthropic.Anthropic(timeout=…)` with no explicit key, and the source comment says not to pass one — the SDK resolves `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, or a CLI auth profile itself.
- Requests set `max_tokens=300`, thinking disabled and effort low, because this is a one-line rewrite where latency matters more than reasoning depth. If the model rejects those two parameters, the call is retried without them.
- A response whose `stop_reason` is `refusal` is treated as an empty result, so the raw line is used.

> [!IMPORTANT]
> **This is the one configuration that sends conversation content to a third party.** Each polished reply sends the raw engine line *and the user's message text* to Anthropic's API. See [Privacy-and-Security](Privacy-and-Security) before enabling it on a corpus drawn from other people's chat.

---

## Output cleaning

Models add things that are not the line. `_clean()` strips, in order:

1. `<think>…</think>` / `<thinking>…</thinking>` blocks
2. Any remaining short `<tag>`
3. Blank lines
4. Anything before an arrow (`->`, `-->`, `→`, `=>`), because some models show their working as `before -> after`
5. A `Here's the line:` style preamble, when the first line ends in `:` and another line follows
6. Surrounding quotes and backticks

What survives is one line.

## Watching it work

`/stats` reports the layer's health, and the ratio is the thing to watch:

```
polish: ollama (llama3.1:8b), 12/40 rejected as invented (last: vessel, holding, items)
```

> [!TIP]
> **If `rejected` is most of `polished`, the model is ignoring the brief and is better turned off.** That is the source's own advice, and the counter exists for exactly this judgement. The last few invented words are shown so you can see *how* it is failing.

## Tuning

| Goal | Setting |
|---|---|
| A mix of raw and smoothed lines | `BUCKET_LLM_POLISH_RATE=0.5` |
| Slow local model, avoid timeouts | Raise `BUCKET_LLM_TIMEOUT` (default 45 s) |
| Keep everything local | `BUCKET_LLM_BACKEND=ollama` |
| Turn it off entirely | `BUCKET_LLM_BACKEND=none` |

## Troubleshooting

| Symptom | `/stats` shows | Fix |
|---|---|---|
| Layer never runs | `off — disabled` | `BUCKET_LLM_BACKEND` is `none`, `off`, or empty |
| | `off — unknown backend 'x'` | Use exactly `none`, `anthropic` or `ollama` |
| | `off — anthropic package not installed` | `pip install -r requirements-optional.txt` |
| | `off — ollama unreachable at …` | Start Ollama, or fix `BUCKET_OLLAMA_URL` |
| | `off — ollama has no models pulled` | `ollama pull llama3.1:8b` |
| | `off — ollama has no model 'x' (has: …)` | Use one of the listed names, exactly as listed |
| Almost everything rejected | high `rejected/polished` | Switch to a non-reasoning model, or turn the layer off |
| Replies got slow | — | Local reasoning model; switch model or lower `POLISH_RATE` |
| Empty replies from Ollama | — | A reasoning model burning the budget on `<think>`; the code already uses `/api/chat` and `think: false`, so switch model |
| Bot answers your question sensibly | — | `BUCKET_LLM_STRICT` is off. Set it to `1` |
| Anthropic backend silently inert | `off — anthropic client init failed: …` | Check that a key or auth profile is available to the SDK |

## Related pages

[Configuration](Configuration) · [Response-Generation](Response-Generation) · [Privacy-and-Security](Privacy-and-Security) · [Testing](Testing) · [Roadmap](Roadmap)

## Source references

`bucket/llm.py` (`Polisher.polish`, `invented_words`, `_vocabulary`, `_stem`, `_clean`, `_call_anthropic`, `_call_ollama`, `_ollama_chat`, `_init_anthropic`, `_init_ollama`, `status`, `SYSTEM`, `USER_TEMPLATE`, `CONTRACTIONS`, `FUNCTION_WORDS`) · `bucket/core.py` (`speak`) · `bucket/config.py` (LLM settings) · `.env.example` · `requirements-optional.txt` · `polish_test.py`
