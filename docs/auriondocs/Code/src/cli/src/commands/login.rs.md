# run

> **File:** `src/cli/src/commands/login.rs`  
> **Kind:** function

```rust
pub fn run(api: &api::Client, github: bool) -> Result<()>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `api` | `&api::Client` | — |
| `github` | `bool` | — |

**Returns:** `Result<()>`


This function starts the GitHub OAuth device-flow login via the `api::Client` when the `github` flag is true, obtaining a device code and guiding the user through verification. It prints the `verification_uri` and `user_code`, attempts to open a browser, then polls with `api.github_complete` until a token is returned, at which point it saves the session (including `handle` and `token`) with `config::save` and prints the authenticated `handle`; if `github` is false, it bails with the message `only --github login is supported`.