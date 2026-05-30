## Context

Yaynu is a greenfield Fix codebase. The surrounding stack already exists: `llm-fix` provides provider-agnostic types (`Conversation`, `LlmRequest`, `LlmResponse`, `StreamEvent`, `LlmError`), and `llm-anthropic-fix` provides `AnthropicProvider` with `send` / `stream_send` methods. The transitive chain (`ssec-fix`, `httpc-fix`, `openssl-fix`) handles TLS and HTTP. None of that has been exercised from an end-user program yet.

Phase 1 is the first integration consumer. Its job is to be boring: invoke the existing libraries from a CLI and surface their results. Every architectural decision below is biased toward minimizing new abstractions and maximizing information flow back to the underlying libraries (a rough edge here is a spec bug in `llm-fix` or `llm-anthropic-fix` we want to catch early).

Two policy-level constraints shape the design:

1. **Dependency-layer policy.** The app layer (Yaynu itself) is free to use Minilib. The library layer (`llm-fix`, `llm-anthropic-fix`, and everything below) remains Minilib-free — it only uses `Std` and its own JSON adapter internally. Phase 1 honors this by consuming Minilib at the binary boundary only.
2. **Future-proofing without over-building.** In-process conversation state is plumbed through `Yaynu.Run` even though Phase 1 never adds a second turn. This gives Phase 3 (persistence via `sqlite-fix`) and Phase 4 (REPL) an obvious seam to land on, without shipping unused features now.

Minilib.App.Clap investigation (see research log) confirmed concrete API shapes: `Command::new`, `Arg::new(id).short(c).long(s).takes_value.required.default_value(v)`, `get_matches : Command -> IOFail ArgMatches`, `get_matches_from : Array String -> Command -> Result ErrMsg ArgMatches`, `get_one / get_flag` readers. Registry entry: `minilib-app` 0.7.2. Env helper `Minilib.Common.IOEx::getenv : [m: MonadIO] String -> m String` exists but returns `""` for unset variables — that behavior drives several decisions below.

## Goals / Non-Goals

**Goals:**

- Ship a single-shot `yaynu "<prompt>"` CLI that actually round-trips to Anthropic, streamed by default.
- Validate that `llm-fix` + `llm-anthropic-fix` are usable end-to-end from a consumer program; capture friction for upstream follow-up.
- Establish the module layout (`Yaynu`, `Yaynu.Cli`, `Yaynu.Env`, `Yaynu.Run`) every later phase will extend.
- Establish the Minilib-usage convention at the app layer.
- Unit-test the parts that don't need the network; defer live integration to a documented manual checklist.

**Non-Goals:**

- Multi-turn interactions, config files, multi-provider, REPL, TUI, tool calls, MCP, token accounting, persistence. All are explicit Phase 2+ material and must not leak into Phase 1 code shape (no placeholder modules, no feature flags).
- A general-purpose CLI framework. `Yaynu.Cli` is app-specific.
- An Anthropic-specific error taxonomy beyond what `LlmError` already gives us.

## Decisions

### D1. Use `Minilib.App.Clap` (minilib-app 0.7.2) instead of hand-rolled argv parsing

**Chosen.** The library already covers the required surface: positional required args, long/short options with defaults, auto-generated `--help` / `--version`, automatic `--no-<long>` negation for boolean args, and a test-friendly `get_matches_from : Array String -> Command -> Result ErrMsg ArgMatches`.

**Alternatives considered:**
- *Hand-rolled parser over `Array String`.* Rejected — duplicates Clap's help rendering and negation logic, diverges from the project's stated "don't reinvent what Minilib already solves" policy.
- *Build our own tiny parser tailored to Yaynu.* Rejected for the same reason; even Phase 2 (config files, sub-commands) would push us toward Clap eventually.

**Consequence:** Yaynu binary transitively pulls `minilib-app`, `minilib-common`, `hashmap`. Acceptable at the app layer.

### D2. Model `--stream` / `--no-stream` as one boolean arg with `default_value("true")`

**Chosen.** Clap's `set_true`/`set_false` boolean args automatically accept `--no-<long>` as negation. A single `.arg(Arg::new("stream").long("stream").default_value("true"))` gives us both `--stream` and `--no-stream` with the right default.

