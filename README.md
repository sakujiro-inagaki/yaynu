# yaynu

A single-shot Anthropic CLI. Send one prompt, print the response. That's it —
for now.

Yaynu is intended to grow into a full AI-agent CLI (MCP, tool use, TUI,
history, token accounting). Phase 1 is deliberately boring: prove the
underlying Fix stack (`llm-fix` + `llm-anthropic-fix` + `httpc-fix` + `ssec-fix` +
`openssl-fix`) round-trips against the real Anthropic API from a user program,
and establish the module layout every later phase will extend.

- **Phase 1 scope:** single-shot `yaynu "<prompt>"`, streaming-by-default,
  one vendor (Anthropic), one model family, no persistence, no tools, no REPL.
- **Non-goals (deferred to Phase 2+):** config files, multi-provider, REPL, TUI,
  tool calling, MCP, token/cost accounting, persistent history.

Full background: [openspec/changes/phase1-scaffold/proposal.md](openspec/changes/phase1-scaffold/proposal.md)
and [openspec/changes/phase1-scaffold/design.md](openspec/changes/phase1-scaffold/design.md).

## Install

Yaynu is a [Fix](https://github.com/tttmmmyyyy/fixlang) project. You need the
Fix compiler (tested with 1.3.0) and OpenSSL 3.x on your `PATH`.

```sh
# Compile to ./a.out
fix build

# Or compile-and-install to ~/.fixlang/bin/yaynu
fix install
```

To pull dependencies before building, run `fix deps install`. The dependency
tree (all resolved automatically) includes:

- `llm-anthropic` (git) — Anthropic adapter for `llm-fix`
- `llm` — provider-neutral LLM types (`Conversation`, `LlmRequest`, `LlmResponse`,
  `StreamEvent`, `LlmError`)
- `httpc` — HTTP/1.1 client
- `ssec` — SSE framing
- `openssl` — TLS via OpenSSL 3
- `url`, `tcp`, `io`, `bytes`, `time`, `character`, `hash`, `hashmap`
- `minilib-app` 0.7.2 — CLI parsing (`Minilib.App.Clap`)
- `minilib-common`, `minilib-collection`, `minilib-json`, `minilib-text`

### Dependency-layer policy

Yaynu (the app) is free to consume Minilib. The library layer
(`llm-fix`, `llm-anthropic-fix`, and everything below) stays Minilib-free and
depends only on `Std` plus its own JSON bridge. Phase 1 honours this by using
Minilib exclusively at the binary boundary (`Yaynu.Cli`).

## Usage

```text
yaynu [OPTIONS] <PROMPT>

OPTIONS:
    -h, --help                  Print help information
    -V, --version               Print version information
    -m, --model <MODEL>         Model name (overrides $YAYNU_MODEL and the built-in default)
        --max-tokens <N>        Maximum tokens in the response (default: 4096)
        --system <TEXT>         System prompt
        --stream                Stream output (default); use --no-stream to buffer
```

Streaming is on by default. Pass `--no-stream` to buffer the full response and
print it at the end.

### Environment variables

| Variable            | Required | Purpose                                                                 |
|---------------------|----------|-------------------------------------------------------------------------|
| `ANTHROPIC_API_KEY` | yes      | Authenticates against `api.anthropic.com`.                              |
| `YAYNU_MODEL`       | no       | Default model when `--model` is not supplied. Falls back to `claude-haiku-4-5`. |

The unset-vs-set-to-empty distinction matters for `ANTHROPIC_API_KEY`: unset is
a user-config error (`error: … is not set`, exit 2); set-to-empty is forwarded
to the provider as-is (which returns an authentication error, exit 1).

### Exit codes

| Code | Meaning                                                                 |
|------|-------------------------------------------------------------------------|
| `0`  | Success, or `--help` / `--version` rendered.                            |
| `1`  | API / runtime failure (auth, rate limit, network, server, other).       |
| `2`  | User error (missing prompt, unknown flag, malformed `--max-tokens`, `ANTHROPIC_API_KEY` unset). |

## Testing

```sh
fix test
```

runs the unit suite covering `Yaynu.Env` (FFI `getenv` / required-variable
semantics) and `Yaynu.Cli` (parser, `options_of`, env-fallback precedence,
help/version payload detection). It does not hit the network.

### Manual verification checklist

Live Anthropic calls are not automated in Phase 1 — they need a real key and
cost money. After changes that touch `Yaynu.Run` or the provider wiring, run
the checklist by hand:

1. **Happy path (buffered):**
   `ANTHROPIC_API_KEY=… yaynu --no-stream "say hi"` → single-line response,
   exit 0.
2. **Happy path (streaming):**
   `ANTHROPIC_API_KEY=… yaynu "count to 10 slowly"` → characters appear
   incrementally.
3. **System prompt:**
   `ANTHROPIC_API_KEY=… yaynu --system "Reply in Japanese." "What is your name?"`
   → response honours the system instruction.
4. **Explicit model:**
   `ANTHROPIC_API_KEY=… yaynu -m claude-opus-4-7 "hi"` → uses the Opus model.
5. **Missing API key:**
   `unset ANTHROPIC_API_KEY; yaynu "test"` → `error: ANTHROPIC_API_KEY environment variable is not set`,
   exit 2.
6. **Invalid API key:**
   `ANTHROPIC_API_KEY=invalid yaynu "test"` → `error: authentication failed: …`,
   exit 1.

## Known limitations

- No HTTP-proxy support (`httpc-fix` 0.2.0 does not honour `HTTP(S)_PROXY`).
  To force a network-error path for testing, disable the network at the OS
  level rather than relying on a proxy redirect.
- Connection pooling leaks until process exit — acceptable for single-shot
  runs. REPL/TUI modes will need explicit `Client::close` wiring.
- No support for tool use, images, MCP, or multi-turn conversations. Deferred
  to Phase 2+ (see roadmap).

## Roadmap

Directional; no commitments or timelines.

- Config-file support (via `toml-fix`).
- Multi-provider: OpenAI, Gemini adapters behind `LlmProvider`.
- Interactive REPL with readline-style editing.
- Full-screen TUI (`ratatui`-style).
- Tool calling and MCP client integration.
- Persistent conversation history (`sqlite-fix`).
- Token accounting and per-call cost display.
