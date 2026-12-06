# run

> **File:** `src/cli/src/commands/delete.rs`  
> **Kind:** function

```rust
pub fn run(api: &Client, yes: bool) -> Result<()>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `api` | `&Client` | — |
| `yes` | `bool` | — |

**Returns:** `Result<()>`


Loads the current session from local config via `config::load()` and, unless `yes` is true, prompts with `delete @{session.handle} permanently? [y/N]` and aborts with `aborted` if the answer isn't `y` or `yes`. If confirmed, it calls the remote API via `api.delete(&session.token)` to delete the session, then clears local state via `config::clear()` and prints the value `deleted` via `println!` before returning `Ok(())`.