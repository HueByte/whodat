# main.rs

> **Source:** `src/cli/src/main.rs`

## Contents

- [Cli](#cli)
- [AliasAction](#aliasaction)
- [Command](#command)
- [main](#main)
- [parse_kv](#parse_kv)

---

## Cli
> **File:** `src/cli/src/main.rs`  
> **Kind:** struct

```rust
struct Cli {
    #[command(subcommand)]
    command: Option<Command>,

    handle: Option<String>,

    #[arg(long, global = true)]
    api: Option<String>,
}
```


The `Cli` struct models the top-level arguments for this CLI. It optionally carries a subcommand (`command`) that, when present, is parsed into the `Command` enum, and it can also hold a `handle` (`Option<String>`) as a shorthand for performing a lookup with `whodat lookup <handle>`. Additionally, a global `api` (`Option<String>`) option allows overriding the base URL used to reach the API, defaulting to the environment variable `$WHODAT_API` or to the public registry when not provided. Together, these fields define the input state that determines which operation to execute and from where to fetch data.

### Remarks
This type acts as a thin, clap-driven input model that centralizes how the CLI is invoked, serving as the bridge between raw command-line arguments and the internal `Command` dispatch. It keeps concerns separated: `command` selects explicit actions via `Command`, while `handle` provides a quick lookup path and `api` offers runtime backend configuration for all commands.

### Notes
- The `api` flag is global, so subcommands inherit it without repeating the option.
- If both `command` and `handle` are provided, ensure your runtime logic resolves to a deterministic path to avoid ambiguity.

---

## AliasAction
> **File:** `src/cli/src/main.rs`  
> **Kind:** enum

```rust
pub enum AliasAction {
    Add { name: String },
    Rm { name: String },
    Clear,
}
```


`AliasAction` encodes the mutating operations on the CLI's alias list. It has three variants: `Add { name: String }` (adding an alias, subject to a maximum of five total), `Rm { name: String }` (removing a named alias), and [`Clear`](config.rs.md) (removing all aliases).

### Remarks
AliasAction acts as a small, typed command that conveys what mutation should be performed on the alias collection. By representing each mutation as a separate variant, it enables precise dispatching to handlers and straightforward validation (e.g., enforcing the five-alias cap at the mutation boundary). The `Add` variant carries the `name` payload, making intent explicit and centralizing validation of input shape at the call site.

---

## Command
> **File:** `src/cli/src/main.rs`  
> **Kind:** enum

```rust
enum Command {
    Lookup { handle: String },

    Register {
        handle: String,

        #[arg(long)]
        github: bool,

        #[arg(long)]
        profile: Option<PathBuf>,

        #[arg(long)]
        text: Option<String>,

        #[arg(long)]
        avatar: Option<String>,

        #[arg(long = "meta", value_parser = parse_kv)]
        meta: Vec<(String, String)>,
    },

    Login {
        #[arg(long, default_value_t = true)]
        github: bool,
    },

    Set {
        #[arg(long)]
        profile: Option<PathBuf>,
        #[arg(long)]
        text: Option<String>,
        #[arg(long)]
        avatar: Option<String>,
        #[arg(long = "meta", value_parser = parse_kv)]
        meta: Vec<(String, String)>,
    },

    Me,

    Hide,

    Unhide,

    Discoverable,

    Undiscoverable,

    Alias {
        #[command(subcommand)]
        action: AliasAction,
    },

    Delete {
        #[arg(long)]
        yes: bool,
    },

    Update {
        #[arg(long)]
        check: bool,
    },
}
```


The `Command` enum aggregates all top-level CLI actions exposed by the whodat client. Each variant corresponds to a distinct user operation (e.g., `Lookup`, `Register`, `Login`, `Set`, `Me`, [`Hide`](commands/visibility.rs.md), [`Unhide`](commands/visibility.rs.md), [`Discoverable`](commands/visibility.rs.md), `Undiscoverable`, `Alias`, `Delete`, `Update`), and Clap derives parsing to turn command-line input into these strongly-typed variants for dispatch to the appropriate handlers.

### Remarks
At a high level, `Command` defines the external surface of the CLI and acts as a contract between the user interface and the internal command handlers. The `Alias` variant delegates to a nested `AliasAction` subcommand, illustrating how the enum composes with subcommands to model more complex workflows without leaking implementation details.

### Notes
- Multiple `--meta` entries are supported for `Register` and are collected into the `meta` vector; the order is preserved.


---

## main
> **File:** `src/cli/src/main.rs`  
> **Kind:** function

```rust
fn main() -> anyhow::Result<()>
```

**Returns:** `anyhow::Result<()>`


The `main` function is the program's entry point that wires the CLI to the application logic. It parses the CLI with `Cli::parse()`, constructs an API client via `api::Client::from_env(cli.api.as_deref())?`, and dispatches to the appropriate command handler by pattern matching on `(cli.command, cli.handle)`, invoking the corresponding `commands::<module>::run(...)` function (for example `commands::lookup::run`, `commands::register::run`, `commands::login::run`, or `commands::set::run`).

### Remarks
`main` acts as the CLI orchestration boundary, delegating all command-specific work to modular handlers. By centralizing CLI parsing and API client setup, it keeps business logic in the `commands::*` modules, enabling easier testing and maintenance. The `(None, None)` branch prints the help via `<Cli as clap::CommandFactory>::command().print_help()?` when no arguments are supplied.

---

## parse_kv
> **File:** `src/cli/src/main.rs`  
> **Kind:** function

```rust
fn parse_kv(s: &str) -> Result<(String, String), String>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `s` | `&str` | — |

**Returns:** `Result<(String, String), String>`


Parses a single `key=value` pair from the input string and returns the pair as `(String, String)` on success, or an error `String` on failure. It uses `split_once('=')` to locate the first delimiter; if no delimiter is found, it returns an `Err` with a message like `expected key=value, got <input>`. The key is trimmed with `trim()` and converted to a `String`, while the value is taken as-is after the delimiter.

### Notes
- Only the first `=` is treated as the separator; any additional `=` characters are preserved in the value.

---