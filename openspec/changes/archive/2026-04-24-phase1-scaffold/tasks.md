## 1. Project bring-up

- [x] 1.1 Create `fixproj.toml` with `yaynu` as an executable crate, listing `llm-anthropic-fix` (git) and `minilib-app` 0.7.2 as dependencies; verify transitive resolution pulls `llm-fix`, `ssec-fix`, `httpc-fix`, `openssl-fix`, `minilib-common`, `hashmap`
- [x] 1.2 Add `LICENSE` (match user's preference — default MIT unless they indicate otherwise) and an empty `src/` tree
- [x] 1.3 Run `fix build` on an empty `Main.fix` that imports nothing yet, to prove the dep graph resolves before writing any code
- [x] 1.4 Create the module skeletons: `src/Main.fix`, `src/Yaynu.fix`, `src/Yaynu/Cli.fix`, `src/Yaynu/Env.fix`, `src/Yaynu/Run.fix`, `tests/YaynuTest.fix` — each with the correct `module` declaration and minimal valid content so `fix build` and `fix test` pass

## 2. `Yaynu.Env` — environment access with unset/empty distinction

- [x] 2.1 Write the FFI shim in `src/Yaynu/Env.fix` wrapping `getenv(3)` and translating NULL → `None`, non-NULL → `Some <string>`
- [x] 2.2 Implement `Env::get : String -> IO (Option String)` on top of the shim
- [x] 2.3 Implement `Env::get_required : String -> IOFail String` that raises with `"<NAME> environment variable is not set"` when `None`
- [x] 2.4 Add unit tests in `tests/YaynuTest.fix`: verify `Env::get` returns `None` for an unset variable, `Some ""` for a set-empty variable, and `Some "value"` for a normal value; verify `Env::get_required` raises for unset

## 3. `Yaynu.Cli` — parser definition

- [x] 3.1 Define the `CliOptions` struct in `src/Yaynu/Cli.fix` with fields `prompt : Option String`, `model : String`, `max_tokens : I64`, `system : Option String`, `stream : Bool`
- [x] 3.2 Implement `Cli::build_app : Command` using `Minilib.App.Clap`: register the required positional `PROMPT`, the `--model/-m` option (no default — resolution happens in `options_of`), `--max-tokens` (default `"4096"`), `--system` (optional), and the boolean `--stream` with `default_value("true")` (Clap auto-generates `--no-stream`). Set `.name("yaynu")`, `.version("0.1.0")`, and `.about(...)` for help text
- [x] 3.3 Implement `Cli::options_of : ArgMatches -> Result ErrMsg CliOptions` that reads each value, parses `max_tokens` via `from_string`, and returns a fully-typed struct. Do NOT consult env vars here
- [x] 3.4 Implement `Cli::parse : Array String -> IOFail CliOptions` that: calls `get_matches_from`, applies `options_of`, then resolves the `model` field with precedence `--model` > `$YAYNU_MODEL` > `"claude-haiku-4-5"` by calling `Env::get("YAYNU_MODEL")`

## 4. `Yaynu.Cli` — unit tests

- [x] 4.1 `["yaynu", "hello"]` → `prompt=Some "hello"`, `stream=true`, `model="claude-haiku-4-5"` (with `YAYNU_MODEL` unset during the test)
- [x] 4.2 `["yaynu", "--no-stream", "hello"]` → `stream=false`
- [x] 4.3 `["yaynu", "--model", "claude-opus-4-7", "hello"]` → `model="claude-opus-4-7"`
- [x] 4.4 `["yaynu", "-m", "claude-opus-4-7", "hello"]` → same as 4.3 (short alias)
- [x] 4.5 `["yaynu", "--max-tokens", "1024", "hello"]` → `max_tokens=1024`
- [x] 4.6 `["yaynu", "--system", "Be brief.", "hello"]` → `system=Some "Be brief."`
- [x] 4.7 `["yaynu", "--max-tokens", "twelve", "hello"]` → `options_of` returns `Err` (spec: non-integer max-tokens is a user error)
- [x] 4.8 `["yaynu"]` → `get_matches_from` returns `Err` mentioning `PROMPT` (missing required arg)
- [x] 4.9 `["yaynu", "--unknown-flag", "hello"]` → `get_matches_from` returns `Err` mentioning `--unknown-flag`
- [x] 4.10 `["yaynu", "--help"]` / `["yaynu", "--version"]` → `Err` whose payload is the Clap-rendered help/version text (record the exact prefix used for detection in `Main.fix`)

## 5. `Yaynu.Run` — non-streaming first (makes iteration cheap)

- [x] 5.1 Implement `Run::run : CliOptions -> IOFail ()` that reads `ANTHROPIC_API_KEY` via `Env::get_required`, constructs an `AnthropicProvider`, builds `Conversation` (start `empty`, conditionally `with_system`, then `add_user_text` with `cli.prompt.as_some`), and builds `LlmRequest` with `model`, `max_tokens`, conversation, and `with_stream` set from `cli.stream`
- [x] 5.2 Implement the `stream == false` branch: call `provider.send(req)`, iterate `response.content`, filter to `text(s)` variants, concatenate and `println` (single trailing newline); ignore non-text blocks
- [x] 5.3 Add `LlmError` translation (auth / rate-limit / network / other) producing the exact stderr prefixes defined in the `llm-chat` spec; propagate as `IOFail`
- [x] 5.4 Wire up `src/Main.fix`: call `Cli::parse`, then `Run::run`. On `IOFail` catch, write the message to stderr and exit with code `1`. For missing-prompt / unknown-flag / max-tokens-parse errors (distinguishable by message prefix from `options_of`/`get_matches_from`), exit with code `2`
- [x] 5.5 Verify manually: `ANTHROPIC_API_KEY=... yaynu --no-stream "say hi"` produces a response


## 6. `Yaynu.Run` — streaming path

- [x] 6.1 Implement the `stream == true` branch: call `provider.stream_send(req)`, loop over events, and dispatch: `text_delta(s)` → `print(s)` then `IO::flush`; `message_stop(_)` → `println("")` and break; `error(s)` → `IOFail::throw`; ignore other variants
- [x] 6.2 Verify manually: `ANTHROPIC_API_KEY=... yaynu "count to 10 slowly"` shows characters appearing incrementally (not one big write at the end)

## 7. `Main.fix` — help/version exit-code handling

- [x] 7.1 In `Main.fix`, catch the `IOFail` from `Cli::parse` and branch on whether the message is a Clap-rendered help or version string: if so, write to **stdout** and exit `0`; otherwise write to **stderr** and exit `2`. Detection heuristic documented inline (tie to task 4.10 findings)
- [x] 7.2 Verify manually: `yaynu --help` exits 0 with output on stdout (`yaynu --help > /dev/null` leaves the terminal clean); `yaynu --unknown` exits non-zero with output on stderr
- [x] 7.3 Verify manually: `yaynu --version` writes `yaynu 0.1.0` to stdout and exits 0

## 8. Error-path manual verification

- [x] 8.1 `unset ANTHROPIC_API_KEY; yaynu "test"` → stderr `error: ANTHROPIC_API_KEY environment variable is not set`, exit 2
- [x] 8.2 `yaynu` (no args) → stderr `error: missing prompt argument` (or Clap's equivalent surfaced through the missing-arg path), exit 2
- [x] 8.3 `ANTHROPIC_API_KEY=invalid yaynu "test"` → stderr begins with `error: authentication failed:`, exit 1
- [x] 8.4 Simulate a network failure (e.g. disconnect Wi-Fi) → stderr begins with `error: network error:`, exit 1  <!-- Verified offline: `error: network error: httpc: connect: tcp: getaddrinfo(api.anthropic.com) (errno=22, Invalid argument)`, exit 1. -->

## 9. Documentation

- [x] 9.1 Write `README.md` covering: project purpose, Phase-1 scope statement, dependency tree summary, the "Yaynu-uses-Minilib; `llm-*` stays Minilib-free" policy, build/install instructions (`fix build`, `fix install`), all environment variables, exit codes, and the 6-case manual verification checklist (happy path, `--no-stream`, `--system`, `--model`, API-key-missing, API-key-invalid)
- [x] 9.2 Add a Roadmap section listing Phase 2+ items (config files / toml-fix, multi-provider, REPL, TUI, tool calls, MCP, sqlite-fix persistence, token/cost display) as bullets — no detail, just direction
- [x] 9.3 Cross-link the README to this change's `proposal.md` and `design.md`

## 10. Final gates

- [x] 10.1 `fix build` succeeds on a clean checkout with no warnings
- [x] 10.2 `fix test` passes (all unit tests from sections 2 and 4)
- [x] 10.3 All manual checklist items in sections 5.5, 6.2, 7, and 8 have been executed and their outputs match the spec  <!-- Rate-limit scenario dropped from the checklist by user decision — OQ3 resolution (retry-after parsing) stays code-tested via the translation path. -->

## 11. Post-Phase-1 retrospective (non-blocking; feeds Phase 2 planning)

- [x] 11.1 Note any friction in `llm-fix` abstractions (`Conversation`, `LlmRequest`, `StreamEvent`) encountered during sections 5–6 — to feed back into the `llm-fix` repo  <!-- see retrospective.md §11.1 -->
- [x] 11.2 Note any friction in `llm-anthropic-fix` error classification or streaming event granularity — to feed back into the `llm-anthropic-fix` repo  <!-- see retrospective.md §11.2 -->
- [x] 11.3 Note any `Minilib.App.Clap` limitations that hurt (e.g. help-vs-error ambiguity) — to inform Phase 2 CLI extensions  <!-- see retrospective.md §11.3 -->
- [x] 11.4 Rank Phase 2 candidate libraries (config file support, multi-provider, REPL) by how acutely they were missed during Phase 1 usage  <!-- see retrospective.md §11.4 -->
