# config.rs

> **Source:** `src/cli/src/config.rs`

## Contents

- [Session](#session)
- [clear](#clear)
- [config_path](#config_path)
- [load](#load)
- [save](#save)

---

## Session
> **File:** `src/cli/src/config.rs`  
> **Kind:** struct

```rust
pub struct Session {
    pub handle: String,
    pub token: String,
}
```


`Session` is a lightweight data container that groups the session's identifier (`handle`) and authentication token (`token`) as `String` values. It provides a cohesive unit to pass around session credentials within the CLI configuration, instead of threading two separate strings through call-sites.

---

## clear
> **File:** `src/cli/src/config.rs`  
> **Kind:** function

```rust
pub fn clear() -> Result<()>
```

**Returns:** `Result<()>`


Deletes the configuration file determined by `config_path()` if it already exists, serving as a focused cleanup when resetting CLI configuration. It computes the path, checks for existence, and removes the file if present; otherwise it completes with `Ok(())`.

### Remarks
This function acts as a minimal cleanup primitive for the CLI configuration subsystem. It centralizes the removal semantics behind a single call, ensuring callers share the same error handling and file-location logic provided by `config_path()` and `fs::remove_file`.

### Notes
- This function only touches the single file at the path returned by `config_path()`; it does not touch directories or other artifacts.
- There is a small race between the `exists()` check and `remove_file` in multi-process scenarios; if another process deletes or creates the file between these steps, `remove_file` may fail and propagate an error.

---

## config_path
> **File:** `src/cli/src/config.rs`  
> **Kind:** function

```rust
fn config_path() -> Result<PathBuf>
```

**Returns:** `Result<PathBuf>`


config_path determines the path to the application's session data file inside the user's configuration directory. It queries the platform config directory via `dirs::config_dir()`, appends the app subdirectory `whodat`, and then returns the full path to `session.json`. If the config directory cannot be found, it returns an error with context.

### Remarks
By centralizing path construction, this function shields callers from platform-specific layout decisions and makes it easy to relocate or rename the config file in one place. It also propagates configuration-dir lookup failures so callers can handle them appropriately.

### Notes
- This function does not create directories; ensure the configuration directory and its `whodat` subdirectory exist before attempting I/O.

---

## load
> **File:** `src/cli/src/config.rs`  
> **Kind:** function

```rust
pub fn load() -> Result<Session>
```

**Returns:** `Result<Session>`


Loads the current `Session` by resolving the configured path with `config_path`, reading the file via `fs::read`, and deserializing the bytes with `serde_json::from_slice` into a `Session`. It returns a `Result<Session>` and propagates I/O or JSON errors; if the file cannot be read, the error is augmented with context like `no session at {path} — run `whodat register` first`.

### Remarks
This function acts as a small persistence boundary for the `Session` type: it encapsulates where the session is stored, how it is loaded from disk, and how it is reconstructed from JSON. It centralizes user-facing error messaging to guide registration when no session exists, and it relies on the `Session` type being deserializable via `serde_json`.

### Notes
- The `with_context` augmentation ensures that a missing or unreadable session yields a helpful hint to run `whodat register` rather than a raw I/O error.

---

## save
> **File:** `src/cli/src/config.rs`  
> **Kind:** function

```rust
pub fn save(session: &Session) -> Result<()>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `session` | `&Session` | — |

**Returns:** `Result<()>`


Persists a `Session` to the configuration file by resolving the target path with `config_path()`, then ensuring its parent directory exists with `fs::create_dir_all`. It serializes `session` to pretty JSON via `serde_json::to_vec_pretty` and writes the bytes to that path using `fs::write`, propagating any errors to the caller via `?`.

### Remarks
This function centralizes the persistence of CLI session state, combining path resolution, directory creation, and file I/O into one call. Using `serde_json::to_vec_pretty` produces a human-friendly JSON file, which is helpful for manual inspection or debugging. Error propagation with `?` ensures callers can react to both I/O and serialization failures.

### Notes
- Not atomic: a failure during serialization or disk I/O can leave a partially written file.
- If `config_path()` yields a path with no parent, no directory is created.


---