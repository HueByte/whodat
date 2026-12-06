# Program

> **File:** `src/api/Whodat.Api/Program.cs`  
> **Kind:** file


The `Program` file is the application's bootstrapper that uses the minimal hosting model to build and run the web host. It wires dependency injection for authentication, data access, logging, API documentation, and the endpoint map, applies EF Core migrations on startup, and then starts listening for requests.

## Remarks
The startup config embraces EF Core migrations as the single source of truth for the database schema, invoking `db.Database.Migrate()` within a scoped service to apply pending migrations rather than using `EnsureCreated`, which would silently bypass schema evolution. Secrets are loaded early from `Infisical` with `builder.Configuration.AddInfisical(...)`, allowing dynamic values to override other configuration sources at boot. Forwarded headers are configured via `ForwardedHeadersOptions` to trust proxies and RFC1918 hops, ensuring correct client identity and scheme behind container networks. OpenAPI is mapped only in development environments, reflecting a development-time debugging aid rather than a production concern.