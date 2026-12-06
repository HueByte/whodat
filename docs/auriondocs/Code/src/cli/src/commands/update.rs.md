# run

> **File:** `src/cli/src/commands/update.rs`  
> **Kind:** function

```rust
pub fn run(check_only: bool) -> Result<()>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `check_only` | `bool` | — |

**Returns:** `Result<()>`


`run` orchestrates the CLI's self-update flow by configuring a GitHub-based updater with the current crate version and repository details (owner `HueByte`, repo `whodat`, bin `whodat`), then either checking for a newer release or applying the update. If `check_only` is true, it fetches the latest release via `updater.get_latest_release()`, prints the current version (from `cargo_crate_version!()`) and the latest version, and signals whether an update is available (hint: run `whodat update`) or that it is up to date. If `check_only` is false, it performs the update via `updater.update()` and prints whether it is already on the latest version or has been updated.

## Remarks
`run` serves as the single, centralized entry point for the CLI's self-update logic. By encapsulating updater configuration (owner `HueByte`, repo `whodat`, bin `whodat`, and non-interactive mode via `no_confirm(true)`) and branching between a dry-run check and a real update, it ensures consistent user-facing messaging and predictable behavior across update invocations. It relies on the `self_update` crate to fetch and apply releases from GitHub and uses `cargo_crate_version!()` for the current version.

## Notes
- Errors from the updater propagate to the caller as `Result<()>`; callers should handle or propagate them.