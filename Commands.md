# Command Reference and Authorization

---

## Command availability by surface

The three surfaces do **not** expose the same set. This table was built by reading each surface's dispatcher, not the help text.

| Command | Telegram | Discord | Console | Admin gated? |
|---|---|---|---|---|
| Help | `/help`, `/start` | `!help`, `!start`, `!bucket` | `/help` | no |
| Stats | `/stats` | `!stats` | `/stats` | no |
| Literal | `/literal <thing>` | `!literal <thing>` | `/literal <thing>` | no |
| Who | `/who <thing>` | `!who <thing>` | **not available** | no |
| Recall | `/recall <text>` | `!recall <text>` | `/recall <text>` | no |
| Inventory | `/inventory` | `!inventory` | `/inventory` | no |
| Say | `/say <text>` | `!say <text>` | `/say <text>` | no |
| Forget | `/forget <thing>` | `!forget <thing>` | `/forget <thing>` | **chat surfaces only** |
| Chattiness | `/chattiness <0-1>` | `!chattiness <0-1>` | **not available** | **yes** |
| Wipe | `/wipe confirm` | `!wipe confirm` | `/wipe` (y/N prompt) | **chat surfaces only** |
| Quit | — | — | `/quit`, `/exit`, `/q` | n/a |

> [!NOTE]
> **Discord accepts `!` or `/` as a prefix.** Both are in `PREFIXES`. These are prefix commands parsed from message text, not registered Discord slash commands, so `/stats` will not autocomplete in Discord's UI.
>
> **Telegram supports `/command@botusername`.** In a group, `/stats@some_other_bot` is correctly ignored by this bot.

## Authorization model

```mermaid
flowchart TD
    IN["Command received"] --> WHO{"Which surface?"}
    WHO -->|"Console"| LOCAL["No gate — whoever has<br/>the terminal has full control"]
    WHO -->|"Telegram"| TGA{"sender id in<br/>BUCKET_ADMIN_IDS?"}
    WHO -->|"Discord"| DCA{"author id in<br/>BUCKET_DISCORD_ADMIN_IDS?"}
    TGA -->|"no"| DENY["Reply: no"]
    DCA -->|"no"| DENY
    TGA -->|"yes"| RUN["Run the command"]
    DCA -->|"yes"| RUN
    LOCAL --> RUN
```

The whole policy lives in one seven-line helper so a new surface cannot reintroduce a fail-open check:

```python
def is_admin(user_id: object, allowed_ids: frozenset[int]) -> bool:
    return isinstance(user_id, int) and user_id in allowed_ids
```

Three consequences:

1. **An empty allowlist denies everyone.** This is fail-closed, added in v1.0.1, and covered by `access_test.py`.
2. **Telegram and Discord IDs are separate namespaces.** You must populate both `BUCKET_ADMIN_IDS` and `BUCKET_DISCORD_ADMIN_IDS`.
3. **The console has no gate at all** for `/forget` and `/wipe`. That is a deliberate local-operator boundary, not an oversight — but it means terminal access equals full destructive access. See [Privacy-and-Security](Privacy-and-Security).

Denied users get the single word `no`.

---

## Command details

### `/stats` — what it knows

No arguments. Prints one line per table counter, then the status of the optional layers.

Verified output on a freshly seeded database with both optional backends disabled:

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

| Counter | Table | Meaning |
|---|---|---|
| `utterances` | `utterances` | Distinct lines it has stored |
| `pairs` | `pairs` | Prompt→reply adjacency edges |
| `factoids` | `factoids` | Distinct `subject / verb / object` triples |
| `transitions` | `chain` | n-gram edges, order 1 and order 2 combined |
| `vocabulary` | `words` | Distinct content words with a document frequency |
| `inventory` | `inventory` | Items currently carried |
| `vectors` | `vectors` | Utterances with an embedding |
| `phrases` | `phrases` | Phrases said **two or more times** — not the raw row count |