**Alternatives considered:**
- *Two separate flags with mutual-exclusion logic in `options_of`.* Rejected — Clap has no `ArgGroup`, so we'd hand-roll the exclusivity check, and the UX ("which wins if both are passed?") is less clean than letting Clap's last-wins behavior handle it.

### D3. Read value with `get_flag` / `get_one`; parse numerics manually

Clap returns everything as `Option String`. `get_flag(id)` returns a `Bool` by comparing against the literal `"true"`. For `--max-tokens` we call `get_one("max_tokens").as_some.from_string : Result ErrMsg I64` and surface parse failures as CLI errors (exit code 2).

**Consequence:** The `CliOptions` struct is the single typed contract — downstream code (`Yaynu.Run`) never touches `ArgMatches`.

### D4. `--help` / `--version` handling: explicit success exit, not `.try(eprintln)`

Clap surfaces `--help` and `--version` as `err` values from `get_matches` whose payload is the rendered help/version text. The README's `.try(eprintln)` idiom prints to stderr with exit 1 — incorrect UX for `--help` (should be stdout, exit 0).

**Chosen:** In `Main.fix` we catch the `IOFail`, inspect the error string, and branch:
- If it starts with Clap's help/version prefix (e.g. contains `"Usage:"` or matches the version string): print to **stdout**, exit 0.
- Otherwise (parse error, missing required arg, unknown flag): print to **stderr**, exit 2.

Detection relies on a heuristic (prefix/content match). Acceptable for Phase 1; if Clap upstreams a tagged error type later, swap to that.

**Alternatives considered:**
- *Fork Clap to raise a typed "help requested" signal.* Rejected — out of scope, and upstream may change.
- *Always print on stderr with exit 0 for help.* Rejected — breaks `yaynu --help | less` convention.

### D5. Env var access: thin wrapper with FFI shim for "unset vs empty" distinction

`Minilib.Common.IOEx::getenv` returns `""` for unset variables, collapsing the "unset" and "set-to-empty" cases. For `ANTHROPIC_API_KEY` we need the distinction: empty is an explicit user mistake; unset is a missing-config error with a different message.

**Chosen:** `Yaynu.Env` exposes:

```
namespace Env {
    get : String -> IO (Option String);          // None iff unset; Some "" if set empty
    get_required : String -> IOFail String;       // IOFail if None; Ok "" if Some ""
}
```

Implementation uses a ~10-line FFI shim calling `getenv(3)` directly and checking `NULL`. This is the only FFI in Phase 1.

**Alternatives considered:**
- *Use `IOEx::getenv` and treat `""` as unset.* Rejected — silently conflates two meaningfully different states; a user with `ANTHROPIC_API_KEY=` in their shell would see the "not set" message and be confused.
- *Read `/proc/self/environ`* etc. Rejected — non-portable, overkill.

### D6. Flag-vs-env precedence resolved in `options_of`, not `Run`

Order of precedence for `model`: CLI `--model` > env `YAYNU_MODEL` > hardcoded default `"claude-haiku-4-5"`. Clap has no env binding, so we implement it manually. We do it once, in `options_of`, so `Yaynu.Run` receives a fully-resolved `CliOptions` and doesn't need to know about the env at all.

**Detection of "was --model explicitly set"**: we set `default_value` to a sentinel ... no, simpler: we register `--model` with **no default**, read `get_one("model") : Option String`, then resolve `model = cli_value .or(env_value) .or_else("claude-haiku-4-5")`. Clean, no sentinel needed.

### D7. Module layout and public surface

```
src/Main.fix           -- main, thin; calls Cli.parse then Run.run; translates IOFail to exit code
src/Yaynu.fix          -- re-exports CliOptions + Run.run; future library entry point (kept thin)
src/Yaynu/Cli.fix      -- build_app : Command ; options_of : ArgMatches -> Result ErrMsg CliOptions ; parse : Array String -> IOFail CliOptions
src/Yaynu/Env.fix      -- get, get_required (+ FFI shim)
src/Yaynu/Run.fix      -- run : CliOptions -> IOFail () ; handles provider, conversation, streaming/buffered output, LlmError translation
tests/YaynuTest.fix    -- Cli.options_of and Env tests
```

`Main.fix` stays under ~30 lines. All logic moves to `Yaynu.*` so later phases can build library consumers of Yaynu itself.

