# InfisicalConfigurationSource

> **File:** `src/api/Whodat.Api/Infisical/InfisicalConfigurationSource.cs`  
> **Kind:** class

```csharp
public class InfisicalConfigurationSource(InfisicalOptions options) : IConfigurationSource
```


InfisicalConfigurationSource holds an [`InfisicalOptions`](InfisicalOptions.cs.md) instance and, when asked by a `IConfigurationBuilder`, creates and returns an [`InfisicalConfigurationProvider`](InfisicalConfigurationProvider.cs.md) bound to this source. It serves as the bridge between option data and the runtime provider so Infisical configuration can be integrated into the standard .NET configuration pipeline rather than instantiated directly.

## Remarks
InfisicalConfigurationSource exists to separate the concerns of constructing options from consuming them as a configuration provider. It lets the configuration system treat Infisical as just another source and defers the actual loading logic to [`InfisicalConfigurationProvider`](InfisicalConfigurationProvider.cs.md), keeping concerns modular.

## Notes
- The `Options` object is stored by reference. If the options are mutable and shared across threads, changes may be observed by the provider after construction. Prefer immutable options or copy-on-use patterns to avoid unexpected mutations.