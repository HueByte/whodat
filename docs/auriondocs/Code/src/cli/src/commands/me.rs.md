# run

> **File:** `src/cli/src/commands/me.rs`  
> **Kind:** function

```rust
pub fn run(api: &Client) -> Result<()>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `api` | `&Client` | — |

**Returns:** `Result<()>`


The `run` function acts as the glue for the CLI's "me" command. Given a reference to a [`Client`](../api.rs.md), it loads the current session via `config::load()`, uses the session token to fetch the authenticated user's data through `api.me(&session.token)`, and renders the resulting `entry` with `render::entry`, returning `Ok(())` on success.

## Remarks
This small conductor decouples session management, API access, and presentation, making the flow easy to test and reuse across commands that operate on the current user. It centralizes error propagation from `config::load()` and `api.me(...)`, so callers need not handle each failure individually.

## Notes
- If `config::load()` fails (e.g., missing or invalid configuration), the function will return an error with no retry or fallback logic.
- The call to `api.me` relies on a valid `session.token`; if the token is expired or lacks the required scope, the endpoint will fail accordingly.