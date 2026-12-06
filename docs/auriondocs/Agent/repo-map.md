# Repo Map — HueByte/whodat

> Deterministic structural map generated for AI agents. Read this file for
> orientation, query [`symbol-graph.json`](symbol-graph.json) for exact
> dependencies, and open the linked per-file docs for behaviour — instead of
> scanning the source tree.

Commit `a3dfa8531d2ea21eefb4ce80fc5943610784e193` · 61 symbols · 30 files · 72 dependency edges

## Subsystems

*Structural clusters detected from the dependency graph — groups of symbols more densely wired to each other than to the rest of the codebase.*

### src/cli/src

15 symbols across 5 files. Key symbols (by connectivity):

- [`Entry`](../Code/src/cli/src/api.rs.md) (struct) — `src/cli/src/api.rs`
- [`GithubStartResponse`](../Code/src/cli/src/api.rs.md) (struct) — `src/cli/src/api.rs`
- [`RegisterRequest`](../Code/src/cli/src/api.rs.md) (struct) — `src/cli/src/api.rs`
- [`TokenResponse`](../Code/src/cli/src/api.rs.md) (struct) — `src/cli/src/api.rs`
- [`UpdateRequest`](../Code/src/cli/src/api.rs.md) (struct) — `src/cli/src/api.rs`
- [`default_interval`](../Code/src/cli/src/api.rs.md) (function) — `src/cli/src/api.rs`
- [`default_true`](../Code/src/cli/src/api.rs.md) (function) — `src/cli/src/api.rs`
- [`load_bytes`](../Code/src/cli/src/ascii.rs.md) (function) — `src/cli/src/ascii.rs`
- *…and 7 more (see symbol-graph.json)*

### src/cli/src/commands

8 symbols across 8 files. Key symbols (by connectivity):

- [`Client`](../Code/src/cli/src/api.rs.md) (struct) — `src/cli/src/api.rs`
- [`run`](../Code/src/cli/src/commands/delete.rs.md) (function) — `src/cli/src/commands/delete.rs`
- [`run`](../Code/src/cli/src/commands/lookup.rs.md) (function) — `src/cli/src/commands/lookup.rs`
- [`run`](../Code/src/cli/src/commands/me.rs.md) (function) — `src/cli/src/commands/me.rs`
- [`register_password`](../Code/src/cli/src/commands/register.rs.md) (function) — `src/cli/src/commands/register.rs`
- [`flip`](../Code/src/cli/src/commands/visibility.rs.md) (function) — `src/cli/src/commands/visibility.rs`
- [`mod`](../Code/src/cli/src/commands/mod.rs.md) (file) — `src/cli/src/commands/mod.rs`
- [`run`](../Code/src/cli/src/commands/update.rs.md) (function) — `src/cli/src/commands/update.rs`

### src/api/Whodat.Api/Models

7 symbols across 4 files. Key symbols (by connectivity):

- [`UsersEndpoints`](../Code/src/api/Whodat.Api/Endpoints/UsersEndpoints.cs.md) (class) — `src/api/Whodat.Api/Endpoints/UsersEndpoints.cs`
- [`WhodatUser`](../Code/src/api/Whodat.Api/Models/WhodatUser.cs.md) (class) — `src/api/Whodat.Api/Models/WhodatUser.cs`
- [`WhodatDb`](../Code/src/api/Whodat.Api/Data/WhodatDb.cs.md) (class) — `src/api/Whodat.Api/Data/WhodatDb.cs`
- [`UserAlias`](../Code/src/api/Whodat.Api/Models/WhodatUser.cs.md) (class) — `src/api/Whodat.Api/Models/WhodatUser.cs`
- [`EntryDto`](../Code/src/api/Whodat.Api/Models/Dtos.cs.md) (record) — `src/api/Whodat.Api/Models/Dtos.cs`
- [`RegisterRequest`](../Code/src/api/Whodat.Api/Models/Dtos.cs.md) (record) — `src/api/Whodat.Api/Models/Dtos.cs`
- [`UpdateRequest`](../Code/src/api/Whodat.Api/Models/Dtos.cs.md) (record) — `src/api/Whodat.Api/Models/Dtos.cs`

### src/cli/src · Command

7 symbols across 3 files. Key symbols (by connectivity):

- [`Command`](../Code/src/cli/src/main.rs.md) (enum) — `src/cli/src/main.rs`
- [`main`](../Code/src/cli/src/main.rs.md) (function) — `src/cli/src/main.rs`
- [`Cli`](../Code/src/cli/src/main.rs.md) (struct) — `src/cli/src/main.rs`
- [`discoverable`](../Code/src/cli/src/commands/visibility.rs.md) (function) — `src/cli/src/commands/visibility.rs`
- [`hide`](../Code/src/cli/src/commands/visibility.rs.md) (function) — `src/cli/src/commands/visibility.rs`
- [`unhide`](../Code/src/cli/src/commands/visibility.rs.md) (function) — `src/cli/src/commands/visibility.rs`
- [`TokenResponse`](../Code/src/api/Whodat.Api/Models/Dtos.cs.md) (record) — `src/api/Whodat.Api/Models/Dtos.cs`

### src/api/Whodat.Api/Auth · GithubAuthEndpoints

4 symbols across 4 files. Key symbols (by connectivity):

- [`GithubAuthEndpoints`](../Code/src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs.md) (class) — `src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs`
- [`Tokens`](../Code/src/api/Whodat.Api/Auth/Tokens.cs.md) (class) — `src/api/Whodat.Api/Auth/Tokens.cs`
- [`GithubOptions`](../Code/src/api/Whodat.Api/Auth/GithubOptions.cs.md) (class) — `src/api/Whodat.Api/Auth/GithubOptions.cs`
- [`Handles`](../Code/src/api/Whodat.Api/Auth/Handles.cs.md) (class) — `src/api/Whodat.Api/Auth/Handles.cs`

