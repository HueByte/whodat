# InfisicalConfigurationProvider

> **File:** `src/api/Whodat.Api/Infisical/InfisicalConfigurationProvider.cs`  
> **Kind:** class

```csharp
public class InfisicalConfigurationProvider(InfisicalConfigurationSource source) : ConfigurationProvider
```


InfisicalConfigurationProvider pulls secrets from an Infisical project and exposes them as configuration keys in the application's `IConfiguration`. When the `Infisical:Enabled` option is true, it validates required identifiers, authenticates with the Infisical client, fetches secrets for the configured project/environment, and flattens them into a case-insensitive dictionary that the configuration system can consume. Secrets named with `__` as a section separator are mapped to hierarchical keys by replacing `__` with `:` using `ConfigurationPath.KeyDelimiter` — for example, a secret named `GitHub__ClientId` becomes `Configuration["GitHub:ClientId"]`. If required options are missing when enabled, the provider throws `InvalidOperationException`s to fail fast.