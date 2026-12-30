# trail — a hash-chained agent loop journal in Blood

<div align="center">

<img src="docs/banner.svg" alt="trail — a hash-chained agent loop journal in Blood." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-2dd4bf?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-2dd4bf?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-2dd4bf?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-9%20passed-2ea043?style=flat-square)](#tests)

**A chat loop with tools, and a journal you can verify.**

</div>

`trail` is an agent loop written in [Blood](https://github.com/anomalyco/blood). It sends a prompt
to an OpenAI-compatible `/v1/chat/completions` endpoint (tested against local Ollama), runs the
tool call the model returns, feeds the result back, and appends one JSONL record per step to a
BLAKE3 hash-chained journal. `verify` re-checks the chain; `replay` re-runs the journal's tool
calls without a model.

## What it does

- `run_agent(endpoint, model, prompt, max_steps)` — the chat loop; tool calls run locally (`echo`,
  `count`, `upper`), results are fed back until the model answers with no tool.
- `push_record(...)` — appends a `JournalRecord` whose `hash` is BLAKE3 of
  `prev + record body`; the next record's `prev` is that hash. First record's `prev` is `genesis`.
- `verify_chain(journal)` — recomputes every hash and link; returns problem strings.
- `replay_problems(journal)` — re-executes each `tool` record and compares the recorded result.
- `demo` runs the scripted stub loop, no network needed.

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

Live against Ollama (needs `allow_http` and `allow_private_ips`; the CLI provides
`http.ClientFetch` for that):

```sh
$ ./blood_agent_journal_cli chat qwen35-9b-abliterate:32k \
    "Use the count tool on the text hello, then tell me the count." \
    http://127.0.0.1:11434/v1/chat/completions ./run-journal.jsonl
The count tool determined that the text "hello" contains 5 bytes. So the answer is: 5!
journal: ./run-journal.jsonl (2 records)

$ ./blood_agent_journal_cli verify ./run-journal.jsonl
records: 2
chain problems: 0
replay problems: 0
OK
```

The journal produced by that run:

```json
{"step":0,"kind":"tool","model":"qwen35-9b-abliterate:32k","tool":"count","args":"{\"text\":\"hello\"}","result":"5","prev":"genesis","hash":"67144fc8b9dfa2db1abd49ba3f70015fc42d2c2da7ba5b48244bd4e2cb4284f0"}
{"step":1,"kind":"final","model":"qwen35-9b-abliterate:32k","tool":"","args":"","result":"The count tool determined that the text \"hello\" contains 5 bytes. So the answer is: 5!","prev":"67144fc8b9dfa2db1abd49ba3f70015fc42d2c2da7ba5b48244bd4e2cb4284f0","hash":"fc37be2a63d48a98cd22e30919fcb1fd218841d5da5a3726e9c8abc92b534c4e"}
```

Offline:

```sh
$ ./blood_agent_journal_cli demo
content: The count is 5.
{"step":0,"kind":"tool","model":"stub","tool":"count","args":"{\"text\":\"hello\"}","result":"5","prev":"genesis","hash":"1a7399072853bef38d95fb2ba77f43c9820c70ea02927503eb45fde911cd93b0"}
{"step":1,"kind":"final","model":"stub","tool":"","args":"","result":"The count is 5.","prev":"1a7399072853bef38d95fb2ba77f43c9820c70ea02927503eb45fde911cd93b0","hash":"bfae9dfb418c28464372485712efcf69be0ff0be5d93964d845b4163ac5d83f3"}
verify: 0 problems
```

## Console

`console` renders a journal as one self-contained HTML page: the chain verdict, a card per
step with the tool call and its result, and the replay verdict. No server, no JavaScript.

```sh
$ ./blood_agent_journal_cli console run-journal.jsonl docs/console.html
console: docs/console.html (2 records)
```

## Tests

Run on 2026-12-30 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check

$ blood test
ok listed=0 picked=11 executed=9 passed=11 failed=0 skipped=0 refused=0 cached=2
```

The suite covers tool dispatch, hash-chain verification and tamper detection, JSONL round trip,
the stub loop, max-step stop, request body content, and the chat endpoint parse (stubbed HTTP).

![trail running in a terminal](docs/screenshot.png)

## Originality

`pulse` (blood-agents) is a loop skeleton that posts `{prompt, step}` to a custom endpoint and
dispatches `echo`/`count`, with no chat-completions protocol, no journal and no replay. This
is the first Blood agent loop with an OpenAI-compatible chat endpoint, a hash-chained JSONL
step journal and an offline replay/verify path.

## License

MIT © NovaTerra Ventures LLC. See [LICENSE](LICENSE).
