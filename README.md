# trail — a hash-chained agent loop journal in Blood

<div align="center">

<img src="docs/banner.svg" alt="trail — a hash-chained agent loop journal in Blood." width="100%">

[![version](https://img.shields.io/badge/version-0.4.0-2dd4bf?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-2dd4bf?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-2dd4bf?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-24%20passed-2ea043?style=flat-square)](#tests)

**A chat loop with tools, a journal you can verify, and approvals pinned to the tool you approved.**

</div>

[Site page](https://novaterraventures.digital/trail/) · [Journal console](https://novaterraventures.digital/trail/console.html)

`trail` is an agent loop written in [Blood](https://github.com/anomalyco/blood). It sends a prompt
to an OpenAI-compatible `/v1/chat/completions` endpoint (tested against local Ollama), runs the
tool call the model returns, feeds the result back, and appends one JSONL record per step to a
BLAKE3 hash-chained journal. `verify` re-checks the chain; `replay` re-runs the journal's tool
calls without a model.

## What it does

- **The loop** — `run_agent` / `run_agent_with`: tool calls run locally (`echo`, `count`, `upper`, `read_file`, `write_file`, `list`, `search`, `fetch`),
  results are fed back until the model answers with no tool.
- **The journal** — every step is a `JournalRecord` whose `hash` is BLAKE3 of `prev + record
  body`; the next record's `prev` is that hash. `verify_chain` recomputes it all; `replay_problems`
  re-executes each tool record offline.
- **Schema-pinned approvals** (`guard`) — a deny-by-default policy file lists `tool schema_hash`.
  A remembered grant matches only the exact tool definition it was approved for. If the tool's
  schema changes (e.g. an argument is widened), the call is denied with `drift:` and an
  `approval` record carrying the new `schema_hash` is chained into the journal. The name is not
  the tool. ([arXiv:2612.25397](https://arxiv.org/abs/2612.25397))
- **Token budget** (`budget`) — count each step with the byte-level BPE tokenizer (vendored from
  [blast](https://github.com/Mr-Process/blast)), write `tokens` into the record, and stop with a
  `budget_exceeded` record before the call that would cross the cap.
- **Session memory** (`session`) — a JSONL conversation store with `--continue` semantics,
  context trimming, and a facts file injected into the prompt.
- **Resume** (`resume`) — continue a verified journal from its last step; a broken chain is
  refused.
- **Live journal** — `chat`, `guard`, and `budget` rewrite the journal file after every step, so a
  watcher sees each record as it is chained.
- **Model fallback** — `chat model1,model2,...` tries each model in order; the model that
  answered is recorded on every step.
- **Console** — one self-contained HTML page: filterable step timeline, keyboard navigation
  (`j`/`k`, `enter`, `e`, `/`), copyable hashes, pinned schema hash per approval.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood pkg lock
blood check
blood test
blood build blood_agent_journal_cli.main
```

`blood build` writes `./blood_agent_journal_cli`.

## Usage

```sh
trail chat MODEL[,FALLBACK...] PROMPT [ENDPOINT] [JOURNAL]
trail guard MODEL PROMPT POLICY [ENDPOINT] [JOURNAL]
trail budget MODEL PROMPT MAX_TOKENS [ENDPOINT] [JOURNAL] [VOCAB]
trail session SESSIONFILE PROMPT [ENDPOINT] [MODEL]
trail resume JOURNAL PROMPT [ENDPOINT] [MODEL]
trail spawn MODEL PROMPT [ENDPOINT] [JOURNAL]
trail verify FILE
trail replay FILE
trail console JOURNAL.jsonl [OUT.html]
trail schema            # tool name + schema hash
trail policy            # a ready-to-edit policy file for the current tools
trail demo              # scripted stub loop, no network
```

### Guard: approvals pinned to the schema

```sh
$ ./blood_agent_journal_cli policy > trail-policy.txt     # echo/count/upper, pinned
$ ./blood_agent_journal_cli guard qwen4-35b-a3b-abliterate:32k \
    "Use the count tool on the text hello, then answer with the number." \
    trail-policy.txt http://127.0.0.1:11434/v1/chat/completions run.jsonl
5
journal: run.jsonl (3 records)

$ ./blood_agent_journal_cli verify run.jsonl
records: 3
chain problems: 0
replay problems: 0
OK
```

The run journals an `approval` record (`result: allowed`, `schema_hash: 9924…f6d79b`) before the
`tool` record, then the `final`. With an empty or mismatched policy the same loop writes
`approval` with `result: denied: …` or `drift: …` and does not run the tool.

### Budget

```sh
$ ./blood_agent_journal_cli budget qwen4-35b-a3b-abliterate:32k "Use the count tool on hello, then answer." \
    200 http://127.0.0.1:11434/v1/chat/completions run.jsonl
```

Each step carries its token count (66 tool, 115 final on the guarded run above). When the next
step would cross the cap, the loop writes a `budget_exceeded` record and stops — the cap is
enforced before the call, not after.

### Session memory

```sh
$ ./blood_agent_journal_cli session chat.jsonl "My name is Jon and I am testing session memory." … qwen4-35b-a3b-abliterate:32k
$ ./blood_agent_journal_cli session chat.jsonl "What is my name?" …
I'm remembering it from earlier in this conversation — ... Jon!
```

The session file is JSONL (`{"role","content"}`), trimmed to the last 24 entries per prompt and
200 on disk; `chat.jsonl.facts` (plain text) is injected as a "Known facts" block.

### Console

```sh
$ ./blood_agent_journal_cli console run.jsonl docs/console.html
console: docs/console.html (3 records)
```

![trail journal console](docs/console.png)

## Tests

Run on 2026-12-30 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check

$ blood test
ok listed=0 picked=24 executed=15 passed=24 failed=0 skipped=0 refused=0 cached=9
```

Covers tool dispatch, hash-chain verify and tamper detection, journal and session round trips,
the stub loop, max-step and budget stops, schema-pin approval deny/drift, the guarded loop's
approval records, resume transcript, console rendering and escaping, and the chat endpoint parse
(stubbed HTTP).

![trail running in a terminal](docs/screenshot.png)

## Originality

`pulse` (blood-agents) is a loop skeleton that posts `{prompt, step}` to a custom endpoint and
dispatches `echo`/`count`, with no chat-completions protocol, no journal and no replay. This is
the first Blood agent loop with an OpenAI-compatible chat endpoint, a hash-chained JSONL step
journal, offline replay/verify, approvals pinned to a tool's definition hash, an inline token
budget, session memory, resume, and a keyboard-driven journal console.

## License

MIT © NovaTerra Ventures LLC. See [LICENSE](LICENSE).
