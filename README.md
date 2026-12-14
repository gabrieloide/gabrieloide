# Gabriel Fuentes

**Backend Software Engineer (C# / .NET)**

Software engineer with 5 years of experience in C#, focused on building reliable backend APIs with ASP.NET Core (.NET 10), Entity Framework Core, Dapper, and PostgreSQL. Experienced in API design, relational performance tuning, distributed caching, security, and automated integration testing.

[Portfolio](https://gabrieloide.vercel.app) | [LinkedIn](https://linkedin.com/in/gabrieloide) | [Email](mailto:gabrielfuentes7312@gmail.com)

---

## Tech Stack

**Backend and Data**
C#, .NET 10, ASP.NET Core Minimal APIs, Entity Framework Core 10, Dapper, PostgreSQL, SQLite, Redis (`HybridCache`), OpenAPI / Scalar

**Architecture, Security and Testing**
REST API Design, Keyset Pagination, Idempotency, Optimistic Concurrency (`xmin`), FluentValidation, JWT and Refresh Token Rotation, Argon2id, OWASP Resource Authorization, xUnit, `WebApplicationFactory`

**Additional Experience**
TypeScript, React, Swift (SwiftUI, SwiftData), Unity (C#, DOTS ECS, Mirror), Git, GitHub Actions, Python

---

## Featured Backend Projects

### [Fitness Workout Tracker API](https://github.com/gabrieloide/fitness-workout-tracker)
*C# | .NET 10 | ASP.NET Core Minimal APIs | EF Core 10 | Dapper | PostgreSQL | Redis*

Production-oriented REST API for workout logging, exercise catalogs, and exercise history reporting.
* Designed composite B-Tree indexes validated with `EXPLAIN ANALYZE` on a 1.5M-row local test dataset (`0.209 ms` vs `40.0 ms` compared to the unindexed query) and paired `EF.CompileAsyncQuery` with keyset pagination (`~0.55 ms` across 4,000 benchmark runs).
* Implemented `HybridCache` (L1 in-memory + L2 Redis) with stampede protection (`20` concurrent cold requests resolved with `1` SQL query), optimistic concurrency via PostgreSQL `xmin` (`409 Conflict`), `Idempotency-Key` filtering, API versioning (`v1`/`v2`), RFC 7807 `ProblemDetails`, and OpenAPI 3.1 documentation with Scalar.
* Built security controls including `Argon2id` password hashing, short-lived JWTs with rotating refresh tokens and family revocation on reuse, resource-based ownership authorization (`403 Forbidden`), strict CORS, and security headers.

### [Nexus Commerce (E-Commerce API)](https://github.com/gabrieloide/E-Commerce-API)
*C# | .NET 10 | EF Core 10 | SQLite | Stripe | xUnit | React 19 | TypeScript*

Full-stack e-commerce platform with a modular Minimal API backend and a React storefront.
* Structured domain route groups, role-based JWT authentication (`Admin`, `Customer`), and a generic `FluentValidation` pipeline using `IEndpointFilter`.
* Integrated Stripe Checkout with cryptographically verified webhooks and transactional stock/order reconciliation (`BeginTransactionAsync`).
* Covered end-to-end authentication, catalog, and checkout flows with automated integration tests using xUnit, `WebApplicationFactory`, an isolated in-memory SQLite database, and a simulated payment gateway.

### [Inventory Management Ecosystem](https://github.com/gabrieloide/InventoryApi) ([iOS Client](https://github.com/gabrieloide/Inventory))
*C# | .NET 10 | EF Core 10 | PostgreSQL | xUnit | Swift | SwiftUI | SwiftData*

REST API paired with an offline-first native iOS application.
* Modeled PostgreSQL schemas with unique SKU constraints (`409 Conflict`), an immutable `StockChanges` audit table, DTO validation, and `AsNoTracking` projections.
* Built a background FIFO synchronization queue in Swift (`@MainActor`) with dependency chaining and non-destructive conflict resolution, verified with xUnit and XCTest.

---

## Additional Backend APIs

| Repository | Stack | Highlights |
| :--- | :--- | :--- |
| [ExpenseTrackerApi](https://github.com/gabrieloide/ExpenseTrackerApi) | C#, .NET 10, EF Core, Identity, xUnit | Personal finance REST API with ASP.NET Core Identity, JWT, per-user data isolation, RFC 7807 `ProblemDetails`, integration tests, and GitHub Actions CI. |
| [Blogging-Platform-API](https://github.com/gabrieloide/Blogging-Platform-API) | C#, .NET 10, EF Core, SQLite, xUnit | Full RESTful blogging API with relational modeling (posts, categories, tags, comments), RFC 7807 `ProblemDetails`, integration tests, and GitHub Actions CI. |

---

More projects (including native Apple tools and C# / Unity systems) are available on [gabrieloide.vercel.app](https://gabrieloide.vercel.app).
