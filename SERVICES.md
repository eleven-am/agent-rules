# Service Architecture

Read this before service or platform work: backends, APIs, workers, jobs, billing, identity. It extends `CODING_PROFILE.md` and grants no permission. Apply each boundary only where that responsibility actually exists; this file does not ask for a new service, process or framework per row.

## Who owns what

| Responsibility | Owner, when that layer exists |
| --- | --- |
| What developers may declare | Declaration or client layer |
| Local validation, compilation, packaging, deployment preparation | Build or deployment tooling |
| Authorization, scheduling, durable orchestration, reconciliation, quota, billing, durable audit | Control plane |
| Executed work and direct tool or vendor calls | Execution worker |
| Domain data, behaviour and final usage facts | Domain service |
| Presentation and user workflow | Frontend |

Be explicit about who decides, executes, retries, reconciles, audits and accounts. Transport parsing and local checks never replace the authoritative check.

## Transports and operations

- HTTP, gRPC, MCP, CLI and other transports adapt to the same application operations. A transport parses input, builds the operation request, calls it, and uses the shared response mechanism. It owns no business policy, validation meaning, error meaning or custom envelope.
- An application operation owns scope and access expectations, request validation, dispatch, error meaning, domain calls and response shape. Domain owners keep their behaviour and data.
- Related entry points use the same shared clients, encoders, errors, validation, authentication, caching and execution infrastructure.

## Data

- Use the designated store and data model for the problem. Prefer operations native to the authoritative store over loading data into application code to rebuild another model.
- Graph operations belong in the graph system where the architecture has one. Transactional state stays with its transactional owner.
- Do not add another store because a data-model label sounds suitable.

## Trusted metadata

Platform identity, tenant scope, grants, invocation identifiers, audit correlation and accounting context are platform-owned. Reject, or authoritatively replace, conflicting fields a caller supplies. Developer input never silently overrides trusted metadata.

## Asynchronous work

- The component that starts asynchronous work reports only its actual synchronous effects and a stable job reference.
- The component doing the work owns its final results and usage facts. The accounting owner reconciles and aggregates them.
- Do not invent completion, storage, usage or billing facts at the starting boundary.
- Do not block a response on unrelated background completion unless the contract requires it. A missing job reference is an observability gap; say so.
- Keep credentials and secret payloads out of completion metadata.

## Lifecycle and staleness

- Reject stale lifecycle work at the owner. In one process, keep and check the identity of the instance that scheduled the work. Across processes, use the system's version or lifecycle token. A copied identifier is not proof the work still belongs to the current lifecycle.
- Describe any accepted race and what a user would see. It is acceptable only if the contract still holds; "rare" is not a reason.

## Deletion

Deleting something defines the fate of everything it owned: durable rows, stored assets, active deployments, queued work, credentials, retained audit or billing records, frontend state and external provider resources. Stop obsolete work from recreating deleted state. Keep what retention requires. A partial cleanup is never reported as a complete deletion. Deleting data stays a hard gate (`AGENTS.md`, zone 3).

## Cross-repository contracts

For a contract that spans repositories or components, list every producer and consumer: declarations, generated clients, builds, runtime bundles, execution paths, domain services, documentation and frontend assumptions. Use one shape and one vocabulary. Each participant implements the new contract or rejects it explicitly. Changing a contract used outside the repository is a stop-and-ask point (`AGENTS.md`, zone 1).
