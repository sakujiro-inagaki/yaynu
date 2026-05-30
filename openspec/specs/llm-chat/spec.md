# llm-chat Specification

## Purpose

Defines the single-shot LLM chat behavior for the `yaynu` executable: conversation construction, provider wiring, request assembly, streaming vs buffered output, and mapping of provider errors to user-visible messages.

## Requirements

### Requirement: Single-shot conversation construction

`Yaynu.Run` SHALL construct a fresh `Conversation` for each invocation by starting from `Conversation::empty`, applying the optional system prompt via `with_system` when `CliOptions.system` is `Some`, and appending a single user message via `add_user_text` with the value of `CliOptions.prompt`. The resulting conversation MUST be submitted exactly once per program run; no retry loop is introduced at this layer.

#### Scenario: Prompt-only conversation
- **WHEN** `Run.run` is called with `CliOptions { prompt = Some "hi", system = None, ... }`
- **THEN** the submitted conversation contains exactly one user message with text `"hi"` and no system prompt

#### Scenario: System + prompt conversation
- **WHEN** `Run.run` is called with `CliOptions { prompt = Some "hi", system = Some "Be brief.", ... }`
- **THEN** the submitted conversation has system prompt `"Be brief."` and one user message `"hi"`

### Requirement: Provider construction from `ANTHROPIC_API_KEY`

`Yaynu.Run` SHALL construct the Anthropic provider via `AnthropicProvider::make(api_key)` where `api_key` is read from `ANTHROPIC_API_KEY` via `Yaynu.Env.get_required`. The provider value returned by `send` / `stream_send` MAY be discarded at end of `run` (process exit releases connections).

#### Scenario: API key is read once per invocation
- **WHEN** `Run.run` starts
- **THEN** `ANTHROPIC_API_KEY` is read via `Yaynu.Env.get_required` before any provider construction

### Requirement: Request construction with resolved CLI values

`Yaynu.Run` SHALL construct the `LlmRequest` with `model = CliOptions.model`, `max_tokens = CliOptions.max_tokens`, the constructed conversation, and streaming flag `CliOptions.stream` applied via `with_stream`. No additional fields (tools, stop sequences, temperature) are set in Phase 1.

#### Scenario: Request mirrors CLI options
- **WHEN** `CliOptions { model = "claude-haiku-4-5", max_tokens = 4096, stream = true, ... }` is passed to `Run.run`
- **THEN** the constructed `LlmRequest` carries those exact values

### Requirement: Streaming output with per-delta flush

When `CliOptions.stream = true`, `Yaynu.Run` SHALL invoke `provider.stream_send(req)` and consume the resulting stream of `StreamEvent` values. For each event it MUST:
- on `text_delta(s)`: print `s` to stdout and immediately call `IO::flush`;
- on `message_stop(_)`: print a single trailing newline and end consumption;
- on `error(s)`: raise an `IOFail` carrying `s`;
- on all other variants: ignore.

Flushing MUST occur after every `text_delta` so the user sees output incrementally.

#### Scenario: Deltas are flushed
- **WHEN** the provider emits `text_delta("Hello")` followed by `text_delta(" world")` then `message_stop(_)`
- **THEN** the user sees `Hello` appear before ` world` is printed (not buffered into a single write)
- **AND** a trailing newline is emitted after `message_stop`

#### Scenario: Mid-stream error aborts with message
- **WHEN** the provider emits `text_delta("Hi")` followed by `error("connection reset")`
- **THEN** `Run.run` raises an `IOFail` whose message contains `connection reset`
- **AND** no `message_stop` handling is attempted

### Requirement: Buffered (non-streaming) output

When `CliOptions.stream = false`, `Yaynu.Run` SHALL invoke `provider.send(req)` and print the concatenation of all `text(s)` entries in `response.content` to stdout followed by a trailing newline. Non-text content blocks (if any) MUST be ignored in Phase 1.

#### Scenario: Single text block printed
- **WHEN** `provider.send` returns a response with `content = [text("The answer is 42.")]`
- **THEN** `The answer is 42.` is printed to stdout followed by a newline

#### Scenario: Multiple text blocks concatenated
- **WHEN** `response.content = [text("Part one. "), text("Part two.")]`
- **THEN** `Part one. Part two.` is printed to stdout followed by a newline

### Requirement: `LlmError` variants mapped to user-visible messages

`Yaynu.Run` SHALL translate each `LlmError` variant it encounters (from either `send` or `stream_send`) into an `IOFail` whose message starts with the exact prefix in the table below. `Main.fix` MUST print these messages to **stderr** and exit with code `1`.

| `LlmError` variant | stderr prefix |
|---|---|
| authentication failure | `error: authentication failed:` |
| rate limited | `error: rate limited` *(with retry-after suffix when available)* |
| network error | `error: network error:` |
| any other variant | `error: ` followed by the variant's `to_string` |

The retry-after suffix for rate-limit errors takes the form `(retry after <N>s)` when the provider supplies it, and is omitted otherwise.

#### Scenario: Auth failure
- **WHEN** the provider returns an authentication `LlmError`
- **THEN** stderr begins with `error: authentication failed:`
- **AND** the program exits with code `1`

#### Scenario: Rate limit with retry-after
- **WHEN** the provider returns a rate-limit `LlmError` with retry-after of 30 seconds
- **THEN** stderr contains `error: rate limited (retry after 30s):`
- **AND** the program exits with code `1`

#### Scenario: Rate limit without retry-after
- **WHEN** the provider returns a rate-limit `LlmError` with no retry-after value
- **THEN** stderr begins with `error: rate limited`
- **AND** the program exits with code `1`

#### Scenario: Network error
- **WHEN** the provider returns a network `LlmError`
- **THEN** stderr begins with `error: network error:`
- **AND** the program exits with code `1`

#### Scenario: Other error
- **WHEN** the provider returns any unclassified `LlmError`
- **THEN** stderr begins with `error: ` followed by the variant's rendered text
- **AND** the program exits with code `1`

### Requirement: Conversation state is plumbed but not persisted

`Yaynu.Run` SHALL construct and retain the `Conversation` value as a local variable throughout `run` to leave a clear seam for Phase 3 persistence. In Phase 1 the conversation MUST NOT be written to disk, mutated after submission, or exposed outside `Yaynu.Run`.

#### Scenario: No persistence side effects
- **WHEN** `Run.run` completes successfully
- **THEN** no file, database, or other external store has been touched
