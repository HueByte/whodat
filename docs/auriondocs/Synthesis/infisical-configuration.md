# Infisical configuration integration

> How Infisical is wired into the application's configuration system, providing options and sources.

Infisical configuration integration wires Infisical secret storage into the application's IConfiguration pipeline so secrets can be consumed like any other configuration value. The integration is opt-in via an options object and a single startup extension; when enabled it creates a configuration source that fetches secrets at runtime and flattens them into configuration keys, while leaving the normal configuration chain (including environment variable overrides) intact.

## InfisicalConfigurationExtensions.cs
Provides extension methods to wire Infisical services into the DI pipeline.

This static class exposes an AddInfisical extension on IConfigurationBuilder that centralizes the startup wiring for the Infisical provider. At startup the extension binds the "Infisical" configuration section into an [InfisicalOptions](../Code/src/api/Whodat.Api/Infisical/InfisicalOptions.cs.md) instance; if the resulting options have Enabled set to true it appends an [InfisicalConfigurationSource](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationSource.cs.md) to the builder, otherwise it leaves the configuration pipeline unchanged. By doing this the extension lets the rest of the application consume Infisical secrets through the standard IConfiguration lookups and also allows environment variables (for example, Infisical__ClientId or Infisical__ClientSecret) to override option values without redeploying. This file depends on [InfisicalConfigurationSource](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationSource.cs.md) and [InfisicalOptions](../Code/src/api/Whodat.Api/Infisical/InfisicalOptions.cs.md): it reads/writes the options and, when appropriate, hands an options instance to the configuration builder as a source.

## InfisicalConfigurationProvider.cs
Implements a provider that supplies configuration data from Infisical.

This class derives from ConfigurationProvider and contains the runtime logic that actually retrieves secrets from an Infisical project and exposes them as configuration keys. When the integration is enabled the provider validates required identifiers, authenticates with the Infisical client, fetches secrets for the configured project/environment, and flattens the returned secrets into a case-insensitive dictionary that IConfiguration can consume. It maps Infisical secret names that use `__` as a section separator into hierarchical configuration keys by replacing `__` with ConfigurationPath.KeyDelimiter (so a secret named `GitHub__ClientId` becomes accessible as Configuration["GitHub:ClientId"]). If required options are missing while Enabled is true, the provider fails fast by throwing InvalidOperationException. This provider is constructed from the [InfisicalConfigurationSource](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationSource.cs.md) and depends on that source for its options.

## InfisicalConfigurationSource.cs
Represents a configuration source that reads from Infisical options.

This class implements IConfigurationSource and simply holds an [InfisicalOptions](../Code/src/api/Whodat.Api/Infisical/InfisicalOptions.cs.md) instance by reference. When the configuration system asks the source to build a provider it creates and returns an [InfisicalConfigurationProvider](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationProvider.cs.md) bound to this source (and therefore to the contained options). The source exists to separate option construction from the provider logic so Infisical can be treated like any other IConfigurationSource and the heavy lifting of secret retrieval is delegated to the provider. Note that the Options object is stored by reference, so if callers mutate the options after the source is created those changes may be observed by the provider. The source is used by [InfisicalConfigurationExtensions](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationExtensions.cs.md) (the startup wiring) and constructs [InfisicalConfigurationProvider](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationProvider.cs.md) instances.

## InfisicalOptions.cs
Holds Infisical-related configuration values used by the provider.

This is a plain data container that captures the host, environment, path, retrieval behavior, and authentication pieces the provider needs. Key defaults documented are SiteUrl = https://app.infisical.com, EnvironmentSlug = "dev", SecretPath = "/", and Recursive = true; Enabled has no implicit default and must be set to true to activate the integration. Optional fields ProjectId, ClientId, and ClientSecret let callers scope access or supply credentials as needed. The options object is what [InfisicalConfigurationExtensions](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationExtensions.cs.md) binds from configuration and what [InfisicalConfigurationSource](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationSource.cs.md) stores and passes to the provider; because SecretPath and Recursive control retrieval breadth, the docs caution against using "/" with Recursive = true unless you intend to fetch many secrets.

How the pieces fit

At startup the application calls the AddInfisical extension on IConfigurationBuilder, which binds configuration into an [InfisicalOptions](../Code/src/api/Whodat.Api/Infisical/InfisicalOptions.cs.md) instance and, if Enabled is true, appends an [InfisicalConfigurationSource](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationSource.cs.md) to the builder. The configuration system will then call the source to create an [InfisicalConfigurationProvider](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationProvider.cs.md); that provider validates options, authenticates, fetches secrets, and flattens them into IConfiguration keys (mapping `__` to `:`). In short, dependency flows from the startup extension -> source -> provider, and environment variables or the normal configuration precedence remain available to override option values or disable the integration entirely.

---
*Covers 4 of 4 source files identified for this topic.*

*Synthesised by AurionDocs on 2026-12-06 16:48:44 UTC*
