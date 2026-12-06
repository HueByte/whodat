# GithubAuthEndpoints

> **File:** `src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs`  
> **Kind:** class

*Figure: How GithubAuthEndpoints works.*

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
flowchart TB
  Cli["CLI"]
  GithubAuthEndpoints["GithubAuthEndpoints: handlers for /auth/github/start and /auth/github/complete"]
  GithubOptions["GithubOptions: IsConfigured?"]
  Handles["Handles: normalize/validate requested handle"]
  TokenResponse["TokenResponse: GitHub device/token response"]
  WhodatUser["WhodatUser: find or create by GitHub id/handle"]
  Tokens["Tokens: issue or rotate session tokens"]

  Cli -->|"POST /auth/github/start"| GithubAuthEndpoints
  GithubAuthEndpoints -->|"check GithubOptions.IsConfigured"| GithubOptions
  GithubOptions -->|"not configured -> return Disabled"| Cli

  GithubAuthEndpoints -->|"if req.Handle present -> normalize"| Handles
  Handles -->|"invalid or taken -> 400/409"| Cli
  Handles -->|"ok -> continue"| GithubAuthEndpoints

  GithubAuthEndpoints -->|"POST https://github.com/login/device/code -> TokenResponse"| TokenResponse
  TokenResponse -->|"error -> 502"| Cli
  TokenResponse -->|"success -> return StartResponse (user_code, device_code, verification_uri, expires, interval)"| Cli

  Cli -->|"POST /auth/github/complete (poll device_code)"| GithubAuthEndpoints
  GithubAuthEndpoints -->|"validate device_code and text size"| GithubAuthEndpoints
  GithubAuthEndpoints -->|"missing/invalid -> 400"| Cli

  GithubAuthEndpoints -->|"exchange device_code for token -> TokenResponse"| TokenResponse
  TokenResponse -->|"authorization_pending -> 202 retry"| Cli
  TokenResponse -->|"error -> 400/502"| Cli
  TokenResponse -->|"success -> obtain GitHub identity"| WhodatUser

  WhodatUser -->|"existing mapping -> rotate session"| Tokens
  WhodatUser -->|"no mapping -> create new WhodatUser using Handles"| Handles
  Handles -->|"create WhodatUser"| WhodatUser
  Tokens -->|"return session tokens to CLI"| Cli
```

```csharp
public static class GithubAuthEndpoints
```


Provides GitHub OAuth using the device-code flow for CLI and headless clients. Use `GithubAuthEndpoints` when you want a minimal server-side entrypoint that issues a GitHub `user_code` (`/auth/github/start`) and completes the authorization exchange (`/auth/github/complete`) so the CLI can register or log in a [`WhodatUser`](../Models/WhodatUser.cs.md) without an interactive browser.

## Remarks
`GithubAuthEndpoints` implements a two-step device-code flow: `Start` asks GitHub for a device/user code and returns a `StartResponse` containing the values the CLI needs to show to the user; `Complete` consumes the device `device_code` and completes the token exchange. The class centralizes constants used across the flow (for example `HttpClientName`, `LoginProvider`, and `LoginProviderDisplayName`) and enforces input limits (`MaxText`, `MaxAscii`) and basic validation (handle normalization via `Handles.Normalize` and handle availability via `UserManager<WhodatUser>.FindByNameAsync`). The endpoints short-circuit when `GithubOptions.IsConfigured` is false so the feature can be disabled at runtime.

## Example
```csharp
// In a minimal API Program.cs
var app = builder.Build();
// register the two endpoints at `/auth/github/start` and `/auth/github/complete`
GithubAuthEndpoints.Map(app);
app.Run();
```

## Notes
- The `Start` path validates an optional handle early to avoid sending the user to GitHub only to discover the handle is taken; however, this introduces a possible race: a handle checked as free in `Start` could be taken before the final user creation in `Complete`.
- The endpoints require a configured named `HttpClient` matching `GithubAuthEndpoints.HttpClientName` (default: `"github"`) and a valid `GithubOptions.ClientId` (`GithubOptions.IsConfigured` must be true) — otherwise the endpoints return a disabled response.
- `Complete` enforces payload size limits: the `text` field is limited by `MaxText` and `avatar` ASCII art by `MaxAscii`; omitting `device_code` results in a `400 Bad Request`. Upstream failures from GitHub are surfaced as `502 Bad Gateway` JSON responses.