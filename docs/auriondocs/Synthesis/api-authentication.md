# API authentication and endpoints

> Authentication mechanisms and HTTP API endpoints for user sign-in, token handling, and OAuth flows.

*Figure: How API authentication and endpoints works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
sequenceDiagram
participant Client
participant Program_cs as Program.cs
participant GithubAuthEndpoints_cs as GithubAuthEndpoints.cs
participant UsersEndpoints_cs as UsersEndpoints.cs
participant BearerTokenHandler_cs as BearerTokenHandler.cs
participant Tokens_cs as Tokens.cs
participant GithubOptions_cs as GithubOptions.cs
participant WhodatUser_cs as WhodatUser.cs
participant Handles_cs as Handles.cs

Client->>Program_cs: GET /signin/github
Program_cs->>GithubAuthEndpoints_cs: Handle GitHub OAuth start
activate GithubAuthEndpoints_cs
GithubAuthEndpoints_cs->>GithubOptions_cs: Read GithubOptions
GithubAuthEndpoints_cs->>Handles_cs: Build redirect URL
Handles_cs-->>GithubAuthEndpoints_cs: Redirect URL
GithubAuthEndpoints_cs-->>Client: 302 Redirect to GitHub
deactivate GithubAuthEndpoints_cs

Client->>Program_cs: GET /signin/github/callback?code=...
Program_cs->>GithubAuthEndpoints_cs: Handle callback
activate GithubAuthEndpoints_cs
GithubAuthEndpoints_cs->>Tokens_cs: Exchange code for GitHub token
Tokens_cs-->>GithubAuthEndpoints_cs: GitHub access token
GithubAuthEndpoints_cs->>WhodatUser_cs: Create or find WhodatUser
WhodatUser_cs-->>GithubAuthEndpoints_cs: WhodatUser record
GithubAuthEndpoints_cs->>Tokens_cs: Issue local token (JWT)
Tokens_cs-->>GithubAuthEndpoints_cs: Local JWT
GithubAuthEndpoints_cs-->>Client: 200 OK with local token
deactivate GithubAuthEndpoints_cs

Client->>Program_cs: GET /users/me (Authorization: Bearer <token>)
Program_cs->>BearerTokenHandler_cs: Authenticate request
activate BearerTokenHandler_cs
BearerTokenHandler_cs->>Tokens_cs: Validate token
Tokens_cs-->>BearerTokenHandler_cs: Token valid
BearerTokenHandler_cs->>WhodatUser_cs: Load user from token
WhodatUser_cs-->>BearerTokenHandler_cs: WhodatUser
BearerTokenHandler_cs-->>Program_cs: Attach user principal
deactivate BearerTokenHandler_cs

