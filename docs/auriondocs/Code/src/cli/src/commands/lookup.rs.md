# run

> **File:** `src/cli/src/commands/lookup.rs`  
> **Kind:** function

```rust
pub fn run(api: &Client, handle: &str) -> Result<()>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `api` | `&Client` | — |
| `handle` | `&str` | — |

**Returns:** `Result<()>`


Fetches an entry by its `handle` using the provided `&Client` and then renders that entry to the terminal via `render::entry`. The function propagates any errors from the lookup and returns `Ok(())` after rendering, serving as the CLI command bridge between data retrieval and presentation.

## Remarks
This function acts as a thin CLI orchestrator: it retrieves an entry via the provided `api` and then delegates display to `render::entry`. By centralizing data access and presentation, it keeps the command implementation focused and makes error propagation explicit through the return type `Result<()>`.