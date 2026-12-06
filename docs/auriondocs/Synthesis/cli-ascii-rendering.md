# CLI ASCII rendering

> Rendering ASCII art in the CLI via byte loading, pixel rendering, and a separate render entry point.

# CLI ASCII rendering

This guide explains the small CLI-focused ASCII/ANSI art renderer and the CLI entry point that lays out an `Entry` with an optional avatar. Read this if you need to understand where image bytes are sourced, how the ASCII art string is produced or when a default representation is used, and how the renderer output is embedded into the two-column CLI layout.

## ascii.rs

Public rendering function for ASCII output.

The [render](../Code/src/cli/src/ascii.rs.md) function is the public surface that converts an image identified by a `source` string into a terminal-friendly ANSI art string. According to the writer, it handles decoding image bytes and producing the multiline ANSI result that the CLI prints; it composes lower-level helpers in the same file (for example, pixel-level helpers) and returns the assembled string wrapped in a `Result`.

## ascii.rs

Loads raw bytes from a source string for rendering.

The [load_bytes](../Code/src/cli/src/ascii.rs.md) helper centralizes obtaining raw bytes from either a remote URL or a local filesystem path. If the source begins with `http://` or `https://` it performs a synchronous fetch with `reqwest::blocking::get` and converts the response body into a `Vec<u8>`; otherwise it treats the input as a filesystem path and reads the file with `std::fs::read`, attaching path context to errors. The writer emphasizes this function is blocking (suitable for synchronous CLI tooling) and that URL detection is intentionally simple, delegating error propagation to the caller.

## ascii.rs

Renders a default ASCII representation when no source is provided.

The [render_default](../Code/src/cli/src/ascii.rs.md) function provides a fallback ASCII representation the CLI can use when no image `source` is available or when rendering from bytes is not possible. The renderer code keeps this default path separate so callers (like the CLI entry code) can request a known, consistent avatar block without reimplementing layout or fallback rules.

## render.rs

Exposes the rendering entry point used by the CLI renderer.

The [entry](../Code/src/cli/src/render.rs.md) function is the CLI presentation helper that composes a two-column layout for an `Entry`: an optional ASCII avatar on the left and a right-hand block containing the handle (bolded), registration timestamp (formatted via a small internal date helper), aliases, visibility flags, and optional wrapped text. It aligns the avatar and right-hand block by computing a common height and printing line-by-line, applies styling (bold/dim/color) and wraps long text to a configured width, and always prints a blank line after the assembled block.

How the pieces fit

- The byte-loading helper [load_bytes](../Code/src/cli/src/ascii.rs.md) is the source-of-truth for obtaining image bytes (remote or local) that the renderer needs. 
- The public [render](../Code/src/cli/src/ascii.rs.md) function builds the ANSI art string from those bytes, using smaller helpers in the same module (including the file's pixel- and line-level utilities) and falling back to [render_default](../Code/src/cli/src/ascii.rs.md) when appropriate. 
- The CLI [entry](../Code/src/cli/src/render.rs.md) consumes the renderer output (the optional ASCII avatar) and composes it with the entry metadata into a two-column terminal layout, keeping layout and presentation concerns centralized so callers only need to supply an `Entry`.

---
*Covers 4 of 4 source files identified for this topic.*

*Synthesised by AurionDocs on 2026-12-06 16:50:37 UTC*