### src/api/Whodat.Api/Infisical

4 symbols across 4 files. Key symbols (by connectivity):

- [`InfisicalConfigurationSource`](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationSource.cs.md) (class) — `src/api/Whodat.Api/Infisical/InfisicalConfigurationSource.cs`
- [`InfisicalConfigurationProvider`](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationProvider.cs.md) (class) — `src/api/Whodat.Api/Infisical/InfisicalConfigurationProvider.cs`
- [`InfisicalConfigurationExtensions`](../Code/src/api/Whodat.Api/Infisical/InfisicalConfigurationExtensions.cs.md) (class) — `src/api/Whodat.Api/Infisical/InfisicalConfigurationExtensions.cs`
- [`InfisicalOptions`](../Code/src/api/Whodat.Api/Infisical/InfisicalOptions.cs.md) (class) — `src/api/Whodat.Api/Infisical/InfisicalOptions.cs`

### src/cli/src · run

4 symbols across 3 files. Key symbols (by connectivity):

- [`run`](../Code/src/cli/src/commands/register.rs.md) (function) — `src/cli/src/commands/register.rs`
- [`Profile`](../Code/src/cli/src/profile.rs.md) (struct) — `src/cli/src/profile.rs`
- [`run`](../Code/src/cli/src/commands/set.rs.md) (function) — `src/cli/src/commands/set.rs`
- [`merge`](../Code/src/cli/src/profile.rs.md) (function) — `src/cli/src/profile.rs`

### src/api/Whodat.Api/Auth · Program

3 symbols across 2 files. Key symbols (by connectivity):

- [`Program`](../Code/src/api/Whodat.Api/Program.cs.md) (file) — `src/api/Whodat.Api/Program.cs`
- [`BearerTokenHandler`](../Code/src/api/Whodat.Api/Auth/BearerTokenHandler.cs.md) (class) — `src/api/Whodat.Api/Auth/BearerTokenHandler.cs`
- [`BearerTokenOptions`](../Code/src/api/Whodat.Api/Auth/BearerTokenHandler.cs.md) (class) — `src/api/Whodat.Api/Auth/BearerTokenHandler.cs`

### src/cli/src · Session

3 symbols across 1 files. Key symbols (by connectivity):

- [`Session`](../Code/src/cli/src/config.rs.md) (struct) — `src/cli/src/config.rs`
- [`load`](../Code/src/cli/src/config.rs.md) (function) — `src/cli/src/config.rs`
- [`save`](../Code/src/cli/src/config.rs.md) (function) — `src/cli/src/config.rs`

### src/cli/src · clear

3 symbols across 3 files. Key symbols (by connectivity):

- [`clear`](../Code/src/cli/src/config.rs.md) (function) — `src/cli/src/config.rs`
- [`run`](../Code/src/cli/src/commands/alias.rs.md) (function) — `src/cli/src/commands/alias.rs`
- [`AliasAction`](../Code/src/cli/src/main.rs.md) (enum) — `src/cli/src/main.rs`

### src/cli/src · run (2)

3 symbols across 2 files. Key symbols (by connectivity):

- [`run`](../Code/src/cli/src/commands/login.rs.md) (function) — `src/cli/src/commands/login.rs`
- [`GithubCompleteRequest`](../Code/src/cli/src/api.rs.md) (struct) — `src/cli/src/api.rs`
- [`GithubPoll`](../Code/src/cli/src/api.rs.md) (enum) — `src/cli/src/api.rs`

## Most connected symbols

The load-bearing symbols — changes here have the widest blast radius.

| Symbol | Kind | Used by | Uses | File |
|---|---|---|---|---|
| [`Client`](../Code/src/cli/src/api.rs.md) | struct | 13 | 0 | `src/cli/src/api.rs` |
| [`UsersEndpoints`](../Code/src/api/Whodat.Api/Endpoints/UsersEndpoints.cs.md) | class | 1 | 7 | `src/api/Whodat.Api/Endpoints/UsersEndpoints.cs` |
| [`WhodatUser`](../Code/src/api/Whodat.Api/Models/WhodatUser.cs.md) | class | 7 | 1 | `src/api/Whodat.Api/Models/WhodatUser.cs` |
| [`Program`](../Code/src/api/Whodat.Api/Program.cs.md) | file | 0 | 8 | `src/api/Whodat.Api/Program.cs` |
| [`Command`](../Code/src/cli/src/main.rs.md) | enum | 2 | 5 | `src/cli/src/main.rs` |
| [`GithubAuthEndpoints`](../Code/src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs.md) | class | 1 | 5 | `src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs` |
| [`main`](../Code/src/cli/src/main.rs.md) | function | 0 | 6 | `src/cli/src/main.rs` |
| [`BearerTokenHandler`](../Code/src/api/Whodat.Api/Auth/BearerTokenHandler.cs.md) | class | 1 | 4 | `src/api/Whodat.Api/Auth/BearerTokenHandler.cs` |
| [`Cli`](../Code/src/cli/src/main.rs.md) | struct | 4 | 1 | `src/cli/src/main.rs` |
| [`WhodatDb`](../Code/src/api/Whodat.Api/Data/WhodatDb.cs.md) | class | 2 | 2 | `src/api/Whodat.Api/Data/WhodatDb.cs` |

*Regenerated on every full documentation run; see [README](README.md) for how to use this pack.*