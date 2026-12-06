# Onboarding — HueByte/whodat

> *A curated reading path through this codebase for new contributors. Work through the stops in order.*

This guide is a fast on-ramp for a new engineer joining the HueByte/whodat codebase. Read the stops in order to understand the system-level architecture, how the application is wired at startup, how an incoming request flows through authentication into routed endpoints, where the core CLI work happens, and which types define the persisted and wire contracts.

## Stop 1: What this project is
At this stop you should skim the generated architecture overview to pick up the system's collaboration pattern, the major components, and where state is stored. Open the [Architecture](Architecture.md) document to see the high-level module boundaries and how the repo organizes API, CLI, and data ownership.

## Stop 2: Where execution starts
This stop shows how the app is bootstrapped and which cross-cutting systems are registered at startup. Read the [Program](../Code/src/api/Whodat.Api/Program.cs.md) file to see the minimal-hosting bootstrapper that wires dependency injection for authentication, data access, logging, API documentation, and the endpoint map; it is the place that composes middleware, hosted services, and the route registration the rest of the app relies on.

## Stop 3: Where requests come in
Trace a request through the authentication layer and the routed endpoints that Program registers. Inspect the [BearerTokenHandler](../Code/src/api/Whodat.Api/Auth/BearerTokenHandler.cs.md) class to see the component involved in bearer token handling, then read the endpoint definitions in [GithubAuthEndpoints](../Code/src/api/Whodat.Api/Endpoints/GithubAuthEndpoints.cs.md) and [UsersEndpoints](../Code/src/api/Whodat.Api/Endpoints/UsersEndpoints.cs.md) to understand the concrete HTTP surface (the GitHub auth and user-related routes) that receive authenticated requests.

## Stop 4: Where the business logic lives
Follow the code paths that perform work behind the endpoints by looking at the CLI-side implementation. The Rust files define the CLI client and entrypoint: the public Client in [Client](../Code/src/cli/src/api.rs.md) and the CLI entry structure in [Cli](../Code/src/cli/src/main.rs.md). These files contain the operational code that exercises the API and encapsulates the commands a developer or operator will run.

## Stop 5: Where state lives
Review the persistence and contract shapes that cross the API/CLI boundary. Open the DTOs defined in [EntryDto](../Code/src/api/Whodat.Api/Models/Dtos.cs.md) to learn the wire and stored shape for entries, and re-check the CLI [Client](../Code/src/cli/src/api.rs.md) to see how the client-side code refers to those shapes when calling or interpreting the API.

## Next steps
First contribution suggestion: read the [Architecture](Architecture.md) overview, then run the application locally via the startup described in [Program](../Code/src/api/Whodat.Api/Program.cs.md) so you can observe the authentication path and one of the endpoints (for example the GitHub auth flow) end-to-end.

---
*Synthesised by AurionDocs on 2026-12-06 16:51:34 UTC*
