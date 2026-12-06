# Dtos.cs

> **Source:** `src/api/Whodat.Api/Models/Dtos.cs`

## Contents

- [EntryDto](#entrydto)
- [RegisterRequest](#registerrequest)
- [TokenResponse](#tokenresponse)
- [UpdateRequest](#updaterequest)

---

## EntryDto
> **File:** `src/api/Whodat.Api/Models/Dtos.cs`  
> **Kind:** record

```csharp
public record EntryDto(
    string Handle,
    string? Text,
    [property: JsonPropertyName("avatar_ascii")] string? AvatarAscii,
    Dictionary<string, string> Metadata,
    List<string> Aliases,
    [property: JsonPropertyName("is_hidden")] bool IsHidden,
    [property: JsonPropertyName("random_visible")] bool RandomVisible,
    [property: JsonPropertyName("registered_at")] long RegisteredAt,
    [property: JsonPropertyName("updated_at")] long UpdatedAt)
{
    public static EntryDto From(WhodatUser u) => new(
        u.UserName ?? "",
        u.Text,
        u.AvatarAscii,
        string.IsNullOrEmpty(u.MetadataJson)
            ? new Dictionary<string, string>()
            : JsonSerializer.Deserialize<Dictionary<string, string>>(u.MetadataJson) ?? new(),
        u.Aliases.Select(a => a.Alias).OrderBy(a => a).ToList(),
        u.IsHidden,
        u.RandomVisible,
        u.RegisteredAt,
        u.UpdatedAt);
}
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `Handle` | `string` | — |
| `Text` | `string?` | — |
| `AvatarAscii` | `string?` | — |
| `Metadata` | `Dictionary<string, string>` | — |
| `Aliases` | `List<string>` | — |
| `IsHidden` | `bool` | — |
| `RandomVisible` | `bool` | — |
| `RegisteredAt` | `long` | — |
| `UpdatedAt` | `long` | — |


EntryDto is a lightweight API-facing data transfer object that represents a single user entry. It is constructed from a [`WhodatUser`](WhodatUser.cs.md) via the `From` method to normalize values (e.g., defaulting a missing username to an empty handle, parsing `MetadataJson` into a `Dictionary<string, string>`, and sorting aliases) and to expose a stable, serializable shape for API clients.

### Remarks
EntryDto serves as a translation boundary between the domain model ([`WhodatUser`](WhodatUser.cs.md)) and the transport contract used by clients. By centralizing the normalization logic here, the API can evolve independently of internal representations. The properties decorated with `JsonPropertyName` ensure consistent JSON field names like `avatar_ascii`, `is_hidden`, and `random_visible` across responses, and the `From` method guarantees deterministic alias ordering.

### Notes
- Potential deserialization failure: `From` uses `JsonSerializer.Deserialize<Dictionary<string, string>>(u.MetadataJson)` when `MetadataJson` is non-empty; invalid JSON can throw an exception at mapper time.
- Defaulting behavior: `Handle` is set to `""` when `u.UserName` is null; callers should ensure usernames exist if they rely on non-empty handles.
- Deterministic aliases: the mapping sorts alias strings before building the list, so output order is stable across runs.

---

## RegisterRequest
> **File:** `src/api/Whodat.Api/Models/Dtos.cs`  
> **Kind:** record

```csharp
public record RegisterRequest(
    string Handle,
    string? Password,
    string? Text,
    [property: JsonPropertyName("avatar_ascii")] string? AvatarAscii,
    Dictionary<string, string>? Metadata)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `Handle` | `string` | — |
| `Password` | `string?` | — |
| `Text` | `string?` | — |
| `AvatarAscii` | `string?` | — |
| `Metadata` | `Dictionary<string, string>?` | — |


Represents the payload of a user registration request. The `RegisterRequest` carries a required `Handle` and optional `Password`, `Text`, and `AvatarAscii` (serialized as `avatar_ascii` via the `JsonPropertyName` attribute), along with an optional `Metadata` dictionary for extra data.

### Remarks
This `RegisterRequest` is a lightweight data contract for the registration API. Declaring it as a `record` provides value-based equality and immutability, which helps with testing and ensures the payload is treated as a single unit across API boundaries. The `AvatarAscii` property is serialized as `avatar_ascii` due to the `JsonPropertyName` attribute, aligning the in-memory model with the API contract.

### Notes
- `Handle` is non-nullable; you must provide a non-null value when constructing `RegisterRequest`.

---

## TokenResponse
> **File:** `src/api/Whodat.Api/Models/Dtos.cs`  
> **Kind:** record

```csharp
public record TokenResponse(string Token, string Handle)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `Token` | `string` | — |
| `Handle` | `string` | — |


TokenResponse is the compact data container returned after a successful register or login. It carries the `Token` used for authenticated requests and the `Handle` of the user, enabling login flows to persist state locally without a follow-up call.

### Remarks
As a `record`, `TokenResponse` provides value-based equality and immutability, making it a safe, simple transport for authentication data. By including both the `Token` and the `Handle`, it standardizes how clients persist login state across local storage and subsequent API interactions, even when the handle isn’t known at the time of login.

### Notes
- Tokens are sensitive; avoid logging or exposing the `Token` value in logs or telemetry.

---

## UpdateRequest
> **File:** `src/api/Whodat.Api/Models/Dtos.cs`  
> **Kind:** record

```csharp
public record UpdateRequest(
    string? Text,
    [property: JsonPropertyName("avatar_ascii")] string? AvatarAscii,
    Dictionary<string, string>? Metadata,
    [property: JsonPropertyName("is_hidden")] bool? IsHidden,
    [property: JsonPropertyName("random_visible")] bool? RandomVisible,
    List<string>? Aliases)
```

**Parameters:**

| Parameter | Type | Default |
|-----------|------|---------|
| `Text` | `string?` | — |
| `AvatarAscii` | `string?` | — |
| `Metadata` | `Dictionary<string, string>?` | — |
| `IsHidden` | `bool?` | — |
| `RandomVisible` | `bool?` | — |
| `Aliases` | `List<string>?` | — |


UpdateRequest represents the update payload sent to the API to modify an entity. It carries optional values for `Text`, `AvatarAscii`, `Metadata`, `IsHidden`, `RandomVisible`, and `Aliases`; the `JsonPropertyName` attributes map `AvatarAscii` to `avatar_ascii`, `IsHidden` to `is_hidden`, and `RandomVisible` to `random_visible` in JSON. The `Aliases` field uses replace-all semantics: `null` leaves existing aliases unchanged; an empty list clears all aliases.

### Remarks
Because `UpdateRequest` is a `record`, it provides value-based equality and immutability, making it ideal as an API boundary payload. The explicit `JsonPropertyName` mappings ensure the JSON contract remains stable even if the C# property names diverge from the wire format, reducing coupling between client and server. This pattern centralizes update semantics in a single envelope so callers can reason about partial updates without touching domain models.

### Example
```csharp
// Clear all aliases while updating other fields
var payload = new UpdateRequest(
    Text: "Updated description",
    AvatarAscii: null, // unchanged
    Metadata: new Dictionary<string, string> { { "updatedBy", "client" } },
    IsHidden: false,
    RandomVisible: true,
    Aliases: new List<string>() // clears all aliases
);
```


---