The `polish:` line also reports the rejection ratio once the layer has run. If `rejected` is most of `polished`, the model is ignoring the brief and is better turned off — see [LLM-Polish](LLM-Polish).

### `/literal <thing>` — exactly what it believes

Reports parsed facts **and** raw mentions, because the two are different things. The Markov chain generates from utterance text, so Bucket can freely say a name it holds no fact about; reporting facts alone made it deny things it had demonstrably just said.

Verified output after teaching a fresh bot `a rock is a small quiet friend` twice and `gives bucket a rock`:

```
a rock:
  is a small quiet friend  (x2)
mentioned in:
  a rock is a small quiet friend
  gives bucket a rock
  a rock is a are you doing
```

If it has facts, they are listed first, capped at 20 with an "... and N more" line. If it has no facts but does have mentions, the header becomes `no facts about <thing>, but i've heard it said:`. If it has neither: `i don't know anything about <thing>`.

Blocked names are redacted from this output, including the subject you typed.

### `/who <thing>` — reverse lookup

Searches the **object** side of the facts. `/who is dead` finds subjects whose predicate matches, rather than facts about a subject called "dead".

- Matches with a SQL `LIKE` against `verb || ' ' || object` and against `object` alone
- Returns at most 12 distinct subjects, one predicate each
- Empty argument returns `who what`
- No matches returns `nobody i know of <thing>`

> [!WARNING]
> `/who` output is **not** run through the redaction filter, unlike `/literal` and `/recall`. `Bucket.cmd_who` never calls `self.redact()`, so a blocked name occupying the subject position can be printed. This was found by reading the code for this wiki and has no corresponding open issue in the public tracker at the baseline. See [Accuracy-Notes](Accuracy-Notes).

### `/recall <text>` — why it said that

The single most useful debugging command. Runs both retrieval halves on your text and prints what came back with scores, using the same code path replies use.

```
recall for: rock
  semantic:
    (nothing)
  lexical:
    2.646  a rock is a small quiet friend
```

The `semantic:` block shows `(nothing)` when the embedding backend is off. Scores from the two halves are **not comparable in absolute terms** — the brain normalises each to 0–1 before blending. Lines are truncated to 70 characters and redacted.

### `/inventory` — what it is carrying

No arguments. Either `i'm not carrying anything` or `i am carrying: ` followed by a comma-separated list in the order items were taken.

Items are handled through role-play in ordinary conversation, not through commands:

| You type | Effect |
|---|---|
| `gives bucket a rock` | Takes the rock |
| `gives a rock to bucket` | Takes the rock |
| `bucket picks up the hammer` | Takes the hammer |
| `bucket drops the rock` | Discards it |
| `bucket gives alice the rock` | Discards it |
| `bucket holds the rock` | Marks it active — active items surface more often |

The direction matters and is enforced grammatically: Bucket must be the **subject** for an outgoing event, so someone saying "Alice gives Bucket a rock" can never take the remove path. Capacity is `BUCKET_INVENTORY_SIZE` (default 12); taking a 13th drops a random existing item.

### `/say <text>` — force a reply

Generates a reply to `<text>` immediately, bypassing the chattiness roll.

> [!NOTE]
> **`/say` does not teach Bucket the line you typed.** It calls `Bucket.speak()` directly, which skips ingestion of the input. Bucket's own *output* is still stored, as it always is. The console help states this plainly: "force a reply without teaching it the line".

### `/forget <thing>` — admin

Deletes every factoid whose subject matches, after normalisation. Returns `forgot N thing(s) about <subject>` or `i never knew anything about <subject>`.

