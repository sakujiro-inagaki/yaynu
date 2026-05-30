# Phase 1 retrospective

Non-blocking notes captured while implementing Phase 1. Feeds Phase 2 planning
and upstream-library follow-ups.

## 11.1 `llm-fix` friction

- **`LlmError::to_string` format and `LlmProvider::classify_error` prefixes
  disagree.** `to_string` renders `rate_limited(info)` as `"rate_limited: …"`
  but `classify_error` matches on the prefix `"rate_limit:"` (no `ed`). Result:
  `send_with_error` mis-classifies every rate-limit throw as `LlmError::other`
  and loses the `retry_after_ms` payload in the process. `Yaynu.Run` had to
  bypass `send_with_error` entirely and re-parse `to_string` output manually,
  including ms→s conversion for the retry-after suffix. The trait should either
  (a) expose a structured-error variant of `send` that avoids the string
  round-trip, or (b) align `to_string` and `classify_error` on the same
  discriminator.
- **No adapter-owned classification hook.** Every adapter already knows the
  correct `LlmError` variant at throw time (see `_throw_llm` in
  `llm-anthropic-fix`). Throwing the structured value and letting callers
  decide how to render would avoid both the ms→s translation and the entire
  classify-by-prefix dance.
- **`Conversation::with_system` takes a non-optional `String`.** The
  Yaynu-side conditional `match cli.@system { some(s) => conv.with_system(s),
  none() => conv }` is boilerplate that would disappear if the library offered
  an `Option String` form (or `.with_system_opt`).

## 11.2 `llm-anthropic-fix` friction

- **`AnthropicProvider::make` is not `IO`.** The implementation uses
  `IO::unsafe_perform` internally to allocate the HTTP client. The unsafe
  edge is safe in practice, but leaks into consumers as a surprising shape
  (a side-effectful constructor that type-checks as pure). `make : String ->
  IO AnthropicProvider` would match `Client::make` and remove the trap.
- **No base-URL override via config.** `with_base_url` exists but there is
  no plumbed-through config path for it, so pointing Yaynu at a local mock
  server (for Phase 2 integration tests) means either re-implementing the
  provider or depending on `httpc-fix` exposing `HTTP(S)_PROXY` — and it
  doesn't (see 11.3).
- **Error granularity is status-code / `error.type` driven.** Acceptable for
  Phase 1. Phase 2 will want the adapter to surface Anthropic's
  overloaded-specific retry-after hint as distinct from the shared
  `rate_limited(RateLimitInfo)` variant.

## 11.3 `Minilib.App.Clap` friction

- **Help/version vs. parse error is indistinguishable by type.** All three
  are returned as `err(String)` from `get_matches_from`. Yaynu has to
  prefix-match the payload (`"yaynu "` means help/version; everything else is
  a real error). Brittle across Clap version bumps, and the
  `Main._is_help_or_version_text` heuristic would break if someone ever
  renames the binary mid-help. A tagged union (`ParseOutcome::Help(s)`,
  `Version(s)`, `Error(s)`) would be a one-line fix upstream.
- **Help output header is `USAGE:` (uppercase) but the CLI spec's scenario
  narrative says `"Usage: yaynu"`.** The spec is looser than the literal
  string (and we match it indirectly via the `yaynu ` prefix check) but this
  is a minor papercut for anyone who reads the spec scenarios literally.
- **No env-var binding.** Clap-rs has `Arg::env`; `Minilib.App.Clap` does not.
  Yaynu re-implements the `--model` → `$YAYNU_MODEL` → default precedence by
  hand in `Cli::parse`. Trivial once, but every new env-backed flag will pay
  the same cost.
- **No `ArgGroup` / mutual-exclusion primitives.** Not needed in Phase 1, but
  `--stream` / `--no-stream` leans on Clap's last-wins behaviour for boolean
  negation — works by luck, not design, and Phase 2 sub-commands will
  eventually need real groups.

## 11.4 Phase 2 candidate-library ranking

Ranked by how much they hurt while building Phase 1 (highest pain first):

1. **Config-file support (`toml-fix`).** The `YAYNU_MODEL` env var is a
   single-value stopgap. The moment a user wants a non-default model, a
   system prompt, and a custom max-tokens all at once, the CLI line balloons.
   A `~/.config/yaynu/config.toml` with shell-env override is the obvious
   next move.
2. **Persistent conversation (`sqlite-fix`).** The conversation value is
   already plumbed through `Yaynu.Run` for exactly this reason. Wiring it
   up is low-risk; the UX payoff (multi-turn from the CLI) is large.
3. **REPL.** Once multi-turn works, interactive mode becomes the natural
   default. Acute pain level is low in Phase 1 (we only ship single-shot) but
   feedback from every test run was "this would be so much nicer as a REPL."
4. **Multi-provider.** Not missed during Phase 1 at all — Anthropic was the
   chosen target. Becomes interesting once the project has actual users who
   might need OpenAI or Gemini.
