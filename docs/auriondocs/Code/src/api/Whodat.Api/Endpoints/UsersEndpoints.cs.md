# UsersEndpoints

> **File:** `src/api/Whodat.Api/Endpoints/UsersEndpoints.cs`  
> **Kind:** class

*Figure: How UsersEndpoints works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
flowchart TB
UsersEndpoints["UsersEndpoints: route dispatch (GET /u/{handle}, POST /register, GET/PUT/DELETE /u/me)"]

UsersEndpoints -->|"GET /u/{handle}"| Handles["Normalize handle; invalid -> 400"]
Handles -->|"find by NormalizedUserName"| WhodatUser["Query userManager.Users including Aliases"]
WhodatUser -->|"found and not hidden"| EntryDto["Return EntryDto (200)"]
WhodatUser -->|"not found"| WhodatDb["WhodatDb: search UserAliases by Alias"]
WhodatDb --> UserAlias["UserAlias record -> linked User"]
UserAlias -->|"alias found"| WhodatUser
WhodatUser -->|"null or hidden -> 404"| UsersEndpoints

UsersEndpoints -->|"POST /register"| RegisterRequest["Validate RegisterRequest: handle/password/text/avatar sizes"]
RegisterRequest -->|"invalid -> 400"| UsersEndpoints
RegisterRequest --> Handles
Handles --> Tokens["Tokens.Generate() and Tokens.Hash(token)"]
Tokens --> WhodatUser
WhodatUser["Create WhodatUser with TokenHash and timestamps"] -->|"CreateAsync succeeded"| TokenResponse["Return TokenResponse(token, user.UserName)"]
WhodatUser -->|"CreateAsync failed -> Conflict/BadRequest"| UsersEndpoints

UsersEndpoints -->|"PUT /u/me"| UpdateRequest["Require auth; validate UpdateRequest"]
UpdateRequest --> WhodatUser
WhodatUser -->|"apply updates; enforce limits"| EntryDto

UsersEndpoints -->|"DELETE /u/me"| clear["clear: delete or hide user; require auth"]
clear --> WhodatUser
WhodatUser -->|"deleted/hidden -> 204"| UsersEndpoints
```

```csharp
public static class UsersEndpoints
```


Provides and registers the HTTP endpoints that implement user-facing operations: a public handle lookup (`GET /u/{handle}`), account registration (`POST /register`), and authenticated self-management endpoints (`GET`, `PUT`, `DELETE /u/me`). Call `UsersEndpoints.Map` to wire these routes into an `IEndpointRouteBuilder` instead of registering each handler individually.

## Remarks
`UsersEndpoints` centralizes request validation, normalization, and security rules for user-related HTTP surface area. It normalizes handles via `Handles.Normalize`, enforces size limits (`MaxText`, `MaxAscii`), and delegates persistence and identity operations to `UserManager<WhodatUser>` and [`WhodatDb`](../Data/WhodatDb.cs.md) (alias lookup). The registration handler generates a one-time plain token with `Tokens.Generate()` (stored as a hash via `Tokens.Hash`) and returns it in a `TokenResponse`. Public lookup first resolves by primary `UserName` and then falls back to alias lookup; accounts with `IsHidden == true` are intentionally opaque to the public API and result in `404` (the authenticated `GET /u/me` is how a user can view their own hidden account). The `Map` method applies `RequireAuthorization()` to the `/u/me` endpoints so those routes require an authenticated principal.

## Notes
- `Handles.Normalize` returning `null` causes handlers to return `400` with `{ error = "invalid handle" }`; callers must provide handles that pass normalization.
- The public lookup hides users with `IsHidden == true` by returning `404` even if a matching handle or alias exists; use `GET /u/me` to retrieve the current authenticated user's full entry.
- `Register` measures `AvatarAscii` size using `string.Length` and compares it to `MaxAscii` (64 * 1024). Because `string.Length` counts UTF-16 code units, non-ASCII characters may affect the measured size differently than raw byte length.
- The plaintext token returned by `Register` is only available in the response; the server stores a hashed value via `Tokens.Hash`. Keep the returned token safe — it is the credential the caller must retain.
- Duplicate handle detection relies on the `UserManager` error code `DuplicateUserName`; a duplicate handle results in `409` with `{ error = "handle taken" }` while other identity creation errors return `400` with joined error descriptions.
- The code intentionally reloads the authenticated user via `userManager.Users.Include(u => u.Aliases)` (rather than `UserManager.GetUserAsync`) so navigation properties like `Aliases` are populated for DTO creation.