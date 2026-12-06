# CLI configuration and session management

> Managing CLI sessions, persisted config paths, and profile merging for user preferences.

This topic covers the small CLI surface that manages a persisted session file and an independent profile-merging utility. The pieces here are intended for simple, predictable behavior: a compact `Session` value and file utilities that centralize where session data lives and how it is removed, plus a small `Profile` type and a pure merge helper for assembling final user-facing values.

## src/cli/src/config.rs
Represents a persisted CLI session state.
The file defines the [Session](../Code/src/cli/src/config.rs.md) struct — a lightweight container with two String fields: `handle` and `token` — intended to be passed around as a single credentials unit. It also exposes filesystem-oriented operations: the [clear](../Code/src/cli/src/config.rs.md) function deletes the single configuration file if present (using the path produced by [config_path](../Code/src/cli/src/config.rs.md)), and `config_path` computes that location under the platform config directory (appending `whodat/session.json` and returning a `PathBuf` or an error when the config directory cannot be found). The module also lists `load` and `save` helpers (for reading and writing session data) so callers have a single place to obtain, persist, and remove the CLI session artifact; within this topic `config.rs` is the persisted-state provider used by the application entrypoint.

## src/cli/src/config.rs
Computes the path to the CLI configuration file.
The `config_path` function (in [config.rs](../Code/src/cli/src/config.rs.md)) centralizes platform-specific path construction: it queries `dirs::config_dir()`, appends the `whodat` subdirectory, and returns the full `session.json` path or an error with context when the platform config directory is unavailable. Because other functions in the same file — notably [clear](../Code/src/cli/src/config.rs.md) — rely on this routine, callers are insulated from layout details and can depend on a single canonical location for session data; `main.rs` is documented as depending on this config module to perform CLI-level session operations.

## src/cli/src/profile.rs
Defines user profile data used for merging and personalization.
This file declares the [Profile](../Code/src/cli/src/profile.rs.md) struct which holds optional `text` and `avatar` fields and a `metadata` map typed as `BTreeMap<String, String>` with a `serde(default)` so missing metadata deserializes as an empty map. It also provides a pure utility, [merge](../Code/src/cli/src/profile.rs.md), that accepts a `Profile`, optional `text` and `avatar` overrides, and a `Vec<(String,String)>` of extra metadata entries; `merge` returns a tuple of the effective `text`, `avatar`, and a merged `BTreeMap` where supplied keys overwrite the profile's existing keys. No cross-file relationships are specified for `profile.rs` in the provided material, so it presents itself as a standalone helper for producing a final, non-mutating view of profile data that other CLI code can call when composing personalization state.

## src/cli/src/profile.rs
Merges profile data to produce a coherent CLI configuration.
The [merge](../Code/src/cli/src/profile.rs.md) function is explicitly designed to build a final representation from a base `Profile` plus overrides: it prefers provided `Option<String>` overrides over the profile's fields and folds the `Vec<(String,String)>` into a new `BTreeMap` that overwrites any existing keys from the original `metadata`. Important semantics are that the original `Profile` is not mutated and the resulting `metadata` map has deterministic ordering courtesy of `BTreeMap`, which aids predictable serialization and testing. This routine is the canonical place to reconcile persisted profile values with command-line overrides or extra key/value pairs before rendering or sending profile data elsewhere.

## src/cli/src/main.rs
`main` collaborates directly with `clear` and other members of this topic (2 dependency links).
The entrypoint module defines the CLI input model and a small set of command-related types. The `Cli` struct (in [main.rs](../Code/src/cli/src/main.rs.md)) captures top-level arguments: an optional `command` parsed into the `Command` enum, an optional one-shot `handle` for quick lookups, and a global `api` option that overrides the backend URL. The `AliasAction` enum models alias mutations with variants `Add { name }`, `Rm { name }`, and `Clear`; the `Clear` variant is explicitly tied to the configuration cleanup behavior documented in [config.rs](../Code/src/cli/src/config.rs.md). The module also exposes `main` and helpers such as `parse_kv`, and the file is documented as depending on the config utilities for session/alias operations.

How the pieces fit
The runtime dependency flow is straightforward: `main.rs` is the CLI driver that parses arguments and dispatches actions; when a command needs to inspect or mutate persisted session state it calls into the routines in [config.rs](../Code/src/cli/src/config.rs.md) (using `config_path` to locate the file and `clear` to remove it). Profile handling is orthogonal: [profile.rs](../Code/src/cli/src/profile.rs.md) offers a pure `merge` utility and a compact `Profile` shape that any CLI command can use to compute the final `text`, `avatar`, and metadata map before presenting or persisting personalization. Overall the pattern is small, single-responsibility modules where `config.rs` encapsulates persistence details, `profile.rs` encapsulates in-memory merging logic, and `main.rs` orchestrates behavior and ties those pieces to command-line input.

---
*Covers 5 of 5 source files identified for this topic.*

*Synthesised by AurionDocs on 2026-12-06 16:51:04 UTC*
