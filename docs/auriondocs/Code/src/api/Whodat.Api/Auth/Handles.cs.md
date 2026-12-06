# Handles

> **File:** `src/api/Whodat.Api/Auth/Handles.cs`  
> **Kind:** class

```csharp
public static partial class Handles
```


Handles is a compact utility class that centralizes the normalization and validation of handle-like strings. The public `Normalize` method trims input, converts it to lowercase, and returns the normalized value only when it conforms to the pattern defined by the private `Valid` regex; otherwise it returns `null`.

## Remarks
This abstraction encapsulates a single source of truth for handle formatting. By colocating the normalization logic and the compiled pattern in one place, it ensures consistent treatment of input across all call sites and reduces duplication. The use of a `GeneratedRegex`-backed `Valid` method allows the regex to be compiled once and reused, minimizing allocations during frequent validations. Returning `null` for invalid input clarifies failure semantics without throwing exceptions, enabling callers to handle validation failures explicitly.

## Example
```csharp
string? result = Handles.Normalize("  User-Name  ");
// result == "user-name"
```

## Notes
- Normalize returns `null` for any string that does not conform to the allowed pattern; callers must check for null before use.
- The normalization is culture-invariant (trim and `ToLowerInvariant`), so behavior is predictable across locales.
