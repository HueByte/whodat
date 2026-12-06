# WhodatDb

> **File:** `src/api/Whodat.Api/Data/WhodatDb.cs`  
> **Kind:** class

```csharp
public class WhodatDb(DbContextOptions<WhodatDb> options) : IdentityDbContext<WhodatUser>(options)
```


WhodatDb is the EF Core DbContext that powers persistence for identity users and their aliases. It exposes a `DbSet<UserAlias>` for alias-related queries and configures model constraints—most notably an index on `WhodatUser.TokenHash` for fast token lookups, a globally unique index on `UserAlias.Alias`, a maximum length of 32 for `UserAlias.Alias`, and a cascade delete from [`WhodatUser`](../Models/WhodatUser.cs.md) to its `Aliases`. By deriving from `IdentityDbContext<WhodatUser>`, it centralizes ASP.NET Identity integration with the application's domain model.

## Remarks
Centralizes EF Core mappings for identity-related entities and their relationships in one place. The unique alias index guarantees deterministic lookups by alias across requests, while the token hash index speeds up authentication token validation. The cascade delete rule enforces referential integrity by removing all associated [`UserAlias`](../Models/WhodatUser.cs.md) records when a [`WhodatUser`](../Models/WhodatUser.cs.md) is deleted.

## Notes
- Deleting a [`WhodatUser`](../Models/WhodatUser.cs.md) cascades to remove related [`UserAlias`](../Models/WhodatUser.cs.md) entries; ensure intentional user deletions or adjust delete behavior if necessary.
- The `UserAlias.Alias` is constrained to a maximum length of 32 characters and must be globally unique; plan migrations and data seeding accordingly to avoid constraint violations.