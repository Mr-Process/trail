# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.1] - 2026-12-30

### Added

- Live journal: `chat`, `guard`, and `budget` rewrite the journal file after every step (`AgentOptions.journal_path`), so a watcher (the Artery macOS app) sees each record as it is chained instead of waiting for the loop to end. The finished journal is unchanged.

## [0.4.0] - 2026-12-30

### Added

- Trail tools (BP25/BH8): `read_file`, `write_file`, `list`, `search`, `fetch` — alongside `echo`, `count`, `upper`. Each has a schema pinned by `schema_hash` so the approval policy covers them too.
- Subagents (BP23/BH6): `run_subagent` runs a child agent loop in its own journal and returns the child's final hash; `push_subagent` chains a `subagent` record into the parent journal carrying that hash. CLI: `trail spawn MODEL PROMPT [ENDPOINT] [JOURNAL]`.
- Tests: 27 passed / 0 failed.

## [0.3.0] - 2026-12-30

### Added

- `guard`: deny-by-default policy file (`tool schema_hash`), `approval_decision`, `schema_hash` per tool; an approved call journals an `approval` record pinned to the tool definition hash, a changed or unlisted tool is denied (`drift:` / `deny:`).
- `budget`: per-step `tokens` via the byte-level BPE tokenizer (vendored from blast), hard cap with a `budget_exceeded` record before the crossing call.
- `session`: JSONL conversation store, context trim, facts file injection.
- `resume`: continue a verified journal from its last step.
- Model fallback list (`chat model1,model2,...`); the answering model is recorded per step.
- Console v2: filterable timeline, keyboard navigation (j/k, enter, e, /), copyable hashes, pinned schema hash per approval, stats row.
- Backward compatibility: journals from 0.1/0.2 still verify (new record fields fold into the hash only when set).
- Tests: 24 passed / 0 failed.

## [0.2.0] - 2026-12-30

### Added

- `console_html(journal, source)` — renders a journal as one self-contained HTML page: chain verdict, one card per step (kind, tool, args, result), replay verdict; HTML-escapes record text; flags a broken chain.
- CLI `console JOURNAL.jsonl [OUT.html]` writes the page or prints it; `docs/console.html` is the rendered `run-journal.jsonl`.
- Tests: 11 passed (console renders every record; escapes text and flags a broken chain).
- `blood check` ok, `blood test` 11 passed / 0 failed, `blood build` ok.

## [0.1.0] - 2026-12-30

### Added

- `run_agent(endpoint, model, prompt, max_steps)` — an OpenAI-compatible `/v1/chat/completions` loop against a local model (Ollama) with tool calls.
- Tools `echo`, `count`, `upper`; tool schema advertised in the request.
- Hash-chained JSONL journal (BLAKE3, `prev` + record hash) written by every step.
- `verify` re-checks the chain; `replay` re-runs the journal's tool calls offline and compares results.
- `demo` runs the scripted stub loop without a network.
- `blood check` ok, `blood test` 9 passed / 0 failed, `blood build` ok, live Ollama run with a real `count` tool call.
- MIT license (NovaTerra Ventures LLC), README, banner, logo, screenshot.
