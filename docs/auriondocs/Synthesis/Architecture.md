# Architecture — HueByte/whodat

> *Auto-synthesized from 61 documented symbols across 30 files on `master`.*

## Topic Guides

Deep-dives into cross-cutting concerns synthesized from the per-symbol corpus.

- [Infisical configuration integration](infisical-configuration.md) — How Infisical is wired into the application's configuration system, providing options and sources.
- [API authentication and endpoints](api-authentication.md) — Authentication mechanisms and HTTP API endpoints for user sign-in, token handling, and OAuth flows.
- [CLI core architecture](cli-core.md) — The CLI's core data structures, entry points, and command-module organization that drive interaction with the API.
- [CLI ASCII rendering](cli-ascii-rendering.md) — Rendering ASCII art in the CLI via byte loading, pixel rendering, and a separate render entry point.
- [CLI configuration and session management](cli-configuration-management.md) — Managing CLI sessions, persisted config paths, and profile merging for user preferences.

## Architecture Diagram

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#faf7ef','primaryColor':'#f0e2c2','primaryTextColor':'#1f2840','primaryBorderColor':'#8a7548','secondaryColor':'#d9efec','secondaryBorderColor':'#1d8a80','secondaryTextColor':'#1f2840','tertiaryColor':'#f2ebd8','tertiaryBorderColor':'#8a7548','tertiaryTextColor':'#1f2840','lineColor':'#1d8a80','titleColor':'#1f2840','fontSize':'14px','edgeLabelBackground':'#faf7ef','clusterBkg':'#f2ebd8','clusterBorder':'#8a7548','actorBkg':'#f0e2c2','actorBorder':'#8a7548','actorTextColor':'#1f2840','actorLineColor':'#8a7548','signalColor':'#1d8a80','signalTextColor':'#1f2840','activationBkgColor':'#d9efec','activationBorderColor':'#1d8a80','noteBkgColor':'#f2ebd8','noteBorderColor':'#8a7548','noteTextColor':'#1f2840','labelBoxBkgColor':'#f0e2c2','labelBoxBorderColor':'#8a7548','labelTextColor':'#1f2840','transitionColor':'#1d8a80','transitionLabelColor':'#1f2840','stateLabelColor':'#1f2840','altBackground':'#f2ebd8'}}}%%
flowchart TB
    n0["src/cli/src (3 files)"]
    n1["src/cli/src/commands (5 files)"]
    n2["src/api/Whodat.Api/Models (4 files)"]
    n3["src/cli/src · Command (2 files)"]
    n4["src/api/Whodat.Api/Auth · GithubAuthEndpoints (4 files)"]
    n5["src/api/Whodat.Api/Infisical (4 files)"]
    n6["src/cli/src · run (3 files)"]
    n7["src/api/Whodat.Api/Auth · Program (2 files)"]
    n8["src/cli/src · Session (1 file)"]
    n9["src/cli/src · clear (1 file)"]
    n10["src/cli/src · run (2) (1 file)"]
    n1 -->|5| n0
    n1 -->|2| n2
    n2 -->|3| n0
    n2 -->|1| n3
    n2 -->|2| n4
    n2 -->|1| n9
    n3 -->|4| n1
    n3 -->|1| n8
    n3 -->|1| n9
    n4 -->|1| n0
    n4 -->|1| n2
    n4 -->|2| n3
    n5 -->|1| n8
    n6 -->|2| n1
    n7 -->|4| n1
    n7 -->|1| n10
    n7 -->|4| n2
    n7 -->|1| n3
    n7 -->|3| n4
    n7 -->|2| n6
    n7 -->|2| n9
    n9 -->|1| n0
    n9 -->|1| n1
    n9 -->|1| n2
```

## System Overview
This repository implements an HTTP API plus a companion CLI for managing users and performing GitHub-based authentication flows while sourcing secrets and configuration from Infisical. The API exposes explicit endpoints for GitHub auth and user operations and enforces bearer-token validation via a handler; secrets/configuration are provided at startup through a custom Infisical configuration provider. State related to authentication (bearer tokens) is handled in the API layer (endpoints and handler), while secrets/configuration are retrieved from the external Infisical service.

## Key Components
**Controllers** — HTTP surface for the system, exposing authentication and user operations. Implemented by [\`GithubAuthEndpoints\`](../Code/src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs.md), [\`UsersEndpoints\`](../Code/src/api/Whodat.Api/Endpoints/UsersEndpoints.cs.md).

**Configuration** — Loads runtime configuration and secrets from Infisical and exposes options for GitHub integration. Implemented by [\`InfisicalOptions\`](../Code/src/api/Whodat.Api/Infisical/InfisicalOptions.cs.md), [\`InfisicalConfigurationExtensions\`](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationExtensions.cs.md), [\`InfisicalConfigurationProvider\`](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationProvider.cs.md), [\`GithubOptions\`](../Code/src/api/Whodat.Api/Auth/GithubOptions.cs.md).

**Authentication / Handlers** — Validates and processes bearer tokens for incoming requests and supports GitHub auth flows. Implemented by [\`BearerTokenHandler\`](../Code/src/api/Whodat.Api/Auth/BearerTokenHandler.cs.md), [\`GithubOptions\`](../Code/src/api/Whodat.Api/Auth/GithubOptions.cs.md).

**External integrations** — Integrates with third-party systems: Infisical for secret/configuration retrieval and GitHub for OAuth flows. Implemented by [\`InfisicalOptions\`](../Code/src/api/Whodat.Api/Infisical/InfisicalOptions.cs.md), [\`InfisicalConfigurationExtensions\`](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationExtensions.cs.md), [\`InfisicalConfigurationProvider\`](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationProvider.cs.md), [\`GithubAuthEndpoints\`](../Code/src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs.md).

## Component Map

*Subsystems below are structural clusters detected from the dependency graph — groups of symbols more densely wired to each other than to the rest of the codebase.*

- **src/cli/src/commands** — 5 documented files
- **src/api/Whodat.Api/Auth · GithubAuthEndpoints** — 4 documented files
- **src/api/Whodat.Api/Infisical** — 4 documented files
- **src/api/Whodat.Api/Models** — 4 documented files
- **src/cli/src** — 3 documented files
- **src/cli/src · run** — 3 documented files
- **src/api/Whodat.Api/Auth · Program** — 2 documented files
- **src/cli/src · Command** — 2 documented files
- **src/cli/src · Session** — 1 documented file
- **src/cli/src · clear** — 1 documented file
- **src/cli/src · run (2)** — 1 documented file

### Components by Role

**API Endpoints**
- `GithubAuthEndpoints` — `src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs`
- `UsersEndpoints` — `src/api/Whodat.Api/Endpoints/UsersEndpoints.cs`

**Configuration**
- `GithubOptions` — `src/api/Whodat.Api/Auth/GithubOptions.cs`
- `InfisicalOptions` — `src/api/Whodat.Api/Infisical/InfisicalOptions.cs`

**Extensions**
- `InfisicalConfigurationExtensions` — `src/api/Whodat.Api/Infisical/InfisicalConfigurationExtensions.cs`

**Handlers**
- `BearerTokenHandler` — `src/api/Whodat.Api/Auth/BearerTokenHandler.cs`

**Providers**
- `InfisicalConfigurationProvider` — `src/api/Whodat.Api/Infisical/InfisicalConfigurationProvider.cs`

---
*Generated by AurionDocs on 2026-12-06 16:51:56 UTC*
