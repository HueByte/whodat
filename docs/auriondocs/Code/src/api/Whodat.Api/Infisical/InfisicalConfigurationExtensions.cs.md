# InfisicalConfigurationExtensions

> **File:** `src/api/Whodat.Api/Infisical/InfisicalConfigurationExtensions.cs`  
> **Kind:** class

```csharp
public static class InfisicalConfigurationExtensions
```


InfisicalConfigurationExtensions exposes the AddInfisical extension on `IConfigurationBuilder` to conditionally integrate Infisical as a configuration source. At startup, you call AddInfisical with your existing `IConfiguration`, and the method reads the `Infisical` section into an [`InfisicalOptions`](InfisicalOptions.cs.md) instance; if `Infisical:Enabled` is true it appends an [`InfisicalConfigurationSource`](InfisicalConfigurationSource.cs.md) to the builder, otherwise it leaves the configuration pipeline unchanged. This enables Infisical secrets to be consumed by the application through the standard configuration system, with the ability to override values via environment variables such as `Infisical__ClientId` and `Infisical__ClientSecret` without redeploying secrets.

## Remarks
By centralizing the wiring in AddInfisical, the startup path remains decoupled from the specifics of the Infisical provider. The extension binds the `Infisical` configuration section into an [`InfisicalOptions`](InfisicalOptions.cs.md) object and, if enabled, wires in an [`InfisicalConfigurationSource`](InfisicalConfigurationSource.cs.md) so that Infisical secrets participate in the standard `IConfiguration` lookup only when requested. This design makes it easy to turn Infisical on or off via configuration and keeps secrets loading behind a single, testable integration point.

## Notes
- Enabling Infisical will trigger validation of required fields; if any required configuration for Infisical is missing, an exception may be thrown during the construction of the [`InfisicalConfigurationSource`](InfisicalConfigurationSource.cs.md).
- You can override Infisical values using environment variables through the standard configuration chain, e.g. `Infisical__ClientId` or `Infisical__ClientSecret`, without redeploying secrets.