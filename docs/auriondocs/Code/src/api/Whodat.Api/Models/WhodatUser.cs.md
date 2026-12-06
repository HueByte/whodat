# WhodatUser.cs

> **Source:** `src/api/Whodat.Api/Models/WhodatUser.cs`

## Contents

- [UserAlias](#useralias)
- [WhodatUser](#whodatuser)

---

## UserAlias
> **File:** `src/api/Whodat.Api/Models/WhodatUser.cs`  
> **Kind:** class

```csharp
public class UserAlias
```


Represents a secondary handle that maps to a `WhodatUser`. Aliases are normalized to lowercase and restricted to the `[a-z0-9-]` character set, and they are globally unique across both `UserName` and `Alias`. The entity stores the alias value in `Alias`, the related user via `UserId`, and an optional navigation reference to the `WhodatUser` in `User`, enabling lookups by alias to resolve to the canonical user.

### Remarks
Alias records decouple alias-based identification from the primary username, allowing systems to discover and reference a user via an alias without duplicating user data. The `User` navigation property enables joining to the canonical user data when needed, but the alias alone remains a lightweight mapping entity.

### Notes
- `User` may be null until the related `WhodatUser` is loaded; callers should handle nulls or eagerly load the relation.
- Aliases are normalized to lowercase and restricted to `[a-z0-9-]`; ensure input is normalized before persisting to maintain cross-entity uniqueness.


---

## WhodatUser
> **File:** `src/api/Whodat.Api/Models/WhodatUser.cs`  
> **Kind:** class

```csharp
public class WhodatUser : IdentityUser
```


WhodatUser represents the app-specific user row that extends the framework's `IdentityUser` with additional profile and discovery data. Use `WhodatUser` when you need the persistent user record augmented with application-level fields such as `Text`, `AvatarAscii`, `MetadataJson`, `TokenHash` (used to revoke older sessions on login), privacy and discovery controls via `IsHidden` and `RandomVisible`, timestamp fields `RegisteredAt` and `UpdatedAt`, and the `Aliases` collection.

### Remarks
This class sits at the boundary between ASP.NET Identity's identity fields and the application's domain concerns. External login providers live in `AspNetUserLogins` and are not stored on this row; `WhodatUser` holds app-specific attributes instead. Tokens are rotated via `TokenHash` on each login to revoke prior sessions, and `IsHidden`/`RandomVisible` control what others can see or discover about the user. The `Aliases` collection enables secondary handles up to a cap of five for this user.

### Notes
- `RandomVisible` defaults to true and `IsHidden` defaults to false; `TokenHash` starts as an empty string. Be mindful when comparing or persisting these values as they drive privacy and session behavior.
- The `Aliases` collection is capped at 5, so code should enforce or validate this limit when adding new aliases.
- External login data lives in the `AspNetUserLogins` table and is not stored on this row; use `WhodatUser` for application-specific identity attributes only.

---