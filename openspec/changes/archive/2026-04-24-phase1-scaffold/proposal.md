## Why

Yaynu is intended to grow into a full AI agent CLI (MCP integration, tool use, TUI, persistent history, token accounting), but none of that is worth building until the foundational request path is proven end-to-end. Phase 1 validates that the underlying stack — `llm-fix` (provider-agnostic types), `llm-anthropic-fix` (Anthropic adapter), and the transitive `ssec-fix`/`httpc-fix`/`openssl-fix` chain — actually works together for a real Anthropic API call. It also establishes the Yaynu-internal conventions (Minilib-friendly at the app layer, Minilib-free at the library layer) that every later phase will inherit.

## What Changes

- Introduce a new Fix executable crate `yaynu` at this repo root with `fixproj.toml`, `src/Main.fix`, and supporting `Yaynu.*` modules.
- Add a single-shot CLI: `yaynu [OPTIONS] PROMPT` sends one user message to the Anthropic API and prints the response.
- Depend on `minilib-app` (0.7.2) for CLI parsing — no hand-rolled argv parser.
- Support flags `--model/-m`, `--max-tokens`, `--system`, `--stream`/`--no-stream`, plus auto-generated `--help`/`--version`.
- Read `ANTHROPIC_API_KEY` (required) and `YAYNU_MODEL` (optional default) from the environment.
- Stream output by default (flush after each text delta); `--no-stream` prints the full response at the end.
- Map `LlmError` variants (auth, rate-limit, network, other) and missing-key/missing-prompt conditions to human-readable stderr messages with distinct exit codes (2 for user error, 1 for API/runtime error).
- Keep in-process conversation history plumbed through but unused at the UX layer — it exists so Phase 3 persistence can slot in without restructuring `Yaynu.Run`.
- Document the dependency-layer policy (Yaynu app may use Minilib; `llm-*` and lower stay Minilib-free) in `README.md`.
- Add unit tests covering the CLI parser and the env helper; defer live Anthropic integration testing to a documented manual checklist in the README.

**Non-goals (explicitly out of scope, deferred to Phase 2+):** config files, multi-provider support, REPL, TUI, tool calling, MCP, token/cost accounting, and persistent history.

## Capabilities

### New Capabilities
- `cli`: command-line surface of the `yaynu` binary — arguments, flags, help/version, exit codes, and environment-variable inputs.
- `llm-chat`: single-shot LLM request flow — construct a `Conversation` from flags, submit via the Anthropic provider, render response in streaming or buffered mode, translate `LlmError` to user-visible messages.

### Modified Capabilities
<!-- None. This is a greenfield project with no existing specs. -->

## Impact

- **New code**: `src/Main.fix`, `src/Yaynu.fix`, `src/Yaynu/Cli.fix`, `src/Yaynu/Env.fix`, `src/Yaynu/Run.fix`, `tests/YaynuTest.fix`, `fixproj.toml`, `README.md`, `LICENSE`.
- **External dependencies (via fixproj.toml)**: `llm-anthropic-fix` (pulls `llm-fix`, `ssec-fix`, `httpc-fix`, `openssl-fix` transitively) and `minilib-app` 0.7.2 (pulls `minilib-common`, `hashmap`).
- **Runtime requirements**: `ANTHROPIC_API_KEY` env var at invocation; network egress to `api.anthropic.com`; OpenSSL available for TLS.
- **APIs exercised**: `AnthropicProvider::make`, `Conversation` builders, `LlmRequest` builders, `provider.send` / `provider.stream_send`, `StreamEvent` pattern matching — this change is the first real consumer, so any rough edges found here become Phase 1 post-mortem input for upstream library revisions.
- **No impact** on existing specs (there are none) or deployed systems. No migration, no backwards-compat concerns.
