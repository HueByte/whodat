# InfisicalOptions

> **File:** `src/api/Whodat.Api/Infisical/InfisicalOptions.cs`  
> **Kind:** class

```csharp
public class InfisicalOptions
```


InfisicalOptions is a simple data container that captures the configuration needed by the Infisical integration. It groups host, environment, and retrieval behavior so the secret-fetching component can operate without hard-coded values. Create and populate an instance of `InfisicalOptions` and pass it to the service that wires up Infisical access (commonly via the options pattern or direct dependency injection). The defaults provide a convenient bootstrap: `SiteUrl` defaults to `https://app.infisical.com`, `EnvironmentSlug` defaults to `dev`, `SecretPath` defaults to `/`, and `Recursive` defaults to `true`. The `Enabled` flag controls whether the integration is active; since no explicit default is assigned in the type, this must be set to `true` to turn on the behavior. The optional `ProjectId`, `ClientId`, and `ClientSecret` support scoped access or different authentication methods as needed.

## Remarks
InfisicalOptions encapsulates all the configuration required to connect to an Infisical secrets store and tailor how secrets are retrieved. It decouples environment-specific details from the secret-fetching logic, enabling easier testing and swapping of backends. This abstraction fits alongside other option-like configurations in the application, serving as the single source of truth for how the Infisical integration should behave at startup and during secret refresh cycles.

## Example
```csharp
var options = new InfisicalOptions
{
    Enabled = true,
    SiteUrl = "https://app.infisical.com",
    EnvironmentSlug = "prod",
    SecretPath = "/production",
    Recursive = true,
    ProjectId = "proj-123",
    ClientId = "client-id-abc",
    ClientSecret = "client-secret-xyz"
};
```

## Notes
- Be mindful: setting `SecretPath` to `/` with `Recursive = true` can fetch a large number of secrets; scope it to a narrower path when possible to avoid unnecessary data transfer.
- `Enabled` must be set to `true` to activate the Infisical integration; leaving it `false` will keep the feature dormant.
- If you provide `ClientId`/`ClientSecret`, ensure they are secured and rotated appropriately; if omitted, the provider may rely on alternate authentication mechanisms if supported by the environment.