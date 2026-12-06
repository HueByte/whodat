# register.rs

> **Source:** `src/cli/src/commands/register.rs`

## Contents

- [register_password](#register_password)
- [run](#run)

---

## register_password
> **File:** `src/cli/src/commands/register.rs`  
> **Kind:** function

```rust
fn register_password(
    api: &api::Client,
    handle: &str,
    text: Option<&str>,
    avatar_ascii: Option<&str>,
    metadata: Option<&BTreeMap<String, String>>,
) -> Result<api::TokenResponse>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `api` | `&api::Client` | — |
| `handle` | `&str` | — |
| `ext` | `Option<&str>` | — |
| `avatar_ascii` | `Option<&str>` | — |
| `etadata` | `Option<&BTreeMap<String, String>>` | — |

**Returns:** `Result<api::TokenResponse>`


Collects a password and its confirmation, ensures they match, and then delegates to the API client to register a new account for the given handle. It forwards optional `text`, `avatar_ascii`, and `metadata` through to the API as part of the `api::RegisterRequest` and returns the resulting `api::TokenResponse` on success; otherwise it bails when the passwords do not match.

### Remarks
This function encapsulates the password-based registration flow inside the CLI layer. By validating the password before making the API call, it prevents unnecessary network requests and centralizes user-input validation for sign-up. It relies on `api::Client` to perform the actual registration and yields a `TokenResponse` on success, keeping this symbol focused on input handling and payload assembly.

---

## run
> **File:** `src/cli/src/commands/register.rs`  
> **Kind:** function

```rust
pub fn run(
    api: &api::Client,
    handle: &str,
    github: bool,
    profile_path: Option<PathBuf>,
    text: Option<String>,
    avatar: Option<String>,
    meta: Vec<(String, String)>,
) -> Result<()>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `api` | `&api::Client` | — |
| `handle` | `&str` | — |
| `github` | `bool` | — |
| `profile_path` | `Option<PathBuf>` | — |
| `ext` | `Option<String>` | — |
| `avatar` | `Option<String>` | — |
| `eta` | `Vec<(String, String)>` | — |

**Returns:** `Result<()>`


`run` implements the registration command by loading a profile (from `profile_path` if provided, otherwise default), merging it with optional `text`, `avatar`, and `meta` values, and then delegating to either `register_github` or `register_password` based on the `github` flag. It persists the resulting session via `config::save` and prints the newly registered handle.

### Remarks
Because it branches on the `github` flag, this function serves as a thin orchestration layer over two backends, preserving a stable CLI surface while swapping the registration strategy. It centralizes profile handling using `profile::Profile::load`, `profile::Profile::default`, and `profile::merge` to compose the identity, then converts the avatar to ASCII with `ascii::render_default` when available. By saving the `config::Session` returned from the backend to disk via `config::save`, it enables a persisted authenticated state across CLI invocations. Errors propagate with `?`, ensuring callers can handle failure paths consistently.

### Notes
- Side effects include writing to disk with `config::save` and printing the registered handle to stdout. 
- Relies on `profile::merge` to combine input with existing profile data; if inputs are absent, defaults are used. 
- Registration path is strictly chosen by the `github` boolean; there is no mixed or dual-path behavior in a single call.

---