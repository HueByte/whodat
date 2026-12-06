# BearerTokenHandler.cs

> **Source:** `src/api/Whodat.Api/Auth/BearerTokenHandler.cs`

## Contents

- [BearerTokenHandler](#bearertokenhandler)
- [BearerTokenOptions](#bearertokenoptions)

---

## BearerTokenHandler
> **File:** `src/api/Whodat.Api/Auth/BearerTokenHandler.cs`  
> **Kind:** class

```csharp
public class BearerTokenHandler(
    IOptionsMonitor<BearerTokenOptions> options,
    ILoggerFactory logger,
    UrlEncoder encoder,
    UserManager<WhodatUser> userManager) : AuthenticationHandler<BearerTokenOptions>(options, logger, encoder)
```


BearerTokenHandler is a custom authentication handler that resolves an `Authorization: Bearer <token>` header into a [`WhodatUser`](../Models/WhodatUser.cs.md) by hashing the token with `Tokens.Hash` and looking up the resulting hash in the user store's `TokenHash` column. It exists because the standard Identity authentication flows (cookies or JWT) do not fit our CLI-issued long-lived bearer model, so authentication is performed manually during request processing and returns an `AuthenticationTicket` under the `Bearer` scheme.

### Remarks

This abstraction isolates token-based authentication from the rest of the Identity pipeline, making it straightforward to support CLI-issued tokens without impacting cookie/JWT flows. It relies on `Tokens.Hash` to compute the token hash and on `UserManager<WhodatUser>` to fetch the user. The handler returns `AuthenticateResult.NoResult()` when no bearer token is present or the header is not a bearer token, allowing other authentication schemes to run or the request to proceed unauthenticated.

### Notes

- If the `Authorization` header is missing or does not start with `Bearer `, the handler yields `AuthenticateResult.NoResult()` rather than a hard failure, enabling other auth mechanisms or unauthenticated paths.
- Token generation and hashing must stay in sync: the code uses `Tokens.Hash(token)` to compare against `WhodatUser.TokenHash`, so changes to the hashing or generation logic will break authentication.

---

## BearerTokenOptions
> **File:** `src/api/Whodat.Api/Auth/BearerTokenHandler.cs`  
> **Kind:** class

```csharp
public class BearerTokenOptions : AuthenticationSchemeOptions
```


BearerTokenOptions is a minimal configuration type for the Bearer token authentication scheme. It derives from `AuthenticationSchemeOptions`, inheriting the common authentication options while currently not introducing any new properties. This separation provides a dedicated type for configuring the bearer scheme via the options pattern and sets up a clean extension point for future bearer-specific configuration without altering existing authentication behavior.

### Remarks
Having a distinct `BearerTokenOptions` type lets the authentication system route bearer-specific configuration through a dedicated options class, avoiding coupling to generic `AuthenticationSchemeOptions` elsewhere. It also supports future evolution—additional properties related to token handling, issuer validation, or events can be added without breaking changes to consumer code.

---