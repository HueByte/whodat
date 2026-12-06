# CLI core architecture

> The CLI's core data structures, entry points, and command-module organization that drive interaction with the API.

# CLI core architecture

This guide summarizes the CLI's core pieces: the HTTP-facing API layer, the command-line input model and dispatch entrypoint, the commands namespace, the visibility command implementation, and the session/config plumbing. It explains the concrete types and functions the writer documented and how they pass responsibility between parsing, session management, API calls, and command handlers.

## api.rs

Defines the public API client used by the CLI to talk to the server.

The file centers on the [Client](../Code/src/cli/src/api.rs.md) struct, a small container that pairs a `base` URL string with a preconfigured `reqwest::blocking::Client` so higher-level code can make synchronous HTTP requests without rebuilding those primitives each time. The same file also defines the serializable transfer object [Entry](../Code/src/cli/src/api.rs.md) (handle, optional text/avatar, metadata, aliases, visibility flags, timestamps) which represents a user-facing entry returned by the service. In practice callers (for example command handlers) receive or produce `api::Entry` values and rely on a shared [Client](../Code/src/cli/src/api.rs.md) instance to perform the underlying HTTP interactions; this file is consumed by the CLI entrypoint and by command implementations such as the visibility command ([commands/visibility.rs](../Code/src/cli/src/commands/visibility.rs.md)).

## main.rs

Bootstraps the CLI entry point and wires command dispatch.

This file contains the program entrypoint and the high-level wiring that turns parsed arguments into work. The runtime constructs the input model ([Cli](../Code/src/cli/src/main.rs.md)), resolves the global `api` override (so commands know which backend to contact), and then dispatches to the selected subcommand handlers under the `commands` namespace. It depends on and passes a configured [Client](../Code/src/cli/src/api.rs.md) and configuration helpers ([config.rs](../Code/src/cli/src/config.rs.md)) into those handlers so they can load sessions and call the API.

## main.rs

Defines the CLI data structure used for parsing and dispatch.

The [Cli](../Code/src/cli/src/main.rs.md) struct is the clap-driven input model: it contains an optional `command: Option<Command>`, an optional quick-lookup `handle: Option<String>`, and a global `api: Option<String>` flag that overrides the default backend (falling back to `$WHODAT_API` or the public registry). This struct is the bridge from raw command-line arguments into the program: `main` inspects `Cli`, resolves the effective API base URL to instantiate a [Client](../Code/src/cli/src/api.rs.md), and either routes to an explicit `Command` or uses `handle` as a shorthand lookup.

## main.rs

Enum of top-level CLI commands.

The file defines the [Command](../Code/src/cli/src/main.rs.md) enum used by the `Cli` struct to represent explicit subcommands. Those enum variants map directly to the modules exposed by the `commands` namespace (e.g., `login`, `lookup`, `register`, `visibility`) so the `main` routine can dispatch to the correct module implementation. The `Command` enum is therefore the switch that ties parsed user-intent to the organizational boundary provided by [commands/mod.rs](../Code/src/cli/src/commands/mod.rs.md).

## main.rs

Represents alias actions available to the CLI.

The [AliasAction](../Code/src/cli/src/main.rs.md) enum models the three mutations that can be performed on the CLI's alias list: `Add { name: String }`, `Rm { name: String }`, and `Clear`. The writer documents that `Add` should be validated (a maximum of five aliases), and the `Clear` variant links to the configuration subsystem for removing stored aliases. Command handlers interpret `AliasAction` and then coordinate with the configuration functions (load/save/clear in [config.rs](../Code/src/cli/src/config.rs.md)) to persist the requested alias changes.

## commands/mod.rs

This module declares and exposes the CLI command submodules under the `commands` namespace.

This file is a lightweight façade: it declares and re-exports the per-command submodules such as `alias`, `delete`, `login`, `lookup`, `me`, `register`, `set`, `update`, and `visibility` so the rest of the application can reference `commands::login`, `commands::register`, etc. It contains no command behavior itself; instead it provides the stable module-level surface that `main` and other callers use to reach each command's implementation, enabling each command to evolve independently.

## commands/visibility.rs

`discoverable` collaborates directly with `Client` and other members of this topic (10 dependency links).

This module implements the visibility-related operations. The documented orchestration entrypoint is `discoverable(api: &api::Client, on: bool) -> Result<()>`, which delegates the state mutation to the internal `flip` helper and then renders the updated entry via the UI renderer. The `flip` function encapsulates the common pattern of loading the current session via [config::load](../Code/src/cli/src/config.rs.md) to obtain the session token, constructing a partial `api::UpdateRequest` with the provided visibility fields, and calling into the API to perform the update; it returns the updated [api::Entry](../Code/src/cli/src/api.rs.md). Simpler helpers such as `hide`/`unhide` exist to call `flip` with concrete boolean values. The module therefore coordinates three responsibilities: session retrieval ([config.rs](../Code/src/cli/src/config.rs.md)), invocation of the API through the shared [Client](../Code/src/cli/src/api.rs.md), and rendering the returned [Entry](../Code/src/cli/src/api.rs.md) to the user.

## config.rs

`Session` collaborates directly with `AliasAction` and other members of this topic (2 dependency links).

The configuration module focuses on persisting and retrieving the CLI's session data. The [Session](../Code/src/cli/src/config.rs.md) struct is a simple holder for `handle` and `token` strings used to authenticate requests. Utility functions documented in the file include `config_path()` (computes the platform-specific path to `session.json`), `clear()` (removes the session file), and `load`/`save` (to read and write session data). Command implementations (for example the visibility commands in [commands/visibility.rs](../Code/src/cli/src/commands/visibility.rs.md) and alias-affecting handlers driven by [AliasAction](../Code/src/cli/src/main.rs.md)) call these helpers to obtain the current session token or update stored configuration.

How the pieces fit

At runtime `main` parses arguments into the [Cli](../Code/src/cli/src/main.rs.md) model and resolves the effective API base URL to create a shared [Client](../Code/src/cli/src/api.rs.md). It dispatches the chosen [Command](../Code/src/cli/src/main.rs.md) to the corresponding module under [commands/mod.rs](../Code/src/cli/src/commands/mod.rs.md). Individual command handlers follow a common flow: load the session from [config.rs](../Code/src/cli/src/config.rs.md) when authentication is required, call the API using the shared [Client](../Code/src/cli/src/api.rs.md) (producing or consuming [Entry](../Code/src/cli/src/api.rs.md) DTOs), and then render results to the user. This separation keeps parsing, session management, HTTP concerns, and command logic isolated while wiring them together through small, explicit types and functions.

---
*Covers 8 of 8 source files identified for this topic.*

*Synthesised by AurionDocs on 2026-12-06 16:50:07 UTC*
