# api.rs

> **Source:** `src/cli/src/api.rs`

## Contents

- [Client](#client)
- [Entry](#entry)
- [GithubCompleteRequest](#githubcompleterequest)
- [GithubStartResponse](#githubstartresponse)
- [RegisterRequest](#registerrequest)
- [TokenResponse](#tokenresponse)
- [UpdateRequest](#updaterequest)
- [GithubPoll](#githubpoll)
- [default_interval](#default_interval)
- [default_true](#default_true)

---

## Client
> **File:** `src/cli/src/api.rs`  
> **Kind:** struct

```rust
pub struct Client {
    base: String,
    http: reqwest::blocking::Client,
}
```


The `Client` struct acts as a lightweight, reusable container for API calls in the CLI's API layer. It encapsulates a `base` URL (as a `String`) and a preconfigured `reqwest::blocking::Client`, allowing higher-level code to perform synchronous HTTP requests without repeatedly constructing these primitives.

### Remarks
By bundling the `base` URL and the `http` client into one place, this type centralizes configuration for server communication and promotes reuse across endpoint helpers. It serves as a simple, composable dependency that higher-level API logic can rely on when constructing requests to the server.

### Example
```rust
// Concrete usage showing the most common case
let http = reqwest::blocking::Client::new();
let api = Client { base: "https://api.example.com/v1".to_string(), http };
```


---

## Entry
> **File:** `src/cli/src/api.rs`  
> **Kind:** struct

```rust
pub struct Entry {
    pub handle: String,
    pub text: Option<String>,
    pub avatar_ascii: Option<String>,
    #[serde(default)]
    pub metadata: BTreeMap<String, String>,
    #[serde(default)]
    pub aliases: Vec<String>,
    #[serde(default)]
    pub is_hidden: bool,
    #[serde(default = "default_true")]
    pub random_visible: bool,
    pub registered_at: i64,
    pub updated_at: i64,
}
```


Entry is a serializable data container used by the CLI API to model a single entry in the system, pairing a required `handle` with optional content and presentation fields. It optionally stores `text` and an ASCII avatar `avatar_ascii`, carries a flexible `metadata` map and `aliases` list, and includes visibility flags (`is_hidden`, `random_visible`) along with timestamps for when it was `registered_at` and last `updated_at`.

### Remarks
`Entry` acts as a lightweight, extensible data transfer object that can be surfaced by UI layers or API clients to render or filter entries. The `[#serde(default)]` attributes on `metadata`, `aliases`, and `is_hidden` ensure forgiving deserialization, while `random_visible` uses a `default_true` function to provide a sensible initial state. The timestamp fields enable synchronization and ordering decisions across components that consume or mutate entries.

---

## GithubCompleteRequest
> **File:** `src/cli/src/api.rs`  
> **Kind:** struct

```rust
pub struct GithubCompleteRequest<'a> {
    pub device_code: &'a str,
    pub handle: Option<&'a str>,
    pub text: Option<&'a str>,
    pub avatar_ascii: Option<&'a str>,
    pub metadata: Option<&'a BTreeMap<String, String>>,
}
```


A borrowed payload struct used by the CLI to complete a Github-related operation. It requires a `device_code` and may include optional `handle`, `text`, `avatar_ascii`, and `metadata` to provide additional context for the completion flow; all fields are borrowed from the caller, reflecting that this is a lightweight view into existing data rather than an owned value.

### Remarks
`GithubCompleteRequest` acts as a compact transport object that consolidates the minimal information needed to finalize a Github flow while allowing optional user-facing hints and metadata. It sits at the boundary between authentication state (the `device_code` and optional `handle`) and user interface context (the optional `text` and `avatar_ascii`) that may accompany a completion request.

### Notes
- The fields are borrowed; ensure all referenced data outlives the `GithubCompleteRequest` instance.
- If `metadata` is provided, the underlying `BTreeMap<String, String>` must live long enough for the borrow contained in `metadata`.


---

## GithubStartResponse
> **File:** `src/cli/src/api.rs`  
> **Kind:** struct

```rust
pub struct GithubStartResponse {
    pub device_code: String,
    pub user_code: String,
    pub verification_uri: String,
    #[serde(default = "default_interval")]
    pub interval: u32,
}
```


Represents the response from GitHub's device authorization endpoint used to initiate the OAuth device flow. It provides the `device_code` to poll for the access token, the `user_code` and `verification_uri` to guide the user through authorization, and the `interval` for how often to poll (defaulted via `default_interval` when missing).

### Remarks
A minimal data-transfer object that travels from the API response into the CLI's authentication flow. It provides direct access to the tokens and user navigation hints so UI and polling logic can operate without additional parsing. The fields are public to allow downstream components to render prompts and perform polling in a straightforward manner.

### Notes
- The `interval` value uses the `default_interval` when the server omits it during deserialization, ensuring a sane polling cadence.
- The struct exposes public fields to enable simple data sharing between the API client and the CLI's authentication workflow.

---

## RegisterRequest
> **File:** `src/cli/src/api.rs`  
> **Kind:** struct

```rust
pub struct RegisterRequest<'a> {
    pub handle: &'a str,
    pub password: Option<&'a str>,
    pub text: Option<&'a str>,
    pub avatar_ascii: Option<&'a str>,
    pub metadata: Option<&'a BTreeMap<String, String>>,
}
```


RegisterRequest<'a> is a borrowed payload used to submit a new user registration via the CLI API. It requires a `handle` and accepts optional `password`, `text` (profile bio), `avatar_ascii`, and `metadata` (a borrowed `BTreeMap<String, String>`). By borrowing data, it enables zero-copy request construction while the provided slices and map live long enough for the request.

### Remarks
The type borrows all provided strings and the metadata map, so it does not take ownership of the data. The lifetime parameter `'a` ties these borrowed values to the scope that creates the `RegisterRequest`, ensuring the data remains valid for the duration of the request. Using a borrowed `BTreeMap<String, String>` for `metadata` keeps the boundary lean and avoids unnecessary allocations at the API edge.

### Notes
- Ensure the lifetimes of the borrowed strings and metadata outlive the use of the `RegisterRequest`; dangling references will lead to compile-time errors if misused.

---

## TokenResponse
> **File:** `src/cli/src/api.rs`  
> **Kind:** struct

```rust
pub struct TokenResponse {
    pub token: String,
    pub handle: String,
}
```


TokenResponse is a small data container that couples an authentication `token` with its associated `handle`. Use it when an API response provides both values together, so callers pass them around as a single unit rather than as separate fields.

### Remarks
TokenResponse encapsulates related credential data to reduce the risk of misalignment between a token and its corresponding handle. By returning or transporting both pieces as one type, APIs communicate intent more clearly and downstream code can treat the pair as an atomic credential payload.

### Example
```rust
let resp = TokenResponse { token: "abc123".to_string(), handle: "session-1".to_string() };
```

---

## UpdateRequest
> **File:** `src/cli/src/api.rs`  
> **Kind:** struct

```rust
pub struct UpdateRequest<'a> {
    #[serde(skip_serializing_if = "Option::is_none")]
    pub text: Option<&'a str>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub avatar_ascii: Option<&'a str>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub metadata: Option<&'a BTreeMap<String, String>>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub is_hidden: Option<bool>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub random_visible: Option<bool>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub aliases: Option<&'a [String]>,
}
```


Update `UpdateRequest<'a>` is a compact, borrow-based payload used when issuing partial updates via the CLI API. Each field is optional; fields set to `Some` are serialized, while `None` is omitted thanks to `serde`'s `skip_serializing_if` attributes, letting callers modify only the parts they care about. The `aliases` field adds a replace-all semantics: `None` leaves the current alias list untouched, while `Some(&[])` clears all aliases; providing `Some` with a non-empty slice replaces the entire alias list. Note that many fields borrow data from the caller (lifetime `'a`), so the underlying data must outlive the `UpdateRequest` instance. 

### Remarks
Used as a single payload object that aggregates several optional update targets, `UpdateRequest` isolates the update concerns from how the server applies changes. It enables the CLI or higher-level clients to construct minimal update commands without creating owned copies of every field. The borrow-based design emphasizes efficiency for transient, request-scoped updates. 

### Notes
- The struct borrows its content (lifetime `'a`); ensure the provided references live long enough for the request's usage. 
- Fields are omitted from serialization when they are `None`, which means they won't affect existing values on the server side.

---

## GithubPoll
> **File:** `src/cli/src/api.rs`  
> **Kind:** enum

```rust
pub enum GithubPoll {
    Done(TokenResponse),
    Pending { slow_down: bool },
}
```


GithubPoll is a compact enum that represents the two possible outcomes of polling for a GitHub OAuth token in the CLI flow. It exposes two variants: `Done(TokenResponse)` when the token response is available, and `Pending { slow_down: bool }` while the poll is ongoing, where the `slow_down` flag hints whether the caller should back off between polls.

### Remarks
By modeling the poll as a tiny discriminated union, callers can pattern-match on a single, explicit state rather than threading booleans or options. It centralizes the backoff signal inside `Pending` instead of scattering retry logic across consumers. The separation of `Done` and `Pending` keeps token handling decoupled from polling mechanics, simplifying error handling and flow control in the authentication sequence.

### Example
```rust
let poll = GithubPoll::Pending { slow_down: false };

match poll {
    GithubPoll::Done(token) => {
        // `token` is of type `TokenResponse`
        // proceed with the token
    }
    GithubPoll::Pending { slow_down } => {
        if slow_down {
            std::thread::sleep(std::time::Duration::from_secs(1));
        }
    }
}
```

---

## default_interval
> **File:** `src/cli/src/api.rs`  
> **Kind:** function

```rust
fn default_interval() -> u32
```

**Returns:** `u32`


Returns the canonical default interval as a `u32`. Call `default_interval` when you need the standard, non-configured interval instead of sprinkling the literal 5 throughout the codebase. This small, pure helper centralizes the value so a future change only requires updating a single location.

### Remarks
By exposing a named function rather than a raw literal, this symbol communicates intent — that there is a defined default that callers may rely on. It sits between configuration and usage, enabling modules to opt into the default without duplicating constants. Because it is a simple, side-effect-free function, it is safe to depend on in many parts of the CLI without worrying about state. If the project later introduces configurable defaults, this function can become the adaptive access point rather than a hard-coded number.

### Notes
- Changing the return value would be a breaking change for all callers relying on the default behavior.
- The unit/meaning of the interval is not explicit in the signature; coordinate with call sites to ensure consistent interpretation.

---

## default_true
> **File:** `src/cli/src/api.rs`  
> **Kind:** function

```rust
fn default_true() -> bool
```

**Returns:** `bool`


```
// Narrative documentation for `default_true` (Rust)
```

It returns the boolean value `true` every time it is called. Use it as a default predicate or as a placeholder function in APIs that expect a `Fn() -> bool` when you want deterministic, always-true behavior without inlining a closure.

### Remarks
`default_true` exists as a tiny, explicit default predicate, avoiding repeated inline expressions like `|| true` across call sites. When wiring up APIs that accept a `Fn() -> bool`, it communicates the intent of always-true behavior and centralizes the default so future changes are localized.

---