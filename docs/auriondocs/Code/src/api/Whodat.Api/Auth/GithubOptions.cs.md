# GithubOptions

> **File:** `src/api/Whodat.Api/Auth/GithubOptions.cs`  
> **Kind:** class

```csharp
public class GithubOptions
```


GithubOptions is a lightweight configuration holder for GitHub integration, primarily encapsulating the OAuth `ClientId`. The read-only `IsConfigured` property returns true when a usable client id has been provided, i.e. when `ClientId` is neither null nor whitespace, enabling GitHub-related features. Use `IsConfigured` to decide whether to initialize GitHub-based authentication or features, instead of checking `ClientId` directly.

## Remarks
This abstraction centralizes the readiness check for GitHub integration, preventing scattered validation logic and making startup behavior explicit. It ties the availability of GitHub features to the `IsConfigured` flag rather than the raw value of `ClientId`, which makes future changes to validation easier and less error-prone.

## Example
```csharp
// Example usage
GithubOptions options = new GithubOptions { ClientId = Environment.GetEnvironmentVariable("GITHUB_CLIENT_ID") };
if (options.IsConfigured)
{
    // Initialize GitHub-based authentication or features
}
```

## Notes
- Whitespace-only `ClientId` is treated as not configured due to `IsConfigured` using `string.IsNullOrWhiteSpace`.
