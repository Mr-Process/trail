# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
