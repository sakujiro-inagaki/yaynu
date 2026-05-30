# cli Specification

## Purpose

Defines the command-line interface contract for the `yaynu` executable: argument and flag parsing, environment variable handling, exit codes, and the typed options surface exposed to downstream consumers.

## Requirements

### Requirement: Executable invocation with a positional prompt

The `yaynu` executable SHALL accept exactly one required positional argument `PROMPT` representing the user message to send. The prompt MUST be surfaced in `--help` as `PROMPT`.

#### Scenario: Prompt supplied
- **WHEN** the user runs `yaynu "Hello"`
- **THEN** the program parses `prompt` as `"Hello"` and proceeds to the LLM request flow

#### Scenario: Prompt missing
- **WHEN** the user runs `yaynu` with no positional argument and no help/version flag
- **THEN** the program writes a usage error to **stderr** beginning with `error: missing prompt argument`
- **AND** exits with code `2`

### Requirement: Model selection via `--model`/`-m`

The `yaynu` executable SHALL accept `--model <MODEL>` and its short alias `-m <MODEL>` to override the model name. When the flag is absent, the effective model MUST be taken from `$YAYNU_MODEL` if that variable is set (including set-to-empty); otherwise from the hardcoded default `claude-haiku-4-5`.

#### Scenario: Flag overrides environment and default
- **WHEN** the user runs `YAYNU_MODEL=claude-sonnet-4-6 yaynu --model claude-opus-4-7 "hi"`
- **THEN** the effective model sent to the provider is `claude-opus-4-7`

#### Scenario: Environment overrides default
- **WHEN** the user runs `YAYNU_MODEL=claude-sonnet-4-6 yaynu "hi"` without `--model`
- **THEN** the effective model sent to the provider is `claude-sonnet-4-6`

#### Scenario: Short alias
- **WHEN** the user runs `yaynu -m claude-opus-4-7 "hi"`
- **THEN** the effective model is `claude-opus-4-7`

#### Scenario: Default when neither flag nor env is set
- **WHEN** the user runs `yaynu "hi"` with `YAYNU_MODEL` unset
- **THEN** the effective model is `claude-haiku-4-5`

### Requirement: Max-tokens selection via `--max-tokens`

The `yaynu` executable SHALL accept `--max-tokens <N>` as a positive integer. When absent, the effective value MUST be `4096`. When present but not parseable as an integer, the program MUST exit with code `2` and write an error message to stderr.

#### Scenario: Valid integer accepted
- **WHEN** the user runs `yaynu --max-tokens 1024 "hi"`
- **THEN** the LLM request uses `max_tokens = 1024`

#### Scenario: Non-integer rejected
- **WHEN** the user runs `yaynu --max-tokens twelve "hi"`
- **THEN** the program writes an error to stderr and exits with code `2`

### Requirement: System prompt via `--system`

The `yaynu` executable SHALL accept an optional `--system <TEXT>` whose value becomes the conversation system prompt. When absent, no system prompt is attached.

#### Scenario: System prompt attached
- **WHEN** the user runs `yaynu --system "Reply in Japanese." "What is your name?"`
- **THEN** the submitted conversation has the system prompt `"Reply in Japanese."` attached

#### Scenario: Omitted by default
- **WHEN** the user runs `yaynu "hi"` without `--system`
- **THEN** the submitted conversation has no system prompt

### Requirement: Streaming toggle via `--stream` / `--no-stream`

The `yaynu` executable SHALL accept the boolean pair `--stream` / `--no-stream` to enable or disable streaming output. Streaming MUST be enabled by default. When both are provided, the last occurrence MUST win.

#### Scenario: Default is streaming
- **WHEN** the user runs `yaynu "hi"` with no streaming flag
- **THEN** streaming mode is enabled

#### Scenario: Explicit disable
- **WHEN** the user runs `yaynu --no-stream "hi"`
- **THEN** streaming mode is disabled

#### Scenario: Explicit enable (redundant)
- **WHEN** the user runs `yaynu --stream "hi"`
- **THEN** streaming mode is enabled

### Requirement: Auto-generated `--help` and `--version`

The `yaynu` executable SHALL expose `--help` (short `-h`) and `--version` (short `-V`). Both MUST write to **stdout** and exit with code `0`. The help output MUST list all recognized flags, their defaults, and the environment-variable section.

#### Scenario: Help flag prints usage to stdout
- **WHEN** the user runs `yaynu --help`
- **THEN** usage text beginning with `Usage: yaynu` is written to **stdout**
- **AND** the program exits with code `0`

#### Scenario: Short help flag
- **WHEN** the user runs `yaynu -h`
- **THEN** the same usage text is written to stdout and the program exits with code `0`

#### Scenario: Version flag
- **WHEN** the user runs `yaynu --version`
- **THEN** a line of the form `yaynu <semver>` (e.g. `yaynu 0.1.0`) is written to stdout
- **AND** the program exits with code `0`

### Requirement: Required environment variable `ANTHROPIC_API_KEY`

The `yaynu` executable SHALL require `ANTHROPIC_API_KEY` to be set in the environment before any LLM request is attempted. An unset (not present) variable MUST produce a distinct error from any API-side failure. A set-but-empty variable MUST be forwarded to the provider (which is expected to return an authentication error).

#### Scenario: Unset API key
- **WHEN** the user runs `yaynu "hi"` with `ANTHROPIC_API_KEY` unset
- **THEN** the program writes `error: ANTHROPIC_API_KEY environment variable is not set` to **stderr**
- **AND** exits with code `2`

#### Scenario: Empty-string API key is forwarded
- **WHEN** the user runs `ANTHROPIC_API_KEY="" yaynu "hi"`
- **THEN** the program does NOT treat this as an unset-variable error
- **AND** the provider call proceeds (and is expected to fail with an authentication error, handled by the `llm-chat` capability)

### Requirement: Unknown-flag rejection

The `yaynu` executable SHALL reject unknown flags with a non-zero exit code and a stderr message identifying the offending flag.

#### Scenario: Unknown flag
- **WHEN** the user runs `yaynu --unknown-flag "hi"`
- **THEN** the program writes an error to stderr mentioning `--unknown-flag`
- **AND** exits with code `2`

### Requirement: Typed options contract for downstream consumers

The CLI parser SHALL expose a pure function `Cli::options_of : ArgMatches -> Result ErrMsg CliOptions` that returns a fully-resolved `CliOptions` struct with fields `prompt : Option String`, `model : String`, `max_tokens : I64`, `system : Option String`, `stream : Bool`. Environment-variable fallback for `model` MUST be applied in the `Cli::parse` wrapper before the struct is handed downstream, so `Yaynu.Run` never reads the environment for CLI-configurable values. Downstream code MUST NOT access `ArgMatches` directly.

#### Scenario: Unit-testable via `get_matches_from`
- **WHEN** test code calls `Cli::build_app.get_matches_from(["yaynu", "hello"])` and passes the result to `options_of`
- **THEN** the returned `CliOptions` has `prompt = Some("hello")`, `stream = true`, `max_tokens = 4096`, and `system = None`

#### Scenario: `Run` is isolated from env lookups
- **WHEN** `Yaynu.Run.run` is called with a fully-populated `CliOptions`
- **THEN** it does NOT read `YAYNU_MODEL` or any other CLI-configurable environment variable
