# run

> **File:** `src/cli/src/commands/set.rs`  
> **Kind:** function

```rust
pub fn run(
    api: &api::Client,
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
| `profile_path` | `Option<PathBuf>` | — |
| `ext` | `Option<String>` | — |
| `avatar` | `Option<String>` | — |
| `eta` | `Vec<(String, String)>` | — |

**Returns:** `Result<()>`


CLI helper that updates the current user's profile by merging provided input with stored profile data and pushing the result to the API, then rendering the updated entry.

It loads a session via `config::load()`, loads the profile from `profile_path` (or uses `Profile::default()`), merges `text`, `avatar`, and `meta` with the stored profile using `profile::merge`, renders the avatar to ASCII with `ascii::render_default` when present, and calls `api.update` with an `api::UpdateRequest` built from the merged result; finally it renders the returned entry with `render::entry`.

## Remarks
This function acts as the orchestration point for a profile update, coordinating session retrieval, profile loading, and the API call. It delegates the heavy lifting of merging inputs to `profile::merge` and the ASCII avatar rendering to `ascii::render_default`, and it only transmits `metadata` when there is something to send, avoiding empty payloads. It then hands off the final entry to `render::entry` to present the result to the user.