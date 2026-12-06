# profile.rs

> **Source:** `src/cli/src/profile.rs`

## Contents

- [Profile](#profile)
- [merge](#merge)

---

## Profile
> **File:** `src/cli/src/profile.rs`  
> **Kind:** struct

```rust
pub struct Profile {
    pub text: Option<String>,
    pub avatar: Option<String>,
    #[serde(default)]
    pub metadata: BTreeMap<String, String>,
}
```


Profile is a lightweight data container that represents a user's profile with an optional `text` bio, an optional `avatar` reference, and a flexible `metadata` map. It is designed for easy serialization and passing around as a single unit, with `metadata` defaulting to an empty map to simplify deserialization and usage.

### Remarks
Using `BTreeMap<String, String>` for `metadata` provides deterministic iteration order, which is useful for predictable serialization and consistent tests. The `serde(default)` attribute on `metadata` ensures that missing metadata deserializes to an empty collection instead of `None`, reducing boilerplate for consumers of the type. Together, this struct offers a compact, extensible profile representation that can be extended with additional fields without breaking changes.

### Notes
- Be mindful that `text` and `avatar` are optional; downstream code should gracefully handle `None` values.

---

## merge
> **File:** `src/cli/src/profile.rs`  
> **Kind:** function

```rust
pub fn merge(
    profile: Profile,
    text: Option<String>,
    avatar: Option<String>,
    meta: Vec<(String, String)>,
) -> (Option<String>, Option<String>, BTreeMap<String, String>)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `profile` | `Profile` | — |
| `ext` | `Option<String>` | — |
| `avatar` | `Option<String>` | — |
| `eta` | `Vec<(String, String)>` | — |

**Returns:** `(Option<String>, Option<String>, BTreeMap<String, String>)`


Given a `Profile`, this function optionally overrides its `text` and `avatar` with the provided `Option<String>` values and merges additional `(String, String)` metadata into a new `BTreeMap`. It returns the effective `text` and `avatar` as `Option<String>` (preferring overrides when present) and a merged metadata map where the supplied keys overwrite existing ones from the profile.

### Remarks
This symbol acts as a small, composable utility to build a final representation from a profile and a set of overrides, without mutating the original `Profile` and without scattering merging logic across call sites. By taking ownership of the `Profile` and returning a new `BTreeMap` of metadata, callers gain a predictable, deterministic composition that's easy to test. The `meta` overrides win when keys collide with the profile's metadata, making explicit overrides straightforward.

### Notes
- The function takes ownership of `profile` (it is moved in), so the caller cannot use the original `Profile` after the call.
- The `meta` vector's entries overwrite any existing keys in `profile.metadata`.
- The returned metadata is a `BTreeMap<String, String>`, which provides deterministic, sorted iteration order.

---