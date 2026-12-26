# 08 — Application architecture

[Documentation index](README.md)

## Scope and evidence

This describes the repository inspected on 23 December 2026, on branch `security/auth-invitation-hardening` at commit `5ee1719`, with existing uncommitted security changes. The main sections describe established, committed implementation patterns. The working-tree section records additional changes observed locally. Planned functionality and unverified operational state are identified separately.

Evidence comes from focused static inspection of package configuration, application routes, authentication, server actions, services, repositories, Prisma schema, workflows and representative tests. Runtime verification was outside this documentation phase.

## Technology and structure

| Layer | Current technology |
| --- | --- |
| Application | Next.js 16.3.8 App Router, React 19.2.4, TypeScript |
| Styling | Tailwind CSS 4, shared React UI components |
| Browser data | TanStack Query 5 |
| Identity | Clerk 7 for Next.js |
| Persistence | PostgreSQL, Prisma 7 with the `pg` driver adapter |
| Email | Resend with a local development delivery mode |
| Tooling | npm, ESLint, Vitest 4, GitHub Actions, Vercel-oriented build configuration |

| Location | Responsibility |
| --- | --- |
| `app/` | App Router pages, layouts, loading and error states, route handlers. |
| `src/components/` | Feature UI, shared workspace shell, authentication and query providers. |
| `src/client/`, `src/query-keys.ts` | HTTP query fetching, query options and cache key definitions. |
| `src/server/actions/` | Server entry points for reads and mutations, validation, authorization and result mapping. |
| `src/server/auth/` | Local identity resolution, active workspace and role checks. |
| `src/server/services/` | Workflows such as invitations, membership and account deletion, including external integration coordination. |
| `src/server/repositories/`, `src/server/db/` | Domain-specific database access and shared Prisma client. |
| `src/server/logging/`, `src/types/`, `src/seo/` | Logging, shared data types and site metadata. |
| `prisma/`, `tests/` | Database schema, migrations, seed and automated test sources. |

## Application boundaries

```mermaid
flowchart TD
    Browser[React UI and TanStack Query] --> Pages[Next.js pages and layouts]
    Browser --> API[Wedding read route handlers]
    Browser --> Actions[Server actions]
    Pages --> Auth[Identity and workspace authorization]
    API --> Auth
    API --> Actions
    Actions --> Auth
    Auth --> Clerk[Clerk]
    Auth --> DB[Server-only Prisma client]
    Actions --> Services[Domain services]
    Actions --> Repos[Repositories]
    Services --> Repos
    Services --> DB
    Services --> Clerk
    Services --> Email[Resend]
    Repos --> DB
    DB --> Postgres[(PostgreSQL)]
```

The root layout is dynamically rendered and combines Clerk, query and authentication providers with server-resolved workspace context. Server components handle route-level context and rendering. Client components provide interactive forms, filters, modals and query-backed views. Database and identity operations run on the server.

Server actions use domain-specific validation and permission checks, delegate persistence to repositories or coordinate multi-step business operations through services. Certain services and authentication helpers also use Prisma directly. Responses typically use typed success/error results and serializable data, with Next.js path revalidation after relevant mutations.

## Persistence and tenant isolation

The shared server-only Prisma client uses `DATABASE_URL` and the PostgreSQL adapter, with development reuse through a global instance. The Prisma generator outputs its client under `app/generated/prisma/`. Repositories scope wedding-owned records by wedding ID and enforce domain relationships. Database constraints and transactions protect multi-record operations and integrity, including household and guest relationships.

Clerk middleware in `proxy.ts` protects workspace routes. Server identity resolution links Clerk identities to local application users, requires verified primary email and checks account-link conflicts. Local user profiles are synchronized during authentication. React server caching is used for identity and active-wedding resolution.

Membership is the basis of workspace access. The active wedding is selected from the user's active memberships, using a persisted preference with fallback to a valid membership. Role checks distinguish `OWNER`, `EDITOR` and `VIEWER`, with actions choosing appropriate roles. The wedding read endpoints also compare the requested wedding ID with the authorized active workspace. The client-side shell provides navigation and access states while server checks enforce authorization. These are application-level isolation mechanisms; a complete isolation audit and database row-level security state are unverified.

## Data fetching, validation and errors

Dashboard, checklist and guest views use TanStack Query with wedding-specific query keys, including filters for guests. The corresponding dynamic `app/api/weddings/[weddingId]/` read endpoints serve private, non-cacheable responses. The query provider maintains a browser cache with stale and garbage-collection intervals, refetch behaviour, and clearing on Clerk user changes. Feature-level cache helpers invalidate affected queries after mutations, alongside server-side revalidation where applicable. Other views can read through server-rendered page flows.