> [!WARNING]
> **`/forget` removes facts only.** The underlying utterances, chain edges, phrases and vectors survive, so Bucket can still say the thing — it just no longer holds it as a structured fact. Tracked as [issue #12](https://github.com/getclawd/bucket-chatbot/issues/12). For genuine removal of a name from generation, use `BUCKET_BLOCKED_NAMES` plus `scrub_legacy.py --apply` — see [Privacy-and-Security](Privacy-and-Security).

### `/chattiness <0-1>` — admin

With no argument, reports the current value and the pacing modifiers:

```
chattiness is 0.18 (min gap 25s, x2.5 for 150s after i speak). give me a number from 0 to 1.
```

With a number, clamps it to `0.0`–`1.0`, applies it immediately, **persists it to the `meta` table**, and replies with a comment scaled to how bad an idea the value is. A persisted value overrides `BUCKET_CHATTINESS` on the next start. Not available in the console.

### `/wipe` — admin, destructive

> [!CAUTION]
> **`/wipe` deletes the entire corpus and cannot be undone.** Every table listed under `/stats` is emptied, the full-text index is rebuilt against the now-empty content table, and the seed corpus is reloaded unless `BUCKET_SEED=0`. Back up `bucket.sqlite3` first if any era of the bot is worth keeping.

Two-step on the chat surfaces. Bare `/wipe` returns:

```
this erases everything bucket has ever learned and cannot be undone.
send: /wipe confirm
```

Only `/wipe confirm` proceeds, and only for an admin. The console instead prompts `wipe everything? [y/N]`. On success: `everything is gone. starting over.`

A known wrinkle, found by reading `cmd_wipe` for this wiki: the `fact_vectors` table is emptied along with everything else, but the in-memory **fact** index is not reloaded the way the utterance index is — `cmd_wipe` calls `self.index.load([])` and `backfill()`, with no equivalent for `self.fact_index`. Restart the process after a wipe to be certain the fact index is clean. See [Accuracy-Notes](Accuracy-Notes).

---

## Commands that are not commands

On **both** chat surfaces, an unrecognised `/word` or `!word` falls through to ordinary message handling — it is learned from and may be replied to. This is intentional (a group is full of other bots' commands) but it means a typo'd command becomes part of the corpus.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Command answers `no` | Not on the admin allowlist for that surface | Set `BUCKET_ADMIN_IDS` or `BUCKET_DISCORD_ADMIN_IDS`, restart |
| `/who` says "no such command" | It is not implemented in the console | Use Telegram or Discord |
| `/chattiness` missing in the console | Not implemented there | Set `BUCKET_CHATTINESS` in `.env`, or use a chat surface |
| `/literal` says it knows nothing about something it just said | It has mentions but no parsed fact, or you typed a different surface form | Check the "mentioned in" section; try `/recall` |
| `/recall` semantic block is always `(nothing)` | Embedding backend off or unreachable | Check the `memory:` line in `/stats`; see [Learning-and-Memory](Learning-and-Memory) |
| Telegram `/` menu is empty | `setMyCommands` failed at startup | Check stderr for the "could not publish the command menu" warning |
| Admin commands missing from the Telegram menu | They are registered only into each admin's **private chat** | Open a DM with the bot |

## Related pages

[Getting-Started](Getting-Started) · [Configuration](Configuration) · [Telegram-Setup](Telegram-Setup) · [Discord-Setup](Discord-Setup) · [Privacy-and-Security](Privacy-and-Security) · [Response-Generation](Response-Generation) · [Accuracy-Notes](Accuracy-Notes)

## Source references

`bucket/core.py` (`cmd_stats`, `cmd_literal`, `cmd_who`, `cmd_recall`, `cmd_forget`, `cmd_chattiness`, `cmd_inventory`, `cmd_wipe`, `speak`, `redact`) · `bucket/auth.py` (`is_admin`) · `telegram_bot.py` (`handle_command`, `PUBLIC_COMMANDS`, `ADMIN_COMMANDS`, `HELP_TEXT`) · `discord_bot.py` (`handle_command`, `PREFIXES`, `HELP_TEXT`) · `console.py` (`HELP`, `main`) · `bucket/learn.py` (`parse_inventory_event`) · `bucket/db.py` (`stats`, `forget`, `wipe`, `factoids_by_predicate`) · `access_test.py` · `inventory_test.py`
