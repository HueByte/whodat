# ascii.rs

> **Source:** `src/cli/src/ascii.rs`

## Contents

- [load_bytes](#load_bytes)
- [render](#render)
- [render_default](#render_default)
- [write_pixel](#write_pixel)

---

## load_bytes
> **File:** `src/cli/src/ascii.rs`  
> **Kind:** function

```rust
fn load_bytes(source: &str) -> Result<Vec<u8>>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `source` | `&str` | — |

**Returns:** `Result<Vec<u8>>`


load_bytes accepts a string `source` and returns a `Result<Vec<u8>>` containing the bytes loaded from that source. If the string begins with `http://` or `https://`, it fetches the resource synchronously using `reqwest::blocking::get`, enforces HTTP success with `error_for_status()`, and converts the body to a `Vec<u8>` via `bytes()?.to_vec()`. Otherwise, it treats `source` as a filesystem path, builds a `Path` with `Path::new(source)`, and reads the file with `std::fs::read`, attaching contextual information via `with_context` that mentions the path.

### Remarks
By unifying remote and local byte loading under one helper, this function keeps the CLI code concise and reduces duplication. It relies on blocking I/O, making it suitable for synchronous tooling rather than high-concurrency tasks; errors carry helpful context (the path) to aid debugging. If you pass an invalid URL or a missing file, the error propagates through the `Result`.

### Example
```rust
// URL case
let data = load_bytes("https://example.com/resource.bin")?;
assert!(!data.is_empty());

// Local file case
let data = load_bytes("/path/to/resource.bin")?;
assert!(!data.is_empty());
```

### Notes
- This function performs blocking I/O via `reqwest::blocking`; avoid calling it on async runtimes or UI threads where you want to stay responsive.
- URL detection is naive: it only treats sources starting with `http://` or `https://` as remote; other strings are treated as local paths, so misformatted URLs may be attempted as file paths.

---

## render
> **File:** `src/cli/src/ascii.rs`  
> **Kind:** function

```rust
pub fn render(source: &str, width: u32) -> Result<String>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `source` | `&str` | — |
| `width` | `u32` | — |

**Returns:** `Result<String>`


The `render` function converts an image described by `source` into a terminal-friendly ANSI art string. It decodes the image bytes, resizes the image to the requested `width`, and encodes two image rows into each terminal row to produce a visually compact representation. The height is computed to preserve aspect ratio and then forced to be even, ensuring a stable two-row-per-line encoding; the output is assembled by pairing top and bottom pixels per column via `write_pixel` and returned as a `String` containing ANSI color sequences. This is the go-to primitive when you want to display an image inside a console application without a GUI, producing ready-to-print art rather than raw image data.

---

## render_default
> **File:** `src/cli/src/ascii.rs`  
> **Kind:** function

```rust
pub fn render_default(source: &str) -> Result<String>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `source` | `&str` | — |

**Returns:** `Result<String>`


The function `render_default` renders the provided `source` using the library’s default wrapping width by delegating to `render(source, DEFAULT_WIDTH)`. This is a convenience wrapper intended for callers who want the standard layout without specifying a width; for custom widths, call `render` directly with the desired value.

### Remarks
Providing `render_default` isolates the default width policy behind a simple name, reducing repetition of the width argument across call sites. It relies on the shared `render` implementation and the `DEFAULT_WIDTH` constant, so any changes to the default width affect all call sites transparently through this wrapper.

---

## write_pixel
> **File:** `src/cli/src/ascii.rs`  
> **Kind:** function

```rust
fn write_pixel(out: &mut String, top: &Rgba<u8>, bot: &Rgba<u8>) -> Result<()>
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `out` | `&mut String` | — |
| `op` | `&Rgba<u8>` | — |
| `bot` | `&Rgba<u8>` | — |

**Returns:** `Result<()>`


Renders a terminal pixel by encoding two RGBA inputs into ANSI color escapes and a block character. It appends to the mutable `out` string with the top pixel's color as the foreground and the bottom pixel's color as the background, using 24-bit color escapes and the upper-half block `\u{2580}` to combine two vertical pixels into one terminal cell. If both inputs are fully transparent (alpha == 0), it emits an ANSI reset (`\x1b[0m`) to clear styling and returns early.

---