### D8. Error translation in `Run`: pattern-match on `LlmError`, enrich, rethrow

`provider.send` / `stream_send` return `LlmError` variants (at minimum: `auth`, `rate_limited`, `network`, `other`). `Run.run` pattern-matches each and produces a distinct `IOFail` message. `Main.fix` catches the `IOFail`, prints to stderr, and exits 1. Missing-key and missing-prompt cases exit 2 (user error, not API error).

**Consequence:** The human-readable prefixes (`error: authentication failed:`, etc.) are asserted by the CLI spec. If `LlmError` grows new variants, `Run.run`'s match becomes exhaustive-check bait — a useful forcing function.

### D9. Streaming output: flush after every `text_delta`

Terminals line-buffer stdout. Without `IO::flush` after each delta, the user sees the whole response at once — defeating streaming. `Yaynu.Run`'s stream loop: for each `StreamEvent`:
- `text_delta(s)` → `print(s) ; IO::flush`
- `message_stop(_)` → `println("")` (trailing newline) and exit loop
- `error(s)` → `IOFail::throw`
- others → ignore

**Consequence:** On an un-terminated response (e.g. network drop before `message_stop`), the user sees a partial response with no trailing newline. Acceptable; error path still runs via `LlmError`.

### D10. In-process conversation state: plumb but don't use

`Yaynu.Run` constructs a `Conversation`, submits, and discards. The variable is named and scoped so Phase 3 persistence code has an obvious landing site. **No feature flag, no TODO comment, no dead code** — it's simply a local binding that today happens to be used once.

### D11. Live Anthropic tests: manual, not automated (Phase 1)

Unit tests cover `Cli.options_of` and `Env`. Live API tests require a real key, cost money, and are flaky across CI providers. README includes a 6-case manual checklist; automation is a Phase 2 concern (when we add a mock HTTP transport seam or a cassette mechanism).

## Risks / Trade-offs

- **Risk: Clap `--help` exit-code heuristic is brittle.** Mitigation: lock the detection behind a single helper in `Main.fix` with a comment tying it to Clap 0.7.2 behavior; the CLI spec's help/version scenarios exercise it so upstream changes break tests immediately.
- **Risk: FFI `getenv` shim has platform-specific signatures (Linux vs. macOS).** Mitigation: `getenv(3)` is POSIX — same signature on both platforms. Test on both via the manual checklist before declaring Phase 1 done.
- **Risk: `LlmError` variants today may not cover what Anthropic actually returns.** Mitigation: Phase 1 explicitly treats "surfacing unknown errors clearly" as part of the validation goal — any `other` variant we hit becomes upstream feedback, not a Yaynu bug.
- **Trade-off: no integration tests in Phase 1 means regressions in the libraries (`llm-anthropic-fix` change breaks `stream_send`) are caught only by humans running the manual checklist.** Accepted because Phase 1's whole point is to be a human-validated existence proof; automation lands when we have a mock-HTTP seam.
- **Trade-off: discarding the provider at end of `run` leaks the HttpClient's pooled connections until process exit.** Accepted in Phase 1; flagged in README that REPL/TUI modes will need explicit `Client::close`.
- **Trade-off: routing env lookup through our own `Yaynu.Env` rather than `Minilib.Common.IOEx::getenv` directly.** Accepted — the unset/empty distinction matters more than the extra ~10 lines of FFI.

## Migration Plan

Not applicable — new project, no prior version to migrate from. Future phases will migrate forward from this Phase 1 surface; care has been taken (see D7, D10) to make that frictionless.

## Open Questions

- **OQ1: Does `minilib-app` 0.7.2 correctly resolve dependency versions alongside `llm-anthropic-fix`'s transitive tree?** Answer during task T1 (dependency bring-up); if a conflict surfaces, escalate to pinning decisions in tasks.
- **OQ2: Clap's help/version error-string prefix format — `"Usage: ..."` vs localization vs future change.** Resolve during T4 (CLI parser tests) by reading the exact rendered string and asserting on a stable substring.
- **OQ3: Does `llm-anthropic-fix` currently distinguish `rate_limited` with a retry-after value, as assumed by the spec's "retry after Ns" message?** If not, downgrade the spec to a less-specific message rather than invent one. Resolve during T6/T7 (Run implementation).