Server action inputs are parsed using domain validation helpers (for example, guest IDs, email addresses, required text and enum values). Repositories check relationships and constraints. Expected domain, authentication and permission errors are translated into user-facing responses; unexpected failures are logged and generally surfaced as generic errors. Route handlers use HTTP status codes for authentication, access, missing workspace/data and server failures. The application includes page-level error and loading states and optional performance logging.

## Invitations and account lifecycle

The committed workspace member invitation flow is distinct from guest invitations. It manages pending invitations, recipient email matching, expiry, revocation, resend and acceptance. The committed service creates token-based links, stores token hashes and uses a seven-day expiry. Acceptance checks the authenticated user's email and updates membership through the repository. Email delivery is delegated to a dedicated service with Resend and development modes. Delivery failure is represented separately from invitation creation so the sender can retry.

Account deletion coordinates database changes and Clerk identity deletion through a service, including ownership checks and recovery handling for provider failures.

## Environment and deployment

- `.env.example` documents configuration categories for PostgreSQL, Clerk, application origin and email. Runtime database access uses `DATABASE_URL`; Prisma CLI configuration uses `DIRECT_URL` and an optional `SHADOW_DATABASE_URL`.
- `package.json` defines local development, linting, tests, seed and build scripts. The build generates Prisma before running the Next.js build, and a `vercel-build` script exposes that build to Vercel.
- Separate GitHub Actions workflows apply Prisma migrations on relevant pushes to `develop` (QA) and `main` (production), using separate repository secrets. These workflows use Node.js 20 and npm. The committed `next.config.ts` disables the powered-by header.
- Hosted email handling requires configured delivery rather than the development mode. Application origin and Vercel environment are used in invitation delivery configuration.

The repository configuration indicates a Vercel deployment approach and separate QA and production database migration targets. Actual hosting, database configuration, environment protection and deployment ordering have not been established by this inspection.

## Working-tree security hardening

At the inspection baseline, the following additional implementation was present locally. These changes are uncommitted and their runtime behaviour, integration results and deployment are unverified.

| Area | Observed local implementation |
| --- | --- |
| Account identity | Shared identity locking and a Clerk account-deletion guard coordinate provisioning and deletion against concurrent requests. |
| Workspace invitations | An authenticated recipient inbox replaces token-based acceptance; legacy links redirect to the inbox. Recipient lookup uses verified email, and repository transactions enforce invitation creation and response consistency. |
| Rate limiting | New PostgreSQL-backed fixed-window buckets, atomic updates and transactional consumption enforce per-user operation budgets, additional wedding budgets and invitation delivery limits. A new schema model and migration support this mechanism. |
| Read and mutation errors | Rate-limited reads return HTTP 429 with retry information; unavailable rate-limit checks return 503. Mutation results carry rate-limit failure information. |
| Client cache security | Query access failures reset and remove affected wedding cache entries and reload workspace state. Account changes reset cache and may reload the page. Access-denied and rate-limited reads avoid automatic retries. |
| HTTP headers | Frame embedding restrictions, MIME sniffing protection, referrer and permissions policies, plus stricter invitation-route referrer handling. |

## Testing architecture

The committed Vitest configuration uses a Node environment and includes TypeScript and TSX test files in `tests/`. Existing tests cover actions, repositories, authentication, workspace access, query caching, business rules and UI rendering. Representative repository tests mock Prisma, and UI tests use React server rendering with mocked framework dependencies.

The working tree adds PostgreSQL concurrency tests for invitations and account deletion, with a separate `vitest.postgres.config.mts` and an explicit disposable database URL requirement. It also adds focused tests for rate limiting, headers and invitation behaviour. These test sources were inspected without execution.

## Planned functionality and unknowns

- The [product overview](01-product-overview.md) includes a broader MVP than currently implemented. Budget, suppliers, guest invitations, RSVPs, seating, timeline, registry, documents and notes have placeholder routes. The intended venue functionality and remaining domain requirements need implementation assessment against the specifications.
- The [data model](04-data-model.md), [entity specifications](05-entity-specifications.md), [database design](06-database-schema.md) and [ERD](07-entity-relationship-diagram.md) cover additional domains beyond the current Prisma schema. Application code and schema should be used to establish implementation status for each requirement.
- The committed identity synchronization code identifies verified Clerk webhooks as a future direction. Webhook deployment and implementation are unverified.
- The repository contains migration workflows. Pull request quality gates, GitHub protection settings, live deployment state, external service configuration and test results remain unverified. No committed application-wide rate limiter was identified in the inspected baseline.

Record future architectural decisions using the [ADR convention](decisions/README.md).