Program_cs->>UsersEndpoints_cs: Route to UsersEndpoints
activate UsersEndpoints_cs
UsersEndpoints_cs->>WhodatUser_cs: Get WhodatUser data
WhodatUser_cs-->>UsersEndpoints_cs: User data
UsersEndpoints_cs->>Handles_cs: Format response
Handles_cs-->>UsersEndpoints_cs: Response payload
UsersEndpoints_cs-->>Client: 200 OK with user info
deactivate UsersEndpoints_cs
```

This set of files implements the server-side pieces for user authentication and the HTTP endpoints that create and consume credentials. It includes low-level token utilities, a custom bearer-token authentication handler for CLI-issued secrets, normalization and validation for user handles, endpoints that register and look up users, and an OAuth device-code flow for GitHub; the application bootstrap wires these pieces together and applies runtime configuration and migrations.

## BearerTokenHandler.cs
Implements authentication handler for bearer tokens.

The `[BearerTokenHandler](../Code/src/api/Whodat.Api/Auth/BearerTokenHandler.cs.md)` class is a custom AuthenticationHandler that turns an incoming `Authorization: Bearer <token>` header into an authenticated principal by hashing the presented token with `[Tokens](../Code/src/api/Whodat.Api/Auth/Tokens.cs.md).Hash` and looking up the resulting value in the user store's `TokenHash` column via `UserManager` for the `[WhodatUser](../Code/src/api/Whodat.Api/Models/WhodatUser.cs.md)` type. It intentionally yields `AuthenticateResult.NoResult()` when no bearer header is present or when the header does not use the Bearer scheme so other authentication schemes can run or requests can be handled unauthenticated. `Program` registers this handler under the `Bearer` scheme so incoming requests may be authenticated by this custom flow rather than cookies or JWTs.

## Tokens.cs
Holds a central Tokens class for token operations used by auth.

The `[Tokens](../Code/src/api/Whodat.Api/Auth/Tokens.cs.md)` static class centralizes token operations used by the other auth code: `Generate` produces a fresh secret that starts with `wd_` followed by a 32-byte cryptographic payload encoded as lowercase hexadecimal (allocated on the stack for performance), and `Hash` computes a SHA-256 digest of the token (UTF-8 encoded) and returns it as lowercase hex. Callers such as `[BearerTokenHandler](../Code/src/api/Whodat.Api/Auth/BearerTokenHandler.cs.md)`, `[GithubAuthEndpoints](../Code/src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs.md)`, and `[UsersEndpoints](../Code/src/api/Whodat.Api/Endpoints/UsersEndpoints.cs.md)` rely on the canonical encoding and hashing conventions in this class so token generation, storage (hashing), and verification remain compatible.

## GithubOptions.cs
Defines GitHub OAuth-related options for authentication.

`[GithubOptions](../Code/src/api/Whodat.Api/Auth/GithubOptions.cs.md)` is a small configuration holder that exposes the OAuth `ClientId` and an `IsConfigured` read-only property that returns true only when `ClientId` is not null or whitespace. The endpoints in `[GithubAuthEndpoints](../Code/src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs.md)` and the application startup in `Program` check `IsConfigured` to decide whether to enable the GitHub device-code flow, allowing the feature to be disabled cleanly by leaving the client id unset.

## GithubAuthEndpoints.cs
Defines endpoints for GitHub-based authentication flows.

`[GithubAuthEndpoints](../Code/src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs.md)` exposes a two-step device-code OAuth flow tailored for CLI and headless clients: a `/auth/github/start` handler that requests a device/user code from GitHub and returns a `StartResponse` for the CLI to display, and a `/auth/github/complete` handler that consumes the `device_code` to finish the exchange and create or log in a `[WhodatUser](../Code/src/api/Whodat.Api/Models/WhodatUser.cs.md)`. The endpoints enforce configuration and limits—short-circuiting when `[GithubOptions](../Code/src/api/Whodat.Api/Auth/GithubOptions.cs.md).IsConfigured` is false, requiring a named `HttpClient` (by `HttpClientName`), validating and normalizing optional handles with `[Handles](../Code/src/api/Whodat.Api/Auth/Handles.cs.md).Normalize`, and checking handle availability via `UserManager<WhodatUser>`. It also uses `[Tokens](../Code/src/api/Whodat.Api/Auth/Tokens.cs.md)` semantics when producing or validating credentials, and surfaces GitHub upstream errors as `502` responses while treating missing or oversized payloads as `400`.

## UsersEndpoints.cs
Defines endpoints for user-related API actions and profiles.

`[UsersEndpoints](../Code/src/api/Whodat.Api/Endpoints/UsersEndpoints.cs.md)` registers the public and authenticated HTTP routes for user operations: `GET /u/{handle}` for public lookup (which first attempts primary username resolution and then an alias lookup), `POST /register` to create an account and return a one-time plaintext token generated by `[Tokens](../Code/src/api/Whodat.Api/Auth/Tokens.cs.md).Generate()` (the server stores only `Tokens.Hash`), and authenticated `GET`, `PUT`, `DELETE /u/me` endpoints for self-management. The class centralizes handle normalization and validation via `[Handles](../Code/src/api/Whodat.Api/Auth/Handles.cs.md).Normalize`, enforces size limits for `Text` and `AvatarAscii`, and applies `RequireAuthorization()` to the `/u/me` routes so the security posture depends on whatever authentication schemes (including the bearer handler) are registered in `Program`. Duplicate handle detection is surfaced to callers (e.g., `409 { error = "handle taken" }` when `UserManager` reports `DuplicateUserName`).

## Program.cs
`Program` collaborates directly with `BearerTokenHandler` and other members of this topic (5 dependency links).

The `[Program](../Code/src/api/Whodat.Api/Program.cs.md)` file is the minimal-host bootstrapper that wires dependency injection, configures authentication (including registering the `[BearerTokenHandler](../Code/src/api/Whodat.Api/Auth/BearerTokenHandler.cs.md)` scheme), and maps endpoints provided by `[UsersEndpoints](../Code/src/api/Whodat.Api/Endpoints/UsersEndpoints.cs.md)` and `[GithubAuthEndpoints](../Code/src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs.md)` conditionally based on `[GithubOptions](../Code/src/api/Whodat.Api/Auth/GithubOptions.cs.md).IsConfigured`. It also applies EF Core migrations at startup via `db.Database.Migrate()`, loads secrets early from Infisical into configuration, configures forwarded headers for proxy scenarios, and exposes OpenAPI only in development—so runtime configuration determines which auth features are active and how requests are authenticated.

## WhodatUser.cs
`WhodatUser` collaborates directly with `BearerTokenHandler` and other members of this topic (4 dependency links).

The `[WhodatUser](../Code/src/api/Whodat.Api/Models/WhodatUser.cs.md)` type is the application user record that extends `IdentityUser` with domain fields used throughout these flows: profile text (`Text`), `AvatarAscii`, `MetadataJson`, the persistent `TokenHash` used to revoke prior tokens, privacy flags (`IsHidden`, `RandomVisible`), timestamps (`RegisteredAt`, `UpdatedAt`), and an `Aliases` collection of secondary handles. The `TokenHash` field is the target of verification by `[BearerTokenHandler](../Code/src/api/Whodat.Api/Auth/BearerTokenHandler.cs.md)` (which compares it to `Tokens.Hash(token)`), and `UsersEndpoints` and `GithubAuthEndpoints` create and manage `WhodatUser` rows (storing only hashed tokens and enforcing discovery/privacy semantics such as hiding `IsHidden` accounts from the public lookup endpoint).

## Handles.cs
`Handles` collaborates directly with `GithubAuthEndpoints` and other members of this topic (2 dependency links).

`[Handles](../Code/src/api/Whodat.Api/Auth/Handles.cs.md)` provides a single `Normalize` method that trims input, converts it to lowercase invariant, and returns the normalized handle only if it matches the compiled `Valid` regex; otherwise it returns `null`. This deterministic normalization and the null-on-invalid contract are used by both `[UsersEndpoints](../Code/src/api/Whodat.Api/Endpoints/UsersEndpoints.cs.md)` and `[GithubAuthEndpoints](../Code/src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs.md)` to validate user-supplied handles early and consistently, avoiding duplicated validation logic across handlers.

How the pieces fit

Incoming HTTP requests are routed by `[Program](../Code/src/api/Whodat.Api/Program.cs.md)` to the endpoint handlers in `[UsersEndpoints](../Code/src/api/Whodat.Api/Endpoints/UsersEndpoints.cs.md)` and `[GithubAuthEndpoints](../Code/src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs.md)`; those endpoints use `[Handles](../Code/src/api/Whodat.Api/Auth/Handles.cs.md)` to normalize handles and `[Tokens](../Code/src/api/Whodat.Api/Auth/Tokens.cs.md)` to generate and hash secrets. Authentication is orthogonal: the `[BearerTokenHandler](../Code/src/api/Whodat.Api/Auth/BearerTokenHandler.cs.md)` verifies presented bearer tokens by hashing with `Tokens.Hash` and looking up the hash on the `[WhodatUser](../Code/src/api/Whodat.Api/Models/WhodatUser.cs.md)` row, while `Program` determines which schemes are registered. Together this produces a flow where token creation (register/GitHub complete), token storage (hashed on the user row), and token verification (bearer handler) are consistent because all three rely on the same `Tokens` encoding and the shared `Handles` normalization enforces a single handle policy across endpoints.

---
*Covers 8 of 8 source files identified for this topic.*

*Synthesised by AurionDocs on 2026-12-06 16:49:15 UTC*
