# render.rs

> **Source:** `src/cli/src/render.rs`

## Contents

- [chrono_compat](#chrono_compat)
- [entry](#entry)

---

## chrono_compat
> **File:** `src/cli/src/render.rs`  
> **Kind:** module


Tiny, stdlib-only date formatting utility. It exposes `format_unix` to convert a Unix timestamp into a `YYYY-MM-DD` string without pulling in the `chrono` crate, keeping the CLI light-weight. The conversion relies on a private helper, `civil_from_days`, which inverts Howard Hinnant's days-from-civil algorithm to derive `(year, month, day)` from a count of days since the Unix epoch.

### Remarks
This module centralizes a small, dependency-free date formatter used by the CLI renderer to display dates from Unix timestamps. By avoiding the `chrono` crate, it keeps the binary lean while providing a precise `YYYY-MM-DD` date in UTC. The private `civil_from_days` implements Howard Hinnant's days-from-civil algorithm inverted to convert a day count into `(year, month, day)`, keeping the public surface minimal and focused on formatting.

### Notes
- The input timestamp is interpreted as seconds since the Unix epoch; the resulting string represents the date in UTC with no time-of-day component.
- The calculation uses Euclidean division (`div_euclid`) to correctly handle negative timestamps, so dates before the epoch are supported.

---

## entry
> **File:** `src/cli/src/render.rs`  
> **Kind:** function

```rust
pub fn entry(e: &Entry)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `e` | `&Entry` | — |


Renders an `Entry` to standard output by composing a two-column visual: an optional ASCII avatar on the left and a right-hand block with the entry’s header, aliases, visibility flags, and optional text. It formats the handle with bold styling and the registration timestamp with a dimmed label, applies color to flags and keys, wraps long text to `RIGHT_WIDTH`, and prints the assembled lines, ending with a blank line for separation.

### Remarks
Acts as a presentation helper for CLI rendering of an `Entry`. It encapsulates conditional pieces (aliases, hidden/undiscoverable flags, and optional text) so other code doesn't have to repeat layout logic. The function aligns the avatar block with the right-hand content by computing a common height and printing line-by-line, preserving a clean two-column layout even when the avatar is missing or when there are many metadata items.

### Notes
- This function prints to `stdout` and thus has IO side effects; consider capturing `stdout` in tests to verify formatting.
- The layout relies on `AVATAR_WIDTH` and `RIGHT_WIDTH`; changing these constants affects alignment and wrapping.
- ANSI styling (e.g. `bold`, `dimmed`, `yellow`, `cyan`) may not render identically in non-color environments.

---