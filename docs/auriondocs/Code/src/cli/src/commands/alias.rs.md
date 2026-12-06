# run

> **File:** `src/cli/src/commands/alias.rs`  
> **Kind:** function

```rust
pub fn run(api: &api::Client, action: AliasAction) -> Result<()>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `api` | `&api::Client` | — |
| `action` | [`AliasAction`](../main.rs.md) | — |

**Returns:** `Result<()>`


Mutates the authenticated user\'s alias list according to the provided [`AliasAction`](../main.rs.md). It loads the current session via `config::load`, fetches the user with `api.me`, and clones the existing `aliases`. It then mutates the list as follows: for `AliasAction::Add { name }`, it trims and lowercases the name, rejects duplicates and a maximum of five aliases, and appends the new alias; for `AliasAction::Rm { name }`, it trims and lowercases the name, removes all matches, and errors if none were found; for `AliasAction::Clear`, it clears the list. The updated alias set is persisted through `api.update` with an `api::UpdateRequest`, and the function prints either `no aliases` or the server-provided comma-separated list from `entry.aliases`.

## Remarks
This function centralizes alias management in the CLI by encapsulating input normalization, validation (duplicate checks and max size), and server persistence behind a single entry point. It relies on the [`AliasAction`](../main.rs.md) enum to express the intent of the mutation and on the authenticated `api::Client` to persist changes, ensuring consistent behavior across alias-modifying commands. By returning the server-confirmed state, it guards the user interface against client-side drift and potential server-side normalization.

## Notes
- The final output you see is produced from the server response (`entry.aliases`) rather than the local `aliases` vector, so any server-side normalization or constraints will be reflected in what is printed.