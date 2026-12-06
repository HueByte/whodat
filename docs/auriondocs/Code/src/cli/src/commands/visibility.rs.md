# visibility.rs

> **Source:** `src/cli/src/commands/visibility.rs`

## Contents

- [discoverable](#discoverable)
- [flip](#flip)
- [hide](#hide)
- [unhide](#unhide)

---

## discoverable
> **File:** `src/cli/src/commands/visibility.rs`  
> **Kind:** function

```rust
pub fn discoverable(api: &api::Client, on: bool) -> Result<()>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `api` | `&api::Client` | — |
| `on` | `bool` | — |

**Returns:** `Result<()>`


Invokes `flip` to set the discoverable state to the provided `on` value and immediately renders the updated entry via `render::entry`. It takes an `&api::Client` and a boolean `on` and propagates any error from `flip` to the caller.

### Remarks
Serves as an orchestration helper within the visibility workflow: it separates the mutation of the discoverable flag from the UI rendering, ensuring consistent feedback to users. By delegating the state change to `flip` and the display to `render::entry`, it keeps higher-level command logic focused on flow control.

### Notes
- Propagates errors from `flip` to the caller; callers should handle the `Result<()>` to surface user-friendly errors.

---

## flip
> **File:** `src/cli/src/commands/visibility.rs`  
> **Kind:** function

```rust
fn flip(
    api: &api::Client,
    is_hidden: Option<bool>,
    random_visible: Option<bool>,
) -> Result<api::Entry>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `api` | `&api::Client` | — |
| `is_hidden` | `Option<bool>` | — |
| `random_visible` | `Option<bool>` | — |

**Returns:** `Result<api::Entry>`


flip loads the current session with `config::load()` to obtain a session token and then calls `api.update` using that token and a partial `api::UpdateRequest` containing the provided `is_hidden` and `random_visible` values, while the rest of the fields are filled with `Default::default()`. It returns a `Result<api::Entry>` representing the updated entry or propagates any error from session loading or the API update.

### Remarks
Encapsulates the pattern of loading the session and forwarding a partial update to the API. By keeping visibility toggling in a single function, the CLI's visibility commands share a consistent error-handling path and avoid duplicating session-management logic.

### Notes
- Passing `None` for both `is_hidden` and `random_visible` may result in no change to those attributes; explicitly provide the flags you intend to update.
- `..Default::default()` fills other fields with their defaults, so verify the API's handling of defaults to avoid unintended resets.

---

## hide
> **File:** `src/cli/src/commands/visibility.rs`  
> **Kind:** function

```rust
pub fn hide(api: &api::Client) -> Result<()>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `api` | `&api::Client` | — |

**Returns:** `Result<()>`


The `hide` function updates the visibility entry by delegating to `flip` with `Some(true)` and then renders the updated entry via `render::entry`, returning `Ok(())` on success. It propagates any error from `flip` to the caller.

### Remarks
Wrapping the operation in `hide` provides a clear, intention-revealing API for concealing a visibility entry rather than invoking the lower-level `flip` logic directly. It coordinates a state change with a UI update by calling `render::entry` on the resulting entry, ensuring the interface reflects the new state. Keeping this as a dedicated symbol isolates changes to the hide behavior from call sites and other visibility actions.

### Notes
- Because the function uses the `?` operator, any error from `flip` will be returned to the caller and `render::entry` will not run.

---

## unhide
> **File:** `src/cli/src/commands/visibility.rs`  
> **Kind:** function

```rust
pub fn unhide(api: &api::Client) -> Result<()>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `api` | `&api::Client` | — |

**Returns:** `Result<()>`


Unhide sets the hidden flag of the current entry to false by calling the shared `flip` operation with `Some(false)`, then renders the updated entry via `render::entry` and returns `Ok(())` on success.

### Remarks
This function acts as a small CLI wrapper around the shared `flip` capability, providing a named action for un-hiding an entry. It relies on `flip` to perform the actual state change and on `render::entry` to reflect the updated state to the user. By exposing a dedicated `unhide` symbol, the codebase keeps visibility-related actions explicit and consistent with related visibility commands.

### Notes
- Propagates errors from `flip` to the caller (via `?`), so callers must handle potential failures.

---