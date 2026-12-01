# Technical Specification

# 1. Introduction

## 1.1 Executive Summary

Shop Demo API is a single-process FastAPI service that implements a miniature commerce domain — accounts, a product catalogue and orders — over one SQLite file. `app.py` declares the application as `FastAPI(title="Shop Demo API", version="1.0.0")` (`app.py:12`) and exposes eight HTTP operations; the eleven code, template and configuration files in the repository total 188 lines, with no packages, no migrations, no CI configuration, and no lock file beyond seven exact `==` pins in `requirements.txt`. The service's own landing page states its purpose in one sentence: it is the "Sample application for Proactive Insights Testing validation" (`templates/index.html:3`).

**Core business problem.** The repository solves a fixture problem rather than a commerce problem. It gives a testing and validation programme a realistic, stateful HTTP target that registers users, verifies passwords, publishes products, prices orders on the server and returns persisted orders, while depending on nothing outside its own container. Every consumer call crosses the real ASGI stack — routing, Pydantic validation, dependency-injected database sessions and ORM persistence — so tooling that observes, records or analyses API traffic meets genuine HTTP behaviour instead of mocks. The absence of any external dependency is structural, not incidental: the Python sources import no HTTP client, mail, queue, cache or cloud SDK, and nothing reads an environment variable, so the service starts identically wherever it is placed and writes only `shop.db` beside its working directory (`database.py:4`).

**Stakeholders and users.**

| Stakeholder | What they depend on | Evidence |
|---|---|---|
| Validation-programme owners | A stable, self-contained target that produces realistic API traffic without standing up dependencies | Purpose statement in `templates/index.html:3`; zero external integrations across the Python sources |
| Automated test suites and QA engineers | Deterministic endpoints, exact status codes and in-process exercise without a live server | `tests/test_api.py`, `tests/test_e2e.py` both wrap `TestClient(app)` from `app.py` |
| API consumers and tooling authors | A machine-readable contract covering every operation | `/openapi.json`, `/docs` and `/redoc` all answer `200`; the document lists all eight operations with no `securitySchemes` |
| Demo presenters and browser visitors | One page that proves the catalogue endpoint works end to end | `templates/index.html` button `#load` driving `/products` via `static/app.js` |
| Maintainers extending the demo | A flat, single-responsibility layout with no framework indirection | Eight root modules and folders, none nested; no packages or `__init__.py` |

**Expected business impact.** The value proposition is operating cost and reproducibility rather than feature breadth:

- **Near-zero footprint.** One container built from `python:3.12-slim`, one SQLite file, one published port, no broker, cache, identity provider or cloud service to provision (`Dockerfile:1-7`).
- **Reproducible behaviour.** Seven exact `==` pins shared by runtime and tests (`requirements.txt`), and schema creation as a deterministic import side effect (`Base.metadata.create_all(bind=engine)`, `app.py:11`).
- **Fast feedback.** The whole automated suite — liveness, input rejection and a five-call purchase workflow — runs as three tests in 0.41 s against the pinned dependency set.
- **A self-describing contract.** Because nothing disables FastAPI's documentation routes, the API advertises itself at `/docs`, `/redoc` and `/openapi.json`.
- **Real-but-safe mechanics.** Genuine PBKDF2-HMAC-SHA256 credential hashing with 120 000 iterations and a 16-byte per-password salt (`security.py:3-6`), genuine Pydantic validation (`schemas.py`), and server-authoritative order totals (`app.py:55-56`).

Those mechanics are deliberately paired with missing access control: no route authenticates its caller, no stock is reserved, and no order can be cancelled or refunded. The system is therefore a demonstrator and validation fixture, not a production commerce platform; Section 1.3.2 enumerates every excluded capability.


## 1.2 System Overview

The system is one ASGI application, three database tables, one HTML page, one browser script and one container image. This sub-section positions that whole against its context, describes its parts and their interaction, and states what counts as success for it.

### 1.2.1 Project Context

**Business context and market positioning.** The project is identified as `PIT_7651` by both `README.md` (which contains only the string `# PIT_7651`) and the repository origin `https://github.com/lakshya-blitzy/PIT_7651.git`. Everything observable about it positions it as a validation asset rather than a commercial product: it carries no licence, no packaging metadata (`pyproject.toml` or `setup.py`), no CI configuration, no release tag and no changelog; its entire history is two commits ("Initial commit" and "Add files via upload"); and its only user-facing page describes itself as a sample for "Proactive Insights Testing validation" (`templates/index.html:3`). Distribution is therefore a source checkout built into a container image, not a published package.

**Current system limitations.** No predecessor system exists to be replaced or upgraded: the history begins at the initial commit, all three branches (`0112_01`, `main`, `2611_01`) are identical, and no deprecated alternative appears anywhere in the tree. The limitations that matter are the deliberate simplifications built into this version, each of which constrains reuse and shapes any successor effort.

| Limitation | Evidence | Consequence |
|---|---|---|
| Single-file SQLite store opened with `check_same_thread: False` | `database.py:4-5` | One writer at a time on one file; no connection pooling discipline or multi-host scaling |
| Schema created as an import side effect, with no migration tooling | `app.py:11` | Any model change requires discarding or hand-migrating `shop.db` |
| No request authentication or authorization | No `securitySchemes` in the OpenAPI document; `POST /login` returns only a message and `user_id` (`app.py:37`); `GET /orders/{order_id}` answered `200` with no credentials | Any client may read any order; identity proves nothing after sign-in |
| Catalogue `stock` recorded but never enforced | `models.py:16` and `schemas.py:11` are its only references; order creation (`app.py:49-58`) never reads or decrements it | Overselling is possible by design |
| Monetary values stored as `Float` | `models.py:15` and `models.py:24`; totals rounded to two decimals at `app.py:56` | Binary floating point rather than fixed-point accounting |
| No observability of any kind | No logging, metrics, tracing or middleware in any module | The service cannot report its own errors, latency or usage |
| Catalogue listing is unbounded | `app.py:39-41` returns the whole table ordered by `id` | Response size grows with the table |
| One product per order, no cart or order listing | `OrderCreate` carries a single `product_id` (`schemas.py:13-16`); no route lists orders | Purchases cannot be grouped, and a buyer cannot enumerate their history |

**Integration with the existing enterprise landscape.** The service meets its surroundings at exactly two places — the HTTP edge and a local file — and offers one machine-readable artefact to the outside world.

| Touchpoint | Mechanism | Evidence |
|---|---|---|
| Browser client | Same-origin `fetch("/products")` from the page served at `/` | `static/app.js:5`; script loaded by `templates/index.html:4` through the `/static` mount (`app.py:13`) |
| Container runtime | Plain HTTP on `0.0.0.0:8000`, exec-form `uvicorn app:app` | `Dockerfile:6-7` |
| Local persistence | `sqlite:///./shop.db`, resolved against the process working directory | `database.py:4` |
| Contract consumers | `/openapi.json` plus Swagger UI at `/docs` and ReDoc at `/redoc`, all served by FastAPI defaults | Verified `200` for each route; eight operations in the document |
| Identity, payment, messaging, ERP, analytics | Absent: no client library import, no webhook, no environment-based endpoint configuration | Text search across all Python sources finds none |

Because no adapter, client library or configuration layer exists, any connection to an enterprise identity provider, payment gateway or event stream would have to be added rather than configured.

### 1.2.2 High-Level Description

**Primary system capabilities.** The complete interface surface is eight operations declared in `app.py`, plus the documentation routes FastAPI provides by default.

| Capability | Operation | Contract |
|---|---|---|
| Liveness signalling | `GET /health` | `200 {"status": "ok"}`; reads no database (`app.py:20-22`) |
| Demo page delivery | `GET /` | `200` HTML rendered from `templates/index.html` (`app.py:16-18`) |
| Account registration | `POST /users` | `201` `{id, name, email}`; `409 "Email already registered"`; `422` on invalid payload (`app.py:24-30`) |
| Credential verification | `POST /login` | `200` `{"message": "Login successful", "user_id": …}`; one undifferentiated `401 "Invalid credentials"` for unknown email or wrong password (`app.py:32-37`) |
| Catalogue publication | `POST /products` | `201` persisted product with generated `id`; `422` when `price <= 0`, `stock < 0`, or name outside 2–120 characters (`app.py:43-47`) |
| Catalogue browse | `GET /products` | `200` array of every product ordered by `id`, unpaginated (`app.py:39-41`) |
| Order placement | `POST /orders` | `201` order including server-computed `total`; `404 "User not found"` / `"Product not found"`; `422` when `quantity < 1` (`app.py:49-58`) |
| Order retrieval | `GET /orders/{order_id}` | `200` order by primary key; `404 "Order not found"`; `422` for a non-integer path value (`app.py:60-64`) |
| Interactive documentation | `/docs`, `/redoc`, `/openapi.json` | `200` each; the OpenAPI document names eight paths and declares no `securitySchemes` |

**Major system components.**

| Component | Location | Responsibility |
|---|---|---|
| Application and router | `app.py` | Declares the `FastAPI` instance, mounts `/static`, owns the Jinja2 environment and all eight handlers |
| Request contracts | `schemas.py` | Pydantic v2 models that bound and type every write payload |
| Persistence model | `models.py` | Three declarative SQLAlchemy classes mapped to `users`, `products`, `orders` |
| Database wiring | `database.py` | Engine, `sessionmaker`, `Base` and the `get_db` generator dependency |
| Credential handling | `security.py` | Salted PBKDF2 hashing and constant-time verification |
| Landing page | `templates/index.html` | Static HTML5 document with the headless "Load products" control |
| Browser client | `static/app.js` | Click handler that fetches `/products` and renders the JSON as inert text |
| Automated tests | `tests/test_api.py`, `tests/test_e2e.py` | In-process verification of liveness, validation rejection and the purchase workflow |
| Packaging | `Dockerfile`, `requirements.txt` | Single-stage image and seven exact dependency pins |

**Core technical approach.** The design favours the shortest path between an HTTP request and a row in SQLite:

- **Synchronous handlers with generator-scoped sessions.** Each data-touching handler receives `db: Session = Depends(get_db)`; `get_db` yields a `SessionLocal()` and closes it in `finally` (`database.py:8-13`), so the framework's threadpool and the SQLite `check_same_thread: False` setting are complementary rather than contradictory.
- **Validation at the edge.** `UserCreate`, `ProductCreate` and `OrderCreate` enforce length and range bounds (`schemas.py:3-16`) before any handler body runs, which turns bad input into a `422` instead of a persisted row; `POST /login` deliberately reuses `UserCreate` as its credential body (`app.py:33`).
- **Thin ORM persistence.** No repository or service layer exists: handlers call `query`/`filter`/`first`, `add`, `commit` and `refresh` directly (`app.py:26-29`).
- **Server-authoritative pricing.** The order total is computed from the stored product price, never from client input: `total=round(product.price * payload.quantity, 2)` (`app.py:56`).
- **Stateless sessions.** Sign-in returns a user identifier only — no token, cookie or server-side session — so no later request carries identity (`app.py:32-37`).
- **Schema by import.** Importing `app.py` creates all three tables before the first request (`app.py:11`); there is no migration step and no startup hook.

```mermaid
flowchart LR
  Browser["Browser<br/>templates/index.html + static/app.js"]
  ApiClient["API consumer<br/>tests/ via TestClient"]
  App["FastAPI application<br/>app.py — 8 operations"]
  Contracts["Pydantic contracts<br/>schemas.py"]
  Credentials["Salted PBKDF2<br/>security.py"]
  Sessions["Session factory<br/>database.py"]
  Tables["ORM models<br/>models.py"]
  Store[("SQLite file<br/>shop.db")]

  Browser -->|"GET / then same-origin GET /products"| App
  ApiClient -->|"JSON over ASGI"| App
  App --> Contracts
  App --> Credentials
  App --> Sessions
  Sessions --> Tables
  Tables --> Store
```

### 1.2.3 Success Criteria

**Measurable objectives.** Each objective below is observable from the repository and, where marked verified, was confirmed by running the suite and the application against the pinned dependencies.

| Objective | Target | Basis |
|---|---|---|
| Liveness contract | `GET /health` returns exactly `{"status": "ok"}` and touches no database | `app.py:20-22`; asserted in `tests/test_api.py:6-7` |
| Automated regression suite | Three tests pass together | Verified: `3 passed` in 0.41 s |
| Purchase arithmetic fidelity | A quantity-2 order of a 49.99 product totals exactly 99.98 | `app.py:56`; asserted in `tests/test_e2e.py:18` |
| Input rejection before persistence | A product with `price = -1` is refused with `422` | `tests/test_api.py:9-11` |
| Registration uniqueness | A repeated email yields `409 "Email already registered"` | `app.py:26-27` (code only; no test asserts it) |
| Contract discoverability | `/openapi.json` lists all eight operations; `/docs` and `/redoc` answer `200` | Verified at runtime; documented surface derived from `app.py` |
| Deterministic cold start | Importing the application creates `users`, `products` and `orders` with no migration step | `app.py:11` |
| Retrieval after commit | An order created by `POST /orders` is readable by `GET /orders/{order_id}` | `tests/test_e2e.py:19` |

**Critical success factors.** The fixture stays usable only while these properties hold:

| Factor | Why it matters | Anchor |
|---|---|---|
| Exact dependency pins shared by runtime and tests | Reproducible behaviour across environments; no version drift between what is tested and what ships | `requirements.txt` (seven `==` pins, no dev/prod split) |
| Zero external services | The service starts and passes its tests with no broker, cache, identity provider or network egress | No client-library imports, no environment reads |
| Self-creating schema | First run needs no provisioning step | `Base.metadata.create_all(bind=engine)` at `app.py:11` |
| No configuration surface | Behaviour is identical wherever the image runs | No `os.environ`/`getenv` usage anywhere |
| Server-side pricing | Client payloads cannot influence an order total | `app.py:56` |
| Inert rendering in the browser | Response content is written with `textContent`, never parsed as markup | `static/app.js:3,7,8` |
| Single container, single port | Deployment cost stays at one process and one published port | `Dockerfile:1-7` |

**Key performance indicators.** The service is judged through probes and the test suite, because it emits no telemetry of its own — no logging, metrics or tracing call exists in any module, so latency, throughput and error-rate history cannot be derived from the system itself.

| KPI | Current state | Source |
|---|---|---|
| Liveness probe result | Passing `{"status": "ok"}` on a database-independent route | `GET /health` |
| Suite pass rate and duration | 3 of 3 tests pass in 0.41 s | pytest run against the pinned set |
| End-to-end workflow completion | Five sequential calls (register, sign in, publish product, place order, read order) succeed | `tests/test_e2e.py:7-19` |
| Validation rejection rate | Invalid price and malformed payloads are refused with `422` before persistence | `tests/test_api.py:9-11`; verified for a malformed user payload |
| Latency, throughput, error rate | Not instrumented; measurable only from outside the process | Absence of logging, metrics or middleware in any module |


## 1.3 Scope

The boundary is drawn at the HTTP response: everything the server can do for a caller is reachable through eight routes declared in `app.py`, and every byte it persists lives in one SQLite file.

### 1.3.1 In-Scope

**Core features and functionalities.** Each in-scope capability is stated with the guarantee the code actually provides and the limit the same code imposes.

| Feature | Guarantee | Limit |
|---|---|---|
| Account registration | A unique email plus a salted PBKDF2 hash is stored, and the response exposes only `id`, `name` and `email` — never the hash (`app.py:28-30`) | Uniqueness is checked with a read-then-write query, not a transactional constraint path, so a race can still surface as an integrity error |
| Credential verification | A correct password yields `200`; any mismatch yields one undifferentiated `401 "Invalid credentials"` (`app.py:35-37`) | Verification proves identity once and issues nothing; nothing downstream reads an identity |
| Catalogue publication | A product is validated (`name` 2–120 characters, `price > 0`, `stock >= 0`) and returned with its generated `id` (`app.py:43-47`, `schemas.py:8-11`) | Any caller can publish; there is no owner, approval or moderation step |
| Catalogue browse | Every product is returned ordered by `id` (`app.py:39-41`) | No filtering, sorting, search or pagination |
| Order placement | Existence of both the user and the product is confirmed, then `total` is computed server-side as `round(price × quantity, 2)` from the stored price (`app.py:51-57`) | One product per order; `stock` is neither read nor decremented |
| Order retrieval | An order is returned by primary key after commit (`app.py:60-64`) | No ownership check: any caller may read any order |
| Demo page delivery | `GET /` renders `templates/index.html` as `HTMLResponse` (`app.py:16-18`) | A single static page with one control and no styling |
| Liveness signalling | `GET /health` answers `{"status": "ok"}` without touching the database (`app.py:20-22`) | It reports process liveness only, not readiness or dependency health |

**Primary user workflows.**

| Workflow | Steps | Verified by |
|---|---|---|
| Buyer purchase | `POST /users` → `POST /login` → `POST /products` → `POST /orders` (quantity 2 of a 49.99 product) → `GET /orders/{id}` | `tests/test_e2e.py:7-19` (total asserted as 99.98) |
| Browser catalogue browse | Page load at `/` → click "Load products" → `GET /products` → pretty-printed JSON in the `<pre>` with id `output` | `templates/index.html:4`, `static/app.js:1-9` |
| Catalogue publication | Supply a valid product payload; the row is committed and returned with its id | `app.py:43-47`; exercised by `tests/test_e2e.py:14-15` |
| Liveness probe | Call `GET /health` with no database dependency | `tests/test_api.py:6-7` |
| Duplicate registration refusal | Register an email that already exists; receive `409 "Email already registered"` | `app.py:26-27` (code only) |

**Essential integrations.** Four integrations are required for the system to function as designed; anything else is out of scope.

| Integration | Direction and mechanism | Evidence |
|---|---|---|
| Browser client | Inbound same-origin `fetch("/products")`; the page and script are served by the application itself | `static/app.js:5`; `/static` mount and `Jinja2Templates` at `app.py:13-14` |
| SQLite file store | Outbound, embedded: `sqlite:///./shop.db` resolved against the working directory, `check_same_thread: False` | `database.py:4-5` |
| Container runtime | Inbound plain HTTP on `0.0.0.0:8000` via exec-form `uvicorn`; `EXPOSE 8000` is documentation only | `Dockerfile:6-7` |
| Contract consumers | Outbound publication of `/openapi.json`, `/docs` and `/redoc` by FastAPI defaults | Verified `200` on each route |

The internal interface between presentation and browser logic is limited to the two DOM identifiers `load` and `output` (`templates/index.html:4`, `static/app.js:1-2`); renaming either breaks the page's only interaction.

**Key technical requirements.**

| Requirement | Value | Evidence |
|---|---|---|
| Language runtime | Python 3.12 (`python:3.12-slim`) | `Dockerfile:1` |
| Dependencies | Seven exact pins: FastAPI 0.115.12, Uvicorn 0.34.0, SQLAlchemy 2.0.38, Pydantic 2.10.6 with the `email` extra, Jinja2 3.1.5, pytest 8.3.4, httpx 0.28.1 | `requirements.txt` |
| Network | Single inbound HTTP port `8000`; no outbound egress required | `Dockerfile:6-7`; no client libraries imported |
| Filesystem | A writable working directory for `shop.db`; static and template directories read at startup | `database.py:4`, `app.py:13-14` |
| Transport security | Plain HTTP inside the image; no TLS termination, certificate or header configuration | `Dockerfile:7` |
| Browser capability | `fetch`, `async`/`await` and `textContent` only — no framework or build step | `static/app.js` |

**Implementation boundaries.**

| Boundary | Extent | Evidence |
|---|---|---|
| Process | One ASGI application; no worker-tier split, no background job, no scheduler, no queue consumer | `app.py` is the sole entry point; `Dockerfile` runs one `uvicorn` process |
| State | Confined to `shop.db` in the working directory; no session store, cache or object storage | `database.py:4` |
| Concurrency | Synchronous handlers executed on the framework threadpool over one SQLite file | `check_same_thread: False` at `database.py:4`; no async handlers or async driver |
| Interface | Eight application routes plus `/docs`, `/redoc`, `/openapi.json` and `/static/app.js` | `app.py`; verified at runtime |
| Delivery | One single-stage image; pytest and httpx ship inside it because there is no dev/prod split | `Dockerfile:4-5`, `requirements.txt` |

**User groups covered.**

| Group | Access granted | Evidence |
|---|---|---|
| Anonymous API consumers | Full access to every operation, including order retrieval by id | `GET /orders/1` returned `200` with no credentials; no route declares a security dependency |
| Registered users | An identity record and a successful sign-in response; no privileges thereafter | `app.py:24-37` |
| Browser visitors | The landing page and a read of the catalogue | `templates/index.html`, `static/app.js` |
| Test harnesses and tooling | The same surface as anonymous consumers, driven in-process | `tests/test_api.py`, `tests/test_e2e.py` |

**Geographic and market coverage.** None is implemented. The code contains no locale, currency, tax, shipping, timezone or regional logic: prices are bare `Float` values (`models.py:15`), responses are unformatted JSON, and the only human-readable strings are English (`app.py`, `templates/index.html`). Coverage is therefore wherever the container is deployed, in a single implicit currency.

**Data domains included.**

| Domain | Fields | Notes |
|---|---|---|
| Users | `id`, `name` (String 80), `email` (String 160, unique, indexed), `password_hash` (String 256) | The hash is never returned by any response (`app.py:30`) |
| Products | `id`, `name` (String 120), `price` (Float), `stock` (Integer, default 0) | `stock` is stored and validated but never consumed by ordering logic |
| Orders | `id`, `user_id` (FK `users.id`), `product_id` (FK `products.id`), `quantity` (Integer), `total` (Float) | Written once at creation; there is no update or delete path |

No other persistent data exists: no sessions, tokens, audit trail, cart, image or file upload, and no derived or reporting tables.


### 1.3.2 Out-of-Scope

Exclusions below are observed absences, not policy statements: each was confirmed by reading the modules and by a text search across every Python, JavaScript, HTML, requirements and Dockerfile file in the repository.

**Explicitly excluded features and capabilities.**

| Area | What is absent | Evidence |
|---|---|---|
| Request authentication | No token, cookie, API key, HTTP Basic or OAuth flow; `/login` returns `{"message", "user_id"}` and nothing else | `app.py:32-37`; the OpenAPI document declares no `securitySchemes` |
| Authorization and ownership | No route compares the caller to `user_id`; `GET /orders/{order_id}` returns any order to anyone | `app.py:60-64`; verified `200` with no credentials |
| Session management | No server-side session store, no sign-out, no refresh | No such table, module or route exists |
| Inventory control | `stock` is stored and validated but never read, reserved or decremented when an order is placed | Only references are `models.py:16` and `schemas.py:11` |
| Payment and settlement | No payment intent, gateway call, currency field or receipt | No payment-related code or library |
| Order lifecycle | No cancellation, refund, fulfilment status, shipping or order listing | No `PUT`/`PATCH`/`DELETE` route; no `GET /orders` collection route |
| Product mutation | No update or removal of products | Only `GET /products` and `POST /products` exist (`app.py:39-47`) |
| User lifecycle | No user read, update, delete, password reset, email verification or role | Only `POST /users` and `POST /login` exist (`app.py:24-37`) |
| Listing ergonomics | No pagination, filtering, sorting or search on any collection | `app.py:41` returns the whole product table ordered by `id` |
| Administrative surface | No admin role, back office, moderation or bulk operations | No role column on `User` (`models.py:4-9`) |
| Abuse protection | No rate limiting, CORS policy, request-size cap or CSRF token | No middleware is registered anywhere in `app.py` |
| Observability | No logging, metrics, tracing, request id or audit trail | No logging import in any module |
| Configuration | No environment variables, settings module, `.env` handling or feature flags; the database URL is hardcoded | No `os.environ`/`getenv` usage; `database.py:4` |
| Schema evolution | No migration tooling, versioning table or seed script | No Alembic or migrations directory; schema comes from `create_all` at `app.py:11` |
| Delivery automation | No CI pipeline, container healthcheck, non-root user, image digest pin or HTTPS termination | `Dockerfile:1-7` contains only `FROM`, `WORKDIR`, `COPY`, `RUN`, `EXPOSE`, `CMD` |
| Money precision | No fixed-point or minor-unit representation, no currency code | `price` and `total` are `Float` (`models.py:15,24`) |
| Multi-item and idempotent purchasing | No cart, no line items, no idempotency key; repeating a request creates another order | `OrderCreate` carries one `product_id` and a plain `quantity` (`schemas.py:13-16`) |

**Future phase considerations.** The repository carries no roadmap of any kind: there is no `TODO` or `FIXME` marker in any file, no contributing guide, no issue template and no commit beyond the second one. The following are therefore candidate phases implied by the gaps above, not commitments recorded in the project: token-based authentication with per-user order access; inventory reservation honouring `stock`; order lifecycle states; a metrics and structured-logging layer; migration tooling for schema change; pagination on catalogue listing; fixed-point monetary storage; and configuration through the environment for the database location and secrets.

**Integration points not covered.**

| External system class | Status | Consequence for a consumer |
|---|---|---|
| Identity provider or SSO | Not integrated; hashes are local to `users.password_hash` | Credentials cannot be federated, and sign-in has no downstream effect |
| Payment gateway or acquirer | Not integrated | An order records an amount but represents no settled transaction |
| Email or notification service | Not integrated | Registration, verification and order confirmation produce no message |
| Message broker or event stream | Not integrated | No event is published on registration or order creation; integration is pull-only via `GET /orders/{id}` |
| Tax, shipping or ERP systems | Not integrated; no such fields exist | Order totals are price × quantity only |
| Analytics, telemetry or log pipeline | Not integrated; the process emits nothing | Usage must be observed from the caller side |
| Enterprise secrets or configuration management | Not integrated; no configuration surface exists | Deployment changes require editing code or the image |

**Unsupported use cases.**

- **Multi-tenant or per-customer isolation.** No tenant identifier exists on any model, and no read path filters by owner.
- **Concurrent high-volume writing.** One SQLite file with `check_same_thread: False` (`database.py:4`) serialises writers; sustained parallel checkout is outside what the store supports.
- **Stock-limited sales.** Because `stock` is never consumed, the service cannot refuse an oversold order.
- **Cart or basket checkout.** One order covers exactly one product and one quantity.
- **Buyer order history.** There is no `GET /orders` collection route, so a caller must already know an order id.
- **Cancellation, returns and refunds.** No mutation path exists for a committed order.
- **Regulated accounting.** `Float` columns cannot serve as an authoritative ledger.
- **Data-subject erasure or retention policies.** No delete path exists for any record, so a removal request cannot be honoured through the API.
- **Internationalisation or multi-currency operation.** No locale, currency or formatting logic is present.
- **Protected access of any kind.** Treating either the API or the demo page as privileged is unsupported until access control is added.


## 1.4 References

- `app.py` — the `FastAPI(title="Shop Demo API", version="1.0.0")` declaration, the import-time `create_all` call, the `/static` mount, and all eight route handlers with their status codes, error strings and the server-side `total = round(price * quantity, 2)` rule.
- `database.py` — the hardcoded `sqlite:///./shop.db` engine URL, the `check_same_thread: False` argument, the `sessionmaker` configuration, and the `get_db` generator dependency.
- `models.py` — the `users`, `products` and `orders` tables, their column types, the unique indexed email, the foreign keys, and the `stock` default.
- `schemas.py` — the Pydantic v2 bounds for `UserCreate`, `ProductCreate` and `OrderCreate`, including `price > 0`, `stock >= 0` and `quantity >= 1`.
- `security.py` — salted PBKDF2-HMAC-SHA256 hashing at 120 000 iterations, the `salt$digest` storage format, and constant-time verification.
- `templates/index.html` — the project's own purpose statement ("Sample application for Proactive Insights Testing validation"), the `<title>`, and the `load`/`output` DOM identifiers.
- `static/app.js` — the browser workflow: `Loading...` placeholder, same-origin `fetch("/products")`, JSON pretty-printing, and error text written through `textContent`.
- `tests/test_api.py` — the liveness and product-validation assertions that anchor two success criteria.
- `tests/test_e2e.py` — the five-call purchase workflow and the `total == 99.98` assertion.
- `requirements.txt` — the seven exact dependency pins shared by runtime and tests.
- `Dockerfile` — the single-stage `python:3.12-slim` build, dependency-then-source copy order, `EXPOSE 8000`, and the exec-form `uvicorn app:app` command; its lack of `USER`, `HEALTHCHECK` and `ENV` establishes the delivery boundaries.
- `README.md` — the project identifier `# PIT_7651`, the repository's only naming document.
- `static/` — a folder holding exactly one asset, `static/app.js`, with no package manifest, build step or third-party library.
- `templates/` — a folder holding exactly one template, `index.html`, with no layout, partials or Jinja2 expressions.
- `tests/` — a flat folder of two pytest modules with no `conftest.py`, fixtures, mocking or teardown.
- Repository metadata (git) — origin `https://github.com/lakshya-blitzy/PIT_7651.git`, a two-commit history, no tags, and three branches (`0112_01`, `main`, `2611_01`) with identical trees; used to establish that no predecessor system or release process exists.
- Runtime verification of the pinned dependency set — established that the documented surface is complete (eight OpenAPI operations, no `securitySchemes`), that `/docs`, `/redoc`, `/openapi.json`, `/static/app.js` and `/` all answer `200`, that `GET /orders/{id}` answers `200` anonymously, that the three-test suite passes in 0.41 s, and that importing the application creates `shop.db`.


# 2. Product Requirements

## 2.1 Feature Catalog

Eleven features account for everything the repository does for a caller. Eight of them are the route handlers declared in `app.py`; two are the browser presentation layer (`templates/index.html` with `static/app.js`); one is the FastAPI documentation surface the framework publishes by default; and one is the persistence foundation that every stateful feature shares (`database.py`, `models.py`, `app.py:11`). Nothing is proposed: each entry below is implemented in the tree at commit `cb0d290` and is marked `Completed` because it is present, reachable and — where a test exists — verified by running `pytest` against the pinned dependency set (3 passed in 0.41 s).

Two conventions hold across the catalog:

- **Priority** measures how much of the product's stated purpose depends on the feature, not revenue. `Critical` means the documented workflows of Section 1.3.1 stop working without it; `High` means a documented workflow degrades; `Medium` means the fixture remains usable without it.
- **Status** is `Completed` for all eleven features. `Proposed`, `Approved` and `In Development` describe nothing in this repository, because the entire history is two commits and no roadmap, `TODO` or `FIXME` marker exists anywhere in the tree (Section 1.3.2).

### 2.1.1 Feature Inventory

| Feature ID | Feature Name | Feature Category | Priority · Status |
|---|---|---|---|
| F-001 | Persistent Store Bootstrap and Session Lifecycle | Platform and Persistence | Critical · Completed |
| F-002 | Liveness Health Probe | Operations | High · Completed |
| F-003 | Account Registration | Identity | Critical · Completed |
| F-004 | Credential Verification | Identity | High · Completed |
| F-005 | Product Publication | Catalogue | Critical · Completed |
| F-006 | Product Catalogue Browsing | Catalogue | High · Completed |
| F-007 | Order Placement with Server-Authoritative Pricing | Ordering | Critical · Completed |
| F-008 | Order Retrieval | Ordering | High · Completed |
| F-009 | Demo Landing Page Delivery | Presentation | Medium · Completed |
| F-010 | Browser Catalogue Loader | Presentation | Medium · Completed |
| F-011 | API Contract and Interactive Documentation | Contract and Documentation | Medium · Completed |

The eight route features correspond one-to-one with the capability table in Section 1.2.2: F-002 is `GET /health`, F-003 `POST /users`, F-004 `POST /login`, F-005 `POST /products`, F-006 `GET /products`, F-007 `POST /orders`, F-008 `GET /orders/{order_id}`, and F-009 `GET /`. The catalog adds no capability that Section 1.3 does not already place in scope.

### 2.1.2 F-001 Persistent Store Bootstrap and Session Lifecycle

| Attribute | Value |
|---|---|
| Unique ID | F-001 |
| Feature Name | Persistent Store Bootstrap and Session Lifecycle |
| Feature Category | Platform and Persistence |
| Priority Level | Critical |
| Status | Completed |
| Primary implementation | `database.py:4-13`, `models.py:4-24`, `app.py:11` |

**Overview.** Importing the application module runs `Base.metadata.create_all(bind=engine)` (`app.py:11`) against the single engine built from the hardcoded URL `sqlite:///./shop.db` with `connect_args={"check_same_thread": False}` (`database.py:4`). Every data-bearing handler receives its session from the `get_db` generator, which yields `SessionLocal()` and closes it in `finally` (`database.py:8-13`).

**Business Value.** The fixture needs no provisioning step, no migration run and no configuration: a bare checkout serves a working schema on first import, and a repeated import against an existing file preserves its rows (verified — a second import reused the populated `shop.db`). That property is what keeps the demonstration and the automated suite reproducible wherever the image is placed.

**User Benefits.** Test suites and demo presenters can start from an empty directory; the schema, its unique email index and its three tables appear without operator action, and the in-process tests in `tests/` rely on exactly this side effect to have tables before the first request.

**Technical Context.** The DDL produced at first import, read back from `sqlite3`, is `users (id INTEGER PK, name VARCHAR(80) NOT NULL, email VARCHAR(160) NOT NULL, password_hash VARCHAR(256) NOT NULL)` with `CREATE UNIQUE INDEX ix_users_email`; `products (id, name VARCHAR(120) NOT NULL, price FLOAT NOT NULL, stock INTEGER NOT NULL)`; and `orders (id, user_id INTEGER NOT NULL, product_id INTEGER NOT NULL, quantity INTEGER NOT NULL, total FLOAT NOT NULL)` with two `FOREIGN KEY` clauses. Two runtime settings matter downstream: `PRAGMA foreign_keys` reports `0`, so the declared foreign keys are not enforced by SQLite, and `PRAGMA journal_mode` reports `delete`, so writes take a rollback journal rather than WAL. There is no Alembic directory, version table or seed script anywhere in the tree, so a model change requires discarding or hand-migrating the file.

**Dependencies**

| Dependency Type | Item | Evidence |
|---|---|---|
| Prerequisite Features | None; this is the foundation that F-003 through F-008 list as a prerequisite | `app.py:11` runs before any handler is reachable |
| System Dependencies | SQLAlchemy 2.0.38 declarative ORM over the standard-library `sqlite3` driver | `requirements.txt:3`, `models.py:1`, `database.py:1-6` |
| External Dependencies | One writable filesystem location for `shop.db`, resolved against the process working directory; no database server, account or credential | `database.py:4`; no environment variable is read anywhere in the tree |
| Integration Requirements | FastAPI dependency injection — each data handler declares `db: Session = Depends(get_db)` and uses it directly | `app.py:25`, `app.py:33`, `app.py:40`, `app.py:44`, `app.py:50`, `app.py:61` |

### 2.1.3 F-002 Liveness Health Probe

| Attribute | Value |
|---|---|
| Unique ID | F-002 |
| Feature Name | Liveness Health Probe |
| Feature Category | Operations |
| Priority Level | High |
| Status | Completed |
| Primary implementation | `app.py:20-22`; assertion at `tests/test_api.py:6-7` |

**Overview.** `GET /health` returns the constant object `{"status": "ok"}` with `200` and `content-type: application/json` (verified). The handler declares no `Depends(get_db)` and performs no query, so it exercises routing and response serialization only.

**Business Value.** It is the cheapest externally observable proof that the ASGI application is serving, and it is the only behavioural anchor the automated suite asserts independently of the purchase workflow.

**User Benefits.** Orchestrators, load balancers and CI pipelines get a single-value probe that neither reads nor locks the SQLite file; the assertion in `tests/test_api.py:6-7` compares the decoded body to the exact object, so any change to the payload breaks the build.

**Technical Context.** Response latency measured in-process against the pinned dependencies averages 0.854 ms over 200 sequential calls, since the handler builds a dict literal and the framework serializes it. Because schema creation happens at import (`app.py:11`), a successful `/health` response also implies that import-time bootstrap completed; it does not, however, prove the database file is writable. The `Dockerfile` declares no `HEALTHCHECK` instruction (`Dockerfile:1-7`), so the container runtime does not consume this route on its own.

**Dependencies**

| Dependency Type | Item | Evidence |
|---|---|---|
| Prerequisite Features | None — the route is independent of the database and of every other feature | `app.py:20-22` declares no `Depends` |
| System Dependencies | FastAPI routing and default JSON serialization | `app.py:1`, `app.py:20-22`; `fastapi==0.115.12` in `requirements.txt:1` |
| External Dependencies | None; no outbound call, no file access, no clock or randomness | Handler body is a single return statement |
| Integration Requirements | HTTP reachability on the container port `8000` | `Dockerfile:6-7` (`EXPOSE 8000`, exec-form `uvicorn app:app`) |

### 2.1.4 F-003 Account Registration

| Attribute | Value |
|---|---|
| Unique ID | F-003 |
| Feature Name | Account Registration |
| Feature Category | Identity |
| Priority Level | Critical |
| Status | Completed |
| Primary implementation | `app.py:24-30`, `schemas.py:3-6`, `security.py:3-6`, `models.py:4-9` |

**Overview.** `POST /users` accepts a JSON body carrying `name`, `email` and `password`, rejects an email already present in `users` with `409 "Email already registered"`, derives a salted PBKDF2 hash, persists the row and answers `201` with exactly `{id, name, email}`.

**Business Value.** It is the entry point of the documented buyer workflow (`tests/test_e2e.py:9-11`) and the only feature that creates the `users` rows every order depends on. It is also the fixture's demonstration of real credential handling: genuine hashing rather than stored plaintext.

**User Benefits.** A caller receives a durable identity and an identifier usable as `user_id` in `POST /orders`, without ever seeing or handling the stored secret; repeat registrations of the same address are refused with a distinguishable `409` instead of silently duplicating.

**Technical Context.** `UserCreate` enforces `name` 2–80 characters, an `EmailStr` address and `password` 8–128 characters (`schemas.py:3-6`); FastAPI turns a violation into `422` before the handler body runs. Storage is `salt.hex() + "$" + digest.hex()` from `hashlib.pbkdf2_hmac("sha256", …, 120_000)`, which yields a 97-character value — 32 hex salt characters, `$`, 64 hex digest characters — with a fresh 16-byte `os.urandom` salt per call, so two registrations of the same password produce different hashes (verified). Uniqueness is enforced twice: a read-then-write existence query in the handler (`app.py:26-27`) and a `UNIQUE` index on `users.email` (`ix_users_email`, confirmed in the DDL).

**Dependencies**

| Dependency Type | Item | Evidence |
|---|---|---|
| Prerequisite Features | F-001 — the `users` table and a request-scoped session | `app.py:11`, `app.py:25` |
| System Dependencies | `UserCreate` contract, `User` ORM model, `security.hash_password`, `pydantic[email]` 2.10.6 for `EmailStr` | `schemas.py:3-6`, `models.py:4-9`, `security.py:3-6`, `requirements.txt:4` |
| External Dependencies | None; hashing uses `hashlib`, `hmac` and `os` from the standard library | `security.py:1` |
| Integration Requirements | Consumed by F-004 (verifies the stored hash) and F-007 (`user_id` must name an existing row); exercised end to end by `tests/test_e2e.py:9-11` | `app.py:34`, `app.py:51-53` |

### 2.1.5 F-004 Credential Verification

| Attribute | Value |
|---|---|
| Unique ID | F-004 |
| Feature Name | Credential Verification |
| Feature Category | Identity |
| Priority Level | High |
| Status | Completed |
| Primary implementation | `app.py:32-37`, `security.py:8-14` |

**Overview.** `POST /login` looks up the user by email, verifies the supplied password against the stored hash and answers `200 {"message": "Login successful", "user_id": …}`. An unknown email and a wrong password both yield the same `401 "Invalid credentials"`.

**Business Value.** It proves that the hashed credential written by F-003 is usable and that sign-in produces a stable, non-enumerating answer: a caller cannot learn from the response whether an address is registered. It completes the second step of the documented buyer workflow (`tests/test_e2e.py:12-13`).

**User Benefits.** A registered user receives an explicit success signal and their own identifier; a failed attempt receives one uniform error, so probing the endpoint does not disclose which addresses exist.

**Technical Context.** The route deliberately reuses `UserCreate` as its body model (`app.py:33`), which has two observable consequences: `name` is mandatory at sign-in (omitting it returns `422`, verified) and a password shorter than 8 characters returns `422` rather than `401` (verified). Verification is constant-time via `hmac.compare_digest` and returns `False` for a malformed stored value instead of raising (`security.py:8-14`; `verify_password("x", "garbage")` returned `False`). Each verification costs a full 120 000-iteration PBKDF2 computation — 19.9 ms measured — whether the password matches or not. No token, cookie or server-side session is issued: the response sets no `Set-Cookie` header and the body carries only the two keys.

**Dependencies**

| Dependency Type | Item | Evidence |
|---|---|---|
| Prerequisite Features | F-003 — a stored `password_hash` to verify — and F-001 for the session | `app.py:34-35` |
| System Dependencies | `security.verify_password`, the `User` query by email, and the shared `UserCreate` body model | `security.py:8-14`, `app.py:33-35` |
| External Dependencies | None | `security.py:1` imports only standard-library modules |
| Integration Requirements | Provides the `user_id` that F-007 expects, although nothing carries it to a later request — there is no security dependency on any route | `app.py:37`; OpenAPI document declares no `securitySchemes` |

### 2.1.6 F-005 Product Publication

| Attribute | Value |
|---|---|
| Unique ID | F-005 |
| Feature Name | Product Publication |
| Feature Category | Catalogue |
| Priority Level | Critical |
| Status | Completed |
| Primary implementation | `app.py:43-47`, `schemas.py:8-11`, `models.py:11-16` |

**Overview.** `POST /products` validates a body of `name`, `price` and `stock`, constructs `Product(**payload.model_dump())`, commits, refreshes and answers `201` with the persisted product including its generated `id`.

**Business Value.** Every ordering and browsing capability needs catalogue content, and this is the only way to create it; it is also the feature that proves edge validation rejects economically impossible input before a row exists.

**User Benefits.** A publisher gets immediate confirmation with the assigned identifier and cannot accidentally persist a negative price or negative stock — the request is refused with a `422` that names the offending field.

**Technical Context.** `ProductCreate` requires all three fields and bounds them: `name` 2–120 characters, `price > 0` (`exclusiveMinimum` in the OpenAPI schema), `stock >= 0` (`minimum`) — `schemas.py:8-11`. `stock` is mandatory even though the column declares `default=0` (`models.py:16`), so that model default is unreachable through this route: omitting `stock` returns `422` (verified), and `stock: 0` is accepted (verified). Unknown payload fields are ignored rather than rejected — a body carrying `"hacked": true` still produced `201` (verified, Pydantic's default `extra` behaviour). No authentication, ownership or approval gate exists: any caller may publish.

**Dependencies**

| Dependency Type | Item | Evidence |
|---|---|---|
| Prerequisite Features | F-001 — the `products` table and a request-scoped session | `app.py:46`, `app.py:11` |
| System Dependencies | `ProductCreate` contract and `Product` ORM model | `schemas.py:8-11`, `models.py:11-16` |
| External Dependencies | None | Handler body only touches the injected session |
| Integration Requirements | Supplies the rows that F-006 lists and that F-007 resolves by `product_id`; exercised by `tests/test_e2e.py:14-15` and constrained by `tests/test_api.py:9-11` | `app.py:41`, `app.py:52` |

### 2.1.7 F-006 Product Catalogue Browsing

| Attribute | Value |
|---|---|
| Unique ID | F-006 |
| Feature Name | Product Catalogue Browsing |
| Feature Category | Catalogue |
| Priority Level | High |
| Status | Completed |
| Primary implementation | `app.py:39-41` |

**Overview.** `GET /products` returns `200` with a JSON array of every row in `products`, ordered by ascending `id`, each element carrying `id`, `name`, `price` and `stock`.

**Business Value.** It is the read half of the catalogue and the only endpoint the browser page consumes, which makes it the feature that visibly proves the API works from a browser.

**User Benefits.** A caller sees the catalogue in a stable order without supplying parameters or credentials, and an empty catalogue answers `200 []` rather than an error (verified), which keeps first-run clients simple.

**Technical Context.** The handler is a single `db.query(Product).order_by(Product.id).all()` (`app.py:41`) returning ORM instances that FastAPI serializes directly — there is no response model, so field order in the JSON follows the mapped object rather than a declared contract. No pagination, filtering, sorting or search parameter exists, and unknown query parameters are ignored: `GET /products?limit=1` returned the whole table (verified). Cost therefore grows with the table: with 5 001 rows the in-process response measured 76.1 ms and 247 835 bytes.

**Dependencies**

| Dependency Type | Item | Evidence |
|---|---|---|
| Prerequisite Features | F-001; meaningful output requires F-005, though an empty catalogue is a valid response | `app.py:41`, verified `[]` on a fresh file |
| System Dependencies | `Product` ORM model and FastAPI's ORM serialization | `models.py:11-16`, `app.py:1` |
| External Dependencies | None | `app.py:39-41` |
| Integration Requirements | Consumed by the browser client at `static/app.js:5` (F-010) and described in the generated contract as `GET /products` (F-011) | `static/app.js:5`; `/openapi.json` path `/products` |

### 2.1.8 F-007 Order Placement with Server-Authoritative Pricing

| Attribute | Value |
|---|---|
| Unique ID | F-007 |
| Feature Name | Order Placement with Server-Authoritative Pricing |
| Feature Category | Ordering |
| Priority Level | Critical |
| Status | Completed |
| Primary implementation | `app.py:49-58`, `schemas.py:13-16`, `models.py:18-24` |

**Overview.** `POST /orders` resolves the referenced user and product, refusing each missing side with a distinct `404`, then inserts an `Order` whose `total` is `round(product.price * payload.quantity, 2)` from the **stored** price and answers `201` with the order.

**Business Value.** This is the product's only computation with commercial meaning: the amount owed is derived from catalogue state rather than from client input, so a caller cannot choose its own price. It is also the step that ties the identity and catalogue features together into a purchase.

**User Benefits.** A buyer receives a priced order and an identifier that can be read back immediately; a client that references a nonexistent user or product learns which reference failed instead of receiving a generic error.

**Technical Context.** `OrderCreate` carries `user_id`, `product_id` and `quantity >= 1` (`schemas.py:13-16`); a client-supplied `total` is ignored — `{"quantity": 2, "total": 0.01}` produced `21.0` from a 10.5 price (verified). The user lookup precedes the product lookup (`app.py:51-54`), so a request naming both an unknown user and an unknown product returns `"User not found"`. `stock` is neither read nor decremented: a quantity of 99 against `stock: 1` returned `201` with `total` 1039.5 and left the product row untouched (verified). No stock reservation, idempotency key or ownership check exists, so two identical requests create two orders (`id` 1 and 2 in the probe). Order placement averages 6.36 ms in-process.

**Dependencies**

| Dependency Type | Item | Evidence |
|---|---|---|
| Prerequisite Features | F-003 (the `user_id` must exist), F-005 (the `product_id` and the price must exist), F-001 (session and tables) | `app.py:51-53` |
| System Dependencies | `OrderCreate` contract, `Order` ORM model with its two foreign keys, and Python's `round` for the two-decimal total | `schemas.py:13-16`, `models.py:18-24`, `app.py:56` |
| External Dependencies | None — no payment gateway, tax engine or currency service is called | No client-library import in any module |
| Integration Requirements | Writes the rows F-008 reads; asserted end to end by `tests/test_e2e.py:16-18`, including `total == 99.98` for 2 × 49.99 | `tests/test_e2e.py:14-18` |

### 2.1.9 F-008 Order Retrieval

| Attribute | Value |
|---|---|
| Unique ID | F-008 |
| Feature Name | Order Retrieval |
| Feature Category | Ordering |
| Priority Level | High |
| Status | Completed |
| Primary implementation | `app.py:60-64` |

**Overview.** `GET /orders/{order_id}` returns the order with that primary key, `404 "Order not found"` when none exists, and a framework `422` when the path segment is not an integer.

**Business Value.** It closes the purchase loop: the fixture can demonstrate that a committed order survives the request that created it, which is what makes it a stateful target rather than an echo service.

**User Benefits.** A caller holding an order identifier can confirm the persisted amount, quantity and references; a non-integer identifier is reported as a validation error rather than as a missing order, so the two failure modes stay distinguishable.

**Technical Context.** One `db.query(Order).filter(Order.id == order_id).first()` (`app.py:62`); the path parameter is typed `int`, which produced `422` with `type: int_parsing` for `/orders/abc` and `404` for `/orders/999` (both verified). The response is the ORM object, so it carries `id`, `user_id`, `product_id`, `quantity` and `total`, and exposes no user or product detail. No credential is required: the route declares no security dependency and returned `200` with no authorization header (verified), which Section 1.3.2 records as a deliberate exclusion.

**Dependencies**

| Dependency Type | Item | Evidence |
|---|---|---|
| Prerequisite Features | F-007 — there is no other way to create an order | No `POST`/`PUT`/`PATCH` alternative touches `orders` |
| System Dependencies | `Order` ORM model and FastAPI path-parameter conversion to `int` | `models.py:18-24`, `app.py:61-63` |
| External Dependencies | None | `app.py:60-64` |
| Integration Requirements | Final assertion of the end-to-end workflow at `tests/test_e2e.py:19` | `tests/test_e2e.py:19` |

### 2.1.10 F-009 Demo Landing Page Delivery

| Attribute | Value |
|---|---|
| Unique ID | F-009 |
| Feature Name | Demo Landing Page Delivery |
| Feature Category | Presentation |
| Priority Level | Medium |
| Status | Completed |
| Primary implementation | `app.py:13-18`, `templates/index.html` |

**Overview.** `GET /` renders `templates/index.html` through the shared `Jinja2Templates(directory="templates")` environment and returns it as `HTMLResponse`; the `/static` mount publishes the companion script at `/static/app.js`.

**Business Value.** The page is the repository's own statement of purpose — "Sample application for Proactive Insights Testing validation" (`templates/index.html:3`) — and the only human-facing surface, giving presenters a one-click demonstration that the API answers.

**User Benefits.** A visitor receives a valid HTML5 document with a single control ("Load products") and an instruction placeholder ("Click to load products."), needing no build step, framework or styling.

**Technical Context.** The template is four lines and fully static: it contains no Jinja2 expression, variable, loop, block or inheritance, and the `request` value passed in the render context is never referenced (`app.py:18`, `templates/index.html:1-4`). The response measured 390 bytes with `content-type: text/html; charset=utf-8` (verified), and `/static/app.js` answered `200` through the mount registered at `app.py:13`. The page loads no CSS framework, font or CDN asset, so it renders identically without outbound network access.

**Dependencies**

| Dependency Type | Item | Evidence |
|---|---|---|
| Prerequisite Features | None | `app.py:16-18` touches no database |
| System Dependencies | `Jinja2Templates` and `StaticFiles` from Starlette, `jinja2==3.1.5` | `app.py:3-4`, `app.py:13-14`, `requirements.txt:5` |
| External Dependencies | None; no third-party asset, font or stylesheet is referenced by the page | `templates/index.html:1-4` |
| Integration Requirements | Shares the DOM identifiers `load` and `output` with `static/app.js`, which is the page's only internal interface | `templates/index.html:4`, `static/app.js:1-2` |

### 2.1.11 F-010 Browser Catalogue Loader

| Attribute | Value |
|---|---|
| Unique ID | F-010 |
| Feature Name | Browser Catalogue Loader |
| Feature Category | Presentation |
| Priority Level | Medium |
| Status | Completed |
| Primary implementation | `static/app.js:1-9` |

**Overview.** A single click listener on `#load` writes `Loading...` into `#output`, awaits `fetch("/products")`, and replaces the output with the response JSON pretty-printed at two-space indentation; a non-2xx status or any thrown error is rendered as `Unable to load products: …`.

**Business Value.** It is the only client that exercises the API from a browser, and therefore the only place where the JSON contract of F-006 is consumed exactly as an external caller would consume it.

**User Benefits.** A visitor gets immediate feedback on click, sees the live catalogue as readable text, and receives a specific failure message — including the HTTP status — instead of a silent or blank panel.

**Technical Context.** Nine lines, no module system, no library and no build step; its only dependencies are the browser globals `document`, `fetch` and `JSON.stringify`. Every write goes through `textContent` (`static/app.js:3`, `static/app.js:7`, `static/app.js:8`), so response content is inert text and there is no HTML-injection sink. The status guard `if (!response.ok) throw new Error(\`HTTP ${response.status}\`)` routes non-2xx answers to the catch block rather than parsing them as JSON. The handler keeps no state and does not guard against overlapping clicks, so a second click during a slow request simply re-issues it. No automated test imports or asserts on this file — the two pytest modules reference only `app` — so its behaviour is established by reading the file and by the fact that `/static/app.js` is served with `200`.

**Dependencies**

| Dependency Type | Item | Evidence |
|---|---|---|
| Prerequisite Features | F-009 (the script tag and the `load`/`output` elements) and F-006 (the endpoint it calls) | `templates/index.html:4`, `static/app.js:5` |
| System Dependencies | Browser Fetch API, `JSON.stringify` and `textContent`; no framework or package manifest | `static/app.js` declares no imports |
| External Dependencies | None; the request is same-origin and the script loads no third-party code | `static/app.js:5`, `templates/index.html:4` |
| Integration Requirements | Consumes the unpaginated JSON array of `GET /products`; any change to that response shape surfaces only in the browser, because no test covers this client | `app.py:39-41`; `tests/` contains no reference to `app.js` |

### 2.1.12 F-011 API Contract and Interactive Documentation

| Attribute | Value |
|---|---|
| Unique ID | F-011 |
| Feature Name | API Contract and Interactive Documentation |
| Feature Category | Contract and Documentation |
| Priority Level | Medium |
| Status | Completed |
| Primary implementation | `app.py:12` plus FastAPI defaults; verified at `/openapi.json`, `/docs`, `/redoc` |

**Overview.** Because nothing disables the framework's documentation routes, the application publishes an OpenAPI 3.1.0 document at `/openapi.json` and interactive clients at `/docs` and `/redoc`. The document derives from the route decorators and the Pydantic models, with `title: "Shop Demo API"` and `version: "1.0.0"` supplied by the `FastAPI(...)` constructor.

**Business Value.** A machine-readable contract lets tooling generate clients and lets reviewers enumerate the entire surface without reading source. Section 1.3.1 lists contract publication as an in-scope integration, and the absence of `securitySchemes` is itself a truthful statement that no operation is protected.

**User Benefits.** A consumer can browse and try every operation from a browser page and can download a schema for code generation; the published bounds (`minLength`, `maxLength`, `exclusiveMinimum`, `minimum`) document validation up front instead of only on failure.

**Technical Context.** The document lists seven paths carrying eight operations — `/`, `/health`, `/login`, `/orders`, `/orders/{order_id}`, `/products` (GET and POST) and `/users` — with top-level keys `openapi`, `info`, `paths` and `components`, and a `components` object containing only `schemas` (verified; no `securitySchemes` key). All three routes answered `200`. Both interactive pages fetch assets from third-party origins: `/docs` loads `swagger-ui-dist@5` from `cdn.jsdelivr.net`, and `/redoc` loads `redoc@next` from `cdn.jsdelivr.net` plus Google Fonts, so a browser rendering them needs outbound access that the demo page itself does not.

**Dependencies**

| Dependency Type | Item | Evidence |
|---|---|---|
| Prerequisite Features | F-002 through F-008 — the routes and schemas it publishes | `/openapi.json` operations map one-to-one onto `app.py` decorators |
| System Dependencies | FastAPI 0.115.12 OpenAPI generation and the bundled Swagger UI and ReDoc HTML | `app.py:12`, `requirements.txt:1` |
| External Dependencies | `cdn.jsdelivr.net` and `fonts.googleapis.com` for rendering `/docs` and `/redoc` in a browser | Observed in the served HTML for both routes |
| Integration Requirements | Read by contract consumers and tooling; no runtime feature depends on it, and nothing validates that the document stays in step with the handlers | No test asserts the OpenAPI document |


## 2.2 Functional Requirements

### 2.2.1 Conventions and Verification Basis

Every requirement carries an identifier of the form `F-XXX-RQ-YYY`, where `XXX` is the feature from Section 2.1 and `YYY` is a sequence number within that feature. Identifiers are stable: they are cited by the traceability matrix in Section 2.3.5 and must not be renumbered when a requirement is edited — a change of intent adds a new identifier instead.

| Convention | Values and meaning |
|---|---|
| Requirement priority | `Must-Have` — the implemented contract breaks or a documented workflow stops without it; `Should-Have` — behaviour that is depended on by tooling or by the browser client; `Could-Have` — an observed convenience that no documented workflow relies on |
| Complexity | `Low` — a single handler or table with no computation beyond validation; `Medium` — hashing, arithmetic over stored state, or coordination between two tables; `High` — would require a schema or protocol change (no requirement in this repository is `High`) |
| `[V]` marker | The acceptance criterion was executed against the pinned dependency set (FastAPI 0.115.12, SQLAlchemy 2.0.38, Pydantic 2.10.6) and behaved as stated |
| `[C]` marker | The acceptance criterion is established by reading the source; no automated coverage exists for it |
| Money and precision | `price` and `total` are binary `Float` (`models.py:15`, `models.py:24`); rounding to two decimals happens once, at `app.py:56`, and no currency, tax or minor-unit field exists |

No requirement below describes behaviour the repository does not already perform. Capabilities that Section 1.3.2 records as excluded — authentication, authorization, inventory control, order lifecycle, listing ergonomics, observability, migration tooling — appear here only where an exclusion is itself an observable contract (for example F-007-RQ-006, which asserts that stock is *not* consumed).

### 2.2.2 F-001 — Persistent Store Bootstrap and Session Lifecycle

| Requirement ID | Requirement | Acceptance Criteria | Priority · Complexity |
|---|---|---|---|
| F-001-RQ-001 | On import, the application shall create `users`, `products` and `orders` with their indexes if they are absent (`app.py:11`). | Importing `app.py` against an empty working directory produces `shop.db` with the three tables plus `ix_users_email` and one `ix_<table>_id` per table; a second import against a populated file completes and leaves every row intact. `[V]` | Must-Have · Low |
| F-001-RQ-002 | Each request that touches data shall receive one session from `get_db`, closed when the request ends (`database.py:8-13`). | Every stateful handler declares `db: Session = Depends(get_db)`; `get_db` closes the session in `finally`; no handler constructs `SessionLocal()` or calls `close()` itself. `[C]` | Must-Have · Low |
| F-001-RQ-003 | The three models shall map to the declared column types, lengths and constraints (`models.py:4-24`). | DDL reads `VARCHAR(80)`, `VARCHAR(160)`, `VARCHAR(256)`, `VARCHAR(120)`, `FLOAT` for `price` and `total`, `INTEGER` elsewhere, `NOT NULL` on every column, and `FOREIGN KEY` clauses on `orders.user_id` and `orders.product_id`. `[V]` | Must-Have · Medium |
| F-001-RQ-004 | The engine shall be constructed so that sessions created in different worker threads can share the single SQLite file (`database.py:4`). | The engine is built with `connect_args={"check_same_thread": False}`; no handler or helper opens a raw connection or sets a thread-local engine. `[C]` | Must-Have · Low |
| F-001-RQ-005 | The store shall be reachable through one hardcoded URL resolved against the process working directory. | `create_engine("sqlite:///./shop.db", …)` is the only engine definition; no environment variable, settings module or `.env` file is read anywhere in the tree. `[C]` | Must-Have · Low |

| Aspect | Specification | Evidence |
|---|---|---|
| Input Parameters | None at runtime. The only input is the process working directory, against which the relative database path resolves. | `database.py:4` |
| Output / Response | Side effects rather than an HTTP response: DDL at import and a `Session` instance injected per request. | `app.py:11`, `database.py:8-13` |
| Performance Criteria | Table creation is paid once per process (SQLAlchemy `create_all` checks first). Observed engine connection reports `journal_mode = delete` (rollback journal, no WAL) and `foreign_keys = 0`; no pool size, timeout or pragma is configured in code. | Runtime pragma query and DDL dump against the pinned stack `[V]` |
| Data Requirements | Three tables of 4, 4 and 5 columns; one UNIQUE index (`ix_users_email`); no seed data, no version table, no migration history. | DDL read back from `shop.db` `[V]` |

| Rule Type | Rule | Evidence |
|---|---|---|
| Business Rules | The schema must exist before the first request, and it is created by import rather than by a deployment step; a model change therefore requires discarding or hand-migrating the file. | `app.py:11`; no Alembic directory or migrations folder in the tree |
| Data Validation | `NOT NULL` on every column is enforced by SQLite; email uniqueness is enforced by the `ix_users_email` unique index; the two foreign keys are declared but not enforced at runtime because the connection reports `foreign_keys = 0`, so referential integrity depends on the handler checks in F-007. | DDL and pragma output `[V]`; `app.py:51-54` |
| Security Requirements | There is no database account, password or network listener — filesystem permission is the whole access control — and no encryption at rest. The image declares no `USER`, so the process and the database file belong to root. | `database.py:4`; `Dockerfile:1-7` |
| Compliance Requirements | None implemented: no audit trail, retention policy, erasure path or backup procedure exists, consistent with the exclusions in Section 1.3.2. | No such code in any module |

### 2.2.3 F-002 — Liveness Health Probe

| Requirement ID | Requirement | Acceptance Criteria | Priority · Complexity |
|---|---|---|---|
| F-002-RQ-001 | `GET /health` shall answer `200` with the exact body `{"status": "ok"}` (`app.py:20-22`). | The response has status `200`, `content-type: application/json`, and a decoded body equal to `{"status": "ok"}`; the assertion at `tests/test_api.py:6-7` passes. `[V]` | Must-Have · Low |
| F-002-RQ-002 | The probe shall perform no database access. | The handler declares no `Depends(get_db)` and executes no query; its body is a single `return` of a dict literal. `[C]` | Must-Have · Low |
| F-002-RQ-003 | The probe shall require no credentials. | A request with no authorization header or cookie returns `200`, not `401`. `[V]` | Should-Have · Low |

| Aspect | Specification | Evidence |
|---|---|---|
| Input Parameters | None: no path parameter, query parameter, body or header is read. | `app.py:21` |
| Output / Response | `200 application/json`, body `{"status": "ok"}` — a constant, independent of database state. | `[V]` |
| Performance Criteria | 0.854 ms mean over 200 sequential in-process calls against the pinned stack; work is one dict construction plus framework serialization, with no I/O. | Measured with `TestClient` `[V]` |
| Data Requirements | None read, none written. | `app.py:20-22` |

| Rule Type | Rule | Evidence |
|---|---|---|
| Business Rules | It answers for process liveness only; it does not report readiness, database writability or dependency health. A `200` here proves the module imported, and therefore that import-time schema bootstrap completed. | `app.py:11`, `app.py:20-22` |
| Data Validation | Not applicable — the route accepts no input. | — |
| Security Requirements | Only a fixed constant is disclosed; no version, dependency or environment detail appears in the body (the version string is published separately in `/openapi.json`). The route is unauthenticated. | `[V]`; `app.py:12` |
| Compliance Requirements | None applicable. | — |

### 2.2.4 F-003 — Account Registration

| Requirement ID | Requirement | Acceptance Criteria | Priority · Complexity |
|---|---|---|---|
| F-003-RQ-001 | `POST /users` shall create a user and answer `201` with exactly the keys `id`, `name` and `email` (`app.py:24-30`). | A valid payload returns `201`; the body parses to exactly three keys; the `users` table gains one row whose `id` equals the returned value. `[V]` | Must-Have · Medium |
| F-003-RQ-002 | A registration naming an email that already exists shall be refused with `409` and detail `"Email already registered"`. | A second identical `POST /users` returns `409` with that exact detail string, and the row count is unchanged. `[V]` | Must-Have · Low |
| F-003-RQ-003 | Invalid payloads shall be refused with `422` before any row is written: `name` shorter than 2 or longer than 80, an address rejected by `EmailStr`, a password shorter than 8 or longer than 128. | A 1-character name, `"nope"` as an email and a 5-character password each return `422` with a Pydantic `detail` array naming the offending field; no row is inserted. `[V]` (3 cases) | Must-Have · Low |
| F-003-RQ-004 | The password shall be stored only as a salted PBKDF2-HMAC-SHA256 hash: 16-byte random salt, 120 000 iterations, encoded as 32 hex salt characters, `$`, 64 hex digest characters. | Stored values match `^[0-9a-f]{32}\$[0-9a-f]{64}$` and are 97 characters long; two registrations of the same password yield different stored values; the plaintext appears in no column. `[V]` | Must-Have · Medium |
| F-003-RQ-005 | No response shall expose the stored hash. | The `201` body contains no `password_hash` key and no 97-character hex value; the handler's return dict names three fields. `[V]` | Must-Have · Low |
| F-003-RQ-006 | Email uniqueness shall also be enforced by the storage layer. | `users.email` carries the unique index `ix_users_email` in the created schema. `[V]` | Should-Have · Low |

| Aspect | Specification | Evidence |
|---|---|---|
| Input Parameters | JSON body `{name: string 2–80, email: EmailStr, password: string 8–128}`; all three required; unknown fields are ignored, not rejected. | `schemas.py:3-6`; `[V]` for a 1-character name, a malformed address, a short password and an unknown field |
| Output / Response | `201` `{id, name, email}` on success; `409 {"detail": "Email already registered"}`; `422` with the FastAPI validation envelope. | `app.py:27-30`; `[V]` |
| Performance Criteria | 26.2 ms mean per successful registration in-process, dominated by the 120 000-iteration PBKDF2 computation measured at 19.9 ms; the remainder is one existence query, one insert and one refresh. | Measured `[V]` |
| Data Requirements | One `users` row: `name` (≤80), `email` (≤160), `password_hash` (97 characters). No profile, role, status or timestamp column exists. | `models.py:4-9` |

| Rule Type | Rule | Evidence |
|---|---|---|
| Business Rules | One account per email address; registration is open to any caller with no approval, invitation or email-verification step; there is no role, owner or tenant attribute, so every account is equal. | `app.py:26-27`; `models.py:4-9` |
| Data Validation | Length and format bounds come from `UserCreate`; `EmailStr` requires a parseable address (verified message: "An email address must have an @-sign"); the column lengths `VARCHAR(80)`/`VARCHAR(160)` match the schema maxima; `NOT NULL` prevents empty rows. | `schemas.py:3-6`, `models.py:7-9`; `[V]` |
| Security Requirements | Plaintext never reaches storage or a response; the per-password salt defeats precomputed tables; length bounds also cap the hashing cost. Absent: password-strength policy beyond length, rate limiting, breach checks, and any authenticated update path. Because uniqueness is a read-then-write check, two concurrent requests for the same address can both pass the query, and the second `commit()` surfaces the unique-index violation as an unhandled error — no handler in the tree catches `IntegrityError`. | `security.py:3-6`, `app.py:26-29`; verified absence of exception handling in `app.py` |
| Compliance Requirements | None implemented: no consent record, terms acceptance, data-retention rule or erasure path, and no delete route exists for a user (Section 1.3.2). | No such code in any module |

### 2.2.5 F-004 — Credential Verification

| Requirement ID | Requirement | Acceptance Criteria | Priority · Complexity |
|---|---|---|---|
| F-004-RQ-001 | `POST /login` shall answer `200` with `{"message": "Login successful", "user_id": <id>}` when the password matches the stored hash (`app.py:32-37`). | A correct email/password pair returns `200`; the body has exactly those two keys; `user_id` equals the `users.id` for that address. `[V]` | Must-Have · Medium |
| F-004-RQ-002 | An unknown email and a wrong password shall both produce `401` with detail `"Invalid credentials"`. | Both cases return `401` with that identical detail string and no distinguishing field. `[V]` | Must-Have · Low |
| F-004-RQ-003 | Sign-in shall issue no credential artifact. | The response sets no `Set-Cookie` header, carries no token field, and creates no session row; the body has exactly two keys. `[V]` | Must-Have · Low |
| F-004-RQ-004 | The request body shall be validated as `UserCreate` before the credential comparison. | Omitting `name` returns `422`; a password shorter than 8 characters returns `422` rather than `401`; neither request reaches the hash comparison. `[V]` | Should-Have · Low |
| F-004-RQ-005 | The comparison shall be constant-time, and a malformed stored value shall be treated as a failed verification rather than an error. | Verification uses `hmac.compare_digest`; `verify_password("x", "garbage")` returns `False` without raising. `[V]` | Must-Have · Low |

| Aspect | Specification | Evidence |
|---|---|---|
| Input Parameters | JSON body reusing `UserCreate`: `{name, email, password}` — `name` is mandatory although the handler never reads it. | `app.py:33`, `schemas.py:3-6`; `[V]` |
| Output / Response | `200` `{message, user_id}` on success; `401 {"detail": "Invalid credentials"}` on either failure; `422` for an invalid body. No cookie, header or token is returned. | `[V]` |
| Performance Criteria | 19.9 ms measured per verification, and the full PBKDF2 computation runs on the failure path too, so the two branches cost the same and no timing signal distinguishes "unknown email" from "wrong password" by iteration count. | Measured `[V]` |
| Data Requirements | Reads one `users` row by email (`User.email`); writes nothing; no session, token or last-login field exists to update. | `app.py:34-37` |

| Rule Type | Rule | Evidence |
|---|---|---|
| Business Rules | Identity is proven once per request and is not retained; the returned `user_id` is not bound to any later call, because no route declares a security dependency. | `app.py:37`; OpenAPI document has no `securitySchemes` `[V]` |
| Data Validation | The same bounds as registration apply (`name` 2–80, valid email, password 8–128), inherited from the shared `UserCreate` model; a password outside those bounds is a `422`, never a `401`. | `[V]` |
| Security Requirements | Constant-time comparison, uniform error text and uniform cost prevent trivial account enumeration; the malformed-hash guard converts a corrupt row into an ordinary failure. Absent: lockout, rate limiting, MFA, password reset, and any audit of failed attempts. | `security.py:8-14`; `[V]` |
| Compliance Requirements | None implemented: no authentication log, no retention of sign-in events, no password-rotation policy. | No such code in any module |

### 2.2.6 F-005 — Product Publication

| Requirement ID | Requirement | Acceptance Criteria | Priority · Complexity |
|---|---|---|---|
| F-005-RQ-001 | `POST /products` shall persist a product and answer `201` with the stored values including the generated `id` (`app.py:43-47`). | A valid payload returns `201`; the body carries `id`, `name`, `price` and `stock`; a subsequent `GET /products` lists it. `[V]` | Must-Have · Low |
| F-005-RQ-002 | A price of zero or below shall be refused with `422`. | `price: -1` returns `422` with `type: greater_than`, `ctx: {gt: 0}`; `price: 0` is likewise refused; no row is inserted. `[V]` (`-1`); `[C]` (`0`) | Must-Have · Low |
| F-005-RQ-003 | Negative stock shall be refused with `422`. | `stock: -2` returns `422` with `type: greater_than_equal`, `ctx: {ge: 0}`; `stock: 0` is accepted. `[V]` | Must-Have · Low |
| F-005-RQ-004 | The name shall be between 2 and 120 characters. | A 1-character or 121-character name returns `422`; the published OpenAPI schema carries `minLength: 2`, `maxLength: 120`. `[C]` | Must-Have · Low |
| F-005-RQ-005 | All three fields shall be required, and unknown fields shall be ignored rather than persisted or rejected. | Omitting `stock` returns `422` ("Field required"); a body carrying an extra `"hacked": true` returns `201` with that field absent from the row. `[V]` | Should-Have · Low |

| Aspect | Specification | Evidence |
|---|---|---|
| Input Parameters | JSON body `{name: string 2–120, price: number > 0, stock: integer >= 0}`; all required; extra keys dropped. | `schemas.py:8-11`; `[V]` |
| Output / Response | `201` with `id`, `name`, `price`, `stock`; `422` with the validation envelope on failure. | `[V]` |
| Performance Criteria | One insert plus one refresh, with only the primary-key index to maintain; no external call and no hashing, so cost is bounded well below the ordering and registration paths (6.36 ms and 26.2 ms measured respectively). | Comparison from the same in-process measurement run `[V]` |
| Data Requirements | One `products` row: `name` (≤120), `price` (`FLOAT`), `stock` (`INTEGER`, `default=0`). That column default is unreachable through this route because `stock` is mandatory in `ProductCreate`. | `models.py:11-16`, `schemas.py:8-11`; `[V]` |

| Rule Type | Rule | Evidence |
|---|---|---|
| Business Rules | The catalogue is openly writable: no authentication, ownership, approval or moderation step exists, and there is no update or delete route (`PUT` and `DELETE` on `/products/1` both answer `404`). | `app.py:43-47`; `[V]` |
| Data Validation | Range and length bounds come from `ProductCreate`, and the published contract states them as `exclusiveMinimum: 0` and `minimum: 0`; `NOT NULL` protects the columns if a row is written outside the API. | `schemas.py:8-11`; OpenAPI components `[V]` |
| Security Requirements | None beyond validation: the write path is anonymous, so any caller can inflate or distort the catalogue, and a published price immediately becomes the price used by F-007. | `app.py:43-47`, `app.py:56` |
| Compliance Requirements | None implemented: no currency field, no tax category, no product provenance or audit record. | `models.py:11-16` |

### 2.2.7 F-006 — Product Catalogue Browsing

| Requirement ID | Requirement | Acceptance Criteria | Priority · Complexity |
|---|---|---|---|
| F-006-RQ-001 | `GET /products` shall return `200` with a JSON array of every product ordered by ascending `id` (`app.py:39-41`). | With products 1, 2 and 3 present the array is returned in that order regardless of insertion order of attributes; the response is a JSON array, never an object. `[V]` | Must-Have · Low |
| F-006-RQ-002 | Each element shall carry `id`, `name`, `price` and `stock`. | Every element parses to exactly those four keys, with `price` numeric and `stock` integer. | `[V]` |
| F-006-RQ-003 | An empty catalogue shall return `200` with `[]`. | On a freshly created database the request returns `200` and a body of `[]`, not `404`. | `[V]` |
| F-006-RQ-004 | Undeclared query parameters shall be ignored, leaving the result set unchanged. | `GET /products?limit=1` returns every row, identical to `GET /products`. | `[V]` |

| Aspect | Specification | Evidence |
|---|---|---|
| Input Parameters | None declared — no pagination, filter, sort or search parameter exists on the route signature. | `app.py:40` |
| Output / Response | `200 application/json` array of ORM-serialized products. There is no response model, so the field set follows the mapped object rather than a declared contract. | `app.py:39-41`; `[V]` |
| Performance Criteria | Unbounded by design: with 5 001 products the in-process response was 76.1 ms and 247 835 bytes, i.e. cost and payload grow linearly with table size because the query carries no `LIMIT`. | Measured with 5 001 rows `[V]` |
| Data Requirements | Reads the whole `products` table; no write, no join, no aggregation. | `app.py:41` |

| Rule Type | Rule | Evidence |
|---|---|---|
| Business Rules | Ordering is by primary key only; there is no relevance, price or name ordering, and no client-shaping of the result. | `app.py:41` |
| Data Validation | Not applicable — the route accepts no input that could be validated. | — |
| Security Requirements | Anonymous read of the full catalogue, including `stock` levels, which are commercially informative in a real store. | `[V]` |
| Compliance Requirements | None applicable. | — |

### 2.2.8 F-007 — Order Placement with Server-Authoritative Pricing

| Requirement ID | Requirement | Acceptance Criteria | Priority · Complexity |
|---|---|---|---|
| F-007-RQ-001 | `POST /orders` shall persist an order and answer `201` with `id`, `user_id`, `product_id`, `quantity` and `total` (`app.py:49-58`). | A valid payload returns `201`; the body carries those five keys; the `orders` table gains one row with the returned `id`. `[V]` | Must-Have · Medium |
| F-007-RQ-002 | `total` shall equal `round(stored_price × quantity, 2)`, computed from catalogue state and never from client input. | For a 10.5 product and quantity 2 the response is `21.0` even when the payload supplies `"total": 0.01`; for a 49.99 product and quantity 2 it is `99.98`. `[V]`, and asserted at `tests/test_e2e.py:18` | Must-Have · Medium |
| F-007-RQ-003 | A `user_id` that does not exist shall return `404` with detail `"User not found"`, evaluated before the product lookup. | `user_id: 999` returns `404` with that detail; a payload naming both an unknown user and an unknown product returns `"User not found"`. `[V]` | Must-Have · Low |
| F-007-RQ-004 | A `product_id` that does not exist shall return `404` with detail `"Product not found"`. | `product_id: 999` with a valid user returns `404` with that detail. `[V]` | Must-Have · Low |
| F-007-RQ-005 | A quantity below 1 shall be refused with `422`. | `quantity: 0` returns `422` with `type: greater_than_equal`, `ctx: {ge: 1}`; no row is inserted. `[V]` | Must-Have · Low |
| F-007-RQ-006 | Order placement shall not read, validate or decrement `stock`. | A quantity of 99 against `stock: 1` returns `201` with `total` 1039.5, and the product row's `stock` is unchanged afterwards. `[V]` | Must-Have · Low |
| F-007-RQ-007 | The created order shall be committed and refreshed so it is immediately retrievable. | The `id` returned by `201` is readable by `GET /orders/{id}` in the same session; the row exists in the file. `[V]`, asserted at `tests/test_e2e.py:19` | Must-Have · Low |

| Aspect | Specification | Evidence |
|---|---|---|
| Input Parameters | JSON body `{user_id: integer, product_id: integer, quantity: integer >= 1}`; numeric strings are coerced (`"1"` accepted, verified); there is no price, total, currency or idempotency field. | `schemas.py:13-16`; `[V]` |
| Output / Response | `201` order object; `404 {"detail": "User not found"}`; `404 {"detail": "Product not found"}`; `422` for a quantity below 1 or a non-integer reference. | `app.py:49-58`; `[V]` |
| Performance Criteria | 6.36 ms mean per order in-process: two primary-key lookups, one insert and one refresh; no hashing and no external call. Cost grows with the `orders` table only through index maintenance. | Measured over 50 sequential calls `[V]` |
| Data Requirements | One `orders` row: `user_id` and `product_id` (declared foreign keys), `quantity`, `total` (`FLOAT`, two decimals after rounding). The referenced `products` row supplies the price and is not modified. | `models.py:18-24`, `app.py:55-56`; `[V]` |

| Rule Type | Rule | Evidence |
|---|---|---|
| Business Rules | Exactly one product and one quantity per order — no cart, no line items. References must exist. Repeating a request creates a second order, because no idempotency key or uniqueness rule exists. The caller's identity is never compared with `user_id`. | `schemas.py:13-16`; two identical requests produced orders `id` 1 and 2 `[V]` |
| Data Validation | `quantity >= 1` from the schema with no upper bound; `user_id` and `product_id` are typed integers, so a non-numeric value is a `422`. The declared foreign keys are not enforced by SQLite (`foreign_keys = 0`), so referential integrity rests entirely on the two handler lookups. | `schemas.py:16`; pragma output `[V]` |
| Security Requirements | The total cannot be tampered with, because no price field is accepted. Absent: authentication, ownership enforcement (any caller may order for any `user_id`), stock reservation, replay protection and rate limiting. | `app.py:49-58`; `[V]` |
| Compliance Requirements | None implemented: `Float` storage cannot serve as an authoritative ledger, and no currency, tax, invoice or receipt field exists. | `models.py:15,24`; Section 1.3.2 |

### 2.2.9 F-008 — Order Retrieval

| Requirement ID | Requirement | Acceptance Criteria | Priority · Complexity |
|---|---|---|---|
| F-008-RQ-001 | `GET /orders/{order_id}` shall return `200` with the order identified by that primary key (`app.py:60-64`). | For an existing order the body carries `id`, `user_id`, `product_id`, `quantity` and `total`, all equal to the stored row. `[V]` | Must-Have · Low |
| F-008-RQ-002 | An unknown identifier shall return `404` with detail `"Order not found"`. | `/orders/999` returns `404` with that exact detail, not an empty body and not `200`. `[V]` | Must-Have · Low |
| F-008-RQ-003 | A non-integer path segment shall return a validation error rather than a missing-order error. | `/orders/abc` returns `422` with `type: int_parsing`; `/orders/999` returns `404`. `[V]` | Should-Have · Low |
| F-008-RQ-004 | The route shall return the order regardless of caller identity, as documented in Section 1.3.2. | The request returns `200` with no authorization header, cookie or query credential; no route-level security dependency exists. `[V]` | Must-Have · Low |

| Aspect | Specification | Evidence |
|---|---|---|
| Input Parameters | Path parameter `order_id`, typed `int`. No query parameter, body or header is read. | `app.py:61` |
| Output / Response | `200` with the order object; `404 {"detail": "Order not found"}`; `422` for a non-integer value. The payload exposes no user or product detail, only their identifiers. | `app.py:60-64`; `[V]` |
| Performance Criteria | One primary-key lookup on `ix_orders_id`; no join, aggregation or serialization of related rows. Single-row cost is on the order of the health probe plus one indexed read. | `models.py:20`, `app.py:62` `[C]` |
| Data Requirements | Reads one `orders` row; writes nothing. | `app.py:60-64` |

| Rule Type | Rule | Evidence |
|---|---|---|
| Business Rules | Retrieval is by identifier only; there is no collection route (`GET /orders` returns `405 Method Not Allowed`, verified) and therefore no way to list or filter orders. | `[V]` |
| Data Validation | The identifier must be an integer; a well-formed but unknown integer is distinguished from a malformed one by status (`404` versus `422`). | `[V]` |
| Security Requirements | Any caller may read any order by identifier; identifiers are sequential integers, so enumeration is trivial. This is an observed exposure recorded as an exclusion in Section 1.3.2, not a protected capability. | `[V]`; `models.py:20` |
| Compliance Requirements | None implemented: no access log, no field masking and no per-subject access restriction. | No such code in any module |

### 2.2.10 F-009 — Demo Landing Page Delivery

| Requirement ID | Requirement | Acceptance Criteria | Priority · Complexity |
|---|---|---|---|
| F-009-RQ-001 | `GET /` shall answer `200` with the HTML rendered from `templates/index.html` (`app.py:16-20`). | The response has `content-type: text/html; charset=utf-8`, a `<!doctype html>` document, and the title `Shop Demo`; the measured body is 390 bytes. `[V]` | Must-Have · Low |
| F-009-RQ-002 | The page shall expose a `load` button and an `output` element whose initial text is `Click to load products.` | The served markup contains `<button id="load">Load products</button>` and `<pre id="output">Click to load products.</pre>`. `[V]` | Must-Have · Low |
| F-009-RQ-003 | The client script shall be reachable at `/static/app.js`. | `GET /static/app.js` returns `200` and the nine-line script body. `[V]` | Must-Have · Low |
| F-009-RQ-004 | The page shall be rendered without server-side data interpolation. | The template contains no Jinja2 expression, loop or block, and the `request` object passed at `app.py:18` is never referenced. `[C]` | Should-Have · Low |

| Aspect | Specification | Evidence |
|---|---|---|
| Input Parameters | None; the handler reads no query, body or header and passes only `{"request": request}` to the template. | `app.py:17-18` |
| Output / Response | `200 text/html; charset=utf-8` with a four-line static document that loads `/static/app.js`. | `[V]` |
| Performance Criteria | One template render with no database access, no template inheritance and no external asset fetch, so response cost is effectively a file read plus serialization. | `app.py:16-20`, `templates/index.html:1-4` |
| Data Requirements | Reads `templates/index.html` and, at startup, mounts the `static/` directory; persists nothing. | `app.py:13-14` |

| Rule Type | Rule | Evidence |
|---|---|---|
| Business Rules | The page is a demonstration surface, not an application shell: one heading, one paragraph of purpose, one button, one output panel, and no navigation, form or styling. | `templates/index.html:1-4` |
| Data Validation | Not applicable — the page accepts no input. | — |
| Security Requirements | No untrusted value is interpolated, so the template has no cross-site-scripting sink; no Content-Security-Policy or other security header is set anywhere in the application, and the page itself loads no third-party resource. | `templates/index.html`; no middleware in `app.py` |
| Compliance Requirements | None applicable. | — |

### 2.2.11 F-010 — Browser Catalogue Loader

No automated test imports or exercises `static/app.js`; the repository's two pytest modules reference only the `app` object. Every requirement below is therefore marked `[C]`, and each acceptance criterion is written so that a browser-automation test could assert it directly.

| Requirement ID | Requirement | Acceptance Criteria | Priority · Complexity |
|---|---|---|---|
| F-010-RQ-001 | A click on the `load` button shall issue a same-origin `GET /products`. | One click produces exactly one request to `/products` in the network log, with no query string and no custom headers. `[C]` | Must-Have · Low |
| F-010-RQ-002 | The output element shall read `Loading...` immediately after the click, before the response arrives. | Observing the element synchronously after dispatch shows `Loading...`. `[C]` | Should-Have · Low |
| F-010-RQ-003 | A successful response shall be rendered as JSON indented by two spaces. | The output text equals `JSON.stringify(payload, null, 2)` for the response array, with line breaks preserved by the `<pre>` element. `[C]` | Must-Have · Low |
| F-010-RQ-004 | A non-2xx response shall be rendered as `Unable to load products: HTTP <status>`. | With the endpoint answering `500`, the output reads `Unable to load products: HTTP 500`. `[C]` | Must-Have · Low |
| F-010-RQ-005 | Any thrown error — network failure or JSON parse failure — shall be rendered as `Unable to load products: <message>`. | With `fetch` rejecting, the output begins `Unable to load products: ` and appends the error message. `[C]` | Must-Have · Low |
| F-010-RQ-006 | Response content shall be written as inert text, never parsed as markup. | Every write targets `textContent`; the script contains no `innerHTML`, `insertAdjacentHTML`, `document.write` or element-construction call. `[C]` | Must-Have · Low |

| Aspect | Specification | Evidence |
|---|---|---|
| Input Parameters | One click event on `#load`; no form field, parameter or configuration value is read. | `static/app.js:1` |
| Output / Response | Text written into `#output`: `Loading...`, then the indented JSON, or one of the two failure strings. The script sends nothing and stores nothing. | `static/app.js:3,7,8` |
| Performance Criteria | One `fetch` per click with no debounce, retry, timeout or cancellation; a second click during an in-flight request simply issues another request, and the last response to arrive wins the `textContent` write. | `static/app.js:1-9` `[C]` |
| Data Requirements | Consumes the unpaginated array from `GET /products` and relies on `response.ok` rather than on inspecting the body's shape. | `static/app.js:5-7` |

| Rule Type | Rule | Evidence |
|---|---|---|
| Business Rules | Loading is user-triggered only: nothing is fetched on page load, so the initial panel keeps its instructional placeholder until the first click. There is no state, caching or persistence on the client. | `static/app.js:1-9`, `templates/index.html:4` |
| Data Validation | The only check is `if (!response.ok) throw …`; the script does not validate the payload's structure, so a `200` body of an unexpected shape is rendered verbatim. | `static/app.js:6` |
| Security Requirements | Response content is inert because every write goes through `textContent`; there is no cross-site-scripting sink even if product names contain markup. Absent: no integrity attribute, no CSP, no CSRF concern (the call is a read with no credentials). | `static/app.js:3,7,8` |
| Compliance Requirements | None applicable. | — |

### 2.2.12 F-011 — API Contract and Interactive Documentation

| Requirement ID | Requirement | Acceptance Criteria | Priority · Complexity |
|---|---|---|---|
| F-011-RQ-001 | The application shall publish an OpenAPI document at `/openapi.json` describing every operation. | The route returns `200` with `openapi: 3.1.0`, seven paths carrying eight operations (`/`, `/health`, `/login`, `/orders`, `/orders/{order_id}`, `/products` with GET and POST, `/users`), and `info` showing `Shop Demo API` version `1.0.0`. `[V]` | Must-Have · Low |
| F-011-RQ-002 | Interactive documentation shall be served at `/docs` and `/redoc`. | Both routes return `200` with an HTML document. `[V]` | Should-Have · Low |
| F-011-RQ-003 | The document shall declare no security scheme, matching the absence of any protected operation. | The `components` object contains `schemas` only; no `securitySchemes` key and no per-operation `security` array appears. `[V]` | Must-Have · Low |
| F-011-RQ-004 | The document shall state the validation bounds the handlers enforce. | `ProductCreate` publishes `price` with `exclusiveMinimum: 0` and `stock` with `minimum: 0`; `UserCreate` publishes `minLength`/`maxLength` 2/80 and 8/128; `OrderCreate` publishes `quantity` with `minimum: 1`. `[V]` | Should-Have · Low |

| Aspect | Specification | Evidence |
|---|---|---|
| Input Parameters | None; the routes take no parameters and are generated from the router and the Pydantic models. | `app.py:12` supplies only `title` and `version` |
| Output / Response | `/openapi.json` returns the JSON document (`openapi`, `info`, `paths`, `components`); `/docs` and `/redoc` return HTML wrappers that load their scripts from a CDN. | `[V]` |
| Performance Criteria | No application data is read to produce the document; it derives from route decorators and schema classes, so its cost is independent of table size. | `app.py:12`; no database dependency on any of the three routes |
| Data Requirements | None persisted or read. | `[V]` |

| Rule Type | Rule | Evidence |
|---|---|---|
| Business Rules | The contract tracks the code automatically — there is no hand-maintained specification file — and nothing verifies that the published document still matches the handlers, because no test reads `/openapi.json`. | `tests/` contains no reference to `openapi` |
| Data Validation | Bounds published in `components.schemas` are the same objects the handlers validate with, so documentation and enforcement cannot drift by construction. | `[V]` |
| Security Requirements | Publishing the full surface and the absence of `securitySchemes` accurately advertises that every operation is anonymous. Rendering `/docs` or `/redoc` in a browser requires outbound access to `cdn.jsdelivr.net` (and `fonts.googleapis.com` for ReDoc), which narrows the claim that the service needs no network egress. | `[V]` from the served HTML |
| Compliance Requirements | None implemented: the document carries no licence, contact, terms-of-service or server URL metadata beyond `info.title` and `info.version`. | `[V]` |


## 2.3 Feature Relationships

Only relationships that the source states explicitly are recorded here: an edge exists where one feature's handler or module reads a table, a model, a helper or a contract that another feature writes or defines.

### 2.3.1 Feature Dependency Map

Solid edges are runtime prerequisites — the target feature cannot complete its work without the source. Dotted edges are publication relationships: the contract feature derives its content from the route features but nothing at runtime depends on it.

```mermaid
flowchart TD
  F001["F-001 Persistent Store Bootstrap<br/>and Session Lifecycle"]
  F002["F-002 Liveness Health Probe"]
  F003["F-003 Account Registration"]
  F004["F-004 Credential Verification"]
  F005["F-005 Product Publication"]
  F006["F-006 Product Catalogue Browsing"]
  F007["F-007 Order Placement"]
  F008["F-008 Order Retrieval"]
  F009["F-009 Demo Landing Page Delivery"]
  F010["F-010 Browser Catalogue Loader"]
  F011["F-011 API Contract and Documentation"]

  F001 --> F003
  F001 --> F004
  F001 --> F005
  F001 --> F006
  F001 --> F007
  F001 --> F008
  F003 --> F004
  F003 --> F007
  F005 --> F006
  F005 --> F007
  F007 --> F008
  F009 --> F010
  F006 --> F010
  F002 -.-> F011
  F003 -.-> F011
  F004 -.-> F011
  F005 -.-> F011
  F006 -.-> F011
  F007 -.-> F011
  F008 -.-> F011
```

| Source Feature | Dependent Feature | Relationship as Implemented |
|---|---|---|
| F-001 | F-003, F-004, F-005, F-006, F-007, F-008 | Every data handler takes `db: Session = Depends(get_db)` and relies on tables created at import (`app.py:11`, `database.py:8-13`, `app.py:25,33,40,44,50,61`) |
| F-003 | F-004 | Sign-in queries the `users` row and verifies the `password_hash` that registration wrote (`app.py:34-35`) |
| F-003 | F-007 | Order placement requires the referenced `users` row to exist, else `404 "User not found"` (`app.py:51-53`) |
| F-005 | F-006 | Browsing lists exactly the rows publication created (`app.py:41`) |
| F-005 | F-007 | The order price is read from the stored `products` row (`app.py:52-56`) |
| F-007 | F-008 | Retrieval can only find orders that placement inserted; no other route writes `orders` |
| F-009 | F-010 | The page supplies the `load` and `output` elements and the `<script src="/static/app.js">` tag (`templates/index.html:4`) |
| F-006 | F-010 | The browser client consumes the `GET /products` array (`static/app.js:5`) |
| F-002, F-003, F-004, F-005, F-006, F-007, F-008 | F-011 | The OpenAPI document is generated from the route decorators and Pydantic models; no feature calls the document |

F-002 has no incoming or outgoing prerequisite edge: its handler touches no database and no other feature reads it. F-009 likewise depends on nothing, and nothing depends on it except F-010.

### 2.3.2 Integration Points

| Integration Point | Features Involved | Mechanism and Contract | Evidence |
|---|---|---|---|
| Browser to API | F-009, F-010 into F-006 | Same-origin `fetch("/products")` from a page the application itself serves; the page and script come from `Jinja2Templates` and the `/static` mount | `static/app.js:5`, `app.py:13-14`, `templates/index.html:4`; `GET /static/app.js` answered `200` |
| Test harness to application | All route features | In-process `TestClient(app)` — no socket, no server, no mocking; every call crosses real routing, validation, dependency injection and serialization | `tests/test_api.py:1-4`, `tests/test_e2e.py:1-5` (3 passed in 0.41 s) |
| Container runtime to application | All route features | Exec-form `uvicorn app:app --host 0.0.0.0 --port 8000`; `EXPOSE 8000` is metadata and the image declares no `HEALTHCHECK`, so probing is the operator's job | `Dockerfile:6-7` |
| Application to persistent store | F-001 through F-008 | One SQLAlchemy engine on `sqlite:///./shop.db`, resolved against the process working directory, with `check_same_thread: False` | `database.py:4` |
| Contract consumers to application | F-011 | `/openapi.json`, `/docs` and `/redoc` served by FastAPI defaults; all three answered `200` | `app.py:12`; verified responses |
| Documentation pages to third-party origins | F-011 | `/docs` loads `swagger-ui-dist@5` from `cdn.jsdelivr.net`; `/redoc` loads `redoc@next` from `cdn.jsdelivr.net` and fonts from `fonts.googleapis.com` | Observed in the served HTML |
| Purchase chain across features | F-003 → F-004 → F-005 → F-007 → F-008 | Five sequential HTTP calls in one test, with the identifiers returned by each call feeding the next | `tests/test_e2e.py:7-19` |
| Absent integrations | None | No identity provider, payment gateway, email service, message broker, tax engine, analytics or secret manager is called; no module imports an HTTP client | No client-library import in any module; Section 1.3.2 |

### 2.3.3 Shared Components

| Shared Component | Consumed By | Coupling and Consequence |
|---|---|---|
| `security.hash_password` / `security.verify_password` | F-003 writes, F-004 verifies | Coupled through the `salt$digest` string format and the 120 000-iteration count. Changing either invalidates every stored `password_hash`: existing rows would fail verification because `verify_password` recomputes with the current parameters (`security.py:3-14`) |
| `schemas.UserCreate` | F-003 request body, F-004 request body | Sign-in reuses the registration model (`app.py:33`), so the `name` field is mandatory at login and password bounds apply before any comparison. Tightening a bound in `schemas.py:3-6` changes both routes at once |
| `schemas.ProductCreate` and `models.Product` | F-005 writes; F-006 and F-007 read | `price` is the single source of an order total; F-007 reads the persisted value (`app.py:56`), so a change to price semantics propagates to every future order, not to existing ones |
| `models.Order` | F-007 writes, F-008 reads | The two features share the column set `user_id`, `product_id`, `quantity`, `total`; adding a field requires both the insert at `app.py:55-56` and the retrieval serialization to account for it |
| `database.get_db` | F-001 and all six data features | One session lifecycle governs commit and close for every write path; a failure inside a handler after `db.add` but before `db.commit` leaves the session to be closed without rollback by `finally` (`database.py:8-13`) |
| The `FastAPI` instance and its router | All eleven features | Declared once at `app.py:12`; it owns the `/static` mount, the Jinja2 environment and every decorator, so route additions change the F-011 document automatically |
| `HTTPException` error envelope | Every error path in F-003 through F-008 | A single shape, `{"detail": "<message>"}`, carries `409`, `401`, `404` and framework `422` payloads; clients can parse one error schema across all operations |
| `Jinja2Templates` and the `load` / `output` DOM identifiers | F-009 and F-010 | The two identifiers are the entire interface between markup and script; renaming either, or changing the `output` element away from `<pre>`, breaks the only browser interaction silently, because no test covers it |
| FastAPI's OpenAPI generation | F-011, fed by F-002 through F-008 | The document is derived, never hand-written, so documentation and enforcement share one source of truth and cannot drift |

### 2.3.4 Common Services

Every request crosses the same framework services before a feature's handler runs. None of them is application code, and no middleware is registered anywhere in `app.py`.

| Common Service | Provided By | Features Relying On It |
|---|---|---|
| Path and method routing | FastAPI/Starlette router over the eight decorators | All route features; `PUT` and `DELETE` on `/products/1` answer `404` and `GET /orders` answers `405`, both with `{"detail": …}` |
| Request-body validation and coercion | Pydantic v2 models in `schemas.py` | F-003, F-004, F-005, F-007 — every bound in Section 2.2 is enforced here, before the handler body |
| Dependency-injected session lifecycle | `get_db` generator | F-001 and the six data features; open on request, close in `finally` |
| ORM serialization of responses | FastAPI's default JSON encoder over SQLAlchemy instances | F-005, F-006, F-007, F-008 return ORM objects rather than a declared response model, so field sets follow the mapped classes |
| Uniform error envelope | `HTTPException` plus FastAPI's handlers | All error paths; the `detail` key carries either a string (handler-raised) or an array of field errors (`422`) |
| Static asset delivery and templating | `StaticFiles` mount and `Jinja2Templates` | F-009 and F-010 |
| Contract and documentation generation | FastAPI defaults at `/openapi.json`, `/docs`, `/redoc` | F-011 |
| Absent common services | — | No authentication, authorization, rate limiting, CORS, request-size limit, logging, metrics, tracing or health-check middleware exists; the only observability is F-002's constant response (Section 1.3.2) |

### 2.3.5 Traceability Matrix

Each row ties a feature to its requirement identifiers, the code that satisfies them, the evidence that verifies them, and the specification sections that describe the surrounding design.

| Feature · Requirements | Implementation | Verification | Related Sections |
|---|---|---|---|
| F-001 · F-001-RQ-001 … 005 | `database.py:4-13`, `models.py:4-24`, `app.py:11` | Schema and pragma dump from the created `shop.db`; reuse of a populated file on a second import; no unit test | 1.2.2 components, 1.3.1 data domains |
| F-002 · F-002-RQ-001 … 003 | `app.py:20-22` | `tests/test_api.py:6-7` plus a runtime probe (200, exact body, no credentials) | 1.2.3 success criteria, 1.3.1 liveness |
| F-003 · F-003-RQ-001 … 006 | `app.py:24-30`, `schemas.py:3-6`, `security.py:3-6`, `models.py:4-9` | `tests/test_e2e.py:9-11`; runtime probes of `409`, `422` (short password, malformed email), stored-hash format and response field set | 1.3.1 account registration, 1.3.2 exclusions |
| F-004 · F-004-RQ-001 … 005 | `app.py:32-37`, `security.py:8-14` | `tests/test_e2e.py:12-13`; runtime probes of `401` for both failure modes, `422` inheritance, absent `Set-Cookie`, malformed-hash tolerance | 1.2.2 core technical approach, 1.3.2 session management |
| F-005 · F-005-RQ-001 … 005 | `app.py:43-47`, `schemas.py:8-11`, `models.py:11-16` | `tests/test_api.py:9-11` (price rejection) and `tests/test_e2e.py:14-15`; runtime probes of `stock: 0`, negative stock, missing field, ignored extra field | 1.3.1 catalogue publication |
| F-006 · F-006-RQ-001 … 004 | `app.py:39-41` | Runtime probes: empty `[]`, ordering, four-key elements, `?limit=1` ignored, 5 001-row payload of 247 835 bytes; no unit test | 1.2.2 limitations, 1.3.2 listing ergonomics |
| F-007 · F-007-RQ-001 … 007 | `app.py:49-58`, `schemas.py:13-16`, `models.py:18-24` | `tests/test_e2e.py:16-18` (`total == 99.98`); runtime probes: ignored client `total`, `404` for each reference, `quantity: 0`, quantity 99 against stock 1 with stock unchanged, duplicate request creating two orders | 1.2.2 server-authoritative pricing, 1.3.2 inventory control |
| F-008 · F-008-RQ-001 … 004 | `app.py:60-64` | `tests/test_e2e.py:19`; runtime probes: anonymous `200`, `404` for unknown id, `422` for non-integer id, `405` for the collection route | 1.3.2 authorization and ownership |
| F-009 · F-009-RQ-001 … 004 | `app.py:13-18`, `templates/index.html:1-4` | Runtime probes: `200 text/html; charset=utf-8`, 390 bytes, `/static/app.js` `200`; DOM identifiers read from the served markup | 1.2.2 components, 1.3.1 demo page delivery |
| F-010 · F-010-RQ-001 … 006 | `static/app.js:1-9` | Source reading only — no test imports or exercises the script; each criterion is stated for browser automation | 1.3.1 browser workflow, 1.2.3 inert rendering |
| F-011 · F-011-RQ-001 … 004 | `app.py:12` plus FastAPI defaults | Runtime probes: `/openapi.json` (3.1.0, 7 paths, 8 operations, no `securitySchemes`, bounds published), `/docs` and `/redoc` `200`, CDN references in both documents | 1.2.2 contract discoverability, 1.3.1 essential integrations |

### 2.3.6 Referenced Process Flows

The component topology — browser, ASGI application, contracts, session factory, ORM models and the SQLite file — is drawn in Section 1.2.2 and is not repeated here. The two flows below show how the features interact to complete the product's documented workflows.

**Purchase workflow (F-003 → F-004 → F-005 → F-007 → F-008).** Values returned by each step feed the next, which is exactly the sequence asserted in `tests/test_e2e.py:7-19`.

```mermaid
flowchart TD
  Register["POST /users<br/>F-003 registration"]
  Dup{"Email already<br/>registered?"}
  Login["POST /login<br/>F-004 verification"]
  Publish["POST /products<br/>F-005 publication"]
  Order["POST /orders<br/>F-007 placement"]
  UserOk{"user_id<br/>exists?"}
  ProdOk{"product_id<br/>exists?"}
  Total["total = round(price × quantity, 2)<br/>from stored product price"]
  Retrieve["GET /orders/{id}<br/>F-008 retrieval"]

  Register --> Dup
  Dup -->|"yes: 409"| Register
  Dup -->|"no: 201 with id"| Login
  Login -->|"200 with user_id"| Publish
  Publish -->|"201 with product id"| Order
  Order --> UserOk
  UserOk -->|"no: 404 User not found"| Order
  UserOk -->|"yes"| ProdOk
  ProdOk -->|"no: 404 Product not found"| Order
  ProdOk -->|"yes"| Total
  Total -->|"201 with order id"| Retrieve
```

**Browser catalogue flow (F-009 → F-010 → F-006).** Nothing is fetched until the visitor clicks, and every failure lands in the same output element.

```mermaid
flowchart LR
  Page["GET / renders index.html<br/>F-009 page delivery"]
  Click["click on #load<br/>F-010 loader"]
  Loading["#output = Loading..."]
  Fetch["fetch /products<br/>F-006 browsing"]
  Ok{"response.ok?"}
  Render["#output = JSON indented 2 spaces<br/>via textContent"]
  Fail["#output = Unable to load products: ..."]

  Page --> Click
  Click --> Loading
  Loading --> Fetch
  Fetch --> Ok
  Ok -->|"2xx"| Render
  Ok -->|"non-2xx or thrown error"| Fail
```

Both flows reuse the shared components listed in Section 2.3.3: the purchase chain is coupled through `models` and `schemas`, and the browser chain through the two DOM identifiers and the `GET /products` array.


## 2.4 Implementation Considerations

### 2.4.1 Platform and Identity Features

| Feature | Consideration Area | Consideration | Evidence |
|---|---|---|---|
| F-001 | Technical Constraint | Schema exists only as an import side effect (`create_all`) with no migration tooling, so any model change requires discarding or hand-migrating `shop.db`; the database URL is hardcoded, so the file follows the process working directory | `app.py:11`, `database.py:4`; no Alembic directory or migrations folder |
| F-001 | Performance Requirement | Table creation is paid once per process and is skipped when the tables already exist; no pool size, statement timeout or pragma is tuned, and the connection reports `journal_mode = delete` with `foreign_keys = 0` | Runtime pragma query `[V]` |
| F-001 | Scalability | One SQLite file serialises writers; `check_same_thread: False` allows sessions in different worker threads but does not provide concurrent write capacity, and no WAL mode is enabled | `database.py:4`; pragma output |
| F-001 | Security Implication | No database account, password or network listener — filesystem permission is the whole control — and no encryption at rest; the image declares no `USER`, so the process and the file belong to root | `database.py:4`, `Dockerfile:1-7` |
| F-001 | Maintenance Requirement | The store is the only stateful artefact: backup, reset or corruption recovery is a file operation, and there is no tooling in the repository to perform it | No script, seed file or management route exists |
| F-002 | Technical Constraint | It reports process liveness only: a `200` proves the module imported (and therefore that bootstrap ran) but says nothing about database writability | `app.py:20-22` |
| F-002 | Performance Requirement | 0.854 ms mean in-process; constant work with no I/O, no database session and no allocation beyond a dict | Measured over 200 sequential calls `[V]` |
| F-002 | Scalability | Unaffected by data volume or catalogue size, which makes it the only route safe to poll aggressively | Handler reads no state |
| F-002 | Security Implication | Discloses a fixed constant and nothing else — no version, dependency list or environment detail; it is unauthenticated by design | `[V]`; `app.py:20-22` |
| F-002 | Maintenance Requirement | The assertion in `tests/test_api.py:6-7` compares the decoded body exactly, so any payload change breaks the build rather than passing silently | `tests/test_api.py:6-7` |
| F-003 | Technical Constraint | Registration is the only write that performs cryptography, and it accepts no price or identity from a trusted source — any caller can create an account | `app.py:24-30` |
| F-003 | Performance Requirement | 26.2 ms mean per registration, of which 19.9 ms is the 120 000-iteration PBKDF2 computation; the cost is deliberate and bounded by the `max_length=128` password ceiling | Measured `[V]`; `schemas.py:6` |
| F-003 | Scalability | Uniqueness is a read-then-write check, so under concurrency two requests for the same address can both pass the query and the second `commit()` raises the unique-index violation as an unhandled error; no handler catches `IntegrityError` | `app.py:26-29`, `models.py:8`; verified absence of exception handling |
| F-003 | Security Implication | Plaintext never reaches storage or a response; the per-password salt defeats precomputed tables. Absent: password policy beyond length, rate limiting, breach checks, email verification and any update or delete path | `security.py:3-6`, `app.py:28-30`; `[V]` |
| F-003 | Maintenance Requirement | Changing the hash parameters or the `salt$digest` encoding silently invalidates every stored credential, because verification recomputes with the current parameters | `security.py:3-14` |
| F-004 | Technical Constraint | The route reuses `UserCreate` as its body model, so `name` is mandatory at sign-in and password bounds apply before any comparison — the contract cannot be tightened for one route without changing the other | `app.py:33`; `[V]` (422 on omitted `name`) |
| F-004 | Performance Requirement | 19.9 ms per verification, incurred identically on the success and failure paths, which also removes a timing distinction between the two | Measured `[V]` |
| F-004 | Scalability | Stateless: no session, token or per-user record is created, so concurrent sign-ins share nothing and the route adds no write load | `app.py:32-37` |
| F-004 | Security Implication | Constant-time comparison, one uniform `401` message and equal cost prevent trivial account enumeration; a malformed stored hash yields `False` rather than an error. Absent: lockout, rate limiting, MFA, reset and any audit of attempts | `security.py:8-14`; `[V]` |
| F-004 | Maintenance Requirement | The response contract is two keys and no credential, so adding real session handling later is a new feature, not a change to this contract | `app.py:37`; no `securitySchemes` in the OpenAPI document |

### 2.4.2 Catalogue and Ordering Features

| Feature | Consideration Area | Consideration | Evidence |
|---|---|---|---|
| F-005 | Technical Constraint | The catalogue is openly writable: no authentication, ownership, approval or moderation step, and no update or delete route (`PUT`/`DELETE` on `/products/1` answer `404`) | `app.py:43-47`; `[V]` |
| F-005 | Performance Requirement | One insert plus one refresh with only the primary-key index to maintain; well below the registration and ordering paths measured in the same run | `[V]` |
| F-005 | Scalability | Appends are cheap, but every product becomes part of the unbounded `GET /products` payload, so catalogue growth degrades F-006 linearly | `app.py:41` |
| F-005 | Security Implication | Any caller can publish, and a published price immediately becomes the price F-007 charges; there is no review step between publication and pricing | `app.py:56` |
| F-005 | Maintenance Requirement | `models.Product.stock` declares `default=0`, but `ProductCreate` requires the field, so the default is unreachable through the API — a discrepancy to resolve rather than rely on | `models.py:16`, `schemas.py:11`; `[V]` (`422` when `stock` omitted) |
| F-006 | Technical Constraint | No pagination, filter, sort or search; unknown query parameters are ignored rather than rejected, so a client that sends `?limit=1` silently receives the full table | `app.py:39-41`; `[V]` |
| F-006 | Performance Requirement | 76.1 ms and 247 835 bytes for 5 001 products in-process — cost and payload grow linearly because the query carries no `LIMIT` | Measured `[V]` |
| F-006 | Scalability | The first feature to fail at scale: response size, serialization time and client memory all rise with row count, and there is no cursor or page contract to change without breaking F-010 | `app.py:41`, `static/app.js:5` |
| F-006 | Security Implication | Anonymous read of the whole catalogue including `stock` levels, which a real store would treat as commercially sensitive | `[V]` |
| F-006 | Maintenance Requirement | There is no response model, so the JSON field set follows the mapped ORM class; changing a `Product` column changes the public payload without any contract to review and without a test that asserts the shape | `app.py:39-41` |
| F-007 | Technical Constraint | One product and one quantity per order — no cart, no line items — and no idempotency key: repeating a request creates another order (verified: two identical requests produced `id` 1 and 2) | `schemas.py:13-16`; `[V]` |
| F-007 | Performance Requirement | 6.36 ms mean per order: two primary-key lookups, one insert and one refresh, with no hashing and no external call | Measured over 50 calls `[V]` |
| F-007 | Scalability | Correct price is guaranteed, but nothing limits volume: no rate limit, per-user quota or replay protection, so a caller can create orders without bound; the only brake is the single SQLite writer | `app.py:49-58`; no middleware in `app.py` |
| F-007 | Security Implication | The total cannot be tampered with and no price field is accepted, but any caller may order on behalf of any `user_id`, `stock` is never consumed (quantity 99 against `stock: 1` was accepted), and declared foreign keys are unenforced, so referential integrity rests on the two handler lookups | `app.py:51-56`; `[V]`; pragma `foreign_keys = 0` |
| F-007 | Maintenance Requirement | Two decimals are applied once, at `app.py:56`, over binary `Float` columns; any move to fixed-point money touches the model, the insert and every stored row, and `round()` semantics must be preserved to keep the `99.98` assertion valid | `app.py:56`, `models.py:15,24`, `tests/test_e2e.py:18` |
| F-008 | Technical Constraint | Retrieval is by identifier only: there is no collection route (`GET /orders` answers `405`), no filtering by user and no order listing | `app.py:60-64`; `[V]` |
| F-008 | Performance Requirement | One primary-key lookup on `ix_orders_id`, no join and no related-row serialization | `models.py:20`, `app.py:62` |
| F-008 | Scalability | Individually cheap and unaffected by table size, but effectively unaddressable at scale for a caller who does not already know the identifier, since no listing exists | `app.py:60-64` |
| F-008 | Security Implication | Any caller may read any order, and identifiers are sequential integers, so enumeration is trivial; this is an observed exposure recorded in Section 1.3.2, not a protected capability | `[V]` (anonymous `200`), `models.py:20` |
| F-008 | Maintenance Requirement | The payload carries identifiers only, so enriching it with user or product detail would change the response shape that the end-to-end test reads | `app.py:64`, `tests/test_e2e.py:19` |

### 2.4.3 Presentation and Contract Features

| Feature | Consideration Area | Consideration | Evidence |
|---|---|---|---|
| F-009 | Technical Constraint | One static page with a single control; the template has no Jinja2 expression, so the `request` object passed by the handler is unused and the page cannot show server-side state | `app.py:18`, `templates/index.html:1-4` |
| F-009 | Performance Requirement | One template render with no database access, no inheritance and no external asset, so cost is a file read plus serialization; the served body measured 390 bytes | `[V]` |
| F-009 | Scalability | Stateless and cacheable; it renders identically for every visitor | Handler reads no state |
| F-009 | Security Implication | No untrusted value is interpolated, so the template has no cross-site-scripting sink; no Content-Security-Policy or other security header is set anywhere in the application | `templates/index.html`; no middleware in `app.py` |
| F-009 | Maintenance Requirement | The `load` and `output` identifiers are the interface to `static/app.js`, and no test asserts them, so a rename breaks the only browser interaction silently | `templates/index.html:4`, `static/app.js:1-2` |
| F-010 | Technical Constraint | Nine lines with no module system, library or build step; ambient dependencies are `document`, `fetch` and `JSON.stringify`, so it cannot be unit-tested without a browser or DOM shim and none exists | `static/app.js:1-9` |
| F-010 | Performance Requirement | One `fetch` per click with no debounce, retry, timeout or cancellation; a second click during an in-flight request issues another request and the last response to arrive wins the write | `static/app.js:1-9` |
| F-010 | Scalability | Renders the entire catalogue into one `<pre>`; with the 5 001-row payload measured at 247 835 bytes the browser must build and lay out a very large text node | `app.py:41`; measured payload `[V]` |
| F-010 | Security Implication | Every write goes through `textContent`, so API content stays inert and product names containing markup cannot execute; the call is a same-origin read with no credentials, so CSRF is not a concern | `static/app.js:3,7,8` |
| F-010 | Maintenance Requirement | No automated coverage exists for this file; any regression in the rendering or the error strings is detectable only by hand or by new browser automation | `tests/` contains no reference to `app.js` |
| F-011 | Technical Constraint | The document is generated from decorators and Pydantic models, so it cannot be edited independently of the code; nothing validates that it still matches the handlers, because no test reads it | `app.py:12` |
| F-011 | Performance Requirement | Producing the document reads no application data, so its cost is independent of table size | `[V]` |
| F-011 | Scalability | Grows with the number of routes and models only, not with data volume | `[V]` |
| F-011 | Security Implication | Publishing the full surface with no `securitySchemes` accurately advertises that every operation is anonymous; `false` in the document, `false` in practice. Rendering `/docs` or `/redoc` in a browser requires outbound access to `cdn.jsdelivr.net` and `fonts.googleapis.com`, weakening the claim of zero egress | `[V]` from both served documents |
| F-011 | Maintenance Requirement | `info` carries only `title` and `version` from `app.py:12`; there is no licence, contact, terms-of-service or server URL metadata to keep current | `[V]` |

### 2.4.4 Cross-Cutting Technical Constraints

These constraints are properties of the tree as a whole rather than of one feature, and each one bounds what can be changed without touching several features at once.

| Constraint | Extent and Consequence | Evidence |
|---|---|---|
| Python 3.12 with exact pins | `python:3.12-slim` base image and seven `==` pins shared by runtime and tests; a pin upgrade changes the framework, the ORM, the template engine and the browser test transport together | `Dockerfile:1`, `requirements.txt` |
| Single process, synchronous handlers | No `async def`, no background task, no scheduler and no worker tier; every handler blocks a threadpool worker for the whole request, including the 19.9 ms hashing cost | `app.py` (all handlers are `def`); `Dockerfile:7` |
| No configuration surface | Database URL, port and host are fixed in code and in the `CMD`; nothing reads an environment variable, so a deployment cannot redirect the database or change the port without editing files | `database.py:4`, `Dockerfile:7` |
| Test dependencies in the runtime image | There is no dev/prod split, so `pytest` and `httpx` ship inside the production container | `requirements.txt:6-7`, `Dockerfile:4-5` |
| Root container, no healthcheck | No `USER`, `HEALTHCHECK`, `ENV` or `ARG` instruction exists, so the process runs as root and the runtime never consumes F-002 | `Dockerfile:1-7` |
| Binary floating-point money | `price` and `total` are `Float`; rounding happens once at write time, so totals are reproducible but not suitable as an accounting ledger | `models.py:15,24`, `app.py:56` |
| No observability or protection middleware | No logging, metrics, tracing, CORS, rate limit, request-size cap or security header is registered; the only externally observable signal is F-002 | No middleware in `app.py`; no logging import in any module |

### 2.4.5 Measured Performance Baseline

The figures below were taken with `TestClient` against the pinned dependency set on one host, in-process (no network hop, no TLS, sequential calls). They characterise the code, not a deployment, and the repository itself measures nothing.

| Operation | Measured Result | Conditions |
|---|---|---|
| `GET /health` (F-002) | 0.854 ms mean | 200 sequential calls |
| `POST /orders` (F-007) | 6.36 ms mean | 50 sequential calls |
| `POST /users` (F-003) | 26.2 ms mean, including 19.9 ms of PBKDF2 | 20 sequential calls |
| `GET /products` (F-006) | 76.1 ms and 247 835 bytes | 5 001 products in the table |
| Automated suite | 3 tests pass in 0.41 s | `pytest` on the pinned set |

### 2.4.6 Scalability Considerations

| Dimension | Current Behaviour | Limit and Consequence |
|---|---|---|
| Concurrent writes | One SQLite file with a rollback journal (`journal_mode = delete`) | Writers serialise; sustained parallel checkout is outside what the store supports, and enabling WAL would be a configuration change the code does not expose |
| Catalogue listing | `GET /products` returns the whole table | The only unbounded response in the system; linear growth in bytes and latency, with no page contract to change without breaking F-010 |
| Registration throughput | Each registration costs a full PBKDF2 computation (~19.9 ms) on a synchronous worker | Registration is the most expensive route per call and consumes a threadpool worker for its whole duration |
| Order throughput | No rate limit, quota or idempotency | Volume is bounded only by the single writer; duplicate submissions create duplicate orders |
| Deployment topology | One container, one process, one port, one local file | Horizontal scaling is impossible without replacing the store, because every replica would hold a different `shop.db` |
| Payload growth | Orders and users are append-only | No retention or archival path exists, and the only indexes are the primary keys plus the unique email index |

### 2.4.7 Maintenance and Verification Requirements

| Requirement | Detail | Evidence |
|---|---|---|
| Schema change requires manual migration | Because the schema comes from `create_all`, a model change either needs a hand-written migration of `shop.db` or a discarded file | `app.py:11`; no migration tooling |
| Credential changes are breaking | Any change to the iteration count, digest or `salt$digest` encoding invalidates every stored `password_hash` | `security.py:3-14` |
| Four files carry all logic | `app.py` (65 lines), `database.py` (14), `models.py` (25) and `security.py` (15) hold the entire server behaviour; `schemas.py` (17) holds every bound | Line counts read from the tree |
| Test coverage is narrow and named | Covered: `/health`, the `422` rejection of a negative product price, and one happy-path workflow through registration, sign-in, publication, ordering and retrieval. Uncovered: the `409` duplicate email, both `401` branches of sign-in, `GET /products`, `GET /`, every `404`, and the whole browser script | `tests/test_api.py:6-11`, `tests/test_e2e.py:7-19`; no other assertions exist |
| Test writes are not cleaned up | The end-to-end test inserts a user, a product and an order and removes nothing, relying on a `uuid`-derived email to avoid collisions on repeat runs | `tests/test_e2e.py:8-19` |
| Contracts absent a response model | `GET /products`, `POST /orders` and `GET /orders/{id}` return ORM objects, so a column change alters the public payload with no declared response schema to review | `app.py:47`, `app.py:58`, `app.py:64` |

### 2.4.8 Assumptions

These assumptions are held by the code as written; where an assumption fails, the feature named beside it stops behaving as specified.

| Assumption | Held By | Basis |
|---|---|---|
| One process writes to one local SQLite file whose directory is writable and persistent | F-001 through F-008 | `database.py:4`; schema created at import |
| Callers are trusted: the service is never exposed to untrusted networks | All features | No authentication, authorization, rate limiting or CORS anywhere in the tree |
| Datasets are small enough that an unpaginated catalogue is acceptable | F-006, F-010 | `app.py:39-41`; no pagination contract exists |
| Traffic is low and mostly sequential | F-001, F-007 | Single SQLite writer; synchronous handlers |
| Two-decimal `Float` arithmetic is adequate for demonstration purposes | F-007 | `models.py:15,24`, `app.py:56` |
| The browser supports `fetch`, `async`/`await` and `textContent` | F-010 | `static/app.js:1-9` |
| The exact pinned versions are used, with Python 3.12 | All features | `requirements.txt`, `Dockerfile:1` |
| A single implicit currency with English text only | All features | No currency, locale or timezone field exists |

### 2.4.9 Requirement Version Control

| Baseline | Version | Scope | Basis |
|---|---|---|---|
| Initial requirements baseline | 1.0 | All eleven features and 46 `F-XXX-RQ-YYY` requirements, every one `Completed` | Tree as committed at `cb0d290`; verified against the pinned dependency set |
| Identifier policy | 1.0 | Identifiers are permanent; a change of intent adds a new identifier rather than renumbering an existing one, so traceability in Section 2.3.5 stays valid | Established by this document |
| Status transitions | 1.0 | No requirement is `Proposed`, `Approved` or `In Development`: the repository's entire history is two commits with no roadmap, `TODO` or `FIXME` marker | `git log`; text search across the tree |

Any future revision of this section should record, per feature, the commit it was verified against and whether its `[V]` criteria were re-executed; the `[C]` markers in Section 2.2 identify the criteria that have never been executed and are therefore the most exposed to silent drift.


## 2.5 References

- `app.py` — the `FastAPI("Shop Demo API", "1.0.0")` declaration and `/static` mount, all eight route decorators with their status codes and error strings, the server-authoritative `total = round(product.price * payload.quantity, 2)`, the import-time `create_all`, the reuse of `UserCreate` as the sign-in body, and the absence of any middleware or security dependency.
- `database.py` — the hardcoded `sqlite:///./shop.db` engine URL, `connect_args={"check_same_thread": False}`, the `sessionmaker`/`declarative_base` setup, and the `get_db` generator that closes each session in `finally`.
- `models.py` — the `users`, `products` and `orders` tables, every column type and length, the unique indexed email, the `stock` default, and the two declared foreign keys.
- `schemas.py` — the `UserCreate`, `ProductCreate` and `OrderCreate` bounds that every `422` in Section 2.2 derives from, including `price > 0`, `stock >= 0` and `quantity >= 1`.
- `security.py` — PBKDF2-HMAC-SHA256 at 120 000 iterations, the 16-byte `os.urandom` salt, the 97-character `salt$digest` hex encoding, and the constant-time verification with its malformed-value guard.
- `templates/index.html` — the project's purpose statement, the `load`/`output` DOM identifiers and their placeholder text, the `/static/app.js` script tag, and the absence of any Jinja2 expression.
- `templates/` — a folder holding exactly one static template, with no layout, partial or macro.
- `static/app.js` — the nine-line click handler: `Loading...` placeholder, `fetch("/products")`, the `response.ok` guard, two-space JSON indentation, and every write through `textContent`.
- `static/` — a folder holding exactly one asset, with no package manifest or build step.
- `tests/test_api.py` — the `/health` body assertion and the `422` rejection of a negative product price.
- `tests/test_e2e.py` — the five-call purchase workflow and the `total == 99.98` assertion that anchors F-007 and F-008.
- `tests/` — a flat folder of two pytest modules with no `conftest.py`, fixture, mock or teardown, and no reference to `static/app.js` or `/openapi.json`.
- `requirements.txt` — the seven exact pins shared by runtime and tests, and the absence of a dev/prod split.
- `Dockerfile` — the single-stage `python:3.12-slim` build, the dependency-then-source copy order, `EXPOSE 8000`, the exec-form `uvicorn app:app` command, and the absence of `USER`, `HEALTHCHECK`, `ENV` and `ARG`.
- `README.md` — the project identifier `# PIT_7651`, the repository's only naming document.
- Repository git metadata — a two-commit history (`49db88d` "Initial commit", `cb0d290` "Add files via upload") and twelve tracked files, used to establish that no requirement is `Proposed`, `Approved` or `In Development`.
- Runtime verification against the pinned dependency set — established every criterion marked `[V]` in Section 2.2: the three passing tests in 0.41 s; the `409`, `401`, `404` and `422` error branches by probe; the DDL, indexes and `PRAGMA` values read back from the created `shop.db`; the stored-hash format, length and per-registration salt divergence; the ignored client-supplied `total` with stock left unchanged; the OpenAPI document's seven paths, eight operations and absent `securitySchemes`; the CDN references inside the served `/docs` and `/redoc` HTML; and the latency and payload figures in Section 2.4.5.
- [web] No external web source was consulted; every statement about third-party software concerns the exact versions pinned in `requirements.txt` and was observed at runtime.
- Correction to Section 2.4.9: the enumerated requirements in Section 2.2 number 53, not 46 (F-001 5, F-002 3, F-003 6, F-004 5, F-005 5, F-006 4, F-007 7, F-008 4, F-009 4, F-010 6, F-011 4). Correction to Section 2.4.7: the line counts read from the tree are `app.py` 64, `database.py` 13, `models.py` 24, `security.py` 14 and `schemas.py` 16, consistent with the 188-line total recorded in Section 1.1.


# 3. Technology Stack

## 3.1 Programming Languages

The repository is written in three languages and shipped with one instruction format: Python 3.12 for every server-side line, JavaScript for the single browser script, HTML5 for the single page, and Dockerfile instructions for delivery. No compiled component, second server runtime, transpilation step or generated-code toolchain exists in the twelve tracked files.

### 3.1.1 Languages by Component

| Component | Language and runtime | Evidence | Responsibility |
|---|---|---|---|
| Application server | Python 3.12 (CPython, from `python:3.12-slim`) | `Dockerfile:1`; `app.py` (65 lines), `models.py` (25), `schemas.py` (17), `security.py` (15), `database.py` (14) | Routing, request validation, ORM mapping, PBKDF2 hashing, engine and session wiring |
| Test suite | Python 3.12 under pytest 8.3.4 | `tests/test_api.py`, `tests/test_e2e.py` | In-process API checks driven through `fastapi.testclient.TestClient` |
| Browser client | JavaScript with no version declaration; uses `async`/`await`, arrow functions and template literals | `static/app.js:1-9` | One click handler that fetches `/products` and writes indented JSON as inert text |
| Presentation | HTML5 with Jinja2 template syntax, none of which the page actually uses | `templates/index.html:1-4` | Static page holding the `#load` button and `#output` target |
| Persistence | SQL (SQLite dialect), emitted by SQLAlchemy; no literal SQL statement exists in the tree | `database.py:4` (URL only), `models.py:1-25` (tables and columns) | DDL via `create_all`, DML via session `query`/`add`/`commit` calls |
| Packaging | Dockerfile instructions | `Dockerfile:1-7` | Base image, dependency layer, exposed port, exec-form entrypoint |

No other language appears. There is no TypeScript (`package.json`, `tsconfig.json` and any `.ts`/`.tsx` file are absent), no shell script, no Makefile, no YAML and no HCL: the only files that are not Python, JavaScript or HTML are `requirements.txt`, `Dockerfile` and the one-line `README.md`.

### 3.1.2 Selection Criteria

The language set follows from four deliberate choices, each visible in the tree.

- **One interpreter for the whole service.** Framework, validation, ORM, template engine and cryptography all execute inside a single CPython process started by one `CMD` (`Dockerfile:7`), which is what keeps the image single-stage and the deployment one container and one port.
- **Standard library before dependency.** Password hashing is `hashlib.pbkdf2_hmac` plus `hmac.compare_digest` and `os.urandom` (`security.py:1-14`) rather than a password-hashing library; identifiers come from the database's autoincrement rather than a UUID library; the browser uses `fetch` and `JSON` rather than an HTTP or rendering framework (`static/app.js:5,7`). Each of these removes a pinned package and an upgrade surface.
- **Async framework, synchronous handlers.** FastAPI's ASGI model was chosen on the server while every request handler is a plain `def` (`app.py:17-64`), so the framework dispatches them to a threadpool and the SQLite engine is opened with `check_same_thread: False` to permit that (`database.py:4`). The concurrency design is therefore a framework property, not a language feature: no `async def`, `asyncio` import, background task or spawned thread exists in any module.
- **No client build chain.** The nine-line script is served verbatim by the `/static` mount (`app.py:13`, referenced at `templates/index.html:4`), so there is no bundler, package registry or asset pipeline to run, pin or patch on the front end.

### 3.1.3 Language Constraints and Dependencies

| Constraint | Detail | Evidence |
|---|---|---|
| Interpreter floor is implicit | Nothing in the repository declares a Python version except the mutable `python:3.12-slim` tag; no `requires-python`, `pyproject.toml`, `setup.py` or `.python-version` exists. The effective floor comes from dependency metadata: uvicorn 0.34.0 and Starlette 0.45+ require Python ≥3.9, FastAPI 0.115.12 declares ≥3.8 | `Dockerfile:1`; absence checks over the tree |
| Modules resolve as top-level siblings | Every import is unqualified (`from database import Base, engine, get_db`), so the project root must be importable — satisfied by `WORKDIR /app` with `uvicorn app:app`, and required for `pytest` to import `app` from the session rootdir | `app.py:6-9`, `Dockerfile:2,7`, `tests/test_api.py:2` |
| SQLite version follows the interpreter | The DBAPI driver is the standard-library `sqlite3` module of the base image's Python; no `sqlite3` or `pysqlite` package is pinned, so engine behaviour tracks the image tag rather than `requirements.txt` | `database.py:4`; `requirements.txt:1-7` |
| No static-typing toolchain | Pydantic models and handler parameters carry annotations, but no `mypy`/`pyright` configuration exists and no function declares a return type | `schemas.py:3-16`, `app.py:25`; no tool config at root |
| JavaScript runtime floor undeclared | The script depends on `fetch`, `async`/`await`, arrow functions, template literals and `textContent` and states no `engines` requirement, so any modern browser satisfies it and no browser is named as supported | `static/app.js:1-9` |
| Template language unused | `index.html` contains no `{{ }}` expression, `{% %}` block, include or inheritance, so Jinja2 is exercised only as the file reader behind `TemplateResponse` | `templates/index.html:1-4`, `app.py:14,18` |
| Text encoding | UTF-8 is declared once, in the page's `<meta charset="utf-8">`; Python and JavaScript files rely on their language defaults, and no locale, currency, timezone or i18n library is present | `templates/index.html:2`; no i18n import anywhere |


## 3.2 Frameworks &amp; Libraries

Every framework in the system is a Python package pinned exactly in `requirements.txt`. There is no JavaScript framework, no CSS framework, no build tool and no test framework beyond pytest. The table below is the complete set the application code touches; the transitive set that arrives with them is covered in Section 3.3.

### 3.2.1 Core Frameworks

| Framework | Pinned version | Used at | What it does in this system |
|---|---|---|---|
| FastAPI | `0.115.12` | `app.py:1-14` | Owns the `app` object (`title="Shop Demo API"`, `version="1.0.0"`), the eight decorator routes, `Depends(get_db)` injection, automatic 422 rejection, and the generated `/openapi.json`, `/docs` and `/redoc` routes |
| Uvicorn | `0.34.0` (`uvicorn[standard]`) | `Dockerfile:7` | ASGI server; the exec-form `CMD` runs `uvicorn app:app --host 0.0.0.0 --port 8000` with no `--workers`, so the image is a single process |
| Starlette | transitive, resolved within `>=0.40.0,<0.47.0` | reached only through `fastapi.*` shims at `app.py:2-4` | Supplies the ASGI application, `HTMLResponse`, `StaticFiles` for the `/static` mount and `Jinja2Templates` for the root page; never imported directly |
| SQLAlchemy | `2.0.38` | `database.py:1-13`, `models.py:1-25` | `create_engine`, `declarative_base`, `sessionmaker`, the `Column`-mapped `User`/`Product`/`Order` classes, and the SQLite dialect behind `sqlite:///./shop.db` |
| Pydantic | `2.10.6` (`pydantic[email]`) | `schemas.py:1-16` | The three request contracts with `Field` bounds and `EmailStr`; FastAPI turns violations into 422 responses before any handler body runs |

```mermaid
flowchart LR
  Uvicorn["Uvicorn 0.34.0<br/>ASGI server, single process"]
  Starlette["Starlette 0.40-0.46<br/>ASGI app, responses, static, templating"]
  FastAPI["FastAPI 0.115.12<br/>routes, dependency injection, OpenAPI"]
  Modules["Application modules<br/>app.py, schemas.py, models.py, database.py, security.py"]
  Libs["SQLAlchemy 2.0.38 - Pydantic 2.10.6<br/>Jinja2 3.1.5 - stdlib hashlib, hmac, sqlite3"]
  Uvicorn --> Starlette
  Starlette --> FastAPI
  FastAPI --> Modules
  Modules --> Libs
```

The layering is enforced by discipline rather than by packaging: the five application modules import only from `fastapi`, `sqlalchemy`, `pydantic` and the Python standard library (`app.py:1-9`, `database.py:1-2`, `models.py:1-2`, `schemas.py:1`, `security.py:1`). `security.py` has no framework dependency at all.

### 3.2.2 Supporting Libraries

| Library | Version | Consumed by | Role |
|---|---|---|---|
| Jinja2 | `3.1.5` (direct pin) | `fastapi.templating.Jinja2Templates` → `templates/index.html` | Renders the single page at `GET /`; the template itself contains no Jinja2 expression |
| email-validator | `>=2.0.0`, unpinned | `pydantic[email]` extra, behind `EmailStr` (`schemas.py:5`) | Rejects malformed addresses on registration and sign-in with a 422 |
| pydantic-core | `2.27.2` | pinned by Pydantic itself | Rust validation core that executes the `Field` bounds |
| anyio | `>=3.6.2,<5`, unpinned | via Starlette | Runs the synchronous `def` handlers in a threadpool and supplies the ASGI event loop |
| typing-extensions | `>=4.8.0`, unpinned | via FastAPI | Typing back-ports required by the framework |
| httpx | `0.28.1` | `fastapi.testclient.TestClient` (`tests/test_api.py:1`, `tests/test_e2e.py:1`) | Transport used by the in-process test client; also present in the runtime image |
| pytest | `8.3.4` | `tests/` | Test collection and the three assertions |

The `uvicorn[standard]` extra additionally installs `httptools`, `uvloop`, `websockets`, `watchfiles`, `python-dotenv`, `PyYAML` (and `colorama` on Windows). Uvicorn selects the protocol and event-loop accelerators when they are present, but the code never enables the rest: there is no WebSocket route, no `--reload` in the `CMD`, no `.env` read and no YAML file anywhere in the tree.

Deliberately absent supporting libraries are as telling as the present ones: no password-hashing package (PBKDF2 comes from `hashlib` at `security.py:5`), no JWT or OAuth library, no HTTP client in application code, no migration tool (no Alembic), no settings library (`pydantic-settings` is not used and no environment variable is read), no `python-multipart` (every write endpoint accepts a JSON body), and no CORS, logging or metrics middleware.

### 3.2.3 Compatibility Requirements

| Requirement | Detail | Evidence |
|---|---|---|
| Pydantic v2 is mandatory for this code | `payload.model_dump()` (`app.py:45`) and `EmailStr` (`schemas.py:5`) are v2-only, while FastAPI's own range still admits `pydantic>=1.7.4`. Only the exact pin `pydantic==2.10.6` holds the application in the version it was written against | `requirements.txt:4`, `app.py:45`, `schemas.py:5` |
| Starlette version is left free inside a window | FastAPI 0.115.12 accepts `starlette>=0.40.0,<0.47.0` and `requirements.txt` does not pin it, so two `docker build` runs at different dates can install different Starlette releases with identical inputs | `requirements.txt:1-7` |
| Python floor comes from the dependencies | FastAPI declares Python ≥3.8, uvicorn 0.34.0 and Starlette 0.45+ require ≥3.9; the image supplies 3.12 and no file states a floor of its own | `Dockerfile:1`; no `requires-python` anywhere |
| SQLAlchemy 2.0 with legacy query style | `declarative_base` and `sessionmaker` are the 2.0 imports, while handlers use `Session.query(...).filter(...).first()` (`app.py:26,34,41,51-52,62`), which 2.0 supports as a legacy interface | `database.py:2,5`, `app.py:26-62` |
| Jinja2 floor lives outside this project | `jinja2>=3.1.5` appears only in FastAPI's `standard` extra, which is not installed; the explicit `jinja2==3.1.5` pin is what keeps the templating path deterministic | `requirements.txt:5` |
| TestClient against httpx 0.28.x | Both test modules construct a module-level `TestClient(app)`; Starlette's test client is built on httpx, so the pinned `0.28.1` is part of the test contract | `tests/test_api.py:1-4`, `tests/test_e2e.py:1-5`, `requirements.txt:7` |
| Single-worker server | The `CMD` passes no `--workers`, no `--reload`, no TLS flags and no `--proxy-headers`; its behaviour is entirely the command line in `Dockerfile:7` | `Dockerfile:7` |

### 3.2.4 Justification for Each Major Choice

| Choice | What it buys, as observed | What it costs, as observed |
|---|---|---|
| FastAPI | Routing, dependency injection, pydantic validation and a generated OpenAPI document arrive in one dependency and one `app` object, so `app.py` stays 65 lines with no serialization or validation code | Only two of its features are used beyond routing (`Depends`, 422 output); no response models are declared, so `/products` and the order routes publish whatever the ORM classes expose; the documentation routes publish the whole surface with no `securitySchemes` |
| Uvicorn | Smallest ASGI entrypoint that runs the `app` object from a one-line exec-form `CMD` | One process, no worker management, no TLS termination, no health integration (`HEALTHCHECK` is absent from the `Dockerfile`) |
| Starlette (transitive) | Static file serving and Jinja2 templating with no separate web server or asset host | Its version drifts inside FastAPI's window because it is never pinned |
| SQLAlchemy | A single URL string (`sqlite:///./shop.db`) plus declarative classes is the entire persistence layer; the ORM also removes hand-written SQL and separate DDL | No migrations (`create_all` at `app.py:11`), no repository abstraction, and the legacy `query()` style means a future 2.1+ upgrade or rewrite is already latent |
| Pydantic | Every bound (`min_length`, `max_length`, `gt`, `ge`) is declared next to the field and enforced before the handler runs, replacing manual checks | `POST /login` reuses `UserCreate` (`app.py:33`), so the sign-in body inherits registration's mandatory `name` and 8-character password floor |
| Jinja2 via `Jinja2Templates` | One call renders the page, with no template inheritance, macro or context plumbing to maintain | The template uses none of the engine's features, so the dependency exists to read a file |
| pytest + `TestClient` | Three integration-level tests cross the real routing, validation, dependency-injection and serialization stack with no live server or socket | Test-only packages (`pytest`, `httpx`) are installed into the production image because there is no dev/prod split |
| stdlib PBKDF2 | No extra dependency, and one algorithm with explicit, readable parameters (SHA-256, 120 000 iterations, 16-byte per-password salt, `salt$digest` hex) | No algorithm agility or rehash-on-login path: changing the parameters invalidates every stored `password_hash` |


## 3.3 Open Source Dependencies

The dependency set is one seven-line file. `requirements.txt` holds seven `==` pins with no index URL, no hash, no constraint include and no environment marker, and it serves both runtime and tests — `Dockerfile:4` installs exactly that file, so the production image carries the test toolchain too.

### 3.3.1 Direct Dependencies

| Package | Pinned version | Serves | Purpose in this repository |
|---|---|---|---|
| `fastapi` | `0.115.12` | Runtime | ASGI app, routing, dependency injection, OpenAPI generation (`app.py:1-14`) |
| `uvicorn[standard]` | `0.34.0` | Runtime | Server process started by the `CMD` (`Dockerfile:7`) |
| `sqlalchemy` | `2.0.38` | Runtime | Engine, session factory, declarative models (`database.py`, `models.py`) |
| `pydantic[email]` | `2.10.6` | Runtime | Request contracts and bounds (`schemas.py`) |
| `jinja2` | `3.1.5` | Runtime | Template rendering for `GET /` (`app.py:14,18`) |
| `pytest` | `8.3.4` | Tests | Test collection and runner |
| `httpx` | `0.28.1` | Tests (also in the image) | Transport for `TestClient` |

Two extras are requested and both are load-bearing: `standard` on uvicorn decides how bytes reach the application, and `email` on pydantic is the only reason `EmailStr` validates at all. Nothing in the repository records a licence inventory, and the project itself ships no `LICENSE` file, so third-party licence obligations are unstated.

### 3.3.2 Transitive Dependencies and Resolution

Only the seven direct pins are recorded. Everything below them is resolved by pip at image-build time and is not captured anywhere in the tree.

| Declared by | Requirement | Consequence here |
|---|---|---|
| `fastapi==0.115.12` | `starlette>=0.40.0,<0.47.0` | The ASGI core that actually serves traffic is the one component left free to move inside a nine-release window |
| `fastapi==0.115.12` | `pydantic>=1.7.4,!=1.8,!=1.8.1,!=2.0.0,!=2.0.1,!=2.1.0,<3.0.0` | Satisfied by the direct pin; without it FastAPI could resolve a v1 release that `model_dump()` cannot run on |
| `fastapi==0.115.12` | `typing-extensions>=4.8.0` | Transitive, unpinned |
| `starlette` | `anyio>=3.6.2,<5` | Supplies the threadpool that runs every synchronous handler |
| `pydantic==2.10.6` | `pydantic-core==2.27.2` | Exact, controlled by pydantic itself, so the validation engine follows the pydantic pin |
| `pydantic[email]==2.10.6` | `email-validator>=2.0.0` | Unpinned; its own dependencies are not enumerated in the repository |
| `uvicorn==0.34.0` | `click>=7.0`, `h11>=0.8`, `typing_extensions>=4.0` (Python <3.11) | Unpinned; on Python 3.12 the last one is skipped by its marker |
| `uvicorn[standard]==0.34.0` | `httptools>=0.6.3`, `python-dotenv>=0.13`, `PyYAML>=5.1`, `watchfiles>=0.13`, `websockets>=10.4`, `uvloop>=0.14.0` (non-Windows), `colorama>=0.4` (Windows) | Six packages on Linux that the code never invokes, installed because of the extra |

Twenty distinct distributions are named by the metadata of the seven pins on a Linux build (twenty-one counting the Windows-only `colorama`), and further packages arrive beneath `email-validator` and `anyio`. None of that set is pinned, hashed or listed in the repository, which is why the manifest is reproducible at the level of the seven direct pins and only reproducible overall while the PyPI index itself is unchanged.

### 3.3.3 Registry, Pinning and Supply-Chain Posture

| Aspect | Current state | Consequence |
|---|---|---|
| Registry | Default PyPI index; `requirements.txt` sets no `--index-url`, `--extra-index-url` or `--trusted-host` | The build has one public upstream and no mirror, proxy or internal index |
| Pin style | Seven exact `==` pins, no ranges, no extras other than `standard` and `email` | Direct upgrade decisions are explicit and reviewable |
| Integrity | No `--require-hashes`, no hash-qualified entries, `pip install --no-cache-dir -r requirements.txt` only (`Dockerfile:4`) | Artifacts are trusted as served; a compromised or replaced release of an unpinned transitive package enters the image silently |
| Lock artefact | None: no `poetry.lock`, `Pipfile.lock`, `uv.lock`, `requirements.txt` output of `pip freeze`, or constraints file | Two builds of the same commit can install different `starlette`, `anyio`, `email-validator`, `httptools`, `uvloop` and `watchfiles` |
| Base image | `python:3.12-slim` on a mutable tag with no `@sha256` digest (`Dockerfile:1`) | The interpreter, the bundled `sqlite3` and the OS package set can change between builds |
| Image contents | `pip install` precedes `COPY . .`, with no `.dockerignore` and no dev/prod split | `pytest` and `httpx` ship to production along with `tests/`, `Dockerfile` and the cached `.pytest_cache` when present in the build context |
| Scanning and refresh | No Dependabot, Renovate, `pip-audit`, `safety` or CI configuration exists; the repository's history is two commits | No automated vulnerability signal and no mechanism that advances a pin; `fastapi 0.115.12` (2025-03-23), `pydantic 2.10.6` (2025-01-23) and `uvicorn 0.34.0` (2024-12-15) are upgraded only by hand |


## 3.4 Third-Party Services

The system calls no third-party service while serving a request. No HTTP client, SDK, webhook or endpoint configuration appears in any application module, and no environment variable is read anywhere in the tree. Identity is the one capability a hosted service would normally supply, and it is implemented in-process instead.

### 3.4.1 Service Category Assessment

| Category | Service used | Evidence | Consequence |
|---|---|---|---|
| Identity and authentication | None hosted. In-process PBKDF2-HMAC-SHA256, 16-byte `os.urandom` salt, 120 000 iterations, stored as `salt$digest` hex, compared with `hmac.compare_digest` | `security.py:3-14`; `app.py:28,35` | No sign-up, sign-in or token endpoint leaves the process; there is also no token, cookie or server-side session afterwards, so `POST /login` returns only `{"message", "user_id"}` (`app.py:37`) |
| Authorization | None | No `securitySchemes` in `/openapi.json`; `GET /orders/{order_id}` answered 200 anonymously | Every operation is anonymous by construction, including reads of other users' orders |
| Monitoring, APM, error tracking | None | No import of `logging`, `sentry_sdk`, OpenTelemetry, Prometheus, StatsD, New Relic or Datadog in any module | The only externally observable signal is `GET /health`, which reads no database (`app.py:20-22`) |
| Cloud platform services | None | No `boto3`, `google-cloud-*`, `azure-*` or other cloud SDK is imported by application code, and `requirements.txt` names none | No managed compute, queue, object store, email, SMS or secret manager is wired in |
| Payments | None | No payment SDK or webhook route exists; `total` is computed locally (`app.py:56`) | Settlement is out of scope of the running code |
| Analytics, search, messaging | None | No outbound request in application code; `static/app.js:5` is the only `fetch`, and it is same-origin | No telemetry leaves the process, and no webhook or event is emitted on any write |

### 3.4.2 External Touchpoints Outside the Request Path

| Touchpoint | When it is contacted | Detail | Evidence |
|---|---|---|---|
| PyPI (default index) | Image build | `pip install --no-cache-dir -r requirements.txt` resolves all seven pins and their unpinned transitives from the public index | `Dockerfile:4` |
| Container base-image registry | Image build | `python:3.12-slim` pulled by mutable tag, no `@sha256` digest | `Dockerfile:1` |
| `cdn.jsdelivr.net` | Browser, only when `/docs` or `/redoc` is opened | FastAPI's default documentation pages load the Swagger UI and ReDoc bundles from the CDN rather than from the image | Verified against the served pages; recorded in Section 2.4.3 |
| `fonts.googleapis.com` | Browser, only when `/redoc` is opened | Stylesheet referenced by the ReDoc page | As above |
| The operator's browser | Runtime | Same-origin `GET /products` issued by the click handler | `static/app.js:5` |

The claim of zero external dependencies therefore holds for the request path and for the application's own assets; the sole egress is the static front end of the two documentation pages, which no API call and no repository code causes.

### 3.4.3 Integration Requirements for Any Future Service

The tree lacks every prerequisite a drop-in third-party integration normally relies on, so each of the following would be new code rather than configuration.

| Missing prerequisite | Why it blocks a configuration-only integration | Evidence |
|---|---|---|
| Configuration surface | Nothing reads the environment: no `os.environ`, `getenv`, `python-dotenv` or settings class, and the database URL, host and port are literals | `database.py:4`, `Dockerfile:7`; absence checks over all modules |
| Credential injection point | The `Dockerfile` declares no `ENV` or `ARG` and no `USER`, so there is no defined place to pass or scope a secret | `Dockerfile:1-7` |
| Outbound HTTP client | No request library is used by application code; `httpx` is present only as the test transport | `requirements.txt:7`, `tests/*` |
| Failure visibility | With no logging, metrics or tracing, a slow or failing external call would surface only as a slow or failing endpoint | No logging or metrics import in any module |
| Identity to propagate | There is no token, claim or session to forward to a downstream service; a caller's identity is not established at all | `app.py:32-37` |
| Data-model place for provider identifiers | No external-subject column exists, and adding one requires a manual migration because `create_all` creates missing tables but never alters existing ones | `models.py:1-25`, `app.py:11` |
| Network policy assumptions | The image runs as root with all default capabilities and publishes `0.0.0.0:8000`, so egress and ingress are unrestricted by anything the repository states | `Dockerfile:1-7` |


## 3.5 Databases &amp; Storage

Persistence is one SQLite file opened through SQLAlchemy. There is no database server, no secondary store, no cache and no object storage in the system; the only other disk artefacts are the template and static files baked into the image.

### 3.5.1 Primary Data Store

| Attribute | Value | Evidence |
|---|---|---|
| Engine URL | `sqlite:///./shop.db` — a relative path, so the file follows the process working directory (`/app` in the image, the repository root in a local checkout) | `database.py:4` |
| Driver | SQLAlchemy's pysqlite dialect over the standard-library `sqlite3` module; no external driver package is pinned | `database.py:1,4`; `requirements.txt` |
| Engine runtime level | SQLite 3.45.1 as bundled with the Python 3.12.3 interpreter used to run the suite; it moves with the base image tag, not with `requirements.txt` | Observed in the interpreter |
| Thread flag | `connect_args={"check_same_thread": False}`, required because synchronous handlers run in the framework's threadpool and each opens its own session | `database.py:4`, `app.py:25` |
| Session factory | `sessionmaker(autocommit=False, autoflush=False, bind=engine)`, closed in `get_db`'s `finally` | `database.py:5,8-13` |
| Pooling | No pool class, size, timeout, `pool_pre_ping` or pragma listener is configured, so dialect defaults apply unchanged | `database.py:4-5` |
| Observed pragmas | `journal_mode = delete` (rollback journal, not WAL) and `foreign_keys = 0` | Runtime query, recorded in Section 2.4.1 |
| Access control | Filesystem permissions only: no database account, password, network listener or encryption at rest | `database.py:4` |

| Table | Columns | Constraints and indexes | Evidence |
|---|---|---|---|
| `users` | `id` Integer PK, `name` String(80) NOT NULL, `email` String(160) NOT NULL, `password_hash` String(256) NOT NULL | Unique index on `email` (the only uniqueness rule in the system); `index=True` on the primary key adds a second index beside the implicit one | `models.py:4-9` |
| `products` | `id` Integer PK, `name` String(120) NOT NULL, `price` Float NOT NULL, `stock` Integer NOT NULL default 0 | `index=True` on the primary key; `stock` has a column default that `ProductCreate` makes unreachable, since it requires the field | `models.py:11-16`, `schemas.py:8-11` |
| `orders` | `id` Integer PK, `user_id` Integer NOT NULL, `product_id` Integer NOT NULL, `quantity` Integer NOT NULL, `total` Float NOT NULL | Declared foreign keys to `users.id` and `products.id` that are not enforced while `foreign_keys = 0` | `models.py:18-24` |

### 3.5.2 Schema Management and Persistence Strategy

| Aspect | Behaviour | Evidence |
|---|---|---|
| DDL timing | `Base.metadata.create_all(bind=engine)` runs as an import side effect, so tables exist before the first request and before any test assertion; there is no startup hook, migration step or version table | `app.py:11` |
| Migration tooling | None: no Alembic directory, migration script, `schema_version` table or seed file exists in the tree | Absence checks over the repository |
| Initial data | None. The application starts with three empty tables; every row arrives through `POST /users`, `POST /products` or `POST /orders` | `app.py:24-58` |
| Write transaction shape | One `add` → `commit` → `refresh` per handler, with no explicit rollback, savepoint or retry; uncommitted work is discarded when `get_db` closes the session | `app.py:29,46,57`, `database.py:8-13` |
| Read shape | `query(...).filter(...).first()` and `query(...).order_by(Product.id).all()`; no joins, no eager loading, no `LIMIT`, no projection | `app.py:26,34,41,51-52,62` |
| Uniqueness enforcement | Delegated to the database's unique index on `users.email`; the handler's read-then-write check (`app.py:26-27`) is the friendly path, and a concurrent duplicate would raise an unhandled `IntegrityError` | `models.py:8`, `app.py:26-29` |
| Referential integrity | Declared in the model but unenforced by SQLite as configured, so it rests entirely on the two lookups in the order handler | `models.py:21-22`, `app.py:51-54` |
| Money | `price` and `total` are `Float`; the total is computed server-side and rounded once with `round(product.price * quantity, 2)` | `models.py:15,24`, `app.py:56` |
| Mutable inventory | `products.stock` is written on creation and never read, decremented or checked; it appears only in the column definition, the request schema and two test payloads | `models.py:16`, `schemas.py:11`, `app.py:49-58` |
| Auditability | No `created_at`, `updated_at`, soft-delete flag, status column or history table exists, so Order and User rows carry no temporal information | `models.py:1-25` |

### 3.5.3 Secondary Stores, Caching and File Storage

| Capability | Present | Detail |
|---|---|---|
| Cache (Redis, Memcached, in-process) | No | No client library, no decorator and no cache header anywhere; the only repeated read (`GET /products`) always hits SQLite |
| Session store | No | Sign-in creates no session, cookie or server-side record, so there is nothing to persist or expire (`app.py:32-37`) |
| Message broker or task queue | No | No Celery, RQ, Kafka or equivalent; there is no background worker and no scheduled job |
| Object or block storage | No | No S3, GCS or Azure Blob client is imported, and no upload route or `python-multipart` dependency exists |
| Search index, data warehouse, replica | No | Not referenced anywhere in the tree |
| Template files | Yes, from the image filesystem | `Jinja2Templates(directory="templates")` resolves `index.html` per request; no caching or auto-reload option is set (`app.py:14,18`) |
| Static assets | Yes, from the image filesystem | The `/static` mount serves `static/app.js` with Starlette's defaults; no cache-control policy, compression or CDN is configured (`app.py:13`) |
| Uploads and generated files | No | The application writes nothing to disk except the SQLite file and SQLite's own journal |

### 3.5.4 Storage Constraints and Operational Requirements

| Requirement | Detail | Evidence |
|---|---|---|
| Start from a stable working directory | Because the URL is relative, launching the process from a different directory silently creates a second, empty `shop.db`; `WORKDIR /app` is what makes the container's location deterministic | `database.py:4`, `Dockerfile:2` |
| Persistent volume for real deployments | The database lives inside the container filesystem, so without a mount at `/app` every restart loses all rows; the repository declares no volume, compose file or storage manifest | `database.py:4`, `Dockerfile:1-7` |
| Keep the database out of the build context | `COPY . .` copies the whole context and there is no `.dockerignore`, so a `shop.db` present at build time would be baked into the image | `Dockerfile:5` |
| Single-writer serialisation | A rollback journal with no WAL mode means one writer at a time; horizontal scaling is impossible because each replica would hold its own file | `database.py:4`; pragma observation |
| Backup and reset by file operation | Copying, restoring or deleting `shop.db` is the whole management toolkit; no script, admin route or snapshot mechanism exists | Absence checks over the repository |
| Manual migration on every model change | `create_all` creates missing tables but never alters existing ones, so a column change against a populated file diverges silently until a query fails | `app.py:11` |
| No retention or archival path | `users`, `products` and `orders` are append-only with no delete route, and the only indexes are the primary keys plus the unique email index | `models.py:1-25`, `app.py` |
| Unencrypted at rest, root-owned | Nothing configures encryption, and the image declares no `USER`, so the file is created by the root process | `Dockerfile:1-7`, `database.py:4` |


## 3.6 Development &amp; Deployment

Development is `pip install -r requirements.txt` followed by `pytest` and `uvicorn`; delivery is one `docker build` and one `docker run`. No pipeline, infrastructure definition or release process exists between the source and the running container.

### 3.6.1 Development Toolchain

| Tool | Version | Role | Configuration in the repository |
|---|---|---|---|
| CPython | 3.12 (from `python:3.12-slim`; 3.12.3 observed) | Interpreter for the service and the tests | Only the image tag; no `.python-version`, `requires-python` or toolchain file |
| pip | supplied by the base image | Installs the pinned set | `Dockerfile:4` |
| pytest | `8.3.4` | Test collection and execution | No `pytest.ini`, `pyproject.toml`, `setup.cfg` or `conftest.py`; the two modules are discovered from the repository root |
| httpx | `0.28.1` | Transport for `TestClient` | `requirements.txt:7` |
| Uvicorn | `0.34.0` | Local and container server | `Dockerfile:7` |

Nothing else is part of the toolchain: there is no linter or formatter (no `ruff`, `black`, `flake8` or `isort` configuration), no type checker (`mypy`/`pyright`), no pre-commit hook, no `Makefile`, `tox` or `nox` task runner, no coverage tool, no editor configuration and no repository-level `.gitignore` — the only ignore file in the tree is the one pytest generates inside `.pytest_cache/`.

The three commands the tree supports are the whole workflow:

```bash
pip install -r requirements.txt      # the same seven pins the image uses
pytest                               # must run from the repository root so "from app import app" resolves
uvicorn app:app --host 0.0.0.0 --port 8000   # the command the image runs
```

Both `pytest` and a local `uvicorn` start ultimately import `app.py`, which creates or opens `shop.db` in the current directory (`app.py:11`, `database.py:4`); running tests or the server therefore leaves a database file beside the sources.

### 3.6.2 Build System

| Aspect | Reality | Evidence |
|---|---|---|
| Packaging | None: no `setup.py`, `pyproject.toml`, `MANIFEST.in`, wheel or sdist. The application is not an installable distribution; modules are imported from the source tree by `uvicorn app:app` | Absence checks; `Dockerfile:7` |
| Build step | Dependency installation only: `pip install --no-cache-dir -r requirements.txt`, placed before `COPY . .` so the dependency layer survives source edits | `Dockerfile:3-5` |
| Artefact | The container image; there is no compiled, bundled or minified output, and no client-side build pipeline | `Dockerfile:1-7` |
| Version identity | Hardcoded literals: `FastAPI(title="Shop Demo API", version="1.0.0")` published in `/openapi.json`; no git tag, changelog or build number ties the image to a revision | `app.py:12`; no tags in the repository |

### 3.6.3 Containerization

The `Dockerfile` is seven instructions in a single stage, with no build arguments, environment variables, non-root user or health check.

| Instruction | Effect | Observation |
|---|---|---|
| `FROM python:3.12-slim` | Base image | Mutable tag, no digest pin; slim variant carries no compiler toolchain |
| `WORKDIR /app` | Working directory | Fixes both the import root for `app:app` and the location of `shop.db` |
| `COPY requirements.txt .` | Dependency manifest | Isolates the dependency layer from source changes |
| `RUN pip install --no-cache-dir -r requirements.txt` | Installs the seven pins | Site-wide install as root, no virtual environment; `pytest` and `httpx` included |
| `COPY . .` | Whole build context into `/app` | Unmasked by any `.dockerignore`, so `tests/`, `Dockerfile`, `.pytest_cache/` and any local `shop.db` would be copied in |
| `EXPOSE 8000` | Documentation metadata | Publishes nothing by itself; the port must be mapped at `docker run` |
| `CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]` | Entrypoint in exec form | Signals reach uvicorn directly; no `--workers`, `--reload`, TLS or proxy-header options, so the container is exactly one process |

Absent by omission: `USER` (the process runs as root), `HEALTHCHECK` (so `GET /health` is never consumed by the runtime), `ENV`/`ARG` (no build-time or runtime configuration), a multi-stage split that would keep `pytest` and `httpx` out of production, image labels, and any `.dockerignore`.

```mermaid
flowchart TB
  subgraph BuildTime["Build time"]
    Src["Build context<br/>12 tracked files, unmasked"]
    Pins["requirements.txt<br/>7 exact pins"]
    PipStep["pip install --no-cache-dir"]
    Reg[("PyPI default index")]
    Img["Image: python:3.12-slim + /app<br/>root user, no HEALTHCHECK"]
    Pins --> PipStep
    Reg --> PipStep
    PipStep --> Img
    Src --> Img
  end
  subgraph RunTime["Run time - one container, one process"]
    Cmd["CMD uvicorn app:app<br/>0.0.0.0:8000"]
    Proc["Uvicorn + FastAPI<br/>8 routes"]
    DbFile[("shop.db<br/>relative to /app")]
    Cmd --> Proc
    Proc --> DbFile
  end
  Operator["Operator<br/>docker build, docker run -p 8000:8000"] --> Src
  Img --> Cmd
```

### 3.6.4 CI/CD and Deployment Requirements

| Concern | Current state | Requirement this implies |
|---|---|---|
| Continuous integration | None: no `.github/workflows`, no other CI configuration, and the history is two commits ("Initial commit", "Add files via upload") | The three tests are run by hand; nothing prevents a broken commit from shipping |
| Continuous delivery and registry | None: no image push, no deployment job, no environment promotion | `docker build` and `docker run` are performed manually by an operator |
| Infrastructure as code | None: no Terraform, CloudFormation, Pulumi, Helm or Kubernetes manifests | Target infrastructure is external to the repository and undocumented |
| Configuration per environment | None: database URL, host and port are literals and no environment variable is read | The same image runs unchanged everywhere, which is why promotion needs no per-environment setup |
| Secrets | None required: no service credential, API key or TLS material is referenced | Deployment adds no secret store, but also has no mechanism to introduce one without code changes |
| Release identity | No tag, changelog or version stamp; `version="1.0.0"` is a literal in `app.py` | Image tags must be chosen by the operator and cannot be traced back to a revision automatically |
| Runtime prerequisites | A writable working directory for `shop.db`, port 8000 free, and a mounted volume if data must outlive the container; no outbound network needed for API traffic | A deployment without a volume at `/app` starts with empty tables on every restart |
| Health verification | `GET /health` returns `{"status": "ok"}` without touching the database, but the image declares no `HEALTHCHECK` | Liveness must be probed externally by the platform |
| Logging and telemetry pipeline | None: nothing is logged, exported or scraped | Failures are visible only as HTTP errors at the client |


## 3.7 Alignment with the Default Technology Stack

The specification's reference stack describes a multi-platform product on AWS; this repository is a single-process Python service in one container. The tables below record, per reference element, what the repository actually contains, so no reader mistakes a default for a decision made here.

### 3.7.1 Adopted Elements

| Reference element | Status | Evidence |
|---|---|---|
| Python (backend language) | Adopted — Python 3.12 for every server-side module and for the tests | `Dockerfile:1`; `app.py`, `database.py`, `models.py`, `schemas.py`, `security.py`, `tests/` |
| Docker (containerization) | Adopted — single-stage image built from a seven-instruction `Dockerfile` | `Dockerfile:1-7` |

### 3.7.2 Replaced or Absent Elements

| Reference element | Status in this repository | Evidence |
|---|---|---|
| Flask | Replaced by FastAPI 0.115.12 | No module imports `flask`; routing, dependency injection and validation come from `fastapi` (`app.py:1-14`) |
| MongoDB | Replaced by SQLite in one file, mapped through SQLAlchemy 2.0.38 | `database.py:4`, `models.py:1-25`; no Mongo client or connection string anywhere |
| Auth0 (authentication service) | Replaced by in-process PBKDF2-HMAC-SHA256 with a per-password salt and no session or token issuance | `security.py:3-14`, `app.py:32-37` |
| LangChain (AI framework) | Not applicable — the system contains no model call, prompt, embedding or vector store | No AI or LLM dependency in `requirements.txt` or in any import |
| AWS (cloud platform) | Absent — no cloud SDK, endpoint, region or credential reference | No `boto3`, `google-cloud-*` or `azure-*` import; no environment read anywhere |
| Terraform (infrastructure as code) | Absent — no `.tf` file exists | Repository file listing |
| GitHub Actions (CI/CD) | Absent — no `.github/workflows` and no other CI configuration; history is two manual commits | Repository file listing, `git log` |
| React with TypeScript, TailwindCSS | Absent — the front end is a four-line HTML5 page and a nine-line vanilla JavaScript file served from the image | `templates/index.html:1-4`, `static/app.js:1-9`; no `package.json`, `tsconfig.json`, npm lock file or stylesheet |
| React Native with TypeScript | Absent — no mobile project or mobile client | No JavaScript build tooling of any kind |
| Swift, Kotlin, Objective-C, ElectronJS | Absent — no native or desktop client, and the API is plain JSON over HTTP with no generated client SDK | Repository file listing; `app.py` |

### 3.7.3 Implications for This Specification

- The reference stack is a frame of comparison, not a description of the delivered system. Every replacement above is already implemented; the corresponding default item is not an unimplemented requirement.
- Adopting any absent item would be new development, not configuration, because the tree has no configuration surface, no secret injection point and no outbound HTTP client (Section 3.4.3).
- Two adoptions would be additive without touching application code — a CI workflow that runs `pytest` (the commands in Section 3.6.1) and an image-digest or lock-file discipline for the dependency set — while replacing SQLite with a networked database would remove the properties the current deployment and test design rely on: self-creating schema at import (`app.py:11`) and a store that needs no credentials.
- Any hosted identity provider would leave the current sign-in contract intact only if it preserved the response shape `{"message": "Login successful", "user_id": …}` (`app.py:37`), since that is what the code — and no test — actually depends on.


## 3.8 References

- `requirements.txt` - The seven exact pins (`fastapi==0.115.12`, `uvicorn[standard]==0.34.0`, `sqlalchemy==2.0.38`, `pydantic[email]==2.10.6`, `jinja2==3.1.5`, `pytest==8.3.4`, `httpx==0.28.1`), the two extras, and the absence of index URL, hashes, constraint includes and markers
- `Dockerfile` - Seven-instruction single-stage build: `python:3.12-slim` base, dependency layer before `COPY . .`, `EXPOSE 8000`, exec-form `uvicorn app:app` command, and the absence of `USER`, `HEALTHCHECK`, `ENV` and `ARG`
- `app.py` - FastAPI instance, `/static` mount, Jinja2 environment, `create_all` import side effect, the eight routes, `model_dump()` usage, synchronous handlers, and the login response shape
- `database.py` - `sqlite:///./shop.db` engine URL, `check_same_thread: False`, `sessionmaker(autocommit=False, autoflush=False)` and the `get_db` generator
- `models.py` - The `users`, `products`, `orders` tables, column types and lengths, the unique email index, declared foreign keys and the `stock` default
- `schemas.py` - Pydantic `UserCreate`, `ProductCreate`, `OrderCreate`, `EmailStr` and every `Field` bound
- `security.py` - Standard-library PBKDF2-HMAC-SHA256 hashing: 16-byte salt, 120 000 iterations, `salt$digest` encoding, `hmac.compare_digest` verification
- `static/app.js` - The nine-line browser client: `fetch("/products")`, `JSON.stringify`, `textContent` writes, no framework or module system
- `templates/index.html` - The four-line HTML5 page, `#load`/`#output` identifiers, `/static/app.js` reference and the UTF-8 declaration
- `tests/test_api.py` - `TestClient` construction, `/health` contract and the 422 product-validation assertion
- `tests/test_e2e.py` - The registration-to-retrieval workflow, `uuid`-derived email, and the 99.98 total assertion
- `README.md` - Ten-byte stub (`# PIT_7651`): no feature, stack or setup documentation
- `static/` - Contains only `app.js`; no package manifest, bundle or third-party asset
- `templates/` - Contains only `index.html`; no layout, partial, macro or stylesheet
- `tests/` - Contains only the two pytest modules; no `conftest.py`, fixtures, mocking or test configuration
- `.pytest_cache/` - Untracked pytest artefact, the only ignore file in the tree and part of the unmasked Docker build context
- [web] https://raw.githubusercontent.com/Kludex/uvicorn/0.34.0/pyproject.toml and https://pypi.org/pypi/uvicorn/0.34.0/json - Confirmed the `standard` extra contents (httptools, python-dotenv, PyYAML, uvloop, watchfiles, websockets, colorama), base dependencies (click, h11) and `requires-python >=3.9`
- [web] https://raw.githubusercontent.com/pydantic/pydantic/v2.10.6/pyproject.toml and https://pypi.org/pypi/pydantic/2.10.6/json - Confirmed the `email` extra (`email-validator>=2.0.0`) and the `pydantic-core==2.27.2` pin
- [web] https://raw.githubusercontent.com/fastapi/fastapi/0.115.12/pyproject.toml and https://pypi.org/pypi/fastapi/0.115.12/json - Confirmed `starlette>=0.40.0,<0.47.0`, `pydantic<3.0.0`, `typing-extensions>=4.8.0` and `requires-python >=3.8`
- [web] https://raw.githubusercontent.com/Kludex/starlette/0.46.2/pyproject.toml, /0.45.0/pyproject.toml, /0.40.0/pyproject.toml and https://starlette.dev/release-notes - Confirmed `anyio>=3.6.2,<5` for 0.45.2+ and the Python 3.9 floor introduced in Starlette 0.45.0
- [web] PyPI release metadata for uvicorn 0.34.0 (2024-12-15), pydantic 2.10.6 (2025-01-23) and fastapi 0.115.12 (2025-03-23) - Dates used in the dependency-refresh assessment


# 4. Process Flowchart

## 4.1 System Workflows

Every workflow in this repository is a single HTTP request. Each request enters through `uvicorn`, is matched to one of the eight route handlers declared in `app.py:16-64`, receives one request-scoped SQLAlchemy session, performs at most two queries plus one commit, and returns a JSON or HTML response. No workflow spans multiple requests, holds server-side session state between them, waits on another system, or continues after the response is sent. A grep for `@app.` across every Python file returns exactly eight decorators, so the workflow set below is complete rather than representative.

Three boundaries enclose that work, and every later diagram in this section draws them the same way:

| Boundary | Inside | Crossing mechanism | Evidence |
|---|---|---|---|
| Client boundary | Human visitor's browser, scripted API consumer, the pytest suite, an orchestrator probe | HTTP over port 8000, or an in-process ASGI call from `TestClient` | `Dockerfile:6-7`; `tests/test_api.py:4`, `tests/test_e2e.py:5` |
| Application boundary | FastAPI router, Pydantic validation, the `get_db` dependency, the eight handlers, `security.py`, Jinja2 and `StaticFiles` | Function calls within one Python process | `app.py:11-14` |
| Persistence boundary | The single SQLite file `./shop.db`, resolved against the process working directory | SQLAlchemy `Session` over the standard-library `sqlite3` driver | `database.py:4-13` |

| Actor | Touchpoint | What the actor can do | Evidence |
|---|---|---|---|
| Human visitor | `GET /`, then the `#load` button | Render the landing page and load the catalogue as inert text | `templates/index.html:4`, `static/app.js:1-9` |
| API consumer | The six data routes | Register, sign in, publish, browse, order, retrieve | `app.py:24-64` |
| Automated test suite | `TestClient(app)`, sharing the app object in-process | Exercise the journey of `tests/test_e2e.py:7-19` and two assertions in `tests/test_api.py` | `tests/test_api.py:4`, `tests/test_e2e.py:5` |
| Documentation reader | `/openapi.json`, `/docs`, `/redoc` | Read the generated contract and try operations | `app.py:12`; Section 2.2 (F-011-RQ-001 to F-011-RQ-002) |
| Orchestrator or probe | `GET /health` | Read a constant liveness object | `app.py:20-22` |

Two properties of that actor table govern every flow that follows. First, no actor is authenticated: none of the eight routes declares a security dependency, and the generated OpenAPI document publishes no `securitySchemes` (F-011-RQ-003). Second, the browser is a read-only participant — `static/app.js:5` performs a single `fetch("/products")` and never posts, so registration, publication and ordering are reachable only by a scripted client.


### 4.1.1 Core Business Processes

Seven processes make up the workflow surface: registration, credential verification, product publication, catalogue browsing, order placement, order retrieval, and the two stateless deliveries (landing page and health probe). Each is a single request, and the only cross-request journey the repository itself documents is the purchase sequence asserted by `tests/test_e2e.py:7-19`.

#### End-to-End Buyer Journey

This is the canonical flow: four state-changing calls followed by one read-back, executed in one test session against a real SQLite file.

| Step | Call | What the system does | Asserted outcome | Evidence |
|---|---|---|---|---|
| 1 | Prepare | Generates a collision-proof address `buyer-<8 hex>@example.com` so a rerun cannot hit the 409 duplicate path | — | `tests/test_e2e.py:8` |
| 2 | `POST /users` | Validates, hashes the password with a fresh salt, inserts and commits the `users` row | `201`; returns `id` | `tests/test_e2e.py:9-11` |
| 3 | `POST /login` | Looks up by email and verifies the hash written in step 2 | `200` | `tests/test_e2e.py:12-13` |
| 4 | `POST /products` | Validates bounds, inserts the catalogue row | `201`; returns `id` | `tests/test_e2e.py:14-15` |
| 5 | `POST /orders` | Resolves user and product, prices the order from stored catalogue state, inserts and commits | `201` | `tests/test_e2e.py:16-17` |
| 6 | Verify price | Compares the returned total with 2 × 49.99 | `total == 99.98` | `tests/test_e2e.py:18` |
| 7 | `GET /orders/{id}` | Reads the committed row back by primary key | `200` | `tests/test_e2e.py:19` |
| 8 | Finish | Nothing is deleted or reset; the rows persist for the rest of the session | — | No teardown or fixture exists in `tests/` |

The journey carries no credential between steps: step 3 returns a `user_id`, and step 5 re-supplies that identifier in the request body rather than proving it. Identity therefore does not accumulate anywhere in the flow, and a caller who skipped step 3 entirely would obtain the same order.

#### Process Steps by Route

**Registration — `POST /users`** (F-003; shape in Figure 4.4.2)

| # | Step | Decision or side effect | Evidence |
|---|---|---|---|
| 1 | Router matches `POST /users`, advertising `201` | — | `app.py:24` |
| 2 | Pydantic validates `UserCreate`: name 2–80, parseable email, password 8–128 | Fail → `422`, handler never entered, no row written | `schemas.py:3-6` |
| 3 | `get_db` yields a session; `finally` closes it | — | `database.py:8-13` |
| 4 | `SELECT users WHERE email = :email` | Row found → `409 "Email already registered"` | `app.py:26-27` |
| 5 | `hash_password`: 16-byte `os.urandom` salt, PBKDF2-HMAC-SHA256 120 000 iterations, stored as `salt_hex$digest_hex` | — | `security.py:3-6` |
| 6 | `add`, `commit`, `refresh` | The only write in the process; `refresh` populates the generated `id` | `app.py:29` |
| 7 | Respond `201 {id, name, email}` | The hash never leaves the server | `app.py:30` |

**Credential verification — `POST /login`** (F-004)

| # | Step | Decision or side effect | Evidence |
|---|---|---|---|
| 1 | Body validated as `UserCreate`, the registration model | Missing `name` or a password under 8 characters → `422`, never a `401` | `app.py:33`; F-004-RQ-004 |
| 2 | `SELECT users WHERE email = :email` | No row → `401 "Invalid credentials"` with no hashing performed | `app.py:34-35` |
| 3 | `verify_password`: recompute PBKDF2, `hmac.compare_digest`; malformed stored value returns `False` | Mismatch → the same `401 "Invalid credentials"` | `security.py:8-14`, `app.py:35-36` |
| 4 | Respond `200 {message, user_id}` | No token, cookie or session row is created | `app.py:37`; F-004-RQ-003 |

**Product publication — `POST /products`** (F-005)

| # | Step | Decision or side effect | Evidence |
|---|---|---|---|
| 1 | Validate `ProductCreate`: name 2–120, price > 0, stock ≥ 0, all required | Fail → `422` naming the field; the test at `tests/test_api.py:9-11` pins the `price: -1` case | `schemas.py:8-11` |
| 2 | Construct `Product(**payload.model_dump())` | Unknown payload keys are dropped, not persisted | `app.py:45`; F-005-RQ-005 |
| 3 | `add`, `commit`, `refresh` | No duplicate-name check, no auth, no approval step exists before the write | `app.py:46` |
| 4 | Respond `201` with the stored product | — | `app.py:47` |

**Catalogue browsing — `GET /` then `GET /products`** (F-009, F-010, F-006; shape in Figure 4.4.5)

| # | Step | Decision or side effect | Evidence |
|---|---|---|---|
| 1 | `GET /` renders `index.html`; `#output` shows the placeholder `Click to load products.` | No Jinja2 expression is evaluated; the page is static | `app.py:16-18`, `templates/index.html:4` |
| 2 | The page requests `/static/app.js` through the mount registered at `app.py:13` | — | `templates/index.html:4` |
| 3 | Click on `#load` writes `Loading...` | Nothing is fetched on page load | `static/app.js:1-3` |
| 4 | `fetch("/products")` | Non-2xx throws `HTTP <status>` from the guard at `static/app.js:6` | `static/app.js:5-6` |
| 5 | Handler runs `SELECT products ORDER BY id`, unpaginated | An empty catalogue is `200 []`; undeclared query parameters are ignored | `app.py:39-41`; F-006-RQ-003, F-006-RQ-004 |
| 6 | Response body is written into `#output` via `textContent` at two-space indentation | Any thrown error renders `Unable to load products: <message>` | `static/app.js:7-8` |

**Order placement — `POST /orders`** (F-007; shape in Figure 4.4.6)

| # | Step | Decision or side effect | Evidence |
|---|---|---|---|
| 1 | Validate `OrderCreate`: `user_id` int, `product_id` int, `quantity` ≥ 1 | `quantity: 0` → `422`; no upper bound is enforced | `schemas.py:13-16` |
| 2 | `SELECT users WHERE id = :user_id` then `SELECT products WHERE id = :product_id` — both execute before either result is inspected | — | `app.py:51-52` |
| 3 | Evaluate the user result | Missing → `404 "User not found"`, which therefore wins when both references are unknown | `app.py:53`; F-007-RQ-003 |
| 4 | Evaluate the product result | Missing → `404 "Product not found"` | `app.py:54` |
| 5 | `total = round(product.price * quantity, 2)` from the stored price | A client-supplied `total` is never read | `app.py:55-56`; F-007-RQ-002 |
| 6 | `add`, `commit`, `refresh` | `stock` is neither read nor decremented; no reservation, idempotency key or ownership check exists | `app.py:57`; F-007-RQ-006 |
| 7 | Respond `201` with the order object | Immediately retrievable by `id` | `app.py:58` |

**Order retrieval — `GET /orders/{order_id}`** (F-008; shape in Figure 4.4.7)

| # | Step | Decision or side effect | Evidence |
|---|---|---|---|
| 1 | Path segment coerced to `int` | Non-integer → `422 int_parsing` | `app.py:61`; F-008-RQ-003 |
| 2 | `SELECT orders WHERE id = :order_id` | Absent → `404 "Order not found"` | `app.py:62-63` |
| 3 | Respond `200` with the order | The caller's identity is never compared with `order.user_id` | `app.py:64`; F-008-RQ-004 |

**Stateless deliveries — `GET /health`, `GET /`** (F-002, F-009; shape in Figure 4.4.8)

| # | Step | Decision or side effect | Evidence |
|---|---|---|---|
| 1 | `GET /health` returns the dict literal `{"status": "ok"}` | No `Depends(get_db)`, no query, no file access | `app.py:20-22` |
| 2 | `GET /` returns `index.html` as `HTMLResponse` | No database access; the `request` value in the render context is never used | `app.py:16-18` |

#### Decision-Point Register

Every branch in the repository, in the order a request meets them.

| ID | Decision | Predicate | Outcome when true | Outcome when false | Evidence |
|---|---|---|---|---|---|
| D-01 | Route and method match a declared handler? | Starlette router | Handler runs | `405 Method Not Allowed` (`GET /orders`); `404` for an undeclared path | Verified per F-008-RQ-001 note; Section 2.2.9 |
| D-02 | Request body satisfies the Pydantic model? | Model validation | Continue | `422` with a field-named `detail`, before any handler code | `schemas.py:3-16`; `tests/test_api.py:9-11` |
| D-03 | Path segment parses as an integer? | `order_id: int` | Continue | `422 int_parsing` | `app.py:61` |
| D-04 | Email already registered? | `db.query(User).filter(...).first()` truthy | `409 "Email already registered"` | Continue to hashing | `app.py:26-27` |
| D-05 | Login: user row found? | `not user` | `401 "Invalid credentials"`, no hashing | Continue to verification | `app.py:34-35` |
| D-06 | Login: password matches stored hash? | `verify_password(...)` | `200` with `user_id` | Same `401 "Invalid credentials"` | `app.py:35-36` |
| D-07 | Order: referenced user exists? | `not user` after the first query | `404 "User not found"` | Continue | `app.py:53` |
| D-08 | Order: referenced product exists? | `not product` | `404 "Product not found"` | Continue to pricing | `app.py:54` |
| D-09 | Order id found on retrieval? | `not order` | `404 "Order not found"` | `200` with the order | `app.py:63` |
| D-10 | Browser: response status 2xx? | `!response.ok` | Parse and render JSON | Throw `HTTP <status>`, render the failure string | `static/app.js:6` |
| D-11 | Browser: any error thrown? | `catch` block | Render `Unable to load products: <message>` | — | `static/app.js:8` |

No decision point in the register tests a permission, a stock level, an ownership claim, a rate limit or a duplicate order. D-02 through D-09 are the complete set of server-side branches, and D-01 plus the framework validators account for the rest.

#### Error Handling Paths

| Failure | Status and body | Where it originates | Recovery left open to the caller |
|---|---|---|---|
| Malformed or out-of-range body | `422` with the FastAPI validation envelope | Pydantic, before handler entry | Correct the field and resend; no state changed |
| Duplicate email | `409 {"detail": "Email already registered"}` | `app.py:27` | Register a different address; the existing account is untouched |
| Unknown email or wrong password | `401 {"detail": "Invalid credentials"}` — one message for both | `app.py:36` | None; the response does not distinguish the cases |
| Unknown user or product on ordering | `404` with the distinguishing detail | `app.py:53-54` | Create the missing row, then resend |
| Unknown order | `404 {"detail": "Order not found"}` | `app.py:63` | None |
| Wrong method or undeclared path | `405` or `404` from the router | Starlette | Use a declared route |
| Malformed stored password hash | Treated as a failed verification, surfacing as the ordinary `401` | `security.py:13-14` | None; the row must be repaired out of band |
| Database write conflict or lock | `500` with no application-level detail — no handler in `app.py` catches an exception, and no `rollback` exists in the tree | `db.commit()` at `app.py:29`, `46`, `57` | Retry the request; nothing is retried automatically |

The two behaviours worth noting in a flowchart review: the login short-circuit at `app.py:35` means an unknown address returns **without** paying the 120 000-iteration hash, so the two indistinguishable `401` bodies are not indistinguishable in cost (Section 4.2.2); and the read-then-write duplicate check has no lock, so two concurrent registrations for one address both pass D-04 and the second `commit()` fails on the unique index as an uncaught `500`.


### 4.1.2 Integration Workflows

The system integrates with exactly two things: an HTTP client and a SQLite file. There is no outbound call from any handler — `app.py` imports only the framework, the ORM, and the project's own modules (`app.py:1-9`), and none of the five sibling modules imports a client library (`database.py:1-2`, `models.py:1-2`, `schemas.py:1`, `security.py:1`). The sequence diagrams for both integrations are Figures 4.4.9 and 4.4.10.

#### Data Flow Between Systems

| Hop | Payload | Direction | Transformation applied at the hop | Evidence |
|---|---|---|---|---|
| Browser → API | `GET /products`, no parameters | Request | None; the URL is a literal | `static/app.js:5` |
| API → Browser | JSON array of `{id, name, price, stock}` | Response | ORM objects serialized by FastAPI with no response model, so the field set follows the mapped class | `app.py:39-41`, `models.py:11-16` |
| Browser DOM | The same array, re-serialized at two-space indentation | In-process | `JSON.stringify(payload, null, 2)` written through `textContent`, so the payload is inert text | `static/app.js:7` |
| Client → API (registration) | `{name, email, password}` | Request | Password replaced by a 97-character `salt_hex$digest_hex` value before storage; the plaintext is never persisted | `app.py:28`, `security.py:3-6` |
| Client → API (ordering) | `{user_id, product_id, quantity}` | Request | `total` is computed server-side from the stored `products.price`; client-side price or total values are discarded | `app.py:55-56` |
| API → Store | One `INSERT` per successful write, one `SELECT` per read | Query | Parameterized ORM queries through SQLAlchemy; no raw SQL appears in the tree | `app.py:26`, `41`, `51-52`, `62` |
| Store → API | Rows mapped to `User`, `Product`, `Order` instances | Response | Server-generated `id` read back by `refresh()` after commit | `app.py:29`, `46`, `57` |

Two reference-integrity implications follow from the persistence hop. The `orders` table declares foreign keys to `users` and `products` (`models.py:21-22`), but the connection reports `PRAGMA foreign_keys = 0` and a probe insert referencing user 999 and product 999 succeeded, so referential integrity is enforced only by D-07 and D-08 in the handler — nothing at the storage tier backs them up. And because `total` is a binary `Float` (`models.py:24`), the two-decimal rounding at `app.py:56` is the only quantization step in the flow.

#### API Interactions

| Operation | Route | Request contract | Success | Consumers in the tree |
|---|---|---|---|---|
| Landing page | `GET /` | None | `200 text/html` | Human visitor | 
| Liveness | `GET /health` | None | `200 {"status": "ok"}` | Probe, `tests/test_api.py:6-7` |
| Register | `POST /users` | `UserCreate` | `201 {id, name, email}` | `tests/test_e2e.py:9` |
| Sign in | `POST /login` | `UserCreate` (reused) | `200 {message, user_id}` | `tests/test_e2e.py:12` |
| Browse | `GET /products` | None declared | `200` array | `static/app.js:5` |
| Publish | `POST /products` | `ProductCreate` | `201` product | `tests/test_e2e.py:14`, `tests/test_api.py:10` |
| Order | `POST /orders` | `OrderCreate` | `201` order | `tests/test_e2e.py:16` |
| Retrieve | `GET /orders/{order_id}` | Integer path segment | `200` order | `tests/test_e2e.py:19` |

Three interaction properties hold across the table: every route is anonymous (F-011-RQ-003), no route declares a response model so no contract is enforced on the way out, and no route accepts a header or a cookie that changes behaviour — the only header the framework reads is `content-type` to decide JSON parsing. The generated contract at `/openapi.json` describes seven paths carrying those eight operations; `/docs` and `/redoc` render it, and both fetch their scripts from `cdn.jsdelivr.net` (`/redoc` additionally from `fonts.googleapis.com`), which is a browser-side integration the server itself never performs (F-011).

#### Event Processing Flows

None exist. A search of every Python, JavaScript, HTML and Docker file returns zero occurrences of `queue`, `celery`, `webhook`, `BackgroundTask`, `background`, `schedul`, `cron`, `on_event`, `startup` or `shutdown`. The consequences are concrete and worth stating in a flow review:

- Creating an order emits nothing. No consumer, audit trail, notification or downstream system can learn that an order was placed, because the only observer of the commit at `app.py:57` is the HTTP response.
- The application registers no startup or shutdown hook; the only import-time work is `Base.metadata.create_all(bind=engine)` at `app.py:11` plus the `/static` mount and template environment at `app.py:13-14`.
- Handlers are declared with `def`, not `async def`, so FastAPI dispatches each one to a worker thread and the request is finished when the thread returns. There is no deferred continuation after the response.

#### Batch Processing Sequences

None exist. There is no scheduler, no worker process, no migration runner and no seed script; `Dockerfile:7` starts a single `uvicorn` command with no `--workers` flag, so one process serves every request. The only sequences that resemble a batch are:

| Sequence | Trigger | Steps | Evidence |
|---|---|---|---|
| Schema bootstrap | Process import | Import `app.py` → build engine → `create_all` issues `CREATE TABLE` for each absent table and its indexes → router becomes reachable | `app.py:11`, `database.py:4-6` |
| Store reset (manual, out of band) | Operator action | Stop the process → delete `shop.db` → restart → bootstrap recreates empty tables | `database.py:4`; no migration tooling in the tree |
| Test-suite sweep | `pytest` | Collect two modules → each builds one module-level `TestClient(app)` → run three tests in one process against the same database file | `tests/test_api.py:4`, `tests/test_e2e.py:5` |

Because the bootstrap step only creates tables that are absent, a restart against an existing file preserves rows but does not reconcile a changed column definition — `create_all` never alters a table, and no Alembic directory exists to do it.


## 4.2 Flowchart Requirements

Every diagram in Section 4.4 uses one notation, so that a reader can compare flows without re-learning symbols. The shapes below are Mermaid primitives and carry these fixed meanings:

| Symbol | Mermaid form | Means in this specification | Example |
|---|---|---|---|
| Stadium | `(["label"])` | Start or end point — an HTTP request entering, or a response leaving | `POST /users` at the start of Figure 4.4.2; `201` at its end |
| Rectangle | `["label"]` | Process step performed by one named component | `hash_password` in Figure 4.4.2 |
| Diamond | `{"label"}` | Decision point whose identifier matches the register in Section 4.1.1 | D-04 in Figure 4.4.2 |
| Cylinder | `[("label")]` | Data store, drawn only inside the persistence boundary | `shop.db` in Figure 4.4.1 |
| Subgraph | `subgraph Name["label"] … end` | System boundary or swim lane; the label names the actor or tier | `Actors`, `App`, `Data` in Figure 4.4.1 |
| Solid arrow | `-->` | Control flow taken on the documented path | — |
| Labelled arrow | `-->|"text"|` | The guard condition, quoted so punctuation cannot break parsing | `-->|"no"|` from a validation diamond |
| Dotted arrow | `-.->` | A failure path that is not part of normal control flow, such as an uncaught exception | The `IntegrityError` edge in Figure 4.4.2 |
| Participant | `participant X as Label` | An actor, tier or component in a sequence diagram | Figure 4.4.9 |
| State | `stateDiagram-v2` transition | A lifecycle state with the event that causes the transition | Figure 4.4.12 |

Four rules apply to every diagram in this section. Each diagram carries at least one explicit start and one explicit end node; every diamond is labelled with a D-identifier from Section 4.1.1 or with a client-side decision (D-10, D-11); every failure path terminates in a node that states the HTTP status and the literal `detail` string the caller receives; and no diagram shows a component, queue, cache or retry that the repository does not contain.


### 4.2.1 Workflow Element Requirements

Each of the seven workflows is drawn with the same nine elements, so that a missing element is itself a finding. The table records what each element must show and where the repository supplies it.

| Element | Requirement | What the repository supplies |
|---|---|---|
| Start point | The request line exactly as the router matches it, including method and path template | Eight routes, `app.py:16-64` |
| Process steps | One node per component action, named by the function it performs | Validation in Pydantic, session acquisition in `get_db`, queries and commits in the handler, hashing in `security.py` |
| Decision diamonds | Every branch from the register in Section 4.1.1, labelled D-01 to D-11 | Server decisions D-02 to D-09; framework decisions D-01, D-03; client decisions D-10, D-11 |
| System boundaries | The client, application and persistence tiers, plus the thread boundary the framework crosses for sync handlers | `app.py:1-14`, `database.py:4-13`; handlers declared `def` |
| User touchpoints | Every human interaction, at the point in the flow it occurs | Two only: page load and the `#load` click (`templates/index.html:4`, `static/app.js:1`) |
| Error states | Every refusal with its status and literal `detail`, drawn as a terminal node | `422`, `405`, `404`, `409`, `401`, `500` — see Section 4.2.2 |
| Recovery paths | What the caller can do next, or the explicit statement that nothing is offered | Section 4.2.2 recovery column |
| Timing constraints | Where a wall-clock or iteration cost changes the shape of the flow | PBKDF2 at 120 000 iterations, SQLite busy timeout, absent request timeout — Section 4.2.2 |
| End points | The success response body's key set, not just its status | `{id, name, email}`, `{id, name, price, stock}`, `{id, user_id, product_id, quantity, total}`, `{message, user_id}`, `{"status": "ok"}` |

#### Element Coverage by Workflow

| Workflow | Figure | Start | Success end | Decision points | Boundary crossings | User touchpoint |
|---|---|---|---|---|---|---|
| Health probe (F-002) | 4.4.8 | `GET /health` | `200 {"status":"ok"}` | D-01 only | Client → application; no persistence | None |
| Registration (F-003) | 4.4.2 | `POST /users` | `201 {id, name, email}` | D-01, D-02, D-04 | Client → application → persistence | None |
| Sign-in (F-004) | 4.4.3 | `POST /login` | `200 {message, user_id}` | D-01, D-02, D-05, D-06 | Client → application → persistence | None |
| Publication (F-005) | 4.4.4 | `POST /products` | `201` product | D-01, D-02 | Client → application → persistence | None |
| Browsing (F-006, F-009, F-010) | 4.4.5 | `GET /` | `200` array rendered as text | D-01, D-10, D-11 | Client → application → persistence, then response → DOM | Page load and `#load` click |
| Ordering (F-007) | 4.4.6 | `POST /orders` | `201` order | D-01, D-02, D-07, D-08 | Client → application → persistence | None |
| Retrieval (F-008) | 4.4.7 | `GET /orders/{order_id}` | `200` order | D-01, D-03, D-09 | Client → application → persistence | None |

The matrix exposes a shape that matters for a reviewer: five of the seven workflows are complete when the commit returns, because nothing observes the write afterwards. Only browsing has a user touchpoint, and only browsing crosses back into a rendering surface. No workflow crosses a network boundary beyond the single hop into the process.

#### Boundary and Lane Definitions

| Lane | Contents | Why the boundary sits there |
|---|---|---|
| Client | Browser at `/`, `fetch("/products")`, `TestClient(app)`, `curl` | The only place a credential or a user gesture could exist; no credential is ever produced |
| Application | Router, Pydantic models, `get_db`, handlers, `security.py`, Jinja2, `StaticFiles` | Everything runs in one Python process with no network egress from handler code |
| Persistence | `shop.db` reached through one SQLAlchemy `Session` per request | The only durable state; the file's path resolves against the process working directory (`database.py:4`) |

A fourth lane, "worker thread", is drawn only where it changes behaviour: handlers are declared with `def` (`app.py:17`, `21`, `25`, `33`, `40`, `44`, `50`, `61`), so FastAPI runs each in a thread from its worker pool, which is why the engine is built with `connect_args={"check_same_thread": False}` (`database.py:4`) and why one process can serve concurrent requests against a single connection-per-session model.


### 4.2.2 Error States, Recovery Paths and Timing Constraints

#### Error States

| State | Trigger | Status and body | Terminal? | Recovery path offered | Evidence |
|---|---|---|---|---|---|
| E-01 Route miss | Undeclared path, or a declared path with an undeclared method | `404`, or `405 Method Not Allowed` for `GET /orders` | Yes | Call a declared operation | Starlette router; Section 2.2.9 |
| E-02 Body invalid | `UserCreate`, `ProductCreate` or `OrderCreate` bound violated | `422` with a `detail` array naming each offending field | Yes, before handler entry | Correct the field, resend; no state changed | `schemas.py:3-16`; `tests/test_api.py:9-11` |
| E-03 Path invalid | `order_id` is not an integer | `422`, `type: int_parsing` | Yes | Supply an integer identifier | `app.py:61` |
| E-04 Duplicate email | An `users` row already holds the address | `409 {"detail": "Email already registered"}` | Yes | Use another address; the existing row is untouched | `app.py:27` |
| E-05 Bad credentials | Unknown email, or a password that fails verification | `401 {"detail": "Invalid credentials"}` — identical for both | Yes | None; the response does not disclose which case occurred | `app.py:35-36` |
| E-06 Unknown user on order | No `users` row for `payload.user_id` | `404 {"detail": "User not found"}` | Yes, and it pre-empts E-07 | Register the user, resend | `app.py:53` |
| E-07 Unknown product on order | No `products` row for `payload.product_id` | `404 {"detail": "Product not found"}` | Yes | Publish the product, resend | `app.py:54` |
| E-08 Unknown order | No `orders` row for the identifier | `404 {"detail": "Order not found"}` | Yes | None | `app.py:63` |
| E-09 Corrupt stored hash | Stored value has no `$` separator or non-hex salt | Surfaces as E-05 | Yes | Repair the row out of band | `security.py:9-14` |
| E-10 Write conflict | Duplicate email committed concurrently, or a locked database | `500` with no application-level detail | Yes | Retry; nothing is retried automatically | `app.py:29`, `46`, `57`; no `except` in `app.py` |
| E-11 Client-visible failure | Non-2xx answer, network failure or unparsable JSON in the browser | Output text reads `Unable to load products: HTTP <status>` or `Unable to load products: <message>` | No — the page stays interactive | Click again; the handler holds no state | `static/app.js:6-8` |

E-10 is the only state with no handler in the request path: `app.py` contains no `try`, no `except` and no `rollback`, and the sole `try/except` outside it is the malformed-hash guard at `security.py:9-14`. Every other error state is an explicit `HTTPException` or a framework validator.

#### Recovery Procedures

| Situation | Procedure a caller or operator can follow | Automated assistance |
|---|---|---|
| Any `4xx` | Correct the request and resend; no partial state was written, because commits happen only after every check passes | None |
| E-10 write conflict | Resend the identical request; SQLite serializes the retry after the competing transaction ends | None — no backoff, no idempotency key, so a resent `POST /orders` would create a second order if the first attempt actually committed |
| Lost or inconsistent schema | Stop the process, delete `shop.db`, restart; import-time `create_all` recreates empty tables (`app.py:11`) | None; no migration tool exists, and `create_all` never alters an existing table |
| Corrupt password hash | Rewrite the row through a registration of the same address, or repair the value directly in the file | None |
| Browser panel showing a failure string | Click `#load` again | None; the script has no retry, timeout or cancellation |

#### Timing and SLA Constraints

The repository states no service-level target. `README.md` is a 10-byte title (`# PIT_7651`), `Dockerfile:1-7` declares no `HEALTHCHECK`, and no configuration file or environment variable exists to hold a threshold, so the only availability signal the system publishes is the constant body of `GET /health`. The timing facts that do constrain the flows are all in code or framework defaults:

| Constraint | Value | Where it comes from | Effect on the flow |
|---|---|---|---|
| Password derivation cost | PBKDF2-HMAC-SHA256, 120 000 iterations per hash and per verification | `security.py:5`, `security.py:11` | Every registration and every matched login pays one full derivation on a worker thread; it is the dominant cost in both flows |
| Login cost asymmetry | An unknown email returns at `app.py:35` **without** running PBKDF2, because `not user` short-circuits the `or`; a wrong password for a known email runs the full derivation | `app.py:35` | The two identical `401` bodies are not identical in latency, so response time distinguishes "address not registered" from "wrong password" — a refinement of the cost claim recorded in Section 2.2.5 |
| Salt randomness | 16 bytes from `os.urandom` per hash | `security.py:4` | Two registrations of one password never share a stored value; no shared secret or cache is involved |
| SQLite lock wait | 5 000 ms busy timeout, the driver default, since no pragma overrides it | `database.py:4`; `PRAGMA busy_timeout` verified as 5000 | A writer blocked by another writer waits up to five seconds, then raises an error that surfaces as E-10 |
| Write serialization | `journal_mode = delete` (rollback journal), verified | `database.py:4`; `PRAGMA journal_mode` verified | One committing writer at a time; readers and writers contend for the same file |
| Worker process count | One `uvicorn` process, no `--workers` flag | `Dockerfile:7` | All concurrency, including thread-pool dispatch for sync handlers, lives in a single process |
| Request timeout | None configured in code or in the `CMD` | No `timeout` occurrence in any application file; `Dockerfile:7` | A slow derivation or a lock wait holds its connection until the client abandons the request |
| Catalogue response size | Unbounded; the query carries no `LIMIT` | `app.py:41` | Response time and payload grow linearly with the `products` table — 76.1 ms and 247 835 bytes at 5 001 rows, as recorded in Section 2.2.7 |
| Probe cadence | None | `Dockerfile:1-7` has no `HEALTHCHECK` | Nothing polls `/health` unless an external orchestrator is configured to |


### 4.2.3 Validation Rules

Validation in this repository happens in exactly two places: Pydantic models at the edge (`schemas.py:3-16`) and inline conditions inside handlers (`app.py:26`, `35`, `53`, `54`, `63`). Nothing validates on the way out — no handler declares a response model — and nothing validates at the storage tier beyond `NOT NULL` and one unique index.

#### Business Rules at Each Step

| Step | Business rule | Enforced by | Behaviour when violated |
|---|---|---|---|
| Registration 1 | An email address identifies at most one account | Read-then-write existence query (`app.py:26`) plus the unique index `ix_users_email` | `409` on the sequential case; uncaught `500` on the concurrent case, because the two are not atomic |
| Registration 2 | A password is stored only as a salted hash | `hash_password` (`security.py:3-6`) | Impossible by construction — the handler never passes plaintext to the model (`app.py:28`) |
| Registration 3 | The stored hash is never returned | Hand-built response dict with three keys (`app.py:30`) | Impossible — the response is not the ORM object |
| Sign-in 1 | A credential must match the stored derivation | `verify_password` (`security.py:8-14`) | `401` with one message for both failure causes |
| Sign-in 2 | A sign-in grants nothing durable | Handler returns two keys and sets no cookie (`app.py:37`) | No later request can rely on the result; there is no rule to violate |
| Catalogue write 1 | A product has a positive price and non-negative stock | `ProductCreate` (`schemas.py:8-11`) | `422` before any row is written |
| Catalogue write 2 | Any caller may publish without approval | Nothing — no auth, no moderation, no duplicate-name check | Not a rule the system holds; recorded as an exclusion in Section 1.3.2 |
| Catalogue read 1 | The catalogue is returned whole, ordered by identifier | `order_by(Product.id)` with no `LIMIT` (`app.py:41`) | Undeclared query parameters are ignored, so no caller can narrow it (F-006-RQ-004) |
| Ordering 1 | Both references must exist | Two lookups, user first (`app.py:51-54`) | `404` naming the missing reference; the user check pre-empts the product check |
| Ordering 2 | Quantity is at least one, with no maximum | `Field(ge=1)` (`schemas.py:16`) | `422`; a quantity larger than any stock level is still accepted |
| Ordering 3 | The amount owed comes from catalogue state | `round(product.price * payload.quantity, 2)` (`app.py:56`) | Client-supplied `total` is discarded; there is no path by which a caller sets a price |
| Ordering 4 | Placing an order does not consume stock | No read or write of `stock` in the handler | `stock` is unchanged after any number of orders (F-007-RQ-006) |
| Ordering 5 | Repeating a request creates a second order | No idempotency key, no uniqueness rule on `orders` | Two identical requests yield two rows |
| Retrieval 1 | An order is readable by identifier alone | `app.py:62-64`, no ownership comparison | Any caller reads any order; identifiers are sequential integers, so enumeration is trivial |

#### Data Validation Requirements

| Field | Declared type and bound | Enforced at | Failure response | Evidence |
|---|---|---|---|---|
| `users.name` | string, 2–80 characters, not null | Pydantic, then `VARCHAR(80) NOT NULL` | `422`, or an integrity error if the row bypasses the API | `schemas.py:4`, `models.py:7` |
| `users.email` | parseable address (`EmailStr`), unique, `VARCHAR(160) NOT NULL` | Pydantic, then the unique index | `422` for a malformed address; `409` for a duplicate | `schemas.py:5`, `models.py:8` |
| `users.password` (input only) | string, 8–128 characters | Pydantic | `422` | `schemas.py:6` |
| `users.password_hash` | `VARCHAR(256) NOT NULL`; observed as 97 characters | Model column only | Not reachable through the API | `models.py:9`, `security.py:6` |
| `products.name` | string, 2–120 characters | Pydantic, then `VARCHAR(120) NOT NULL` | `422` | `schemas.py:9`, `models.py:14` |
| `products.price` | number, strictly greater than zero (`gt=0`) | Pydantic, then `FLOAT NOT NULL` | `422`, `type: greater_than` | `schemas.py:10`, `models.py:15` |
| `products.stock` | integer, at least zero (`ge=0`) | Pydantic, then `INTEGER NOT NULL` | `422`, `type: greater_than_equal` | `schemas.py:11`, `models.py:16` |
| `orders.user_id`, `orders.product_id` | integers | Pydantic; declared foreign keys are **not** enforced (`PRAGMA foreign_keys = 0`) | `422` for a non-integer; `404` from the handler lookups for a missing reference | `schemas.py:14-15`, `models.py:21-22` |
| `orders.quantity` | integer, at least one, no upper bound | Pydantic | `422` | `schemas.py:16` |
| `orders.total` | `FLOAT NOT NULL`, derived | Handler arithmetic only | Not client-settable | `models.py:24`, `app.py:56` |
| Path `order_id` | integer | FastAPI path conversion | `422`, `type: int_parsing` | `app.py:61` |
| Unknown body fields | silently dropped, not rejected | Pydantic default `extra` behaviour | Accepted and discarded | F-005-RQ-005 |
| Numeric strings | coerced to numbers | Pydantic lax coercion | A quoted `"1"` is accepted | F-007 input note |

#### Authorization Checkpoints

There are none. This is not an omission in the flow diagrams — it is the repository's actual shape, and it changes what a flow can promise.

| Route | Credential accepted | Checkpoint before the effect | Evidence of absence |
|---|---|---|---|
| `POST /users` | None | None; any caller registers any identity | No security dependency; no `securitySchemes` in the contract |
| `POST /login` | Email and password in the body | One hash comparison, whose result is not retained | `app.py:35`; no cookie or token in the response (F-004-RQ-003) |
| `POST /products` | None | None; the catalogue is openly writable | `app.py:43-47` |
| `GET /products` | None | None; stock levels are disclosed to any caller | `app.py:39-41` |
| `POST /orders` | None | None; `user_id` is taken from the body, so a caller orders on behalf of any account | `app.py:50-58` |
| `GET /orders/{order_id}` | None | None; no comparison of caller with `order.user_id` | `app.py:60-64` (F-008-RQ-004) |
| `GET /health`, `GET /` | None | Not applicable | `app.py:16-22` |

Mechanically, the absence is verifiable three ways: the six `Depends` declarations across `app.py` all resolve `get_db` and none resolves a security scheme; no middleware is registered (`middleware` returns zero matches across the tree); and the generated document's `components` object contains only `schemas`. A flowchart therefore contains no authorization diamond anywhere, and the only credential-shaped step in the whole system is the branch at `app.py:35`.

#### Regulatory and Compliance Checks

No compliance control is implemented or checked at runtime. The relevant observations for a reviewer are these, and each is consistent with the scope exclusions recorded in Section 1.3.2:

| Control area | Status in this repository | Evidence |
|---|---|---|
| Payment card data | Out of scope by construction: no card, bank or payment field is accepted or stored, so no cardholder-data flow exists to protect | `OrderCreate` carries two identifiers and a quantity (`schemas.py:13-16`); no payment client is imported anywhere |
| Monetary representation | Binary `Float` for price and total, rounded once at write time; unsuitable as an authoritative ledger and carrying no currency field | `models.py:15`, `models.py:24`, `app.py:56` |
| Tax and invoicing | None: no tax rate, invoice, receipt or jurisdiction field | `models.py:18-24` |
| Personal data | Name and email stored in plaintext; password stored only as a salted PBKDF2 hash; no consent record, retention rule or erasure route | `models.py:4-9`; no `DELETE` route in `app.py` |
| Audit trail | None: no event log, no created/updated timestamp column, no `logging` call anywhere in the tree | `models.py:4-24`; `logging` and `logger` return zero matches |
| Access logging | None at the application level; only whatever the ASGI server writes to its own output | No middleware, no logger, no observability dependency in `requirements.txt` |
| Data residency and encryption | None: one unencrypted file whose path resolves against the process working directory, owned by the container's default user because `Dockerfile` declares no `USER` | `database.py:4`, `Dockerfile:1-7` |

Consequently no flowchart in Section 4.4 contains a compliance checkpoint node. Where a regulated deployment would need one, the section states that the step is absent rather than drawing a step that no code performs.


## 4.3 Technical Implementation

The flows in Sections 4.1 and 4.4 are short because the implementation behind them is thin: one process, one database file, one transaction per request, and no state that outlives a response. What state exists is of exactly three kinds — the request-scoped SQLAlchemy session, the rows that a commit makes durable, and the browser's transient display state — and none of them carries identity, so no workflow has to resume where an earlier one stopped. The subsections below record the transitions, the persistence points, the transaction boundaries and the error-handling mechanics that the diagrams depend on.


### 4.3.1 State Management

#### State Transitions

Three state machines exist, and they are drawn as Figures 4.4.12, 4.4.13 and 4.4.14.

| Machine | States | Transitions | Where it lives |
|---|---|---|---|
| Request-scoped session | not created → yielded → in transaction → committed or discarded → closed | One per request: `SessionLocal()` at `database.py:9`; a transaction begins at the first statement; `commit()` for the three write paths; `close()` in `finally` for all six data routes | `database.py:8-13` |
| Persisted record | absent → persisted → readable indefinitely | Created by one `INSERT` plus `COMMIT`; never updated, never deleted, never expired by the API; only an out-of-band file replacement removes it | `app.py:29`, `46`, `57`; `models.py:4-24` |
| Browser display | placeholder → loading → rendered or failed | Click at `static/app.js:1`; `Loading...` at `:3`; rendered at `:7`; failed at `:8`; any click can restart from either terminal state | `static/app.js:1-9` |

A fourth machine that a reader may expect is deliberately absent: there is no identity state. `POST /login` reaches a success state and returns `user_id` in the body (`app.py:37`), but nothing transitions that value into any later request — no token, no cookie, no session row, no server-side map. Every subsequent flow therefore begins in an unauthenticated state regardless of what happened before.

#### Data Persistence Points

| Point | Code | What becomes durable | Commit site |
|---|---|---|---|
| Schema bootstrap | `app.py:11` | The three tables and their indexes, created once per process import if absent | DDL issued by `create_all`, not inside any request transaction |
| Account registration | `app.py:28-29` | One `users` row with `name`, `email`, `password_hash` | `db.commit()` at `app.py:29` |
| Product publication | `app.py:45-46` | One `products` row with `name`, `price`, `stock` | `db.commit()` at `app.py:46` |
| Order placement | `app.py:55-57` | One `orders` row with both references, `quantity`, `total` | `db.commit()` at `app.py:57` |
| Identifier read-back | `app.py:29`, `46`, `57` | Nothing — `refresh()` repopulates the instance from the row it just wrote | Same statement line as the commit |
| Health, browse, retrieve, home | `app.py:20-22`, `39-41`, `60-64`, `16-18` | Nothing; not one of them writes | No commit in those handlers |

Exactly three `commit()` calls exist in the repository. Everything else that reaches the database is a `SELECT` — one in registration, one in sign-in, one in browsing, two in ordering, one in retrieval — so a failed request cannot leave a partial row anywhere.

#### Caching Requirements

No cache exists at any layer, and the flows are drawn accordingly.

| Layer | Cache present | Evidence | Consequence for the flows |
|---|---|---|---|
| Application | None | `cache`, `lru_cache` and `redis` return zero matches across all application files; no middleware is registered | Every request recomputes validation, hashing and queries from scratch |
| Database access | None beyond the driver's page cache | One engine, `create_engine` with no pool tuning or caching strategy (`database.py:4`) | A price is read fresh on every order, so a price change applies to the next order immediately (`app.py:56`) |
| HTTP response | No cache-control or validator header is set by application code | No middleware, no response-model or header manipulation in `app.py` | Every browse returns the whole table; the browser client re-fetches on every click |
| Client | None | `static/app.js:1-9` holds no variable outside the click callback and stores nothing | A second click reissues the request; nothing is displayed from an earlier response unless overwritten |

The practical requirement this creates is the opposite of a cache requirement: the catalogue read carries no `LIMIT` and no cache in front of it (`app.py:41`), so its cost and payload grow with the table on every call.

#### Transaction Boundaries

| Boundary | Begins | Ends | Evidence |
|---|---|---|---|
| Request unit of work | At the first statement the handler issues on its injected session | At `db.commit()` for the three write paths; at `db.close()` for every path | `database.py:8-13`, `app.py:29`, `46`, `57` |
| Write visibility | `INSERT` executed inside the handler | Visible to other sessions once `commit()` returns; a read-only session still holds an open transaction until the request ends | Verified: a session that issues only a `SELECT` reports `in_transaction()` as true, and rows are visible to a later session only after `commit()` |
| Discard on failure | Raised `HTTPException` or any exception inside the handler | `get_db`'s `finally` closes the session, which discards uncommitted work; no explicit `rollback` appears anywhere in the tree | Verified: an insert followed by `close()` without `commit()` left zero rows |
| Read-then-write atomicity | The existence query and the insert of `POST /users` share one transaction | Commit | Not sufficient to serialize competing registrations — two sessions can both pass the query, and the second `commit()` raises `sqlalchemy.exc.IntegrityError`, which no handler catches |
| Order consistency | Both reference lookups and the insert share one transaction | Commit | No stock row is read or written, so there is no second write to keep consistent |
| Schema DDL | Import of `app.py` | Completion of `create_all` | Outside any request transaction and never repeated while the process lives |

Two consequences follow for a flowchart. First, a handler that raises after a `SELECT` — ordering with an unknown reference, retrieval of a missing identifier — leaves an open read transaction that is closed rather than committed, which is why those `404` paths mutate nothing. Second, because the engine is built with `connect_args={"check_same_thread": False}` and no WAL mode is enabled (`journal_mode = delete`, verified), the single SQLite file serializes writers: a commit takes an exclusive lock, other writers wait up to the driver's five-second busy timeout, and past that the wait surfaces as an uncaught error and a `500`.


### 4.3.2 Error Handling

#### Retry Mechanisms

There are none. Every retry-shaped mechanism a reviewer would look for is absent, and the absence is deliberate enough to be a property of the flows rather than a gap in the diagrams.

| Mechanism | Present | Evidence | What happens instead |
|---|---|---|---|
| HTTP client retry | No | `static/app.js:1-9` issues one `fetch` per click, with no loop, no backoff and no timeout | The user clicks again |
| Outbound service retry | Not applicable | No handler makes an outbound call; no client library is imported in any module | Nothing to retry |
| Database retry | No | No `try`/`except` in `app.py`; no `rollback` in the tree | A conflict surfaces as `500` |
| Transaction retry or savepoints | No | Only `commit()` and the implicit discard at `close()` (`database.py:12-13`) | The caller resends the request |
| Idempotency protection on resend | No | `OrderCreate` carries no request key (`schemas.py:13-16`); nothing unique guards `orders` | A resent order that actually did commit creates a second order |
| ASGI keep-alive, timeout or worker restart tuning | No | `Dockerfile:7` passes only `--host` and `--port`; no `--timeout-keep-alive`, `--timeout-worker-healthcheck` or `--limit-concurrency` | Server defaults apply |

#### Fallback Processes

Three fallbacks exist, and each converts an error into an ordinary outcome rather than retrying anything.

| Fallback | Trigger | Behaviour | Evidence |
|---|---|---|---|
| Malformed stored hash | A `password_hash` value with no `$`, or a salt that is not hexadecimal | `verify_password` returns `False` and the request proceeds down the ordinary `401` path instead of raising | `security.py:9-14` |
| Any browser failure | Non-2xx status, network rejection or unparsable JSON | The catch block writes `Unable to load products: <message>` into the output element, leaving the page usable | `static/app.js:6-8` |
| Session release on failure | Any exception raised inside a handler | `get_db`'s `finally` closes the session, returning the connection even when the request ends in an error | `database.py:10-13` |

There is no fallback for a read path: if the database is unavailable, the handler raises and the request fails — nothing serves a stale or default response.

#### Error Notification Flows

| Observer | What it receives | Delay | Evidence |
|---|---|---|---|
| Calling client | The status code plus a `{"detail": …}` JSON object for the five `HTTPException` sites and the framework validators | Immediate, in the same response | `app.py:27`, `36`, `53`, `54`, `63` |
| Calling client (uncaught error) | A `500` response with no application-level detail; nothing in the body identifies which step failed | Immediate | No handler wraps `commit()`; verified an `IntegrityError` propagates from the ORM |
| Browser user | One of two fixed strings in the output panel | Immediate, on failure | `static/app.js:8` |
| Operator | Whatever the ASGI server writes to its own stdout and stderr — the traceback of an uncaught exception reaches nobody else | On occurrence, to the container's log stream | No logging configuration, no `logger`, no error-reporting dependency anywhere in the tree |

No correlation identifier, request identifier, timing record or audit entry is produced for any request, successful or failed, so an operator can only inspect the server's own output and the database file. Nothing informs an external system: no webhook, no queue, no metrics exporter, and no alerting hook exists.

#### Recovery Procedures

| Failure | Recovery | Data consequence | Evidence |
|---|---|---|---|
| Validation failure, `404`, `409` | Resend a corrected request | None — the transaction was discarded before any commit | `schemas.py:3-16`, `database.py:12-13` |
| Uncaught `500` from a write | Resend; if the original `commit()` succeeded before the failure, the row is present and the resend may duplicate it | A duplicate user is impossible (unique index); a duplicate order is possible | `app.py:29`, `57`; no idempotency key |
| `database is locked` after the busy timeout | Resend after the competing writer finishes | None from the failed attempt | `database.py:4`, verified busy timeout of 5 s |
| Corrupt or stale schema | Stop the process, delete `shop.db`, restart; import-time `create_all` recreates the tables (`app.py:11`) but never alters an existing table, and no migration tool exists | Total loss of stored rows | `app.py:11`; no Alembic directory in the tree |
| Process crash | Restart the container; `create_all` runs again and leaves existing rows intact | None | `Dockerfile:7`, `app.py:11` |
| Container health | Nothing acts on `/health` on the system's own initiative, because `Dockerfile:1-7` declares no `HEALTHCHECK`; recovery depends on an orchestrator configured elsewhere | None | `Dockerfile:1-7` |

The one asymmetry a flow review should flag: registration is protected against duplication by the unique index on `users.email`, so a caller who resends after an ambiguous `500` cannot create a second account — while ordering has neither a unique constraint nor a request key, so the same resend pattern produces a second order. That difference is a consequence of the schema (`models.py:8` versus `models.py:18-24`), not of any handler logic.


## 4.4 Required Diagrams

Fourteen diagrams satisfy the five required categories. Each is a numbered subsection so that a figure reference from Sections 4.1 to 4.3 resolves to exactly one diagram, and each uses the notation fixed in Section 4.2.

| Figure | Diagram | Required category | Workflows covered |
|---|---|---|---|
| 4.4.1 | High-level system workflow | High-level system workflow | All eight routes at once |
| 4.4.2 | Account registration | Detailed process flow per feature | F-003 `POST /users` |
| 4.4.3 | Credential verification | Detailed process flow per feature | F-004 `POST /login` |
| 4.4.4 | Product publication | Detailed process flow per feature | F-005 `POST /products` |
| 4.4.5 | Catalogue browsing | Detailed process flow per feature | F-006 `GET /products`, F-009 `GET /`, F-010 browser loader |
| 4.4.6 | Order placement | Detailed process flow per feature | F-007 `POST /orders` |
| 4.4.7 | Order retrieval | Detailed process flow per feature | F-008 `GET /orders/{order_id}` |
| 4.4.8 | Stateless deliveries | Detailed process flow per feature | F-002 `GET /health`, F-009 `GET /`, F-011 contract routes |
| 4.4.9 | End-to-end purchase journey | Integration sequence diagram | Registration through order retrieval, as asserted by `tests/test_e2e.py:7-19` |
| 4.4.10 | Browser catalogue load | Integration sequence diagram | Browser, server and store for one click |
| 4.4.11 | Error handling | Error handling flowchart | Every refusal the system can produce |
| 4.4.12 | Request-scoped session and transaction | State transition diagram | Session lifecycle per request |
| 4.4.13 | Persisted records | State transition diagram | `users`, `products`, `orders` row lifecycle |
| 4.4.14 | Browser loader UI | State transition diagram | Client display states |

Two conventions hold throughout. Every failure node states the status code and, where the code supplies one, the literal `detail` string, so the diagram doubles as the contract. Every diamond carries the D-identifier assigned in Section 4.1.1, so a reader can move from a shape to the predicate in code without re-deriving it.


### 4.4.1 High-Level System Workflow

The whole system in one view: four actors, one HTTP boundary, one Python process, one database file. The diagram shows that every write reaches the store through the same three application components, and that nothing leaves the process once the response is serialized.

```mermaid
flowchart TD
    subgraph Actors["Actors and touchpoints"]
        U1["Human visitor<br/>browser"]
        U2["API consumer<br/>curl or SDK"]
        U3["Automated suite<br/>pytest + TestClient"]
        U4["Orchestrator probe"]
    end

    subgraph Edge["HTTP boundary - port 8000"]
        UV["Uvicorn ASGI server<br/>one worker process"]
    end

    subgraph App["FastAPI application - app.py"]
        RT["Router<br/>8 declared routes"]
        VAL["Pydantic validation<br/>schemas.py"]
        DEP["get_db dependency<br/>database.py 8-13"]
        HND["Handler body<br/>app.py 16-64"]
        SEC["security.py<br/>PBKDF2 120k iterations"]
        TPL["Jinja2Templates<br/>templates index.html"]
        STA["StaticFiles mount<br/>/static"]
    end

    subgraph Store["Persistence boundary"]
        DB[("shop.db<br/>SQLite file")]
    end

    U1 -->|"GET / then GET /static/app.js"| UV
    U2 -->|"JSON requests"| UV
    U3 -->|"in-process ASGI call"| RT
    U4 -->|"GET /health"| UV
    UV --> RT
    RT -->|"body present"| VAL
    VAL -->|"bound violated"| RT
    VAL -->|"valid"| DEP
    RT -->|"no body and no query"| HND
    DEP --> HND
    HND -->|"hash or verify"| SEC
    SEC -->|"stored hash or match result"| HND
    HND -->|"SELECT, INSERT, COMMIT"| DB
    DB -->|"result rows"| HND
    HND -->|"JSON body"| RT
    RT --> TPL
    RT --> STA
    RT -->|"response"| UV
    UV -->|"HTML, script or JSON"| U1
    UV -->|"status and detail body"| U2
    RT -->|"response object"| U3
```

Reading the diagram against the code: the `RT -->|"no body and no query"| HND` edge is the direct path taken by `GET /health`, `GET /products` and `GET /orders/{order_id}` when no validation applies; `DEP --> HND` is the path taken by the six routes that declare `Depends(get_db)` (`app.py:25`, `33`, `40`, `44`, `50`, `61`); and the store is touched by exactly one component, the handler body, because no other module opens a connection (`database.py:4-13` defines the engine and the dependency, and no handler builds its own session).


### 4.4.2 Detailed Process Flow — Account Registration (F-003)

`POST /users` (`app.py:24-30`). Two decisions guard the single write: body validity (D-02) and email uniqueness (D-04). The dotted edge is the one failure the code does not handle — a competing registration that passes D-04 and then loses the race at the unique index.

```mermaid
flowchart TD
    S(["POST /users"]) --> D02{"D-02<br/>body satisfies UserCreate?<br/>name 2-80, EmailStr, password 8-128"}
    D02 -->|"no"| E422(["422 field-named detail<br/>handler never entered, no row"])
    D02 -->|"yes"| SES["get_db yields SessionLocal"]
    SES --> Q["SELECT users WHERE email = :email"]
    Q --> D04{"D-04<br/>email already registered?"}
    D04 -->|"yes"| E409(["409 Email already registered"])
    D04 -->|"no"| H["hash_password<br/>16-byte os.urandom salt<br/>PBKDF2-HMAC-SHA256 120 000 iterations"]
    H --> W["INSERT users<br/>name, email, password_hash"]
    W --> C["COMMIT then refresh"]
    C --> R(["201 id, name, email<br/>hash never returned"])
    C -.->|"IntegrityError from the unique index"| E500(["500 uncaught<br/>no rollback, no retry"])
    E409 --> CL["finally closes the session"]
    E422 --> CL
    R --> CL
    E500 --> CL
```

Timing note: the derivation at `H` is the dominant cost of the flow and runs on a worker thread, because the handler is declared with `def` (`app.py:25`). The session is closed on every path, including the two refusals, so a rejected registration holds no lock and leaves no row.


### 4.4.3 Detailed Process Flow — Credential Verification (F-004)

`POST /login` (`app.py:32-37`). The two `401` end nodes are deliberately separate because they are not the same cost: D-05's short-circuit skips the derivation entirely when no row matches, while a wrong password for a known address pays it.

```mermaid
flowchart TD
    S(["POST /login"]) --> D02{"D-02<br/>body satisfies UserCreate?<br/>name required, password 8-128"}
    D02 -->|"no"| E422(["422 before any hashing<br/>never a 401"])
    D02 -->|"yes"| Q["SELECT users WHERE email = :email"]
    Q --> D05{"D-05<br/>user row found?"}
    D05 -->|"no"| E401A(["401 Invalid credentials<br/>PBKDF2 skipped, fastest refusal"])
    D05 -->|"yes"| V["verify_password<br/>PBKDF2 120 000 iterations<br/>hmac.compare_digest"]
    V --> D06{"D-06<br/>digest matches?"}
    D06 -->|"no"| E401B(["401 Invalid credentials<br/>full derivation paid"])
    D06 -->|"yes"| OK(["200 message and user_id<br/>no token, cookie or session row"])
    OK --> NOTE["Result is not retained:<br/>no later request can prove identity"]
```

Identity never leaves this flow. The success node carries a `user_id`, but no route in the repository accepts one as proof, so the state diagram for a caller after `200` is byte-for-byte the same as after `401` — a fact Section 4.3.1 records as the missing identity machine.


### 4.4.4 Detailed Process Flow — Product Publication (F-005)

`POST /products` (`app.py:43-47`). The shortest write flow in the system: one validation gate, one insert, one commit, and no existence check, approval step or authorization gate anywhere between the request and the row.

```mermaid
flowchart TD
    S(["POST /products"]) --> D02{"D-02<br/>name 2-120, price greater than 0, stock 0 or more?"}
    D02 -->|"no"| E422(["422 greater_than or greater_than_equal<br/>no row written"])
    D02 -->|"yes"| M["Product from payload.model_dump<br/>unknown payload keys dropped"]
    M --> W["INSERT products"]
    W --> C["COMMIT then refresh"]
    C --> R(["201 id, name, price, stock"])
    C -.->|"write lock or disk error"| E500(["500 uncaught"])
```

The published price becomes authoritative the moment this flow ends: `POST /orders` reads it back at `app.py:56` on every subsequent order, so a publication immediately changes what the next buyer is charged, with no approval or review stage in between.


### 4.4.5 Detailed Process Flow — Catalogue Browsing (F-006, F-009, F-010)

The only flow with a user touchpoint. It spans both boundaries: the browser requests the page, loads the script, and on a click issues the catalogue read, whose JSON is written back as inert text. The loop at the end is the client's own recovery path, since nothing retries automatically.

```mermaid
flowchart TD
    S(["Browser requests GET /"]) --> P["Jinja2 renders index.html<br/>output element shows the placeholder"]
    P --> JS["GET /static/app.js through the /static mount"]
    JS --> IDLE(["Page idle: nothing fetched on load"])
    IDLE --> CLICK(["User clicks the load button"])
    CLICK --> LOAD["output set to Loading..."]
    LOAD --> F["fetch GET /products<br/>same origin, no parameters"]
    F --> Q["SELECT products ORDER BY id<br/>whole table, no LIMIT"]
    Q --> D10{"D-10<br/>response.ok?"}
    D10 -->|"no"| FAIL1(["Unable to load products: HTTP status"])
    D10 -->|"yes"| PARSE["await response.json"]
    PARSE --> D11{"D-11<br/>parsed without error?"}
    D11 -->|"no"| FAIL2(["Unable to load products: message"])
    D11 -->|"yes"| SHOW(["output set to the JSON at 2-space indent<br/>written through textContent"])
    FAIL1 --> RETRY(["User may click again"])
    FAIL2 --> RETRY
    SHOW --> RETRY
    RETRY --> CLICK
```

Two properties a reviewer should take from the shape: an empty catalogue is not a failure branch — it reaches `SHOW` with `[]`, because the handler answers `200` for an empty table; and every rendered value passes through `textContent`, so no product name can become markup in the output element.


### 4.4.6 Detailed Process Flow — Order Placement (F-007)

`POST /orders` (`app.py:49-58`). Both reference lookups execute before either result is inspected, which is why D-07 precedes D-08 in the flow: a request naming two unknown references reports the user. The pricing step is the only place in the repository where a monetary amount is computed.

```mermaid
flowchart TD
    S(["POST /orders"]) --> D02{"D-02<br/>ids are integers, quantity 1 or more?"}
    D02 -->|"no"| E422(["422 no row written"])
    D02 -->|"yes"| QU["SELECT users WHERE id = :user_id"]
    QU --> QP["SELECT products WHERE id = :product_id"]
    QP --> D07{"D-07<br/>user exists?"}
    D07 -->|"no"| E404U(["404 User not found<br/>pre-empts the product check"])
    D07 -->|"yes"| D08{"D-08<br/>product exists?"}
    D08 -->|"no"| E404P(["404 Product not found"])
    D08 -->|"yes"| CALC["total = round(product.price * quantity, 2)<br/>client-sent total discarded"]
    CALC --> W["INSERT orders<br/>stock neither read nor decremented"]
    W --> C["COMMIT then refresh"]
    C --> R(["201 id, user_id, product_id, quantity, total"])
    C -.->|"write conflict"| E500(["500 uncaught<br/>a resend can create a second order"])
```

The flow holds two invariants a reviewer can verify from the shape: no arrow carries a price or total from the client into the stored row, so the amount cannot be tampered with; and no diamond tests stock, so a quantity above the published stock level is accepted and leaves `products.stock` untouched.


### 4.4.7 Detailed Process Flow — Order Retrieval (F-008)

`GET /orders/{order_id}` (`app.py:60-64`). The shortest read flow: one path conversion, one indexed lookup, and a success node that returns the row to any caller who knows the identifier.

```mermaid
flowchart TD
    S(["GET /orders/{order_id}"]) --> D03{"D-03<br/>path segment parses as an integer?"}
    D03 -->|"no"| E422(["422 int_parsing"])
    D03 -->|"yes"| Q["SELECT orders WHERE id = :order_id"]
    Q --> D09{"D-09<br/>row found?"}
    D09 -->|"no"| E404(["404 Order not found"])
    D09 -->|"yes"| R(["200 id, user_id, product_id, quantity, total<br/>no comparison of caller with order.user_id"])
```

D-03 and D-09 keep the two failure modes distinguishable: a malformed identifier is reported as a validation error (`422`) and a well-formed but absent one as a missing order (`404`), which is the behaviour the flow's shape must preserve if the identifier type ever changes.


### 4.4.8 Detailed Process Flow — Stateless Deliveries (F-002, F-009, F-011)

Four routes share one shape: a request is answered from a constant, a template file, a script file or the generated contract, with no session, no query and therefore no failure state beyond routing. They are drawn side by side because none of them has a decision point.

```mermaid
flowchart LR
    H(["GET /health"]) --> H1["Return a dict literal"]
    H1 --> H2(["200 status ok<br/>no session, no query"])

    L(["GET /"]) --> L1["TemplateResponse index.html"]
    L1 --> L2(["200 text/html<br/>no value interpolated"])

    A(["GET /static/app.js"]) --> A1["StaticFiles reads static app.js"]
    A1 --> A2(["200 script body"])

    O(["GET /openapi.json and the docs routes"]) --> O1["Generated from route decorators and Pydantic models"]
    O1 --> O2(["200 contract<br/>docs UI fetches assets from a CDN"])
```

The liveness flow deserves emphasis: because `GET /health` performs no query and touches no file, a `200` proves the module imported and the router is serving, and it proves nothing about the database being writable. The only failure state available to these routes is D-01, a method or path that does not match.


### 4.4.9 Integration Sequence — End-to-End Purchase Journey

The five calls of `tests/test_e2e.py:7-19`, shown with the dependency resolution and session teardown that every data route performs. Two properties are visible only in this view: each call gets its own session, so nothing is shared between steps of the journey; and the price used at the ordering step is read from the store during that call, not carried from the publication step.

```mermaid
sequenceDiagram
    autonumber
    participant C as API consumer
    participant R as FastAPI router
    participant G as get_db
    participant S as SQLAlchemy Session
    participant DB as shop.db

    C->>R: POST /users name, email, password
    R->>R: validate UserCreate D-02
    R->>G: resolve Depends get_db
    G->>S: SessionLocal
    R->>S: query user by email
    S->>DB: SELECT users
    DB-->>S: no row
    R->>R: hash_password PBKDF2 120k
    R->>S: add, commit, refresh
    S->>DB: INSERT users and COMMIT
    DB-->>S: generated id
    R-->>C: 201 id, name, email
    G->>S: finally close

    C->>R: POST /login email, password
    R->>G: resolve Depends get_db
    G->>S: SessionLocal
    R->>S: query user by email
    S->>DB: SELECT users
    DB-->>S: one row
    R->>R: verify_password PBKDF2 120k
    R-->>C: 200 message, user_id
    G->>S: finally close

    C->>R: POST /products name, price 49.99, stock 10
    R->>G: resolve Depends get_db
    G->>S: SessionLocal
    R->>S: add, commit, refresh
    S->>DB: INSERT products and COMMIT
    DB-->>S: generated id
    R-->>C: 201 product
    G->>S: finally close

    C->>R: POST /orders user_id, product_id, quantity 2
    R->>G: resolve Depends get_db
    G->>S: SessionLocal
    R->>S: query user then product
    S->>DB: SELECT users and SELECT products
    DB-->>S: both rows
    R->>R: total equals round 49.99 x 2, 2
    R->>S: add, commit, refresh
    S->>DB: INSERT orders and COMMIT
    DB-->>S: generated id
    R-->>C: 201 order with total 99.98
    G->>S: finally close

    C->>R: GET /orders/id
    R->>G: resolve Depends get_db
    G->>S: SessionLocal
    R->>S: query order by id
    S->>DB: SELECT orders
    DB-->>S: one row
    R-->>C: 200 order
    G->>S: finally close
```

No message in the diagram crosses a network boundary except the five from the consumer. The `finally close` message is the last event of every call and, because it discards rather than commits, it is also the reason a refused request cannot leave a partial row behind.


### 4.4.10 Integration Sequence — Browser Catalogue Load

One click, from the human touchpoint to the rendered text. The sequence shows the only place in the repository where a response body is consumed by another system, and it shows that the consuming step performs no validation of the payload's shape.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant U as Uvicorn
    participant R as FastAPI router
    participant S as Session
    participant DB as shop.db

    B->>U: GET /
    U->>R: route to home
    R-->>B: 200 text/html with index.html
    B->>U: GET /static/app.js
    U-->>B: 200 script
    Note over B: page idle, placeholder visible, nothing fetched
    B->>B: click load button, output shows Loading...
    B->>U: GET /products
    U->>R: route to list_products
    R->>S: SessionLocal via get_db
    S->>DB: SELECT products ORDER BY id
    DB-->>S: all rows, no LIMIT
    R-->>B: 200 JSON array
    alt status is 2xx
        B->>B: JSON.stringify at 2-space indent
        B->>B: output set as inert text
    else non-2xx or thrown error
        B->>B: output set to Unable to load products plus the message
    end
```

The `alt` block is the client side of D-10 and D-11. It is the last integration point in the system: after the text is written, no message, event or callback leaves the page until the user clicks again.


### 4.4.11 Error Handling Flowchart

Every refusal the system can produce, in the order a request meets them. The left-hand column of the diagram is the set of guards that run before any handler code; the middle is the set the handlers raise explicitly; the right-hand terminal is the one path with no handler behind it.

```mermaid
flowchart TD
    S(["Request received"]) --> D01{"D-01<br/>route and method declared?"}
    D01 -->|"no"| E405(["405 Method Not Allowed<br/>or 404 for an undeclared path"])
    D01 -->|"yes"| D02{"D-02 and D-03<br/>body and path valid?"}
    D02 -->|"no"| E422(["422 validation envelope<br/>handler never entered, no state changed"])
    D02 -->|"yes"| H["Handler executes on a worker thread"]
    H --> D04{"Which guard fires?"}
    D04 -->|"D-04 duplicate email"| E409(["409 Email already registered"])
    D04 -->|"D-05 or D-06 bad credentials"| E401(["401 Invalid credentials<br/>one message for both causes"])
    D04 -->|"D-07 unknown user"| E404U(["404 User not found"])
    D04 -->|"D-08 unknown product"| E404P(["404 Product not found"])
    D04 -->|"D-09 unknown order"| E404O(["404 Order not found"])
    D04 -->|"no guard fires"| DBQ{"ORM call succeeds?"}
    DBQ -->|"yes"| OK(["2xx with the JSON or HTML body"])
    DBQ -->|"no, IntegrityError or OperationalError"| E500(["500 uncaught<br/>traceback reaches the server log only"])
    E409 --> FIN["get_db finally closes the session<br/>uncommitted work discarded"]
    E401 --> FIN
    E404U --> FIN
    E404P --> FIN
    E404O --> FIN
    E422 --> FIN
    E500 --> FIN
    OK --> FIN
    E405 --> FIN
    FIN --> X(["Response leaves the process<br/>no retry, no notification, no audit entry"])
```

The shape carries the section's main error-handling finding: six of the seven terminal states are deliberate, documented refusals whose bodies a caller can act on, and the seventh — E-10's `500` — is the only state in which the system neither tells the caller what went wrong nor records it anywhere. Comparing this diagram with Section 4.2.2's table, the two are one-to-one: E-01 through E-11 map onto `E405`, `E422`, `E409`, `E401`, `E404U`, `E404P`, `E404O`, `E500` and the client-side branches drawn in Figure 4.4.5.


### 4.4.12 State Transitions — Request-Scoped Session and Transaction

The lifecycle every data-bearing request follows, from process import to the session's destruction. The state names correspond to the operations in `database.py:8-13`, and the two exit branches that end in `Serialized` without a commit are the refusal paths.

```mermaid
stateDiagram-v2
    [*] --> Imported : app.py import runs create_all
    Imported --> Serving : router reachable
    Serving --> Rejected : D-01 or D-02 or D-03 fails
    Serving --> SessionYielded : get_db calls SessionLocal
    SessionYielded --> InTransaction : first SELECT or INSERT
    InTransaction --> Rejected404 : row absent, HTTPException raised
    InTransaction --> Read : SELECT only
    InTransaction --> Committed : INSERT then commit
    Committed --> Refreshed : refresh reads the generated id
    Refreshed --> Serialized : ORM object becomes the response
    Read --> Serialized : ORM objects become the response
    Rejected404 --> Serialized : detail object becomes the response
    Rejected --> Serialized : validation detail becomes the response
    Serialized --> Closed : get_db finally calls close
    Closed --> [*]
```

The transition that matters most is `Serialized --> Closed`: it happens after the response object is built, and it discards rather than commits. A session that reached `InTransaction` and then took the `Rejected404` branch therefore holds an open read transaction only until this transition, which is why a dismissed request cannot leave a lock behind for the next one.


### 4.4.13 State Transitions — Persisted Records

All three entities share one lifecycle, because no route updates or deletes a row. The only transition out of `Persisted` that the API can cause is none at all; removal requires an operator action on the file.

```mermaid
stateDiagram-v2
    [*] --> Absent
    Absent --> Persisted : INSERT followed by commit
    Persisted --> Persisted : a later read returns the row unchanged
    Persisted --> Persisted : an order leaves products.stock untouched
    Persisted --> Persisted : a resent registration cannot duplicate a users row
    Persisted --> Removed : shop.db deleted or replaced outside the API
    Removed --> [*]
```

Applying the diagram per entity gives the concrete invariants a flow review depends on. A `users` row is created once and can never be edited, deactivated or erased, and the unique index on `email` makes a duplicate unreachable. A `products` row is created once; its `price` is re-read on every order (`app.py:56`) but never changed by the API, and its `stock` never moves, so the catalogue's own field for inventory has no lifecycle. An `orders` row is created once and is then immutable; there is no status column, so an order has no fulfilment states to transition through — the only order lifecycle the system models is `absent` to `persisted`.


### 4.4.14 State Transitions — Browser Loader UI

The client's display state machine, which is the only state machine a human observes. It is four states wide because the script keeps no variables outside the click callback (`static/app.js:1-9`).

```mermaid
stateDiagram-v2
    [*] --> Placeholder : page load, output shows Click to load products
    Placeholder --> Loading : click on the load button
    Loading --> Rendered : 2xx response parsed as JSON
    Loading --> Failed : non-2xx status or thrown error
    Rendered --> Loading : a further click
    Failed --> Loading : a further click
```

Two properties follow from the shape. `Rendered` and `Failed` are both reachable from `Loading` on a single response, so the panel always leaves the loading state; and both have an outgoing transition back to `Loading`, which means the client's entire recovery procedure is a second click. Because no transition leads to a state that retains the previous payload, a failed request replaces whatever was displayed rather than preserving it, and overlapping clicks are not serialized — the last response to arrive wins.


## 4.5 References

Every claim in this section rests on the files below. No external source was consulted: the only web-adjacent integration recorded here (the CDN-hosted documentation pages) is described from the application's own contract generation, and is documented in Section 2.2 rather than re-derived here.

**Application modules**

- `app.py` — the complete route inventory (eight decorators, `16-64`); all five `HTTPException` sites (`27`, `36`, `53`, `54`, `63`); the three `commit()` calls (`29`, `46`, `57`); server-authoritative pricing at `56`; import-time `create_all` at `11`; the `/static` mount and template environment at `13-14`; sync `def` handler declarations establishing the worker-thread lane.
- `database.py` — the hardcoded `sqlite:///./shop.db` engine with `check_same_thread=False` (`4`), `sessionmaker(autocommit=False, autoflush=False)` (`5`), and the `get_db` generator whose `finally` closes the session (`8-13`).
- `models.py` — table and column definitions for `users`, `products` and `orders`, the unique email index (`8`), the two foreign keys (`21-22`), the `Float` money columns (`15`, `24`) and the absent timestamp, status and relationship declarations.
- `schemas.py` — the only edge validation: `UserCreate` (`3-6`), `ProductCreate` (`8-11`), `OrderCreate` (`13-16`).
- `security.py` — PBKDF2-HMAC-SHA256 at 120 000 iterations with a 16-byte salt (`3-6`) and the constant-time verification with its malformed-hash fallback (`8-14`).
- `Dockerfile` — single-stage image, one `uvicorn` process with no `--workers`, no `HEALTHCHECK`, no `USER` (`1-7`).
- `requirements.txt` — the seven pinned dependencies, confirming no scheduler, queue, cache, observability or HTTP-client library is present.
- `README.md` — a 10-byte title, establishing that no SLA, SLO or operational documentation exists.

**Presentation layer**

- `templates/index.html` — the static landing page, its `load` button and `output` element (`4`) and the absent Jinja2 interpolation.
- `static/app.js` — the single click listener, `Loading...` write, `fetch("/products")`, the `response.ok` guard (`6`), `textContent` rendering (`7`) and the catch-block failure string (`8`).

**Tests**

- `tests/test_e2e.py` — the eight-step end-to-end purchase journey used as this section's canonical workflow (`7-19`), including the `99.98` total assertion (`18`).
- `tests/test_api.py` — the `/health` contract assertion (`6-7`) and the negative-price `422` assertion (`9-11`).
- `tests/` — the folder confirming there is no `conftest.py`, fixture, teardown or mocking layer.

**Repository structure**

- Repository root — the eight files and three folders that make up the whole system, with no migrations, CI configuration or additional package.

**Runtime verification**

- A probe SQLite database created with the module's engine arguments, queried for `PRAGMA foreign_keys` (0), `PRAGMA journal_mode` (delete) and `PRAGMA busy_timeout` (5000), and used to confirm that an `orders` row referencing absent parents is accepted.
- A probe SQLAlchemy session confirming that `sessionmaker(autocommit=False, autoflush=False)` is accepted, that a read-only session is already in a transaction, that `close()` without `commit()` leaves no row, and that a duplicate unique insert raises `sqlalchemy.exc.IntegrityError`.
- Text searches over every Python, JavaScript, HTML, text and Docker file returning zero matches for `rollback`, `retry`, `cache`, `lru_cache`, `redis`, `middleware`, `BackgroundTask`, `schedul`, `cron`, `queue`, `celery`, `webhook`, `on_event`, `startup`, `shutdown`, `logging`, `logger`, `timeout`, `paginat`, `jwt`, `Bearer`, `cookie` and `CORS`, which is the evidence for the absences recorded in Sections 4.1.2, 4.2.3, 4.3.1 and 4.3.2.

**Related sections of this specification**

- Section 2.1 — the feature identifiers F-001 to F-011 that this section's figures are mapped to.
- Section 2.2 — the requirement identifiers F-XXX-RQ-YYY cited at each decision point, the validation bounds published in the contract, and the measured latencies quoted in Section 4.2.2.
- Section 1.3.2 — the scope exclusions (authentication, authorization, inventory control, observability, migration tooling) that Sections 4.2.3 and 4.3.2 record as deliberate absences rather than gaps.


# 5. System Architecture

## 5.1 High-Level Architecture

### 5.1.1 System Overview

**Architecture style.** The system is a single-process, single-tier layered monolith delivered as one container. It has no service boundary, no message broker, no remote cache and no second deployable: one OS process hosts the HTTP server, the application, the database driver and the HTML renderer, and one file holds all durable state. The design is *package-by-layer* rather than package-by-feature — the four business operations, all five entities of code, and every route live inside a single 65-line module (`app.py`), while the supporting concerns are split by technical role into their own modules.

| Layer | Modules | Responsibility | Depends on |
|---|---|---|---|
| Presentation | `templates/index.html`, `static/app.js` | Renders the landing page and loads the catalogue from the browser | The HTTP surface only |
| Contract | `schemas.py` | Declares the three write payloads and their bounds (`schemas.py:3-16`) | Pydantic v2 |
| Application | `app.py` | Declares the ASGI app, mounts static files, owns all eight route handlers (`app.py:12-64`) | Every layer below |
| Persistence | `models.py`, `database.py` | Three ORM classes, the engine, the session factory and the `get_db` dependency | SQLAlchemy 2.0 |
| Utility | `security.py` | Salted PBKDF2 derivation and constant-time verification (`security.py:3-14`) | Python standard library |

**Rationale.** Every structural choice shortens the distance between an HTTP request and a row in SQLite. Routing, request validation, dependency resolution, JSON serialization and the OpenAPI document are all supplied by FastAPI rather than written; the database is an embedded library rather than a server (``sqlite:///./shop.db``, `database.py:4`); and wiring is done by module import at start-up rather than by a container or factory, so `engine`, `SessionLocal`, `Base` (`database.py:4-6`), `app` and the Jinja2 environment (`app.py:12-14`) are module-level singletons. The consequence is a system whose entire topology is visible in a directory listing, at the cost of every property a distributed design would provide.

**Architectural principles.** Six principles hold throughout the tree, and each is verifiable in code:

- **One deployment unit.** A seven-instruction `Dockerfile` builds one image that runs one `uvicorn` process with no `--workers` flag (`Dockerfile:1-7`).
- **Cross-cutting concerns delegated to the framework.** There is no hand-written middleware, serializer, validator or documentation generator: `app.user_middleware` is empty, and validation runs as Pydantic model construction rather than handler code.
- **Request-scoped unit of work.** Each data-bearing handler receives `db: Session = Depends(get_db)` (`app.py:25`, `33`, `40`, `44`, `50`, `61`), and the generator closes that session in a `finally` block (`database.py:8-13`), so no connection outlives a response.
- **Server-authoritative computation.** The order total is derived from the stored product price and never from client input (`app.py:56`).
- **Statelessness.** Registration and sign-in persist a user row, but no token, cookie, session row or server-side identity map exists anywhere in the tree, so no request carries identity forward (`app.py:32-37`).
- **Configuration by literal.** The engine URL, bind host, port and the advertised API version are hardcoded; no module reads an environment variable.
- **Synchronous handlers on a thread pool.** Not one handler is declared `async def`; FastAPI therefore executes all eight in the AnyIO worker pool, whose default limiter was observed at 40 tokens, while the SQLite driver is unbound from thread affinity by `check_same_thread: False` (`database.py:4`).

**System boundaries and major interfaces.** Three boundaries exist, and nothing crosses any of them except the traffic listed below.

| Interface | Direction | Format | Defined at |
|---|---|---|---|
| HTTP API, eight operations | Inbound | JSON request and response bodies over HTTP/1.1 on port 8000 | `app.py:16-64` |
| HTML landing page | Inbound | `text/html` rendered from a Jinja2 template | `app.py:16-18`, `templates/index.html` |
| Static asset mount | Inbound | `text/javascript` served from `static/` | `app.py:13`, `static/app.js` |
| OpenAPI contract and docs UI | Outbound, generated | OpenAPI 3.1.0 JSON at `/openapi.json`, Swagger UI at `/docs`, ReDoc at `/redoc` | `app.py:12`, FastAPI defaults |
| Relational store | Outbound | SQL through SQLAlchemy's pysqlite dialect | `database.py:4-5` |
| Importable ASGI application | In-process | The Python object `app`, consumed by `TestClient` in both test modules | `app.py:12`, `tests/test_api.py:2`, `tests/test_e2e.py:2` |

The process boundary is the container's own filesystem plus port 8000; there is no second network hop in either direction. Outbound calls are absent from every module, and the only browser-side external fetches are the CDN assets of the documentation pages, recorded in Section 5.1.4.

**Dependency direction.** Imports form a single acyclic chain: `app.py` imports from `schemas`, `models`, `database` and `security` (`app.py:6-9`); `models.py` imports `Base` from `database.py` (`models.py:2`); `database.py` and `security.py` import only third-party and standard-library modules. No module imports `app.py` except the two test modules, so the application layer is the single composition root. That root also performs schema creation as an import side effect — `Base.metadata.create_all(bind=engine)` at `app.py:11` — which means process start-up, DDL and object wiring are one indivisible step.

The layering is directional but not enforced, and one seam is deliberately open: handlers return ORM instances straight to the framework (``return product`` at `app.py:47`, ``return order`` at `app.py:58`, ``return db.query(Product)…all()`` at `app.py:41`), and no route declares a `response_model`. The OpenAPI document confirms the effect — none of the `200` or `201` responses declares a schema, only `422` does — so the persistence layer's attribute names *are* the public response contract, with nothing between them and the wire.

```mermaid
flowchart TB
    subgraph Clients["Client tier"]
        B["Web browser<br/>templates/index.html + static/app.js"]
        A["API consumer<br/>TestClient, curl, generated SDK"]
    end
    subgraph Edge["HTTP edge — uvicorn, 0.0.0.0:8000, one process"]
        U["ASGI server"]
    end
    subgraph Presentation["Presentation layer — app.py 13-18"]
        T["Jinja2 template response"]
        S["StaticFiles mount at /static"]
        D["Generated docs routes<br/>/docs /redoc /openapi.json"]
    end
    subgraph Contract["Contract layer — schemas.py"]
        V["UserCreate, ProductCreate, OrderCreate<br/>Pydantic v2 bounds"]
    end
    subgraph Application["Application layer — app.py 16-64"]
        R["Eight route handlers, all sync def"]
        H["Credential calls"]
    end
    subgraph Persistence["Persistence layer — database.py + models.py"]
        G["get_db generator dependency"]
        O["ORM models User, Product, Order"]
    end
    subgraph Store["Embedded store"]
        DB[("shop.db — single SQLite file")]
    end
    B --> U
    A --> U
    U --> R
    R --> V
    R --> T
    R --> S
    R --> D
    R --> G
    R --> H
    H --> P["security.py — PBKDF2-HMAC-SHA256"]
    G --> O
    O --> DB
```

*Figure 5.1 — Layered view and one-way dependency direction. Every arrow points away from the HTTP edge; nothing calls back into the application layer.*

### 5.1.2 Core Components

Nine components make up the system. The first table records each one's responsibility and the seams it participates in; the second records the properties an architect must weigh when reusing or extending it.

| Component Name | Primary Responsibility | Key Dependencies | Integration Points |
|---|---|---|---|
| Application and router (`app.py`) | Declare the ASGI app, mount static files, own the Jinja2 environment and all eight handlers | FastAPI 0.115.12, Starlette, Jinja2 3.1.5, SQLAlchemy 2.0.38 | The HTTP edge inbound; every other component outbound |
| Request contracts (`schemas.py`) | Bound and type the three write payloads before a handler runs | Pydantic 2.10.6 with `EmailStr` | Invoked by the router's body parsing; re-read by the OpenAPI generator |
| Persistence model (`models.py`) | Map `User`, `Product`, `Order` onto `users`, `products`, `orders` | `database.Base`, SQLAlchemy column types | Instantiated and queried by handlers; serialized straight to JSON |
| Database wiring (`database.py`) | Build the engine and session factory, expose `get_db` | SQLAlchemy 2.0.38, stdlib `sqlite3` | Resolved by the six data-bearing routes as a dependency |
| Credential handling (`security.py`) | Derive a salted PBKDF2 digest; compare in constant time | stdlib `hashlib`, `hmac`, `os` | Called by registration and sign-in only (`app.py:28`, `35`) |
| Landing page (`templates/index.html`) | Present a button and an output panel | Jinja2 variable substitution | Rendered by `GET /`; loads `/static/app.js` |
| Browser client (`static/app.js`) | Fetch `/products` on click and display the payload | Browser `fetch`, DOM `textContent` | Reaches the API same-origin through the `/static` mount |
| Automated suite (`tests/`) | Assert liveness, validation rejection and the purchase journey | pytest 8.3.4, httpx 0.28.1 via `TestClient` | Imports `app` in-process; no network socket |
| Container and pins (`Dockerfile`, `requirements.txt`) | Fix the interpreter, the seven dependency versions and the start command | `python:3.12-slim`, PyPI | Build-time only; defines the runtime envelope |

| Component Name | Critical Consideration | Architectural Consequence |
|---|---|---|
| Application and router | Carries every responsibility that a service layer would otherwise hold — validation dispatch, orchestration, pricing and persistence calls — in 49 lines (`app.py:16-64`) | Adding a business rule means editing the same module as every other rule; there is no seam to test one in isolation |
| Request contracts | `UserCreate` is reused as the sign-in body (`app.py:33`), so login requires a `name` of 2–80 characters that the handler then ignores | Credential verification's contract is coupled to registration's; loosening one loosens the other |
| Persistence model | Declared foreign keys are unenforced: `PRAGMA foreign_keys` was observed at `0`, so referential integrity rests solely on the two lookups at `app.py:51-54` | Any future write path must repeat the existence checks itself |
| Database wiring | One engine, no pool tuning, `journal_mode = delete` and a 5 s busy timeout observed | Writers serialize; throughput is capped by the commit rate of a single file |
| Credential handling | 120 000 PBKDF2-HMAC-SHA256 iterations run on a worker thread per call (`security.py:5`, `11`) | Each registration and sign-in occupies a pool thread for the full derivation; the pool is 40 wide |
| Landing page | Interpolates no server value at all (`templates/index.html`) | The page cannot leak stored data and needs no escaping review |
| Browser client | Writes every response through `textContent` (`static/app.js:3`, `7`, `8`) | Response payloads can never become markup in the output panel |
| Automated suite | Runs `TestClient` in-process against the same `shop.db` path as the server (`tests/test_api.py:4`) | Tests share the working-directory database and rely on unique `uuid4` emails for isolation (`tests/test_e2e.py:8`) |
| Container and pins | `COPY . .` with no `.dockerignore`, and `pytest` plus `httpx` installed in the production image (`Dockerfile:4-5`) | The shipped image carries its own test tooling, and any local database file in the build context enters the image |

### 5.1.3 Data Flow Description

Four ingress paths exist and they all terminate at the same two outputs — an HTTP response and, for the write paths, a committed SQLite transaction.

**Path 1 — HTML delivery.** `GET /` triggers `TemplateResponse("index.html", {"request": request})` (`app.py:16-18`). Jinja2 resolves the template from the `templates` directory configured once at `app.py:14`, compiles it, and caches the compiled form in the environment (auto-reload enabled, so an edit is picked up on the next request). No value is interpolated, no session is opened and no query runs, so the response body is byte-identical for every caller.

**Path 2 — Static asset delivery.** The page's single `<script src="/static/app.js">` (`templates/index.html:4`) reaches Starlette's `StaticFiles` mount (`app.py:13`), which reads `static/app.js` from disk and returns it with `last-modified` and `etag` headers and honours conditional requests with `304`. Neither path 1 nor path 2 touches the database.

**Path 3 — Catalogue read to the browser.** A click invokes the handler at `static/app.js:1`, which sets the output panel to `Loading...`, issues a same-origin `fetch("/products")` with no parameters, checks `response.ok`, and writes `JSON.stringify(payload, null, 2)` into the panel as inert text (`static/app.js:3-8`). Server-side, `list_products` opens a session, runs `query(Product).order_by(Product.id).all()` with no `LIMIT` (`app.py:39-41`), and lets FastAPI serialize the ORM instances. This is the system's only bidirectional data flow: a response body is consumed by another system, and that consumer validates only the HTTP status, never the payload's shape.

**Path 4 — Write flows.** Registration, product publication and order placement share one shape: the JSON body is parsed into a Pydantic model (rejecting the request with `422` before any handler line executes), the handler resolves a session, performs its existence checks, derives any computed value, then issues `add` → `commit` → `refresh` (`app.py:29`, `46`, `57`). Exactly three commit sites exist in the repository, so these three paths are the only ones that make anything durable. Sign-in follows the same path minus the commit, and order retrieval is a single indexed read.

**Integration patterns and protocols.** All application traffic is synchronous request/response over HTTP/1.1 with JSON bodies. There is no publish/subscribe, no webhook, no queue, no batch job, no scheduled task, no streaming response and no server push; nothing in the tree opens an outbound connection. The test modules bypass the network entirely by handing the ASGI application object to `TestClient`, so their flow is a function call rather than a socket exchange. Client-side, the only asynchrony is the browser's own `fetch` promise.

**Data transformation points.** Six places change the representation of data, and each is a candidate for the kind of defect that an architecture review looks for.

| Transformation | From → To | Mechanism | Location |
|---|---|---|---|
| Body parsing and validation | Raw JSON → Pydantic model | FastAPI body parameter with model construction; bounds from `Field` and `EmailStr` | `schemas.py:3-16`, `app.py:25`, `44`, `50` |
| Model to ORM keyword arguments | Pydantic model → column values | `Product(**payload.model_dump())`, which also silently drops unknown keys | `app.py:45` |
| Plaintext to stored credential | Password → `salt_hex$digest_hex` | 16-byte `os.urandom` salt, PBKDF2-HMAC-SHA256 at 120 000 iterations | `security.py:3-6` |
| Price to order total | Stored `price` and requested `quantity` → `total` | `round(product.price * payload.quantity, 2)`, computed server-side | `app.py:56` |
| ORM instance to JSON | Python attributes → response body | FastAPI's default encoder; no `response_model`, so all mapped columns are emitted | `app.py:30`, `41`, `47`, `58`, `64` |
| Route metadata to contract | Decorators and Pydantic models → OpenAPI 3.1.0 document | FastAPI's schema generator, cached by the framework | `app.py:12-64` |

**Key data stores and caches.** One store exists — the SQLite file `shop.db`, resolved relative to the process working directory — and there is no cache tier at any level: no Redis, Memcached, `lru_cache`, HTTP `Cache-Control` header or application-level memoization appears anywhere in the tree. What in-process state does exist is entirely incidental: the engine and session factory are module singletons (`database.py:4-5`), Jinja2 caches compiled templates, and SQLite keeps its own page cache and rollback journal. None of these is invalidated by application logic, and none is consulted to avoid a query.

```mermaid
flowchart LR
    subgraph Browser["Browser"]
        PAGE["index.html"]
        SCRIPT["static/app.js"]
        PANEL["Output panel"]
    end
    subgraph Server["One uvicorn process"]
        STATIC["StaticFiles /static"]
        TPL["Jinja2 renderer"]
        API["Eight handlers"]
        VAL["Pydantic validation"]
        HASH["PBKDF2 derivation"]
        SESS["Session per request"]
    end
    DB[("shop.db")]
    PAGE -->|"GET /static/app.js"| STATIC
    SCRIPT -->|"click: fetch /products"| API
    API -->|"200 JSON array"| PANEL
    API --> VAL
    API --> HASH
    API --> SESS
    SESS -->|"SELECT or INSERT then COMMIT"| DB
    TPL -->|"200 text/html"| PAGE
```

*Figure 5.2 — Data flow across the three boundaries. Only the write paths reach `shop.db` with a `COMMIT`; the browser flow terminates in a text node.*

### 5.1.4 External Integration Points

The system exchanges data with five parties beyond its own process. Two are runtime request/response peers, three are documentation-page asset sources consumed by a browser, and two more are build-time sources that never appear at runtime. No outbound application call exists, and no integration is configured — every one of them is hardcoded in the tree.

| System Name | Integration Type | Data Exchange Pattern | Protocol / Format |
|---|---|---|---|
| Web browser at `/` | Synchronous, inbound and same-origin | Request page, request script, then a click-triggered catalogue read rendered as inert text | HTTP/1.1; `text/html`, `text/javascript`, `application/json` |
| API consumer or SDK generator at `/openapi.json` | Synchronous, inbound, contract consumption | Pull the generated document; operations and payload bounds come from decorators and Pydantic models | HTTP/1.1; OpenAPI 3.1.0 JSON |
| `cdn.jsdelivr.net` — Swagger UI 5 and ReDoc bundles | Synchronous, browser-originated | `/docs` and `/redoc` pages fetch their CSS and script at view time; the API itself serves no such asset | HTTPS; CSS and JavaScript |
| `fonts.googleapis.com` | Synchronous, browser-originated | The ReDoc page requests the Montserrat/Roboto stylesheet | HTTPS; CSS with font declarations |
| `fastapi.tiangolo.com` | Synchronous, browser-originated | Both docs pages reference the project's favicon | HTTPS; image |
| SQLite file `shop.db` | In-process, not a network peer | Read and write through the driver; single writer, rollback journal | SQL over the stdlib `sqlite3` module |
| PyPI default index and `python:3.12-slim` | Build-time only | `pip install --no-cache-dir -r requirements.txt` during `docker build` | HTTPS; wheel and base image layers |

| System Name | SLA Requirements | Basis |
|---|---|---|
| Web browser at `/` | None specified. The client tolerates any failure by displaying a message and relies on the user clicking again; no timeout is set on the `fetch` call (`static/app.js:5`) | Repository contains no timeout, retry or availability commitment |
| API consumer or SDK generator | None specified. The only availability artefact is `GET /health` returning `{"status": "ok"}` without touching the database (`app.py:20-22`) | No `HEALTHCHECK` in `Dockerfile:1-7`, so nothing consumes the probe automatically |
| CDN and font sources | None specified. Documentation pages degrade to unstyled or non-interactive when the CDN is unreachable; the API contract remains fetchable at `/openapi.json` | FastAPI's default `swagger_js_url` and `redoc_js_url`, unconfigured |
| SQLite file | None specified. Writes wait up to the driver's 5 s busy timeout, then surface as an uncaught error and a `500` | Observed `busy_timeout = 5000`, `journal_mode = delete`; no handler catches the error |
| PyPI and base image | None specified. The build is unpinned at the image layer — the `python:3.12-slim` tag is mutable and the digest is not fixed — while the seven Python pins are exact | `Dockerfile:1`, `requirements.txt` |

Two properties of this table matter to anyone integrating with the system. First, every runtime peer except the two inbound ones is reached by a *browser*, not by the service, so an outage of `cdn.jsdelivr.net` degrades the documentation pages and nothing else. Second, because no SLA, timeout, retry or circuit-breaker exists at any integration point, the practical availability of the system is the availability of one container plus one writable directory.


## 5.2 Component Details

### 5.2.1 Application and Router Component

**Purpose and responsibilities.** `app.py` is the only module that knows an HTTP request exists, and it therefore carries every responsibility a service layer would otherwise hold:

- Create the schema as an import side effect: `Base.metadata.create_all(bind=engine)` at `app.py:11`, before the application object exists.
- Declare the application's identity: `FastAPI(title="Shop Demo API", version="1.0.0")` at `app.py:12`, which is what `/openapi.json` publishes.
- Assemble the two non-JSON serving paths: the `/static` mount at `app.py:13` and the Jinja2 environment rooted at `templates` at `app.py:14`.
- Declare all eight operations and perform their orchestration — existence checks, credential calls, price arithmetic and persistence calls (`app.py:16-64`).
- Convert results into responses. Seven of the eight handlers return ORM instances or plain dicts and let the framework serialize them; only registration hand-builds a dict (`app.py:30`).

**Technologies and frameworks.** FastAPI 0.115.12 on Starlette, with Jinja2 3.1.5 for templating and SQLAlchemy 2.0.38 `Session` objects injected per request. Uvicorn 0.34.0 is the server but is not referenced from the module — it is invoked by the container command (`Dockerfile:7`). All eight handlers are declared with `def`, not `async def`, so FastAPI executes each one in the AnyIO worker pool rather than on the event loop.

**Key interfaces and APIs.** The public surface is these eight operations plus the framework's documentation routes; no route declares a `response_model`, so responses are unvalidated encodings of whatever the handler returns.

| Operation | Success contract | Failure contracts | Persistence effect |
|---|---|---|---|
| `GET /` | `200` `text/html` from `index.html`, no value interpolated | None | None |
| `GET /health` | `200` `{"status": "ok"}`, no session and no query | None | None |
| `POST /users` | `201` `{id, name, email}` built by hand at `app.py:30` | `422` payload bounds; `409` email already registered | One `users` INSERT and COMMIT |
| `POST /login` | `200` `{"message": "Login successful", "user_id": …}` | `422` payload bounds; `401` invalid credentials for both unknown address and wrong password | Read only |
| `GET /products` | `200` array of every product ordered by `id` | None | One unbounded SELECT |
| `POST /products` | `201` the full ORM product, `id` included | `422` price, stock or name bounds | One `products` INSERT and COMMIT |
| `POST /orders` | `201` the full ORM order with server-computed `total` | `422` payload bounds; `404` user not found; `404` product not found | One `orders` INSERT and COMMIT |
| `GET /orders/{order_id}` | `200` the stored order | `422` non-integer path value; `404` order not found | One indexed SELECT |

Two interface properties deserve emphasis. First, `password_hash` cannot reach a client, but not because of any serializer policy: no route returns a `User` ORM instance, and the single route that returns user data builds a three-key dict at `app.py:30`. Second, the bodies are inconsistent by design — registration returns a hand-built subset, publishing and ordering return whole ORM rows — so a consumer cannot treat the response shapes uniformly.

**Data persistence requirements.** The component writes through exactly three commit sites (`app.py:29`, `46`, `57`) and never manages a transaction explicitly: it calls `add`, `commit` and `refresh` and leaves disposal to the injected dependency. No handler catches an exception, calls `rollback`, or retries.

**Scaling considerations.** The module holds only two module-level objects — the `FastAPI` instance and the Jinja2 environment — so it is stateless apart from those, and any number of processes could serve it *if* the store were not a single file. Two limits bound throughput: the 40-token thread pool, which every request occupies for its whole duration (including the 19.3 ms credential derivation), and SQLite's single-writer serialization at commit. Horizontal scaling by replica is not merely unconfigured but unsound: each replica would resolve `sqlite:///./shop.db` against its own filesystem and would therefore serve a different catalogue.

### 5.2.2 Request Contract Component

**Purpose and responsibilities.** `schemas.py` is the system's only input-validation boundary. It declares three Pydantic v2 models whose field constraints run during body parsing, before a handler line executes, which is what converts malformed input into a `422` rather than a persisted row. The same declarations also populate the request bodies in the OpenAPI document, so the contract and the runtime check cannot drift apart.

**Technologies and frameworks.** Pydantic 2.10.6 with the `email` extra, which supplies `EmailStr`, plus `Field` for length and range bounds (`schemas.py:1`).

| Model | Field | Constraint | Effect at the boundary |
|---|---|---|---|
| `UserCreate` | `name` | `min_length=2`, `max_length=80` | Rejects empty or single-character names |
| `UserCreate` | `email` | `EmailStr` | Rejects any syntactically invalid address with a `422` before the uniqueness query runs |
| `UserCreate` | `password` | `min_length=8`, `max_length=128` | Rejects short or oversized secrets; the upper bound also keeps the stored hash inside `String(256)` |
| `ProductCreate` | `name` | `min_length=2`, `max_length=120` | Matches the column width |
| `ProductCreate` | `price` | `gt=0` | Makes a zero or negative price unreachable, and makes the column default on `stock` unreachable too |
| `ProductCreate` | `stock` | `ge=0` | Bounds inventory at the edge, though no code later reads it |
| `OrderCreate` | `user_id`, `product_id` | plain `int` | Typed but unbounded; existence is the handler's concern, not the contract's |
| `OrderCreate` | `quantity` | `ge=1` | Rejects zero and negative quantities |

**Key interfaces and APIs.** Each model is consumed as a FastAPI body parameter type (`app.py:25`, `33`, `44`, `50`). The notable coupling is that `POST /login` reuses `UserCreate` as its credential body (`app.py:33`), so sign-in requires a `name` of 2–80 characters that the handler ignores, and a password of at least 8 characters is enforced even for a verification attempt. Because Pydantic's default extra policy applies, unknown keys are discarded: a client that sends `total` or `id` alongside an order has those keys dropped before the handler sees them, which is why a client-supplied price cannot reach the row.

**Data persistence requirements.** None. The component holds no state, opens no session and imports nothing from the persistence layer; it is a pure description of shape and bounds.

**Scaling considerations.** Validation cost is negligible next to the work that follows it. The binding constraint is sequencing, not throughput: every constraint is enforced before the session is resolved, so a request that the contract rejects never occupies a database connection.

### 5.2.3 Persistence Components

**Purpose and responsibilities.** `database.py` owns the only connection to durable state, and `models.py` describes what is stored. Together they provide three things to the rest of the system: an engine and session factory configured once at import, a `get_db` generator that gives each request its own session and closes it in `finally`, and three declarative classes whose attribute names become the JSON field names of every response.

**Technologies and frameworks.** SQLAlchemy 2.0.38's declarative ORM over the standard-library `sqlite3` driver; no separate driver package is pinned, so the SQLite version moves with the Python base image rather than with `requirements.txt`.

| Attribute | Configured value | Evidence |
|---|---|---|
| Engine URL | `sqlite:///./shop.db` — relative, so the file follows the process working directory (`/app` in the image) | `database.py:4` |
| Connect argument | `check_same_thread: False`, required because handlers run in the thread pool and each opens its own session | `database.py:4` |
| Session factory | `autocommit=False`, `autoflush=False`, bound to the engine | `database.py:5` |
| Session lifetime | One per request, yielded by `get_db` and closed in `finally` | `database.py:8-13` |
| Pooling | No pool class, size, timeout or `pool_pre_ping`; dialect defaults apply | `database.py:4-5` |
| Observed pragmas | `journal_mode = delete`, `busy_timeout = 5000`, `foreign_keys = 0` | Runtime inspection of `shop.db` |

| Table | Columns | Constraints and indexes | Architectural note |
|---|---|---|---|
| `users` | `id`, `name` `String(80)`, `email` `String(160)`, `password_hash` `String(256)` | Primary key on `id` plus a redundant `ix_users_id`; unique index `ix_users_email` | The unique index is the only uniqueness rule in the system and the only protection against a duplicate registration race |
| `products` | `id`, `name` `String(120)`, `price` `Float`, `stock` `Integer` default 0 | Primary key on `id` plus `ix_products_id`; no index on `name` or `price` | `stock` is written once and never read, so it carries no inventory behaviour |
| `orders` | `id`, `user_id`, `product_id`, `quantity`, `total` `Float` | Primary key on `id` plus `ix_orders_id`; declared foreign keys to `users.id` and `products.id` | The foreign keys are inert while `foreign_keys = 0`, so referential integrity is enforced only by the two existence queries at `app.py:51-52` |

**Key interfaces and APIs.** `get_db` is the sole interface used by the application layer, resolved through `Depends` on the six data-bearing routes. The ORM classes are used both as query targets and as response payloads, which is the open seam noted in Section 5.1.1: renaming a column renames a JSON field.

**Data persistence requirements.** Durability is the file itself. DDL runs once per process at import (`app.py:11`), creates only tables that are missing, and never alters an existing table, so there is no migration path — a column change against a populated `shop.db` diverges silently until a query fails. Every write is one `INSERT` followed by one `COMMIT`, with no explicit `rollback` anywhere; uncommitted work is discarded when `get_db` closes the session.

**Scaling considerations.** The store is the system's hard ceiling. `journal_mode = delete` admits one writer at a time; a competing commit waits up to the 5 s busy timeout and then fails as an uncaught error surfaced to the client as `500`. Reads are unrestricted but still served from one file on one filesystem, and no read replica, WAL mode, connection pool or external database is configured. Vertical scaling and a faster disk are the only levers available without changing the engine configuration.

### 5.2.4 Credential Handling Component

**Purpose and responsibilities.** `security.py` reduces a plaintext password to a storable string and checks a presented password against one, without ever storing or logging the secret. It is the sole reason `users.password_hash` can be a plain `String(256)` column.

**Technologies and frameworks.** The Python standard library only: `hashlib.pbkdf2_hmac`, `os.urandom` for the salt and `hmac.compare_digest` for the comparison (`security.py:1`). No third-party password-hashing library is pinned.

| Step | Implementation | Value observed | Location |
|---|---|---|---|
| Salt generation | `os.urandom(16)` per call, never reused | 16 bytes, 32 hex characters | `security.py:4` |
| Key derivation | `pbkdf2_hmac("sha256", password, salt, 120_000)` | 120 000 iterations; median 19.3 ms per call on the reference interpreter | `security.py:5` |
| Storage encoding | `salt.hex() + "$" + digest.hex()` | 97 characters total, well inside `String(256)` | `security.py:6` |
| Verification | Split on the first `$`, re-derive, compare in constant time | Median 19.3 ms; total comparison time does not depend on how many leading bytes match | `security.py:8-12` |
| Malformed-stored fallback | `except (ValueError, TypeError)` returns `False` | A stored value without `$` or with a non-hex salt yields an ordinary `401` rather than an error | `security.py:13-14` |

**Key interfaces and APIs.** Two functions, `hash_password(password) -> str` and `verify_password(password, stored) -> bool`, called from exactly two places: registration hashes at `app.py:28`, sign-in verifies at `app.py:35`. The interfaces are pure — no session, no I/O and no module state.

**Data persistence requirements.** The component persists nothing. It produces a string that the caller writes to `users.password_hash`; the format is self-describing, so verification needs no second column and no separate salt storage.

**Scaling considerations.** Each call is a fixed CPU cost of roughly 19 ms, which is the dominant per-request expense of both credential paths and roughly three orders of magnitude larger than a single-row SQLite read. Because each derivation runs on a pool thread, 40 simultaneous sign-ins saturate the pool for about 19 ms and queue every other request behind them. The cost is deliberately high — it is the system's only brute-force mitigation — and it is not tunable, since the iteration count is a literal. One defensive gap is worth recording precisely: the `except` clause covers `ValueError` and `TypeError` only, so a `None` stored value would raise `AttributeError` and escape the fallback. The `NOT NULL` column constraint is what keeps that unreachable in practice.

### 5.2.5 Presentation Components

**Purpose and responsibilities.** The two presentation artefacts provide the system's only human-facing surface: a page with a button and an output panel, and a nine-line script that fills the panel with the catalogue. Neither performs any business logic, and the page interpolates no server value at all, so there is nothing in it to escape.

**Technologies and frameworks.** HTML5 served by Jinja2 through `TemplateResponse` (`app.py:16-18`), and a plain browser script served by Starlette's `StaticFiles` mount (`app.py:13`) with no build step, bundler, framework or client-side dependency.

| Artifact | Responsibility | Technologies | Interface used |
|---|---|---|---|
| `templates/index.html` | Present the title, the load button and the output panel; load the script | HTML5, Jinja2 template resolution only | `GET /` |
| `static/app.js` | On click, set `Loading...`, fetch `/products`, render the JSON as text, or render a failure message | Browser `fetch`, `JSON.stringify`, `textContent` | `GET /products`; the `/static` mount; `#load` and `#output` elements |

**Key interfaces and APIs.** The script's only outbound call is `fetch("/products")` with no parameters, no headers, no timeout and no retry (`static/app.js:5`). It checks `response.ok` and nothing else — the payload's shape is never validated, and every value is written through `textContent`, so no product name can become markup.

**Data persistence requirements.** None. The client stores nothing: no `localStorage`, no cookie, no in-memory variable outside the click callback, so a reload or a second click discards the previous payload.

**Scaling considerations.** Both artefacts are read from the container filesystem per request. The static mount supplies `last-modified` and `etag` and answers a conditional request with `304`, so a browser can revalidate cheaply, but no `Cache-Control`, compression, CDN or asset pipeline is configured, and the response's freshness is therefore decided by the browser's heuristics rather than by policy.

### 5.2.6 Verification and Packaging Components

**Purpose and responsibilities.** Two artefacts bound the system: the test suite that demonstrates the three critical behaviours, and the two files that fix the environment in which everything else runs.

**Technologies and frameworks.** pytest 8.3.4 driving FastAPI's `TestClient`, which is transport over httpx 0.28.1 and calls the ASGI application in-process with no socket; a single-stage `python:3.12-slim` image; and seven exact dependency pins.

| Artifact | Role | Contents | Consideration |
|---|---|---|---|
| `tests/test_api.py` | Liveness and input rejection | Two tests: `GET /health` equality and a `422` for a negative price | Touches the same `shop.db` as every other run; no fixture isolates it |
| `tests/test_e2e.py` | The full purchase journey | One test issuing five sequential calls and asserting `total == 99.98` | Isolates only by generating a `uuid4`-based email (`tests/test_e2e.py:8`); products and orders accumulate across runs |
| `Dockerfile` | Runtime envelope | Seven instructions: slim base, `WORKDIR /app`, pins first, source second, `EXPOSE 8000`, exec-form `uvicorn` command | No `USER`, no `HEALTHCHECK`, no `ENV`, no `.dockerignore`, so the image runs as root and carries `tests/` plus any local database file |
| `requirements.txt` | Environment identity | Seven `==` pins with no dev/production split | Tests and the shipped image share one dependency set, so what is verified is exactly what runs |

**Key interfaces and APIs.** `pytest` must be run from the repository root so `from app import app` resolves; the container command is `uvicorn app:app --host 0.0.0.0 --port 8000`. Both paths import `app.py`, and therefore both create or open `shop.db` in the working directory.

**Data persistence requirements.** The suite writes real rows to the working-directory database and deletes nothing, so repeated runs leave an accumulating `users`, `products` and `orders` history. There is no teardown, fixture, transaction rollback or temporary database.

**Scaling considerations.** The image is single-stage, so test tooling and `httpx` ship to production; the base tag is mutable and unpinned by digest; and the container declares no health check, so the presence of `GET /health` has no operational effect until an external platform is configured to probe it.

### 5.2.7 Component Interaction Diagram

```mermaid
flowchart TB
    subgraph Framework["Framework components from pinned dependencies"]
        ROUTER["Starlette router"]
        BODY["Request body parsing"]
        SER["Response serialization"]
        OA["OpenAPI generator"]
    end
    subgraph Application["Application components"]
        HANDLER["Eight handler bodies<br/>app.py 16-64"]
        DEP["get_db generator<br/>database.py 8-13"]
        SEC["hash and verify<br/>security.py 3-14"]
    end
    subgraph Contracts["Contract component"]
        MODELS["UserCreate, ProductCreate, OrderCreate"]
    end
    subgraph Data["Persistence components"]
        ORM["ORM classes User, Product, Order"]
        ENG["Engine and SessionLocal"]
    end
    subgraph Presentation["Presentation components"]
        TPL["templates/index.html"]
        JS["static/app.js"]
    end
    CLIENTS["Browser and API consumer"]
    STORE[("shop.db")]

    CLIENTS -->|"HTTP/1.1"| ROUTER
    JS -->|"same-origin fetch /products"| ROUTER
    ROUTER -->|"decorator metadata selects one handler"| BODY
    BODY -->|"model construction and bounds"| MODELS
    BODY -->|"validated instance passed as an argument"| HANDLER
    ROUTER -->|"Depends resolution, once per request"| DEP
    DEP -->|"SessionLocal"| ENG
    DEP -->|"yielded Session argument"| HANDLER
    HANDLER -->|"hash_password and verify_password"| SEC
    HANDLER -->|"query, add, commit, refresh"| ORM
    ORM -->|"mapped attribute access"| ENG
    ENG -->|"SQL through pysqlite"| STORE
    HANDLER -->|"TemplateResponse"| TPL
    HANDLER -->|"ORM instances and plain dicts"| SER
    TPL -->|"rendered HTML"| SER
    ROUTER -->|"route and model metadata"| OA
    SER -->|"JSON or HTML response"| CLIENTS
    OA -->|"OpenAPI 3.1.0 document"| CLIENTS
```

*Figure 5.3 — Component-and-connector view. Connector labels name the mechanism rather than the traffic, so the diagram shows that the contract component is reached only through body parsing and the persistence components only through the injected session.*

Three seams in this view are worth naming. The framework components are not the system's code and are never subclassed, overridden or replaced, so their defaults *are* the architecture: serialization behaviour, validation envelopes and the documentation routes all come from FastAPI unmodified. `get_db` is the single connector between the application and persistence layers, so no handler can escape the session lifecycle. And `security.py` is called directly rather than injected, which is why it can be exercised independently of any request.

### 5.2.8 State Transition Diagrams

The application has its own lifecycle, distinct from the per-request and per-row machines in Section 4.4.12 through 4.4.14. Its states are process states, and the transitions that matter are the ones nobody wrote code for.

```mermaid
stateDiagram-v2
    [*] --> Imported : uvicorn imports app
    Imported --> StartFailure : create_all raises, for example a read-only working directory
    StartFailure --> [*] : process exits, no retry and no degraded mode
    Imported --> SchemaReady : missing tables created app.py 11
    SchemaReady --> Serving : module-level app, templates and engine bound
    Serving --> Serving : request handled in the thread pool, session opened and closed
    Serving --> Refused : validation or a guard rejects the request
    Refused --> Serving : response returned, session closed in finally
    Serving --> WriteContended : a commit waits for the single write lock
    WriteContended --> Serving : lock granted within the busy timeout
    WriteContended --> Uncaught : busy timeout of 5 s expires
    Uncaught --> Serving : no handler intervenes, the caller receives 500
    Serving --> Stopped : SIGTERM from the container runtime
    Stopped --> [*]
```

*Figure 5.4 — Application and store lifecycle. There is no recovery transition: the only exits from `Serving` are process termination.*

Reading the diagram against the code: `StartFailure` is reachable because `create_all` executes during import (`app.py:11`), so a storage problem at start-up prevents the process from serving at all rather than degrading. `WriteContended` carries no backoff, so the transition into `Uncaught` is terminal for that request but not for the process, which is why the system's failure mode under write pressure is a stream of `500` responses over a still-healthy `/health`. And because the image declares no `HEALTHCHECK` (`Dockerfile:1-7`), no state in this diagram is observed by the runtime.

### 5.2.9 Concurrency Sequence Diagram

Synchronous handlers, a bounded thread pool and a single-writer store interact in a way that no single-request sequence can show. The diagram below traces two concurrent orders.

```mermaid
sequenceDiagram
    autonumber
    participant A as Consumer A
    participant B as Consumer B
    participant EL as Event loop
    participant TP as Thread pool, 40 tokens
    participant SA as Session A
    participant SB as Session B
    participant DB as shop.db, rollback journal

    A->>EL: POST /orders user_id, product_id, quantity
    B->>EL: POST /orders user_id, product_id, quantity
    EL->>TP: dispatch handler A as a sync call
    EL->>TP: dispatch handler B as a sync call
    Note over EL: the event loop never blocks, both handlers run off-loop
    TP->>SA: SessionLocal via get_db
    TP->>SB: SessionLocal via get_db
    SA->>DB: SELECT user, SELECT product, then INSERT orders and COMMIT
    SB->>DB: SELECT user, SELECT product, then INSERT orders and COMMIT
    DB-->>SA: write lock granted, COMMIT returns
    Note over DB,SB: the second writer queues for up to busy_timeout of 5 s
    DB-->>SB: write lock granted after A commits
    SA->>SA: finally close
    SB->>SB: finally close
    SA-->>A: 201 order with server-computed total
    SB-->>B: 201 order with server-computed total
    alt A holds the write lock beyond 5 s
        DB-->>SB: OperationalError, database is locked
        SB-->>B: 500 uncaught, no retry and no idempotency key
    end
```

*Figure 5.5 — Concurrency across the event loop, the worker pool, the per-request sessions and the serialized writer.*

Three architectural consequences follow. Read concurrency scales to the pool width of 40 because reads take shared locks, so catalogue browsing is not serialized against itself. Write concurrency is one, regardless of pool width, so the pool's real function is to prevent the event loop from blocking during the 19.3 ms credential derivations and the writes that queue behind them. And the `alt` branch has no counterpart in application code: a lost write race produces a `500` that the caller cannot distinguish from a validation failure by status alone, and because `OrderCreate` carries no request key, a caller that resends may create a second order.


## 5.3 Technical Decisions

### 5.3.1 Architecture Style Decisions and Tradeoffs

The system's shape follows from a single constraint: everything must run as one process with no infrastructure. Each decision below is reconstructed from the code rather than from a record in the repository — no ADR file, design note or comment states a rationale anywhere in the tree — so the "basis" column cites the evidence that makes the choice observable.

| Decision | Alternative not taken | Basis in the code | Tradeoff accepted |
|---|---|---|---|
| One process, one container, all layers co-resident | Service split by capability, or a separate read and write service | Seven-instruction single-stage `Dockerfile` with one `uvicorn` command | Simplest possible deployment, at the cost of independent scaling for reads, writes and credentials |
| Package-by-layer, with all eight routes in one module | Package-by-feature, or a repository/service abstraction between handlers and ORM | `app.py` declares the app and every handler in 65 lines; no service, repository or unit-of-work module exists | Total traceability of a request in one file, at the cost of a module that every change touches |
| Cross-cutting concerns delegated to FastAPI and Starlette | Hand-written middleware for validation, serialization, documentation and static serving | `app.user_middleware` is empty; validation comes from Pydantic models; `/docs` and `/openapi.json` are framework defaults | Almost no framework-adjacent code to maintain, at the cost of inheriting every framework default unexamined — including an undocumented `422` envelope and CDN-hosted docs assets |
| Synchronous handlers executed in the worker pool | `async def` handlers with an async database driver | Not one handler is declared `async def`; the SQLite driver is synchronous, and `check_same_thread: False` exists precisely to allow the pool | Correct concurrency semantics for a blocking driver with no async plumbing to write, at the cost of a 40-token ceiling shared by every request |
| Persistence entities returned directly as response bodies | Explicit response models or DTOs | No route declares `response_model`; `return product` and `return order` return ORM instances (`app.py:47`, `58`); the OpenAPI document declares no `200`/`201` schema | No mapping layer and no duplication of field lists, at the cost of coupling the public contract to column names and of emitting every mapped column |

### 5.3.2 Communication Pattern Decisions

| Interaction | Pattern chosen | Pattern not chosen | Consequence |
|---|---|---|---|
| Client to server | Synchronous HTTP/1.1 request/response with JSON bodies | GraphQL, gRPC, HTTP form posts, batch endpoints | Every `POST` needs `python-multipart`, form handling or a schema layer that does not exist; the request body is the only input channel, and query strings and headers carry no parameters |
| Server to browser | A static page delivered once, then an explicit same-origin `fetch` on demand | Server-rendered data injected into the page, WebSocket or SSE push | The page cannot become stale *as HTML*, but nothing refreshes the panel except a click; no push channel, no polling and no cache invalidation to reason about |
| Server to store | Blocking driver calls inside the request, one session per request | Async driver, background worker, outbox or queue | Writes are visible when `commit` returns, so a caller sees its own write immediately; there is no path by which a write can complete after the response |
| Server to external systems | None — no outbound call at any point | Webhook, message publish, third-party API call | No egress required, no credential to manage, and no partial-failure semantics to design; also no integration capability, since none can be added by configuration |
| Browsers to documentation assets | Browser-side fetch of CDN bundles on `/docs` and `/redoc` | Locally vendored Swagger UI and ReDoc assets | The image carries no documentation UI code, at the cost of a runtime external dependency for those two pages only |
| Test to application | In-process ASGI call through `TestClient` | HTTP against a live server | The suite runs with no socket, no port and no server lifecycle, at the cost of not exercising the real network stack |

The JSON-only decision has a second-order effect worth recording: because `httpx` is pinned in `requirements.txt` but imported only by `TestClient` in the two test modules, the application itself has no HTTP client at all. Adding an outbound integration would therefore require a new dependency, not just configuration.

### 5.3.3 Data Storage Decisions

| Decision | Choice made | Basis | Tradeoff |
|---|---|---|---|
| Database engine | Embedded SQLite in one file | `sqlite:///./shop.db` at `database.py:4`; no server, no port, no credential | Zero provisioning and a trivially copyable backup, at the cost of one writer, no network access and no multi-host capability |
| Connection string form | Relative path resolved against the working directory | `./shop.db`, fixed by `WORKDIR /app` at `Dockerfile:2` | The image is deterministic, but launching from another directory silently creates a second, empty database |
| Persistence style | SQLAlchemy declarative ORM with query-per-handler | Three mapped classes in `models.py`; no raw SQL string appears anywhere | Parameterized queries come free and the schema is expressed once, at the cost of two object layers between JSON and a row |
| Session strategy | Per-request session from a generator dependency | `get_db` yields `SessionLocal()` and closes it in `finally` (`database.py:8-13`) | No connection or transaction leaks past a response, at the cost of a connection acquisition per request |
| Schema management | `create_all` as an import side effect, with no migration tool | `app.py:11`; no Alembic directory, script or version table | Cold start needs no operator step, but a schema change against a populated file is a manual operation |
| Monetary representation | IEEE-754 `Float` for `price` and `total` | `models.py:15`, `models.py:24`; total rounded once at `app.py:56` | No decimal library and no fixed-point arithmetic to configure, at the cost of binary rounding; a total serializes as `15.0`, not `15.00`, and accumulation across many rows would drift |
| Referential integrity | Declared foreign keys left unenforced by the engine | `foreign_keys = 0` observed; `models.py:21-22` vs the existence checks at `app.py:51-54` | No pragma listener to configure, at the cost of integrity resting entirely on handler code that any new write path must repeat |
| Temporal and audit columns | None — no `created_at`, status, soft-delete flag or history table | `models.py:1-25` | The schema is minimal, at the cost of being unable to order, age or revert anything: an order has no lifecycle beyond existence |
| Inventory | `stock` stored and bounded but never read or decremented | `models.py:16` and `schemas.py:11` are its only references; order creation never touches it | The column anticipates inventory without committing to it — verified by placing a quantity-5 order against `stock = 2`, which returned `201` and left `stock` at `2` |

### 5.3.4 Caching Strategy Decision

No application cache exists at any layer, and the decision is coherent at the system's present scale: one writer, a bounded working set, and a single process that would gain little from memoizing reads it can serve in a single indexed fetch.

| Layer | Caching present | Why this is defensible | What it costs |
|---|---|---|---|
| Application data | None — no `lru_cache`, Redis, Memcached or memoization appears in the tree | The only repeated read is `GET /products`, whose result is a single-table scan; an in-process cache would introduce invalidation on three write paths for a marginal gain | Every browse call hits SQLite and returns the whole table with no `LIMIT` (`app.py:41`), so per-call cost and payload grow linearly with the catalogue |
| HTTP response | No `Cache-Control`, `ETag`, `Last-Modified` or validator header set by any handler | Correct by omission: the API returns entity data that changes on write, and no invalidation policy is invented | No intermediary or browser can reuse a response; each click re-fetches and re-serializes the full catalogue |
| Static assets | Conditional GET supplied by the framework: `StaticFiles` emits `etag` and `last-modified` and answers `If-None-Match` with `304` (verified) | The mount is read-only and content-addressed by mtime, so framework defaults are correct without configuration | No `Cache-Control`, so freshness is left to browser heuristics; no compression and no CDN in front of it |
| Templates | Jinja2's compiled-template cache, `auto_reload` enabled (verified: cache size 1 after first render, edits picked up) | Rendering cost is paid once per process; the template interpolates nothing, so a stale cache could not serve stale data | Irrelevant at this scale; it adds one in-process object that must be re-warmed per process |
| Session and identity | None, because there is nothing to cache: no token, cookie or session record exists | Nothing to invalidate, nothing to expire, no cache poisoning surface | Identity cannot be reused at all — the same absence seen from the security side |

The practical reading is that the system has no caching *requirement*, only an unbounded-read *problem*: `GET /products` returns every row every time with no pagination, so the first fix for scaling this endpoint is a `LIMIT` or a projection, not a cache.

### 5.3.5 Security Mechanism Decisions

| Concern | Mechanism chosen | Evidence | Residual gap |
|---|---|---|---|
| Password storage | PBKDF2-HMAC-SHA256, 120 000 iterations, 16-byte per-user random salt, `salt_hex$digest_hex` encoding | `security.py:3-6`; measured 19.3 ms per derivation | No bcrypt, scrypt or Argon2 is pinned, and the iteration count is a literal that no configuration can raise |
| Credential comparison | `hmac.compare_digest` on the derived hex digests | `security.py:12` | Correct, and the fallback returns `False` rather than raising for a malformed stored value |
| Authentication | Credential verification only: `POST /login` answers `200` with `message` and `user_id` | `app.py:32-37`; no token, cookie, session or `Authorization` handling exists in the tree | No credential is issued, so no later request can prove identity; the OpenAPI document declares no `securitySchemes` |
| Authorization | None | `GET /orders/{order_id}` returns any order to any caller (`app.py:60-64`); no handler compares the caller with `order.user_id` | Any client that can guess an identifier can read another buyer's order, including `user_id`, `product_id` and `total` |
| Transport security | Plain HTTP; TLS is not configured in the image or the server command | `Dockerfile:7` passes only `--host` and `--port` | Passwords cross the network in cleartext unless a terminating proxy is added outside the repository |
| Transport concurrency control | Not applicable: no cookie is set, so there is no ambient credential for a cross-site request to ride on | No `Set-Cookie` in any handler; no CSRF token anywhere | Correct for a stateless design, and a gap the moment a session mechanism is introduced |
| Input validation | Pydantic model bounds before any handler line, plus path-type coercion | `schemas.py:3-16`, `app.py:60-61`; `422` verified for invalid email, short password, negative price and non-integer id | Constraints are shape-level only: `OrderCreate` bounds no identifier, and no maximum request size, depth or rate is imposed |
| Mass assignment | Field whitelisting by the contract: unknown keys are discarded before the handler runs | Verified — a product payload carrying `id: 999` and an order payload carrying `total: 0.01` both stored server-chosen values | Correct by construction while `Product(**payload.model_dump())` is used; a future `setattr` loop would remove the protection |
| Injection | Parameterized statements through the ORM | No raw SQL, no string-formatted query and no `text()` construct appears in the tree | Correct; the only dynamic input reaches SQL as a bound parameter |
| Output encoding | Jinja2 autoescaping for the page, which interpolates no value; `textContent` for every client-side write | `templates/index.html`; `static/app.js:3`, `7`, `8` | No stored payload is ever rendered as markup, so the system has no XSS sink today |
| Secret material | None required or present | No key, token, password or certificate literal in the tree; no environment variable read | Deployment adds no secret management, but also no leak surface |
| Abuse throttling | None | No rate limit, lockout, captcha or per-address counter exists | PBKDF2's 19 ms cost is the only brake on password guessing, and it applies equally to a legitimate user |
| Cross-origin policy | None configured | `app.user_middleware` is empty, so no CORS middleware and no `Access-Control-*` header | Browser calls are same-origin only; a third-party browser client cannot call the API at all |

### 5.3.6 Decision Tree

The tree below reproduces the decisions actually taken, with the untaken branches retained so that a maintainer can see which precondition would have to change for a different choice to become correct.

```mermaid
flowchart TD
    START{"What constrains the deployment?"}
    START -->|"one container, no infrastructure"| MONO["Single-process layered monolith"]
    START -->|"independent scaling required"| SPLIT["Service split<br/>NOT TAKEN"]
    MONO --> STORE{"How is durable state held?"}
    STORE -->|"one filesystem, one writer acceptable"| SQLITE["Embedded SQLite in one file"]
    STORE -->|"multiple writers or replicas"| SERVER[("Client-server RDBMS<br/>NOT TAKEN")]
    SQLITE --> ACCESS{"How is the schema managed?"}
    ACCESS -->|"disposable data, cold start must be zero-step"| CREATEALL["create_all at import"]
    ACCESS -->|"schema must evolve in place"| MIGRATE["Migration tool<br/>NOT TAKEN"]
    SQLITE --> MONEY{"How are amounts represented?"}
    MONEY -->|"simplicity preferred"| FLT["IEEE-754 Float, rounded once"]
    MONEY -->|"exact accounting required"| DEC["Numeric or Decimal<br/>NOT TAKEN"]
    MONO --> CONC{"What does the driver support?"}
    CONC -->|"blocking synchronous driver"| SYNC["Sync handlers on a 40-token pool"]
    CONC -->|"async driver available"| ASYNCH["async def handlers<br/>NOT TAKEN"]
    MONO --> CONTRACT{"Who owns the response shape?"}
    CONTRACT -->|"speed of change over stability"| PASSTHRU["ORM entities serialized directly"]
    CONTRACT -->|"contract must be stable"| DTO["response_model DTOs<br/>NOT TAKEN"]
    MONO --> IDENT{"Must identity survive a request?"}
    IDENT -->|"no, verification only"| STATELESS["Return message and user_id, issue no credential"]
    IDENT -->|"yes"| TOKEN["Token or session store<br/>NOT TAKEN"]
    STATELESS --> SEQ["No CSRF surface<br/>no authorization decision possible"]
```

*Figure 5.6 — Decision tree. Every terminal labelled NOT TAKEN marks a branch whose precondition is absent from the current system.*

The tree also shows the dependency between decisions that makes the system coherent: choosing an embedded single-writer store forces synchronous handlers, which forces the thread pool, which forces the `check_same_thread` setting; and choosing to issue no credential at login removes the CSRF surface while simultaneously making authorization impossible. Changing any leaf without changing its parent breaks the arrangement rather than improving it.

### 5.3.7 Architecture Decision Records

No ADR file exists in the repository, so the records below are reconstructions from observable behaviour. Each states the decision, the force behind it and the consequence a maintainer inherits.

| ID | Decision | Force | Consequence |
|---|---|---|---|
| ADR-01 | Deploy as one container running one `uvicorn` process | Zero infrastructure and a single deployable artefact | Independent scaling is unavailable; the process is the unit of concurrency, failure and restart |
| ADR-02 | Keep all eight routes in `app.py`, with no service or repository layer | Direct traceability from URL to commit site | No seam to test business rules in isolation; every change touches the same module |
| ADR-03 | Persist to a single SQLite file with a relative URL | No server to provision and a copyable backup | One writer, no horizontal scale, and a database store whose location depends on the working directory |
| ADR-04 | Create the schema at import with `create_all`, without migrations | Cold start needs no operator step | Model changes against a populated file are manual, and a schema mismatch surfaces only when a query fails |
| ADR-05 | Validate at the edge with Pydantic and let the framework serialize | No hand-written validation or DTO code | Input is well-guarded while output is untyped: `password_hash` is safe because no route returns a user entity, not because a serializer policy enforces it |
| ADR-06 | Handle every request synchronously in the worker pool | The driver is synchronous and the handlers are simple | The event loop never blocks, but 40 concurrent requests is a hard ceiling and the 19 ms derivation occupies a token each |
| ADR-07 | Hash with PBKDF2-HMAC-SHA256 at 120 000 iterations using the standard library | No extra dependency and a respectable work factor | The count is a literal and the encode/decode format is bespoke rather than a standard `crypt` string |
| ADR-08 | Verify credentials without issuing any credential | Statelessness, and no session store to build | No request carries identity, so no endpoint can authorize; order retrieval is public by construction |
| ADR-09 | Introduce no cache and no observability toolkit | Keeps the dependency set at seven pins with no operational surface | Nothing to configure, and nothing to observe: performance, errors and usage are invisible to the system itself |

Two of these records carry latent cost that a reader of the code alone would miss. ADR-05 and ADR-08 together mean the API's confidentiality properties rest on which handlers happen to return which objects rather than on a policy: registration's hand-built dict (`app.py:30`) is the only reason `password_hash` never leaves the process, and the absence of any credential at login (`app.py:37`) is the only reason there is no CSRF surface to defend. ADR-03 and ADR-06 together mean that a single slow commit does not degrade gracefully: the write lock queues every other writer, and the first request to exceed the 5 s busy timeout receives a `500` that carries no application-level detail.


## 5.4 Cross-Cutting Concerns

### 5.4.1 Monitoring and Observability

The system observes itself through exactly two mechanisms, both supplied by the runtime rather than by its own code: a constant liveness route and the server's own console output. No metric, counter, histogram, gauge, exporter, health-of-dependency check or application performance monitor exists anywhere in the tree.

| Signal | Available | Source | Limitation |
|---|---|---|---|
| Liveness probe | Yes — `200 {"status": "ok"}` | `GET /health` at `app.py:20-22`, a dict literal with no session and no query | Proves only that the module imported and the router is serving. Verified: it returned `200` while every write to the store was failing |
| Access records | Yes, per request | Uvicorn's own access log on stdout, e.g. `INFO: 127.0.0.1:43070 - "GET /health HTTP/1.1" 200 OK` | Client address, method, path and status only — no duration, no response size, no request identifier |
| Exception records | Yes | Uvicorn's error log on stderr, with a full traceback | See Section 5.4.2: the traceback can contain user data |
| Process lifecycle | Yes | Server start-up and shutdown lines | No readiness distinction, no version stamp, no configuration echo |
| Contract | Yes, generated | `/openapi.json`, OpenAPI 3.1.0 | Describes the interface, not the system's state |
| Metrics, tracing, profiling | No | No `prometheus_client`, OpenTelemetry, StatsD or APM dependency is pinned, and no `/metrics` route exists | Latency, throughput, saturation and error rate cannot be derived from the system |
| Dependency health | No | Nothing queries the database to answer a health question | An unwritable or missing store is invisible to any probe |

The single most consequential property is the one verified in Section 5.4.6: `GET /health` is a *liveness* signal, not a *readiness* signal. It touches no session, so a process whose database is gone, locked or corrupt still answers `200` and still serves the page, the static script and `/openapi.json`. An orchestrator configured against this probe would therefore keep routing traffic to an instance that cannot complete a single data operation. Compounding that, the image declares no `HEALTHCHECK` (`Dockerfile:1-7`), so nothing consumes the probe until a platform is configured to do so from outside the repository.

The dimensions an operator cannot currently answer are worth listing, because they define the observability work a production deployment would require:

- **Latency** — no timing is recorded for any request, so neither the 19.3 ms derivation cost nor the unbounded catalogue read is visible.
- **Throughput and saturation** — the 40-token thread pool and the single SQLite writer expose no queue depth, wait time or utilisation figure.
- **Error rate** — a `500` appears once in an access line and once as a traceback; nothing aggregates either.
- **Data volume** — table row counts and file size are observable only from the filesystem.
- **Business events** — registrations, publications and orders exist as rows and nowhere else; there is no event stream to consume.

### 5.4.2 Logging and Tracing

**Application logging is absent.** No module imports `logging`, calls `print`, defines a logger or configures a handler; a text search across every Python, JavaScript, HTML and Docker file finds no match. Every log line the system emits is produced by Uvicorn.

| Log class | Producer | Destination | Content |
|---|---|---|---|
| Access line | Uvicorn, one per request | stdout | Client socket, method, path, protocol and status only |
| Start-up and shutdown | Uvicorn | stderr | `Started server process`, `Application startup complete`, `Shutting down` |
| Uncaught exception | Starlette's error middleware re-raises to Uvicorn | stderr | The complete traceback, `ERROR: Exception in ASGI application` |
| Application event, state change, decision | Nobody | — | Nothing is logged at any point inside a handler, including on success, on refusal and before a commit |

**The traceback is the system's only detailed record, and it is also its only data-exposure risk in logs.** Verified on a live server: an uncaught `OperationalError` on `POST /users` wrote to stderr the SQLAlchemy stack, then `[SQL: INSERT INTO users (name, email, password_hash) VALUES (?, ?, ?)]` followed by `[parameters: ('Cor', 'c@example.com', '1b1c…$f01a…')]`. The bound-parameter rendering therefore places the submitted name, the email address and the full 97-character password hash into the container's log stream. The plaintext password is not exposed, because hashing happens before the insert, but the hash and the identifier are. It also echoes absolute source paths, which discloses the deployment layout.

| Tracing capability | Present | Detail |
|---|---|---|
| Correlation or request identifier | No | Nothing generates, propagates or returns one; no handler reads a header |
| Distributed trace context | Not applicable | No outbound call exists, so there is no downstream span to join |
| Structured or JSON logging | No | All output is Uvicorn's plain-text format; no formatter, encoder or field set is configured |
| Log levels or configuration | No | Only the default Uvicorn level; no `ENV`, no logging config file, no `--log-config` flag (`Dockerfile:7`) |
| Log shipping or retention | No | Output terminates in the container's console; retention is whatever the platform applies |
| User or session context | No | No log line can associate a request with a user, because identity never survives a request |

The practical consequence is that a failed purchase can be reconstructed only as an access line with a `500` status, possibly accompanied by a traceback that shows the SQL but not which business operation triggered it. Because registration and ordering both reach the same `INSERT` shape and neither logs, an operator diagnosing a `500` must reason from the timestamp and the path alone.

### 5.4.3 Error Handling Patterns

Four patterns are used, one for each tier of the stack, and there is no error taxonomy, no application error code, no exception hierarchy of its own and no global exception handler.

| Error class | Origin | Handling mechanism | Client-visible result |
|---|---|---|---|
| Malformed body or path | Pydantic model construction, `app.py:27`-style path coercion | Framework validation before the handler runs | `422` with a list of `{type, loc, msg, input, ctx}` objects, field-named — verified for a short name and a negative price |
| Undeclared route or method | Starlette routing | Framework default | `404` or `405`; verified both |
| Business rule refusal | Handler code | `HTTPException` with a status and a literal `detail` string, raised at five sites (`app.py:27`, `36`, `53`, `54`, `63`) | `409`, `401` or `404` with `{"detail": "…"}` |
| Malformed stored credential | `verify_password` | Local `try`/`except (ValueError, TypeError)` returning `False` | Treated as an ordinary `401`, never a `500` (`security.py:9-14`) |
| Store failure or constraint violation | SQLAlchemy and `sqlite3` | **None** — no handler has a `try`, `except` or `rollback` | `500` with no application-level body; verified |
| Client-side failure | Browser `fetch` | `catch` block writing a fixed message plus the error text (`static/app.js:8`) | `Unable to load products: <message>` in the output panel |
| Abandoned transaction | Any raised exception | `get_db`'s `finally` closes the session, discarding uncommitted work (`database.py:10-13`) | No partial row; the request simply fails |

Three properties define the pattern's character. First, **containment is delegated rather than coded**: FastAPI converts validation failures and `HTTPException` into responses, and Starlette's error middleware re-raises everything else to the server, so the application writes error *responses* only where it writes `HTTPException`, and error *records* nowhere. Second, **recovery is absent**: there is no retry, no backoff, no circuit breaker, no idempotency key, no dead-letter path and no explicit `rollback`; the caller is the recovery mechanism. Third, **the failure asymmetry between the write paths** matters operationally — registration is protected against duplication by the unique index on `users.email` (`models.py:8`), so an ambiguous `500` cannot create a second account, while `orders` has neither a unique constraint nor a request key (`models.py:18-24`), so a resend of an order that actually committed creates a second order and charges the buyer twice.

```mermaid
flowchart TD
    REQ(["Request enters the ASGI application"])
    subgraph Tier1["Routing and contract tier, framework code"]
        R1{"Route and method declared?"}
        R2["404 or 405 from the router"]
        V1{"Body and path satisfy the Pydantic models?"}
        V2["422 envelope: type, loc, msg, input, ctx"]
    end
    subgraph Tier2["Handler tier, app.py"]
        G1{"An explicit guard fails?"}
        G2["HTTPException with a literal detail string<br/>409, 401 or 404"]
        B1["Business call: add, commit, refresh"]
    end
    subgraph Tier3["Driver tier, SQLAlchemy over sqlite3"]
        D1{"Statement and commit succeed?"}
        D2["Row read or transaction committed"]
        D3["OperationalError, IntegrityError or DatabaseError"]
    end
    subgraph Tier4["Boundary exit and record keeping"]
        E1["Status with a JSON body"]
        E2["500 with no application-level detail"]
        E3["Traceback with SQL and bound parameters<br/>written to the server log"]
        CLOSE["get_db finally closes the session<br/>uncommitted work discarded"]
    end
    REQ --> R1
    R1 -->|"no"| R2
    R1 -->|"yes"| V1
    V1 -->|"no"| V2
    V1 -->|"yes"| G1
    G1 -->|"yes"| G2
    G1 -->|"no"| B1
    B1 --> D1
    D1 -->|"yes"| D2
    D1 -->|"no"| D3
    R2 --> E1
    V2 --> E1
    G2 --> E1
    D2 --> E1
    D3 --> E2
    D3 --> E3
    E1 --> CLOSE
    E2 --> CLOSE
```

*Figure 5.7 — Error propagation by tier. The only tier that produces no client-visible outcome of its own is the driver tier's failure branch, which splits into a detail-free response for the caller and an over-detailed record for the operator.*

The diagram isolates the asymmetry the code creates: every deliberate refusal produces a body a caller can act on, while the single unhandled class produces a body that says nothing and a log entry that says too much. It also shows that no path reaches the session without passing `get_db`, which is why the absence of `rollback` is survivable — the close is the rollback.

### 5.4.4 Authentication and Authorization

**Authentication is a credential check, not a session.** `POST /login` looks up the user by email and compares a derived digest (`app.py:32-37`); on success it returns a message and an integer. Nothing is issued, stored or returned that a subsequent request could present, so every other request arrives anonymous regardless of what happened before. The OpenAPI document confirms this at the contract level: it declares no `securitySchemes` and no security requirement on any operation.

| Control | Implemented | Mechanism | Gap |
|---|---|---|---|
| Password verification | Yes | PBKDF2-HMAC-SHA256, 120 000 iterations, per-user 16-byte salt, constant-time comparison (`security.py:3-14`) | Iteration count is a literal; no rehash-on-login path for a future parameter change |
| Password policy | Partially | 8–128 characters enforced at the contract (`schemas.py:6`) | No complexity, breach, reuse or expiry rule; no reset, change or recovery flow exists |
| Credential issuance | No | Login returns `{message, user_id}` only | No token, cookie, session row or API key, so identity cannot be presented |
| Request authentication | No | No dependency reads a header or a cookie; `Depends` is used only for the database session | Any caller can invoke every operation |
| Authorization | No | `GET /orders/{order_id}` returns the row to whoever knows the identifier (`app.py:60-64`) | No ownership check; no role, scope or tenant concept; the enumeration surface is a sequential integer |
| Account enumeration on login | Mitigated | One undifferentiated `401 "Invalid credentials"` for both an unknown address and a wrong password | — |
| Account enumeration on registration | Not mitigated | `409 "Email already registered"` (`app.py:27`) discloses that an address is registered | The uniqueness message is a deliberate usability trade that leaks membership |
| Transport protection | No | Plain HTTP on `0.0.0.0:8000` (`Dockerfile:7`) | Credentials cross the network in cleartext absent an external TLS terminator |
| Abuse throttling | No | No rate limit, lockout, delay or per-address counter | The 19 ms derivation is the only brake on guessing, and it slows legitimate users equally |
| Privilege of the process | Root | No `USER` instruction in `Dockerfile:1-7` | A compromised process owns the database file and the container filesystem; file permissions are not a boundary (verified: `chmod 444` on the database did not prevent writes) |

The framework's dependency mechanism is the extension point the design leaves open: `db: Session = Depends(get_db)` at six handlers (`app.py:25`, `33`, `40`, `44`, `50`, `61`) demonstrates that a credential-checking dependency would attach to any route without restructuring, and `FastAPI`'s built-in security utilities are available but unused. Until one exists, the system has authentication *in* it but no authentication *framework*: a caller can prove knowledge of a password and gain nothing by it.

### 5.4.5 Performance Requirements and SLAs

No service-level objective, latency target, throughput target, availability commitment, error budget or capacity plan exists in the repository. The following envelope is therefore derived from measured behaviour and from the structural limits recorded in Sections 5.1 through 5.3, and every figure below states which it is.

| Dimension | Observed or implied capability | Binding constraint | Basis |
|---|---|---|---|
| Credential derivation cost | 19.3 ms median, both directions, 19.2–19.4 ms range | 120 000 PBKDF2 iterations, fixed in code | Measured over 20 iterations each way |
| Credential throughput ceiling | Approximately 2 070 derivations per second | 40-token thread pool divided by 19.3 ms per derivation | Arithmetic ceiling from the pool width, not a benchmark; excludes query, commit and network time |
| Read concurrency | Up to 40 concurrent requests | The AnyIO default thread limiter, observed at 40 | Pool width; reads take shared locks so they do not serialize against each other |
| Write concurrency | Exactly 1 | SQLite rollback journal; one exclusive writer at a time | `journal_mode = delete` observed; no WAL, no queue, no batching |
| Write contention behaviour | Waits up to 5 s, then fails | `busy_timeout = 5000` observed | Verified failure mode is an uncaught `OperationalError` surfaced as `500` |
| Catalogue read cost | Grows linearly with row count; payload equals every row | No `LIMIT`, no pagination, no projection (`app.py:41`) | Response size and serialization cost scale with the table |
| Single-row lookup cost | One indexed primary-key or unique-index probe | Primary keys and `ix_users_email` | Schema inspection; no unindexed filter exists in any handler |
| Cold start | Import, DDL and object binding before the first request | `create_all` at import (`app.py:11`) | Deterministic and migration-free, at the cost of start-up failing outright on an unwritable directory |
| Availability | Equal to the availability of one container plus one writable directory | No replica, no failover, no health consumer | `Dockerfile:1-7` plus the absent `HEALTHCHECK` |
| Recovery time after restart | Process start-up only, provided the file survived | Rows live inside the container filesystem unless a volume is mounted | No volume is declared |
| Guaranteed response time | None specified | No timeout is set on the server, the handler or the browser `fetch` | No `--timeout-*` option, no client timeout (`static/app.js:5`) |

Two structural requirements follow for anyone setting an SLA on this system. The first is that the write rate ceiling is a property of the storage choice, not of the code: no amount of application threading raises it, so any target expressed in orders or registrations per second is bounded by commit latency on a single file. The second is that latency is dominated by credential work on exactly the two paths that matter for user-facing sign-up and sign-in — a deliberate trade that makes a login roughly three orders of magnitude more expensive than a catalogue read, and the reason the pool width, rather than the CPU, is the limiting resource during a burst of registrations.

### 5.4.6 Disaster Recovery

No backup, snapshot, replica, point-in-time recovery, restore script, migration tool or documented runbook exists. Recovery is a filesystem operation performed by an operator, and the system's own contribution is that `create_all` re-creates missing tables at import (`app.py:11`).

| Scenario | Impact | Recovery procedure | Data consequence |
|---|---|---|---|
| Container restarts with a volume mounted | Brief unavailability; DDL re-runs and finds the tables present | Restart the process | None — rows survive |
| Container restarts without a volume | Store created empty on the new filesystem | Restart the process | Total loss of every row, silently and repeatably |
| Process crash mid-request | One client sees a dropped connection | Restart the process | At most the in-flight transaction is lost; nothing partial is committed |
| Database file corrupt | Every write fails with `500`; reads may continue to serve from the pooled handle | Stop the process, restore a copy or delete the file so `create_all` rebuilds an empty schema | Total loss unless a copy exists |
| Database file replaced while the process runs | Reads continued to return pre-replacement rows while writes to the new file failed — verified | Restart the process so the pool discards stale handles | Depends on which copy the operator intends to keep; the running process cannot be trusted to reflect either |
| Schema drift after a model change | Queries fail only when the changed column is touched | Manual `ALTER` by an operator, or delete and recreate the file | Total loss under the delete-and-recreate route; there is no migration to avoid it |
| Write lock held beyond the busy timeout | One request fails with `500`; the process stays healthy | Resend the request | A resend of a committed order can duplicate it |
| Accidental deletion of a record | Not possible through the API | Not applicable | No delete route or cascade exists anywhere |
| Host or region loss | Total unavailability | Provision elsewhere, restore a file copy | Whatever the last copy contains |

| Recovery objective | Value | Basis |
|---|---|---|
| Recovery point objective (data loss tolerance) | Undefined; effectively "since the last time an operator copied `shop.db`" | No automated backup of any kind exists |
| Recovery time objective | Process start-up plus the time to place a file in the working directory | `Dockerfile:7`, `database.py:4` |
| Backup mechanism in the repository | None | No script, cron entry, sidecar or storage manifest appears in the tree |
| Restore verification | None | No route, test or check compares a restored file with expected contents |
| Failover | None | A single container with a file-backed store cannot fail over; a second replica would serve a different catalogue |

Three findings from the verification runs change what a recovery procedure must say. First, **replacing the database file under a live process does not take effect cleanly**: reads kept returning the previous data through the engine's pooled connection while writes to the new file failed, so a restore must be followed by a restart rather than by a file copy alone. Second, **file permissions are not a protection**, because the image runs as root — `chmod 444` on the database did not prevent a write. Third, **`/health` cannot gate a restart**, since it answered `200` throughout the store failure; any automated recovery must probe a data operation, such as a catalogue read, instead of the liveness route.


## 5.5 Architectural Assumptions and Constraints

### 5.5.1 Architectural Assumptions

The architecture is only sound while the assumptions below hold. None of them is written down anywhere in the repository — no comment, document or test states one — so each is reconstructed from the code that would break if it were false.

| ID | Assumption | Must hold because | Effect when false |
|---|---|---|---|
| A-1 | The process working directory is stable and writable, and `shop.db` is the single store of record | `sqlite:///./shop.db` is a relative URL (`database.py:4`), pinned to `/app` only by `WORKDIR` (`Dockerfile:2`) | Launching elsewhere silently creates a second, empty database; an unwritable directory makes `create_all` fail during import, so the process never serves |
| A-2 | Exactly one process owns the store | There is no replica, sidecar writer, shared volume or network endpoint for the database | N replicas hold N divergent catalogues, and a client's order history depends on which replica answered |
| A-3 | Sustained write concurrency fits a single serialized writer | `journal_mode = delete` admits one writer; the busy timeout is 5 s | Writes that wait longer than the timeout become `500` responses with no application-level detail |
| A-4 | The catalogue is small enough to return in one response | `GET /products` has no `LIMIT`, no pagination and no projection (`app.py:41`) | Response size, serialization cost and client memory grow linearly until the endpoint becomes unusable |
| A-5 | No workflow needs identity to survive a request | `POST /login` issues no credential (`app.py:32-37`) and no route accepts one | Any authorization requirement forces a new mechanism — a session store, token issuance and a dependency — not a configuration change |
| A-6 | TLS, and any proxy behaviour, is supplied outside the repository | The server command passes only `--host` and `--port` (`Dockerfile:7`) | Credentials and order data cross the network in cleartext, and the client's address in the access log is the proxy's |
| A-7 | Stored data is disposable, or can be migrated by hand | `create_all` creates missing tables and never alters existing ones (`app.py:11`); no migration tool exists | A model change against a populated file diverges silently until a query fails, and the simplest remedy deletes every row |
| A-8 | The `python:3.12-slim` tag resolves to a compatible interpreter and SQLite build | The base tag is mutable and not pinned by digest (`Dockerfile:1`), while the seven Python pins are exact | The SQLite version, and therefore the observed pragma behaviour, changes without any change in the repository |
| A-9 | Every client is cooperative about volume and payload size | No rate limit, concurrency cap, body-size limit, timeout or abuse control exists anywhere | A request flood would saturate the 40-token pool at 19.3 ms of work per credential call, so the most expensive endpoint is also the cheapest to abuse |
| A-10 | The advertised version `1.0.0` tracks observable behaviour | It is a literal in `FastAPI(title="Shop Demo API", version="1.0.0")` (`app.py:12`) and appears in `/openapi.json` | A consumer cannot distinguish a breaking change from a cosmetic one; no tag, changelog or build stamp ties the version to a revision |
| A-11 | An order references exactly one product with a positive quantity | `OrderCreate` carries a single `product_id` and a `quantity` (`schemas.py:13-16`) | Multi-line orders, carts and partial fulfilment cannot be represented, and the row model would have to change rather than gain a row |

### 5.5.2 Constraints Imposed by the Technology Set

The seven pins in `requirements.txt` fix what the architecture can do without adding a dependency. Each constraint below is a consequence of the current dependency set rather than a design preference.

| Constraint | Cause | Consequence for the architecture |
|---|---|---|
| Handlers must be synchronous | The SQLite driver is synchronous; no async driver is pinned | FastAPI runs every handler in the AnyIO worker pool, so 40 tokens is the concurrency ceiling and `check_same_thread: False` becomes necessary |
| One writer only | SQLite's rollback journal, with no WAL mode and no pool configuration | Write throughput is bounded by commit latency on one file; horizontal scaling is unsound rather than merely unconfigured |
| No output contract | No `response_model` is declared, and FastAPI serializes whatever the handler returns | Column names are wire field names; adding a column changes the API; there is no filter between an entity and the response |
| No validation of unknown keys beyond field whitelisting | Pydantic's default extra policy | A client-supplied `total` or `id` is silently dropped, which is what makes mass assignment impossible today |
| No schema evolution | No migration library is pinned and `create_all` only creates | Every model change is a manual operation on the file |
| No identity, metrics, cache or tracing capability | No dependency provides them, and no middleware is registered | Security, observability and caching all require new pins, so none can be switched on by configuration |
| Documentation UI assets are external | FastAPI's default Swagger UI and ReDoc URLs are unmodified | `/docs` and `/redoc` depend on `cdn.jsdelivr.net` and `fonts.googleapis.com` at view time; `/openapi.json` does not |
| One dependency set for tests and production | A single `requirements.txt` with no dev/production split | `pytest` and `httpx` ship in the image, and exactly what is tested is what runs |

### 5.5.3 Standards and Patterns Referenced

| Pattern or standard | Where it appears | Conformance note |
|---|---|---|
| Layered architecture | Presentation, contract, application and persistence modules with one-way imports (`app.py:6-9`, `models.py:2`) | Followed in dependency direction; not enforced, since handlers return persistence entities straight to the framework |
| Single-deployment monolith | One image, one process, one command (`Dockerfile:1-7`) | Followed completely; no module is independently deployable |
| Dependency injection with a request-scoped unit of work | `db: Session = Depends(get_db)` on six routes, closed in `finally` (`database.py:8-13`) | Followed for the database only; no other collaborator is injected, and `security.py` is called directly |
| Data-mapper ORM | Three declarative classes mapped to tables, queried through `Session` (`models.py`, `app.py`) | Followed, without a repository or unit-of-work abstraction above it |
| Stateless request handling | No cookie, token or session record exists | Followed, and it is the reason no CSRF control is required — but it also prevents authentication |
| OpenAPI 3.1.0 | `/openapi.json`, `/docs`, `/redoc`, generated from decorators and Pydantic models | Contract is accurate for requests and for `422`; no `200`/`201` schema and no `securitySchemes` are declared |
| HTTP status semantics (RFC 9110) | `201` on the three creations, `401`, `404`, `409`, plus `405` from routing | Followed, with one inherited quirk: `422 Unprocessable Entity` comes from WebDAV and is FastAPI's default validation status rather than an RFC 9110 core code |
| JSON as the only body format (RFC 8259) | Every request and response body | Followed; there is no form, multipart or XML path, and `python-multipart` is not a dependency |
| PBKDF2-HMAC-SHA256 password derivation | `security.py:5`, `11` at 120 000 iterations with a 16-byte random salt | Substantially above NIST SP 800-132's recommended minimum of 1 000 iterations, and below OWASP's published recommendation of 600 000 for HMAC-SHA256 as read at the time of writing; the value is a literal with no rehash-on-login path |
| Twelve-factor configuration | Nothing reads an environment variable; the engine URL, host, port and version are literals | Deviates deliberately from factor III, which is what makes the same image run unchanged everywhere and also makes any per-environment difference a code change |
| Health-check endpoint convention | `GET /health` returning a constant (`app.py:20-22`) | Endpoint follows the convention; the runtime does not, because no `HEALTHCHECK` is declared and the route does no dependency check |
| Idempotency for unsafe retries | Absent — no request key, no unique constraint on `orders` | Not followed; a resent order may be stored twice, while a resent registration cannot be, because `users.email` is unique |


## 5.6 References

Every statement in this section rests on the files below, on direct execution of the application and its suite, or on the two external standards consulted for Section 5.5.3.

**Application and library modules**

- `app.py` — the ASGI application, its eight operations, the `/static` mount, the Jinja2 environment, the import-time `create_all`, all five `HTTPException` sites, the three commit sites, the server-side price arithmetic, and the untyped responses that make ORM attributes the wire contract (`app.py:11-64`).
- `database.py` — the relative `sqlite:///./shop.db` engine URL, `check_same_thread: False`, the `sessionmaker` settings, `Base`, and the `get_db` generator whose `finally` is the system's only rollback (`database.py:1-13`).
- `models.py` — the three tables, the unique index on `users.email`, the declared-but-unenforced foreign keys, the `Float` monetary columns and the never-read `stock` column (`models.py:1-24`).
- `schemas.py` — the three request contracts, their length and range bounds, the absence of any response model, and the field whitelisting that blocks mass assignment (`schemas.py:1-16`).
- `security.py` — PBKDF2-HMAC-SHA256 at 120 000 iterations, the 16-byte `os.urandom` salt, the `salt$digest` encoding, `hmac.compare_digest`, and the `ValueError`/`TypeError`-only fallback (`security.py:1-14`).

**Presentation and verification assets**

- `templates/index.html` — the landing page, its single script reference, and the fact that no server value is interpolated.
- `static/app.js` — the click-triggered `fetch("/products")`, the `response.ok`-only check, and the `textContent` rendering that gives the page no markup sink.
- `tests/test_api.py` — the liveness and negative-price assertions, and the in-process `TestClient` that bypasses the network.
- `tests/test_e2e.py` — the five-call purchase journey, the `uuid4` email that is its only isolation, and the `total == 99.98` assertion.
- `tests/` — the folder holding both modules; it contains no `conftest.py` and no fixture, so tests share the working-directory database.

**Packaging and runtime**

- `Dockerfile` — the single-stage `python:3.12-slim` build, `WORKDIR /app`, the dependency layer before the source copy, the exec-form `uvicorn` command, and the absent `USER`, `HEALTHCHECK`, `ENV` and `.dockerignore`.
- `requirements.txt` — the seven exact pins that fix FastAPI 0.115.12, Uvicorn 0.34.0, SQLAlchemy 2.0.38, Pydantic 2.10.6, Jinja2 3.1.5, pytest 8.3.4 and httpx 0.28.1.
- `static/` — the folder served by the `/static` mount, whose conditional-GET behaviour was verified.
- `templates/` — the folder that Jinja2 resolves from, whose compiled-template caching was verified.

**Runtime verification performed for this section**

- Test suite run against the pinned set: three tests passed in 0.41 s.
- OpenAPI inspection: version 3.1.0, title `Shop Demo API`, version `1.0.0`, no `securitySchemes`, no `200`/`201` response schema, eight application paths plus four framework routes, `app.user_middleware` empty.
- Behavioural probes: duplicate registration `409`; invalid email and short password `422`; wrong and unknown credentials `401`; unknown order and user `404`; non-integer identifier `422`; quantity-5 order against `stock = 2` accepted with `stock` unchanged; client-supplied `id` and `total` discarded; undeclared route `404` and wrong method `405`.
- Storage inspection: `journal_mode = delete`, `busy_timeout = 5000`, `foreign_keys = 0`, the full DDL for all three tables and their indexes.
- Live server on a loopback port: one access line per request on stdout; an uncaught `OperationalError` producing a `500` with no body detail and a stderr traceback containing the SQL statement and its bound parameters, including name, email and password hash; `GET /health` answering `200` throughout the store failure; `chmod 444` on the database not preventing writes because the process runs as root; replacing the database file leaving reads served from a stale pooled handle while writes failed.
- Cost measurement: `hash_password` and `verify_password` both at 19.3 ms median over 20 iterations; stored hash length 97 characters.
- Cache behaviour: `/static/app.js` returning `etag` and `last-modified` and answering `If-None-Match` with `304`; the Jinja2 environment caching one compiled template with `auto_reload` enabled; no `Cache-Control` on any JSON route.
- Concurrency ceiling: the AnyIO default thread limiter observed at 40 tokens, and the traceback confirming `run_in_threadpool` dispatch for a synchronous handler.

**Internal cross-references**

- Section 1.2 System Overview — the component inventory and the eight-operation capability table, used as the baseline this section elaborates architecturally.
- Section 3.5 Databases & Storage — the storage attribute findings (`foreign_keys = 0`, `journal_mode = delete`) reused here as architectural constraints.
- Section 3.6 Development & Deployment — the build and container analysis, extended here into the runtime envelope recorded in Sections 5.2.6 and 5.4.6.
- Section 4.3 Technical Implementation — transaction boundaries, retry absence and caching absence, referenced rather than repeated.
- Section 4.4 Required Diagrams — the fourteen figures covering per-feature flows, the end-to-end sequence and the per-request state machines, which Section 5 complements with architecture-scoped Figures 5.1 through 5.7.

**External sources**

- [web] OWASP Password Storage Cheat Sheet — current recommendation of 600 000 PBKDF2-HMAC-SHA256 iterations, cited in Section 5.5.3 against the 120 000 implemented in `security.py`.
- [web] NIST SP 800-132, *Recommendation for Password-Based Key Derivation, Part 1* (December 2010) — the recommended minimum of 1 000 iterations, cited in Section 5.5.3 to place the implemented work factor above that floor.
- [web] OWASP Application Security Verification Standard 5.0 (May 2025) — the corroborating requirement of at least 600 000 PBKDF2-HMAC-SHA256 iterations.


# 6. SYSTEM COMPONENTS DESIGN

## 6.1 Core Services Architecture

### 6.1.1 Applicability Assessment

**Core Services Architecture is not applicable for this system.** The repository defines exactly one deployable unit — a single FastAPI application (`app.py:12`) shipped as one container image whose start command launches one `uvicorn` process (`Dockerfile:7`). Nothing inside the application crosses a network boundary: request validation, business logic, credential derivation and persistence all execute as function calls in that one process, and the data tier is the embedded `sqlite3` driver reading a file in the container's own working directory (`database.py:4`). There is no second deployable, no service registry, no broker, no cache tier and no peer to call.

The distributed vocabulary the section prompt assumes has no referent here, and that is a property of the code, not an inference. A text search across every Python, JavaScript, HTML, requirements and Docker file in the tree returns zero matches for `workers`, `gunicorn`, `discovery`, `consul`, `etcd`, `balanc`, `replica`, `circuit`, `retry`, `backoff`, `fallback`, `queue`, `celery`, `rabbit`, `kafka`, `redis`, and zero matches for any outbound HTTP, mail or cloud client. The complete import graph is `fastapi`, `sqlalchemy`, `pydantic` and the standard library (`app.py:1-9`, `database.py:1-2`, `models.py:1-2`, `schemas.py:1`, `security.py:1`), so there is no call site that a retry policy, circuit breaker or discovery client could wrap.

This section therefore documents the architectural equivalent for a single-service system, because the questions the prompt raises still have concrete answers: the module boundaries that stand in for service boundaries (6.1.2), the measured envelope in which the service scales and the point at which it stops (6.1.3), and the verified failure and recovery behaviour (6.1.4). Every number quoted below was measured against a copy of this repository running the exact `Dockerfile` start command with the pinned dependency set; every structural claim cites a file and line.

**Table 6.1.1-1 — Evidence of single-unit topology**

| Property | Observation | Evidence |
|---|---|---|
| Deployment units | One image, one `CMD`, seven `Dockerfile` instructions | `Dockerfile:1-7` |
| Processes per container | Exactly one process, no worker children, no supervisor | `Dockerfile:7`; live check of the started command returned a single process |
| Durable stores | One SQLite file, reached in-process, addressed by a relative URL | `database.py:4` |
| Internal network hops | None — no module opens a socket or resolves a host | Import graph in `app.py:1-9`; zero outbound-client matches repo-wide |
| Orchestration manifests | None — no compose, Kubernetes, Terraform, Procfile or CI file exists | Repo-wide file search returns only `Dockerfile` |
| Internal service interfaces | One Python call graph, no RPC, no message contract | `app.py:6-9`, `models.py:2` |

**Table 6.1.1-2 — Disposition of each required area**

| Required area | Applicability | Where this section treats it |
|---|---|---|
| Service boundaries and responsibilities | Applicable as *module* boundaries inside the single service | 6.1.2.1 |
| Inter-service communication patterns | Not applicable as network calls; the in-process call graph and the two real hops are documented instead | 6.1.2.2 |
| Service discovery | Not applicable — every address is a literal in `Dockerfile:7` and `database.py:4` | 6.1.2.3 |
| Load balancing | Not applicable inside the repository; no proxy, no target list, no `HEALTHCHECK` | 6.1.2.3, 6.1.3.2 |
| Circuit breaker patterns | Not applicable — no remote dependency to break the circuit on | 6.1.2.3, 6.1.4.5 |
| Retry and fallback | Not applicable as coded mechanisms; the caller is the recovery path | 6.1.2.3, 6.1.4.1 |
| Horizontal and vertical scaling | Applicable and measured, including the measured cost of replication | 6.1.3.1 |
| Auto-scaling triggers | Not applicable — no signal the system emits can drive a scaler | 6.1.3.2 |
| Resource allocation | Applicable — thread pool, connection pool and busy timeout are all fixed in code | 6.1.3.3 |
| Performance optimization | Applicable — what is present and what is absent are both enumerated | 6.1.3.4 |
| Capacity planning | Applicable — measured rates and the two hard ceilings | 6.1.3.5 |
| Fault tolerance | Applicable — heavy framework delegation plus one verified concurrency defect | 6.1.4.1 |
| Disaster recovery | Applicable — one recoverable artefact and a restart-only procedure | 6.1.4.2 |
| Data redundancy | Applicable — none exists; the journal provides crash consistency only | 6.1.4.3 |
| Failover | Not applicable — a single instance with a file-backed store cannot fail over | 6.1.4.4 |
| Service degradation | Applicable — observed degradation is latency first, failure second | 6.1.4.5 |

Two written sections already establish the premises this section builds on, and they should be read together with it: Section 5.1.1 records the same architecture as a "single-process, single-tier layered monolith delivered as one container" with "no service boundary, no message broker, no remote cache and no second deployable", and Section 5.5.1 states assumption A-2, that exactly one process owns the store. The measurements below exist to show what that assumption costs.


### 6.1.2 Service Components

#### 6.1.2.1 Service Boundaries and Responsibilities

The only boundary in the system that has an operational consequence is the process boundary. Inside it, the code is divided by technical layer rather than by business capability, and those divisions are boundaries of convention held in place by the import graph, not by any runtime isolation. `app.py` imports from `schemas`, `models`, `database` and `security` (`app.py:6-9`); `models.py` imports `Base` from `database.py` (`models.py:2`); no module imports `app.py` except the two test modules. That direction is respected everywhere but is unenforced — handlers return ORM instances straight to the framework (`app.py:41`, `47`, `58`, `64`) with no `response_model` in between, so the persistence layer's column names are the public wire contract.

**Table 6.1.2-1 — Module-level boundaries and what each owns**

| Module | Responsibility | Owns |
|---|---|---|
| `app.py` | The ASGI application, the `/static` mount, the Jinja2 environment and all eight handlers (`app.py:12-64`) | Routing, orchestration, status-code policy, the three commit decisions (`app.py:29`, `46`, `57`) |
| `schemas.py` | The three write payloads and their bounds (`schemas.py:3-16`) | The request contract, and by derivation two thirds of the OpenAPI document |
| `models.py` | `User`, `Product`, `Order` mapped to `users`, `products`, `orders` (`models.py:4-24`) | Column names, types, the `users.email` unique index (`models.py:8`), the two foreign-key declarations |
| `database.py` | Engine, session factory, `Base` and the `get_db` generator (`database.py:4-13`) | Connection lifecycle and the URL literal that decides where data lives |
| `security.py` | PBKDF2 derivation and constant-time verification (`security.py:3-14`) | The stored credential format, `salt_hex$digest_hex` |
| `templates/index.html`, `static/app.js` | Landing page and browser-side catalogue fetch | The only client-side representation of the API |

Three business capabilities exist — identity, catalogue and ordering — and they are not separated by any boundary that matters at runtime. All three are served by handlers in the same module, over the same session dependency, against tables in the same file. The ordering capability reads across the other two in one request (`app.py:51-56`), which is the clearest illustration of why the single-service shape has an architectural benefit to weigh against its costs: the cross-domain operation needs no distributed transaction, no saga and no compensating action, because a single `COMMIT` covers it.

**Table 6.1.2-2 — Capability ownership and store effect**

| Operation | Handler | Store effect | Capability |
|---|---|---|---|
| `GET /` | `home` (`app.py:16-18`) | None | Presentation |
| `GET /health` | `health` (`app.py:20-22`) | None | Operations |
| `POST /users` | `create_user` (`app.py:24-30`) | `INSERT` + `COMMIT` | Identity |
| `POST /login` | `login` (`app.py:32-37`) | Read only | Identity |
| `GET /products` | `list_products` (`app.py:39-41`) | Read, unpaginated | Catalogue |
| `POST /products` | `create_product` (`app.py:43-47`) | `INSERT` + `COMMIT` | Catalogue |
| `POST /orders` | `create_order` (`app.py:49-58`) | Read identity, read catalogue, `INSERT` + `COMMIT` | Ordering |
| `GET /orders/{order_id}` | `get_order` (`app.py:60-64`) | Read by primary key | Ordering |

What the responsibilities table shows is a single service whose internal seams are clean in one direction only: control flows down through the four layers and data flows back up as raw entities. There is no boundary at which a future split could be made cheaply — a hypothetical identity service would have to take `users` and `security.py`, and the ordering path would then need a network call and a failure mode it currently does not have.

#### 6.1.2.2 Inter-Service Communication and Collaboration Patterns

There is no inter-service communication. Five interaction patterns exist instead, and only two of them leave the process.

**Table 6.1.2-3 — Interaction patterns in place of service calls**

| Interaction | Pattern | Transport | Evidence |
|---|---|---|---|
| Browser → application | Synchronous request/response, same origin | HTTP/1.1, JSON and HTML bodies | `static/app.js:5`; `app.py:16-64` |
| Application → store | Synchronous, per-request session, one transaction per write | In-process call into `sqlite3`, no socket | `database.py:4-13`; `app.py:29`, `46`, `57` |
| Application → credentials | Direct function call, no seam | Python call | `app.py:28`, `35`; `security.py:3-14` |
| Tests → application | In-process ASGI dispatch, no network | `TestClient` over the ASGI callable | `tests/test_api.py:2-4`, `tests/test_e2e.py:2-5` |
| Documentation pages → CDN | Browser-originated asset fetch at view time | HTTPS | FastAPI defaults, recorded in Section 5.1.4 |

**Composition.** FastAPI's dependency mechanism is the only collaboration mechanism in the system: six of the eight handlers declare `db: Session = Depends(get_db)` (`app.py:25`, `33`, `40`, `44`, `50`, `61`) and receive a session whose `finally` block closes it (`database.py:8-13`). Everything else is called directly — `hash_password` and `verify_password` are module functions invoked inline, and no repository, service class, unit-of-work or interface exists between a handler and a table. Adding a collaborator would mean adding a `Depends` parameter, which is the one extension point the design leaves open (Section 5.4.3).

**Synchrony.** All eight handlers are declared `def`, not `async def`, so FastAPI executes every one of them on the AnyIO worker pool and the SQLite driver is unbound from thread affinity by `check_same_thread: False` (`database.py:4`). Nothing in the tree publishes an event, schedules work, streams a response or runs a background task; there is no `BackgroundTasks` parameter, no scheduler and no queue. The consequence is that the request is the only unit of work the system can express, and the response is the only signal it can emit.

**Cost structure.** Because there is no hop between components, the per-request cost is entirely local: contract validation, one or two indexed queries, optionally a commit, and — on the two credential paths — a PBKDF2 derivation measured at 19.3 ms (Section 5.4.5). That derivation dominates sign-up and sign-in by roughly three orders of magnitude over a catalogue read, which is why the concurrency ceiling explored in 6.1.3 is a property of thread and connection limits rather than of any network budget. Figure 6.1.5-1 shows the whole interaction set on one page.

#### 6.1.2.3 Discovery, Load Balancing, Circuit Breaking, Retry and Fallback

None of these mechanisms exists, and in each case a specific property of the code takes its place. The distinction matters: the substitutes are not weaker versions of the same guarantee, they are the absence of it, made visible.

**Table 6.1.2-4 — Absent mechanisms and their substitutes**

| Mechanism | Present | Substitute in this system | Operational consequence |
|---|---|---|---|
| Service discovery | No | Two literals: `--host 0.0.0.0 --port 8000` (`Dockerfile:7`) and `sqlite:///./shop.db` (`database.py:4`) | Relocating the process or the store is an image or code change; a different working directory silently creates a second empty database (Section 5.5.1, A-1) |
| Load balancing | No | None — one process is the only target | Any balancing must be supplied outside the repository, and it has no readiness signal to steer by (6.1.3.2) |
| Health-gated routing | Partially | `GET /health` returns a constant `{"status": "ok"}` without touching the store (`app.py:20-22`) | Verified to answer `200` while every write failed, so a balancer would keep routing to a store-less instance (Section 5.4.1) |
| Circuit breaker | No | Immediate failure: an unhandled driver error becomes a `500` with no application body | No open, half-open or closed state, no failure counter, no automatic recovery when the store returns |
| Retry | No | The caller retries by hand; the browser's `catch` block only prints a message (`static/app.js:5-8`) | No backoff, no jitter, no attempt limit, no retry budget anywhere in the tree |
| Fallback | No | None — there is no cached copy, no stale read path and no default response | A store failure removes the data operations entirely rather than degrading them |
| Timeout | Only at the driver | SQLite `busy_timeout` of 5 000 ms (observed) | No server-side request timeout and no client timeout in `static/app.js` |
| Idempotency | Partially | The `users.email` unique index (`models.py:8`) makes a repeated registration safe | `orders` has no request key and no unique constraint (`models.py:18-24`), so a retried order can be stored twice |

Two consequences follow, and both are load-bearing for the resilience discussion in 6.1.4.

**Retry is unsafe on the order path.** Because order creation is neither idempotent nor guarded by a unique constraint, a client or proxy that retries `POST /orders` after an ambiguous failure can duplicate a purchase; the same retry against `POST /users` fails cleanly with a constraint violation. Any future retry layer must therefore be confined to reads until an idempotency key exists.

**Health cannot gate traffic.** The one probe the system exposes is a constant, so an external load balancer, orchestrator or circuit breaker configured against `/health` would treat a container that cannot reach its store as healthy. The evidence is direct: during a verified store failure, `/health` returned `200` while every write returned `500`. The only signal that reflects real capacity is a data-bearing request.


### 6.1.3 Scalability Design

#### 6.1.3.1 Horizontal and Vertical Scaling Approach

The HTTP tier is genuinely stateless — no token, cookie or session row exists, so any request can be served by any process — but the data tier is a single file, and that single fact decides the scaling strategy. Measurement settles the question that documentation alone would leave open: adding a second process against the same `shop.db` does work and does share data, and it *reduces* write throughput by roughly six times.

**Table 6.1.3-1 — Measured effect of each scaling lever**

| Lever | Measured or derived effect | Binding constraint | Evidence |
|---|---|---|---|
| Second process, same `shop.db` | Write throughput fell from 114.5 rps to 19.1 rps; median write latency rose from 267.5 ms to 1 996.1 ms; no errors, all `201` | One SQLite writer, plus lock hand-off between processes | Measured: 120 writes at concurrency 60 on one process versus the same load split across two processes on one file |
| Second process, separate file | Each process serves its own catalogue and its own order history | Nothing shares rows; assumption A-2 of Section 5.5.1 fails | `database.py:4` resolves `shop.db` relative to the working directory |
| `uvicorn --workers N` | Would multiply processes contending for one file, reproducing the row above | `Dockerfile:7` passes no `--workers`; the image runs one process | `Dockerfile:7`; live check returned one process |
| More CPU in the same process | Raises credential throughput and JSON serialization speed; leaves commit serialization untouched | 120 000 PBKDF2 iterations per credential call (`security.py:5`, `11`) | Derived from the measured 19.3 ms derivation cost |
| More memory | Absorbs the unbounded catalogue payload and SQLite page cache | `GET /products` has no `LIMIT` (`app.py:41`) | Payload measured at 247 835 bytes for 5 001 rows |
| More I/O capability | Marginal: the file is small and the journal is `delete`, not WAL | One exclusive writer at a time | `journal_mode = delete` observed on the live file |

**Reads scale; writes do not.** Read traffic measured 2 220 rps for `GET /health` and 1 240 rps for `GET /products` on a single process at concurrency 20, with no write contention. A mixed workload of half reads and half writes reached 222.1 rps. In the same environment the write path plateaued near 115 rps regardless of whether concurrency was 20 or 60, while tail latency grew to about 0.68 s at p95. The pattern is the classic serialized-writer curve: throughput saturates and the excess turns into queueing, not into errors.

**The three concurrency ceilings.** The HTTP tier admits 40 concurrent handlers (the AnyIO default thread limiter, observed at 40 tokens), but only 15 can hold a database connection (SQLAlchemy `QueuePool` with `pool_size` 5 and `max_overflow` 10, observed on the engine built by `database.py:4-5`), and only one can commit at a time.

**Table 6.1.3-2 — Concurrency ceilings and what each caps**

| Ceiling | Value | Configured at | What it caps |
|---|---|---|---|
| Handler threads | 40 | AnyIO default, inherited — never configured | Total in-flight requests, including `/` and `/health` |
| Database connections | 15 (5 + 10 overflow, checkout timeout 30 s) | SQLAlchemy engine defaults; no pool arguments are passed | Data-bearing requests; the 16th waits up to 30 s for a checkout |
| Concurrent commits | 1 | SQLite rollback journal, `journal_mode = delete` | Write throughput and the shape of the latency tail |

The practical conclusion is that vertical scaling of a single process is the only lever the current architecture rewards, and that horizontal scaling is not a deployment flag but a data-tier replacement. Any replica count above one either divides one file's commit capacity or multiplies divergent catalogues. Figure 6.1.5-2 places the two admissible directions side by side.

#### 6.1.3.2 Auto-Scaling Triggers and Rules

No auto-scaling configuration exists, and — more importantly — the system emits nothing that could drive one. There is no metrics endpoint, no `HEALTHCHECK` in the image (`Dockerfile:1-7`), no latency record in any log and no request counter. The only externally observable signal is a constant liveness response.

**Table 6.1.3-3 — Candidate triggers and why none is usable today**

| Candidate trigger | Signal available | Why it cannot drive scaling | Evidence |
|---|---|---|---|
| CPU utilisation | None emitted by the application | CPU is dominated by PBKDF2 on two of eight routes, so CPU tracks sign-in traffic rather than total load | `security.py:5`, `11`; Section 5.4.5 |
| Request rate | Uvicorn access lines on stdout only, per request, no aggregation | Nothing consumes or aggregates them; no counter is exposed | Section 5.4.2 |
| Latency or queue depth | None | Queueing appears only as a latency tail (p95 ≈ 0.65 s at concurrency 20); it is invisible until a human measures it | Measured in 6.1.3.1 |
| Dependency health | None — `/health` does not touch the store | A scaler would scale on a probe that stays `200` through a total store failure | `app.py:20-22`; Section 5.4.1 |
| Database wait time | None | SQLite exposes lock waits only as latency; no pragma or metric is surfaced | `busy_timeout = 5000` observed |

**Rules that would be sound if a scaler were introduced.** The measurement in 6.1.3.1 constrains the answer to three statements. Scale *out* only after the store has been externalized to a server that accepts concurrent writers, because until then each additional replica removes write capacity. Scale *up* freely while the store remains a file, since one process benefits from CPU and memory without introducing contention. Never scale out on a CPU signal alone, because the most expensive route is the one least representative of total traffic. Scale-in is safe from a state perspective — no session, no in-flight state and no cache needs draining — which is the one property the stateless design contributes to autoscaling.

Until a readiness signal and a latency metric exist, the honest position is that this system cannot be auto-scaled, only sized by hand from the figures in 6.1.3.5.

#### 6.1.3.3 Resource Allocation Strategy

Every allocation that matters is fixed in code rather than in deployment configuration: no module reads an environment variable (zero matches for `os.environ` or `getenv` across the tree), the image declares no CPU or memory limit, and no orchestration manifest exists to declare one elsewhere.

**Table 6.1.3-4 — Resource allocation as observed at runtime**

| Resource | Allocation | Why it binds | Evidence |
|---|---|---|---|
| Application process | Exactly one `uvicorn` process, no workers, no supervisor | A second process on the same file measured six times slower for writes | `Dockerfile:7`; measured in 6.1.3.1 |
| Handler threads | 40 (AnyIO default limiter) | Caps in-flight requests; a credential-heavy burst occupies every token for 19.3 ms each | Observed with anyio 4.16.0 |
| Database connections | 15 maximum, 30 s checkout timeout | Tighter than the thread pool, so it is the real ceiling for data routes | Observed on the engine created at `database.py:4-5` |
| SQLite writer | One at a time, 5 s busy wait | Turns surplus write concurrency into latency, then into `500`s | `busy_timeout = 5000`, `journal_mode = delete` observed |
| Runtime privilege | Root — no `USER` instruction | File permissions are not a boundary; `chmod 444` did not prevent a write | `Dockerfile:1-7` |
| Image content | `pytest` and `httpx` installed alongside the runtime | The shipped image carries its test tooling; no dev/prod dependency split | `requirements.txt`, `Dockerfile:4-5` |
| CPU and memory limits | None declared anywhere in the repository | Sizing is whatever the platform applies externally | No compose, manifest or CI file exists |

The allocation plan the code implies is therefore static and identical in every environment: 40 threads, 15 connections, one writer, one process. That determinism is a real benefit — behaviour cannot drift between environments because nothing is configurable — and it is also the reason a capacity figure computed in one environment transfers to another only if the host's CPU speed is comparable, since the credential work that dominates two routes is bound by CPU instructions rather than by I/O.

#### 6.1.3.4 Performance Optimization Techniques

The techniques in place were chosen for brevity rather than for throughput, and they are worth separating from the ones conspicuously absent, because several of the absent ones are one-line changes with large effects.

**Table 6.1.3-5 — Optimization techniques present and absent**

| Technique | Status | Effect | Evidence |
|---|---|---|---|
| Per-request session with pooled connections | Present | Connections are reused across requests; no connect cost per call | `database.py:4-13` |
| Index-backed lookups | Present | Every handler filter is a primary key or the `users.email` unique index | `models.py:6-8`, `app.py:26`, `34`, `51-52`, `62` |
| Server-side total computation | Present | Order totals cannot be influenced by a client-supplied value | `app.py:56` |
| Conditional GET on static assets | Present | `ETag` and `304` responses from Starlette's mount | `app.py:13`; Section 5.1.3 |
| Compiled template cache | Present | Template re-read only when the file's mtime changes | `app.py:14` |
| Pagination or projection | Absent | The whole `products` table is serialized on every request | `app.py:41` |
| Response compression | Absent | No `GZipMiddleware`; middleware stack is empty | `app.user_middleware == []` |
| Application or HTTP caching | Absent | No cache layer, no `Cache-Control` on JSON routes | Zero `redis`/`lru_cache` matches repo-wide |
| WAL journal mode | Absent | Readers and the writer block each other | `journal_mode = delete` observed |
| Async handlers or async driver | Absent | Every handler occupies a pool thread for its full duration | All eight handlers are `def` |
| Rate limiting or body-size limits | Absent | The most expensive route is also the cheapest to flood | No middleware, no limit configured |

**Table 6.1.3-6 — Measured latency by route (single process, concurrency 20)**

| Route | p50 | p95 | Note |
|---|---|---|---|
| `GET /health` | 7.8 ms | 13.1 ms | No database access; 2 220 rps |
| `GET /products` | 15.3 ms | 20.1 ms | Serialization-bound; 1 240 rps |
| `POST /orders` | 32.3 ms | 650.3 ms | Commit-serialized, hence the wide tail |
| `POST /users` | 63.0 ms | 364.7 ms | 40 writes at concurrency 20; PBKDF2 at 19.3 ms per call |

The ordering of improvements follows from the tables. WAL mode and pagination address the two structural limits — reader/writer blocking and unbounded payload — and neither requires a new dependency. Compression would cut the catalogue payload materially but needs `GZipMiddleware` registered where the stack is currently empty. `uvicorn --workers` would raise read throughput only after the store stops being a file, and would degrade writes until then. Nothing in the list improves credential latency except lowering the iteration count, which is a security decision rather than a performance one.

#### 6.1.3.5 Capacity Planning Guidelines

Every figure below was measured against the pinned dependency set on a 64-core host with an in-process HTTP client, so it excludes real network latency while including all server work. Treat them as relative rather than absolute: a container with fewer effective cores will sit below the credential figures, because PBKDF2 is CPU-bound.

**Table 6.1.3-7 — Measured workload envelope for one process**

| Workload | Measured rate | Measured p95 | Planning note |
|---|---|---|---|
| Liveness reads | 2 220 rps | 13.1 ms | Upper bound on routing overhead; no store involved |
| Catalogue reads (5 rows) | 1 240 rps | 20.1 ms | Falls as the table grows, since the payload is unbounded |
| Order writes | 94.3 rps at concurrency 20; 114.5 rps at concurrency 60 | 650.3 ms / 679.8 ms | Throughput plateaus near 115 rps; extra concurrency converts to tail latency |
| Credential writes | 67.6 rps at concurrency 20 | 364.7 ms | Bound by the 15-connection pool and the 19.3 ms derivation, well below the arithmetic 2 070-per-second thread-pool ceiling |

**Four rules for sizing a deployment.**

1. **Budget writes against the plateau, not the peak.** Throughput stops improving near 115 writes per second while latency grows with admitted concurrency, so provision for a sustained write rate well below that figure and treat the gap as the burst allowance. Anything above the plateau becomes queueing, then `500`s once a commit waits past the 5 s busy timeout.
2. **Budget credentials separately.** Sign-up and sign-in consume a pool thread and a connection for 19.3 ms each, so a burst of registrations starves catalogue reads of connections rather than of threads. The measured 67.6 rps at concurrency 20 is the figure to plan against, not the thread-pool arithmetic.
3. **Budget the catalogue by bytes, not rows.** The response is every row and every column, measured at 247 835 bytes for 5 001 rows and 76.1 ms of server time. Capacity planning for `GET /products` is egress and client parse time, and it grows linearly until pagination is added.
4. **Budget one replica.** Write capacity cannot be raised by adding containers against the same file, so a plan that assumes N replicas provide N times the write throughput is contradicted by measurement (6.1.3.1). Read capacity may be replicated, at the cost of each replica serializing its own writes on the same file.

The prerequisites for any formal capacity commitment are absent today: no readiness probe, no latency metric, no queue-depth signal and no externalized store. Sections 5.4.5 and 5.5.1 record the same absence from the observability and assumption angles, and the figures here are the envelope an SLA would have to be written against.


### 6.1.4 Resilience Patterns

#### 6.1.4.1 Fault Tolerance Mechanisms

Fault tolerance in this system is almost entirely delegated: FastAPI converts contract violations and raised `HTTPException`s into responses, Starlette's error middleware re-raises everything else to the server, and `get_db`'s `finally` closes the session so uncommitted work is discarded (`database.py:8-13`). The application itself contains no error-handling layer over its data operations — no `try`, no `except`, no `rollback` — so the distinction between "contained" and "unhandled" is exactly the distinction between the framework's two paths.

**Table 6.1.4-1 — Failure modes and what contains them**

| Failure mode | Mechanism that contains it | Client-visible result | Evidence |
|---|---|---|---|
| Malformed or out-of-bounds body | Pydantic validation before the handler runs | `422` with field-level detail | `schemas.py:3-16` |
| Business rule refusal | `HTTPException` at five sites | `409`, `401` or `404` with a literal `detail` | `app.py:27`, `36`, `53`, `54`, `63` |
| Malformed stored credential | Local `try`/`except (ValueError, TypeError)` returning `False` | Ordinary `401`, never a `500` | `security.py:9-14` |
| Exception after a partial write | Session closed in `finally`; nothing committed | Request fails with no partial row | `database.py:10-13` |
| Duplicate email, sequential | Pre-check query | `409 "Email already registered"` | `app.py:26-27` |
| Duplicate email, concurrent | **Nothing** — the check and the insert are not atomic | 1 × `201` and 7 × unhandled `500` | Measured with 8 simultaneous registrations |
| Store lock held past 5 s | **Nothing** — no retry, no handler, no `rollback` | `500` with no application body, full traceback in the log | `busy_timeout = 5000` observed; Section 5.4.3 |
| Committed data across a crash | SQLite journal on commit | Rows survive; verified after `SIGKILL` | Measured: restart served the last committed order |
| Missing tables at start-up | `create_all` at import | Schema re-created, empty | `app.py:11` |

**The one verified defect is a genuine concurrency fault, not a theoretical one.** Eight simultaneous `POST /users` requests carrying the same email produced one `201` and seven `500`s — never a `409`. The pre-check at `app.py:26-27` reads before any concurrent transaction commits, so every caller passes it; the `users.email` unique index (`models.py:8`) then rejects seven inserts, and no handler catches the resulting `IntegrityError`. The behaviour is the textbook read-then-write race, and it is reachable by ordinary load rather than by an exotic interleaving: the server log recorded seven ASGI exceptions and the corresponding `UNIQUE constraint failed` statements. The correct fix is to catch the integrity error and translate it to the same `409` the sequential path produces, which would also remove the now-redundant pre-check.

**Containment is not recovery.** Nothing retries, nothing compensates and nothing escalates. `orders` has neither a request key nor a unique constraint (`models.py:18-24`), so an ambiguous failure on the order path leaves the client unable to distinguish "committed" from "not committed" and unable to retry safely — the property Section 5.4.3 identifies as the most consequential gap in the error model. Figure 6.1.5-3 maps these paths.

#### 6.1.4.2 Disaster Recovery Procedures

The recoverable unit is the process plus one file. Recovery is therefore a filesystem operation performed by an operator; the system contributes only the fact that importing `app.py` re-creates missing tables (`app.py:11`). Section 5.4.6 records the full scenario table and the observed recovery behaviour; this sub-section states the objective and the procedure in the terms a runbook needs.

**Table 6.1.4-2 — Recovery objectives**

| Objective | Current value | Basis |
|---|---|---|
| Recovery point (data loss tolerance) | Everything since an operator last copied `shop.db` | No backup, snapshot or replica mechanism exists in the tree |
| Recovery time | Process start-up plus the time to place a file in the working directory | `Dockerfile:7`; `database.py:4` |
| Verified restore path | Restore file, then restart — a file copy alone is insufficient | Measured: replacing the file under a live process left reads serving the previous data while writes failed |
| Recovery verification | Manual, and it must be a data-bearing request | `/health` returned `200` throughout a verified store failure |

**Procedure.**

1. Stop the process. There is no in-flight state to drain — no session, no token, no cache — so a stop loses at most the transaction in flight.
2. Place a known-good `shop.db` in the working directory the process will use. The URL is relative (`database.py:4`) and resolves against the process working directory, fixed to `/app` only by `WORKDIR` (`Dockerfile:2`).
3. Start exactly one process. A second one would serialize against the same file and, per 6.1.3.1, cut write throughput several-fold.
4. Verify with `GET /products` or `GET /orders/{order_id}`, never with `GET /health`, which is a constant and cannot see a broken store (`app.py:20-22`).
5. Confirm row counts against the last known figure; the schema is re-created empty if the file is absent, so a silent total loss looks exactly like a clean start.

Two caveats belong in the runbook. File permissions are not a boundary because the image runs as root — `chmod 444` on the database did not prevent a write — and the process cannot be trusted to notice a restored file while it is running, so step 1 is mandatory rather than cautious.

#### 6.1.4.3 Data Redundancy Approach

There is no redundancy at any layer. One file holds every row, the `Dockerfile` declares no volume, and no replica, snapshot, backup or point-in-time mechanism appears anywhere in the tree. What exists is *crash consistency*: SQLite's rollback journal keeps the file structurally valid across an abrupt termination, which is a different guarantee from redundancy and does not survive loss of the host.

**Table 6.1.4-3 — What the storage layer does and does not provide**

| Mechanism | Present | Protects against | Does not protect against |
|---|---|---|---|
| Rollback journal (`journal_mode = delete`) | Yes | Torn writes and partial commits during a crash; verified across `SIGKILL` | Loss of the host, the volume or the file; concurrent writers |
| `create_all` on import (`app.py:11`) | Yes | A missing or empty database at start-up | Any data loss — it rebuilds an empty schema, silently |
| `users.email` unique index (`models.py:8`) | Yes | Duplicate accounts, including under concurrency (as a `500`) | Duplicate orders — `orders` has no comparable constraint |
| Declared foreign keys | Declared only | Nothing at runtime — `PRAGMA foreign_keys` observed at `0` | Orphaned order rows; integrity rests on the two handler lookups at `app.py:51-54` |
| Second copy of the file | No | — | Everything: host loss, volume loss, accidental deletion, corruption |
| A second process reading the same file | Possible | Nothing; it is not redundancy | It makes writes slower (measured 6× throughput drop) without adding durability |

The practical reading is that durability is delegated to the storage medium and availability to whoever operates the container. A container restart with a mounted volume preserves every committed row; the same restart without one begins from an empty schema, twice-verified as a silent and repeatable outcome. Section 5.4.6 records the same conclusion from the operator's angle.

#### 6.1.4.4 Failover Configurations

There is no failover configuration, and the architecture forecloses most of the forms it could take. A single process with a file-backed store has no standby to promote, no shared endpoint to move and no replication channel to lag. Recovery is a restart, and a restart is only a recovery if the file outlives the process.

**Table 6.1.4-4 — Failover levels and their status**

| Failover level | Configured | Would function as failover | Evidence |
|---|---|---|---|
| Process supervision (supervisor, systemd, restart policy) | Not in the repository; may be applied externally | Yes, for a crash — it restarts the same process against the same file | `Dockerfile:1-7` has no `HEALTHCHECK` and no supervisor |
| Readiness-gated replacement | No | No — the probe is a constant, so a broken instance is never marked out | `app.py:20-22`; Section 5.4.1 |
| Active-passive replica | No | No — a second instance either shares the file (throughput collapse) or holds a divergent copy | Measured in 6.1.3.1 |
| Active-active across zones | No | No — nothing synchronizes rows between files | `database.py:4` |
| Database-level failover | Not applicable | The store is an embedded library, not a server | `database.py:4` |
| Traffic shifting between versions | No | No — no proxy, no target group, no health signal in the tree | Repo-wide search: no balancing or proxy configuration |

The one failover path that exists is therefore identical to the disaster-recovery path in 6.1.4.2: stop, restore the file if needed, start one process, verify with a data-bearing request. Anything stronger requires replacing the store with a server that supports concurrent writers and replication — an architectural change rather than a deployment setting.

#### 6.1.4.5 Service Degradation Policies

No degradation policy is written, configured or coded. What the system does under stress is nonetheless consistent and was measured: it degrades through latency first, then through hard failure, and the boundary between the two is the SQLite busy timeout.

**Table 6.1.4-5 — Observed degradation behaviour by stressor**

| Stressor | Observed behaviour | User-visible effect | Evidence |
|---|---|---|---|
| Rising write concurrency | Throughput plateaus near 115 rps; p95 grows to ≈0.65 s while every response stays `201` | Slower checkout, no errors | Measured at concurrency 20 and 60 |
| Accidental scale-out (two processes, one file) | Write throughput fell to 19.1 rps; p50 1 996 ms | Severe slowdown with no error signal to explain it | Measured 120 writes across two processes |
| Commit waiting beyond 5 s | Unhandled `OperationalError` | `500` with no application-level body | `busy_timeout = 5000`; Section 5.4.3 |
| Store unwritable | Writes fail; reads continue from pooled handles; `/health` still `200` | Split behaviour: part of the API works, nothing reports the fault | Verified in Section 5.4.6 |
| Database file replaced while running | Reads served pre-replacement rows, writes to the new file failed | Inconsistent answers depending on the endpoint | Verified in Section 5.4.6 |
| Credential burst | Pool threads and connections held for 19.3 ms each | Catalogue reads queue behind sign-ins | 15-connection pool observed; Section 5.4.5 |
| CDN unreachable | Documentation pages lose styling or interactivity; API unaffected | Only `/docs` and `/redoc` degrade | Section 5.1.4 |

**No degradation primitive exists to switch on.** There is no circuit state to open, no queue to shed from, no bulkhead separating the catalogue from the credential path, no rate limit and no cache to serve stale data from. Every mechanism above is an emergent property of resource limits rather than a designed response, which is why the failure at the end of the ladder is abrupt and uninformative: the transition from "slow" to "`500` with an empty body" has no intermediate step.

**The minimum set of levers the current code could support** — each requiring code, none requiring a new architecture — is a readiness probe that performs a `SELECT`, an exception handler that maps store errors to `503` so a caller can distinguish "retry later" from "bad request", a page-size limit on `GET /products` to cap the largest response, and a bound on concurrent credential work so sign-ins cannot starve reads. Sections 5.4.3 and 5.4.5 describe the same gaps from the error-handling and performance angles.


### 6.1.5 Service Architecture Diagrams

Three diagrams carry the architecture this section describes. Each is scoped to a single question, and each is referenced from the sub-sections that depend on it.

**Table 6.1.5-1 — Figure index**

| Figure | Question it answers | Referenced from |
|---|---|---|
| Figure 6.1.5-1 | What interacts with what, and where the only real hops are | 6.1.2.2 |
| Figure 6.1.5-2 | Which scaling directions the architecture rewards and which it rejects | 6.1.3.1 |
| Figure 6.1.5-3 | What happens on each failure path, and how the system degrades | 6.1.4.1, 6.1.4.5 |

**Figure 6.1.5-1 — Service interaction diagram**

The two client entry points and the single service are shown with the interaction patterns of 6.1.2.2. Every arrow inside the service box is a Python call on the same thread; the only edges that leave the process are the inbound HTTP requests, the store write, and the browser's separate fetch of documentation assets.

```mermaid
flowchart TB
    subgraph ClientTier["Client tier — outside the service boundary"]
        B["Web browser<br/>templates/index.html + static/app.js"]
        C["API consumer<br/>curl, generated SDK, TestClient"]
    end
    EDGE["ASGI server<br/>one uvicorn process, port 8000"]
    VAL["schemas.py<br/>Pydantic request contracts"]
    subgraph HandlerLayer["Handler layer — app.py 16-64, all synchronous"]
        H1["GET / and GET /health<br/>no store access"]
        H2["Identity<br/>POST /users, POST /login"]
        H3["Catalogue<br/>GET /products, POST /products"]
        H4["Ordering<br/>POST /orders, GET /orders/{id}"]
    end
    CRED["security.py<br/>PBKDF2-HMAC-SHA256"]
    DEP["database.py<br/>get_db session dependency"]
    ORM["models.py<br/>User, Product, Order"]
    STORE[("shop.db<br/>single file, single writer")]
    CDN["cdn.jsdelivr.net<br/>fonts.googleapis.com"]

    B -->|"page and script over HTTP/1.1"| EDGE
    C -->|"JSON request, JSON response"| EDGE
    EDGE --> H1
    EDGE --> H2
    EDGE --> H3
    EDGE --> H4
    H2 --> VAL
    H3 --> VAL
    H4 --> VAL
    H2 -->|"in-process call"| CRED
    H2 --> DEP
    H3 --> DEP
    H4 --> DEP
    DEP --> ORM
    ORM -->|"SELECT, or INSERT then COMMIT"| STORE
    B -->|"asset fetch at view time"| CDN
```

*Figure 6.1.5-1 — Service interaction. There is no inter-service edge: the single service is the whole call graph, and its only external dependency at runtime is a file.*

**Figure 6.1.5-2 — Scalability architecture**

The architecture admits scale-up and rejects scale-out, and the diagram shows why in structural terms: the three fixed ceilings sit between traffic and the one file, and replication either adds processes to the same file or splits the data.

```mermaid
flowchart TB
    LOAD["Incoming HTTP traffic"]
    subgraph Rewarded["Rewarded lever — scale up the one process"]
        VCPU["Additional CPU<br/>raises credential and serialization throughput"]
        VMEM["Additional memory<br/>absorbs catalogue payload and page cache"]
    end
    subgraph Ceilings["Fixed ceilings, none configurable"]
        THR["40 handler threads<br/>AnyIO default limiter"]
        CONN["15 pooled connections<br/>5 plus 10 overflow, 30 s checkout"]
        WRITE["1 concurrent commit<br/>rollback journal, 5 s busy wait"]
    end
    STORE[("shop.db<br/>one file, one writer")]
    subgraph Replicated["Rejected lever — replicate the service"]
        RA["Replica A<br/>own session pool"]
        RB["Replica B<br/>own session pool"]
    end
    SHARED["Shared file outcome<br/>measured 19.1 rps writes, p50 1 996 ms"]
    DIVERGE["Separate file outcome<br/>divergent catalogues, history split by replica"]

    LOAD --> THR
    VCPU --> THR
    VMEM --> THR
    THR --> CONN
    CONN --> WRITE
    WRITE --> STORE
    RA --> SHARED
    RB --> SHARED
    SHARED --> STORE
    RA --> DIVERGE
    RB --> DIVERGE
```

*Figure 6.1.5-2 — Scalability architecture. Only the vertical path reaches the store without adding contention; both replication paths degrade it.*

**Figure 6.1.5-3 — Resilience pattern implementation**

The response path, the data path and the degradation ladder are shown together, because the system's resilience is defined by what is missing from the middle column: no retry, no rollback, no handler for driver errors.

```mermaid
flowchart TD
    REQ(["Request admitted to the thread pool"])
    GUARD{"Contract or guard violation?"}
    RESP["422 from validation, or 409 / 401 / 404<br/>from an HTTPException, with a detail body"]
    Q["Indexed lookups for the referenced rows"]
    ADD["add, commit, refresh"]
    RACE{"Constraint or lock error raised?"}
    OK["200 or 201 with the row"]
    FIVE["500 with no application detail<br/>traceback carrying SQL and bound parameters"]
    CLOSE["get_db finally closes the session<br/>uncommitted work discarded"]
    RESTORE["Operator: stop process, restore shop.db,<br/>start one process, verify with a data request"]
    D1["Queueing under write contention<br/>p95 rises, every response still 201"]
    D2["Commit waits past 5 s<br/>hard 500, no intermediate state"]
    D3["Store unusable<br/>writes fail, reads may serve stale, /health still 200"]

    REQ --> GUARD
    GUARD -->|"yes"| RESP
    GUARD -->|"no"| Q
    Q --> ADD
    ADD --> RACE
    RACE -->|"no"| OK
    RACE -->|"yes, including concurrent duplicate email"| FIVE
    OK --> CLOSE
    RESP --> CLOSE
    FIVE --> CLOSE
    FIVE -->|"only when the store is the cause"| RESTORE
    OK --> D1
    D1 --> D2
    D2 --> D3
```

*Figure 6.1.5-3 — Resilience pattern implementation. Containment runs left to right; nothing in the data path returns to a retry, which is why the degradation ladder has no rung between slow and failed.*


### 6.1.6 References

- `app.py` — the ASGI application, the `/static` mount, the Jinja2 environment (`app.py:12-14`), `create_all` at import (`app.py:11`) and all eight handlers (`app.py:16-64`); source of the three commit sites (`29`, `46`, `57`), the five `HTTPException` sites (`27`, `36`, `53`, `54`, `63`), the constant `/health` route (`20-22`), the unpaginated catalogue read (`39-41`) and the server-computed order total (`56`).
- `database.py` — the SQLite URL literal and `check_same_thread` flag (`database.py:4`), the session factory (`5`) and the `get_db` generator whose `finally` closes the session (`8-13`); the file that fixes the single-store, single-writer topology and the engine whose pool limits were measured.
- `models.py` — the three table mappings (`4-24`), the `users.email` unique index (`8`) that makes concurrent registration fail with a constraint error, and the `orders` table with no unique constraint or idempotency key (`18-24`).
- `schemas.py` — the Pydantic request contracts and their bounds (`3-16`), the source of every `422` response.
- `security.py` — PBKDF2-HMAC-SHA256 at 120 000 iterations with a 16-byte salt (`3-6`) and the constant-time verification with its malformed-hash fallback (`8-14`), the cost that dominates credential capacity.
- `Dockerfile` — the seven-instruction single-stage image (`1-7`), including `EXPOSE 8000`, the exec-form `CMD` with no `--workers` flag that fixes one process per container, and the absence of `USER` and `HEALTHCHECK`.
- `requirements.txt` — the seven exact pins (FastAPI 0.115.12, Uvicorn 0.34.0, SQLAlchemy 2.0.38, Pydantic 2.10.6, Jinja2 3.1.5, pytest 8.3.4, httpx 0.28.1) that bound the runtime and explain anyio 4.16.0 and the 40-token thread limiter.
- `static/app.js` — the browser-side catalogue fetch with no retry and no timeout (`1-9`), the only client-side error handling in the system.
- `templates/index.html` — the landing page that mounts `static/app.js` (`4`) and interpolates no server value.
- `tests/test_api.py` — the in-process `TestClient` dispatch that shows tests bypass the network (`2-4`).
- `tests/test_e2e.py` — the documented purchase journey and the `uuid4` email isolation (`7-19`).
- `static/` — the single static asset served through the Starlette mount.
- `templates/` — the single Jinja2 template directory configured at `app.py:14`.
- `tests/` — the only consumers of the ASGI application object besides the server; no concurrency, load or failure-path test exists.
- repository root (`""`) — the whole system; searched exhaustively for orchestrator manifests, distributed-system primitives, environment configuration, logging, timeouts and outbound clients, and confirmed to contain one `Dockerfile` and no compose, Kubernetes, Terraform or CI file.

Cross-referenced specification sections, relied on rather than re-derived here:

- Section 5.1.1 — the same architecture stated as a single-process, single-tier layered monolith with no service boundary and no second deployable; the empty middleware stack and the synchronous-handler thread pool.
- Section 5.1.3 and 5.1.4 — static-asset conditional GET behaviour and the external integration inventory that 6.1.2.2 cites.
- Section 5.4.1 — the two available observability mechanisms, and the verified fact that `/health` returned `200` during a store failure.
- Section 5.4.2 — the log record classes, including the traceback that carries SQL and bound parameters.
- Section 5.4.3 — the error-handling tiers, the absence of retry, rollback, circuit breaker and idempotency, and the duplicate-order exposure.
- Section 5.4.5 — the performance envelope this section's capacity figures extend (19.3 ms credential cost, the 40-token pool, the single writer, the 5 s busy timeout).
- Section 5.4.6 — the disaster-recovery scenario table and the observed behaviour of a file replaced under a live process.
- Section 5.5.1 — assumptions A-1 (working directory and store of record), A-2 (exactly one process owns the store), A-3 (sustained writes fit one serialized writer) and A-9 (no rate or size limits), which the scaling and resilience findings quantify.

No web sources were used: every statement in this section derives from the repository files above or from measurements taken against a copy of this repository running its own pinned dependencies and start command. The measurement copy lived outside the repository tree, and no repository file was modified.


## 6.2 Database Design

### 6.2.1 Applicability Assessment and Storage Topology

**Database design is applicable to this system.** Every domain record the application serves is read from or written to a relational store. Three SQLAlchemy models map to three SQLite tables (`models.py:4-24`), the tables and their indexes are created as an import side effect of the application module (`app.py:11`), and five of eight handlers take an injected `Session` (`app.py:25`, `33`, `40`, `44`, `50`, `61`) through which they issue `SELECT`, `INSERT` and `COMMIT`. Identity, catalogue and ordering are each defined by the row they write or read, so the schema is the system's only durable state.

**Table 6.2.1-1 — Persistence evidence**

| Property | Observation | Evidence |
|---|---|---|
| Engine and dialect | SQLAlchemy ORM over the standard-library `sqlite3` driver; SQLite 3.45.1 in the interpreter used for these observations | `requirements.txt:3`; `database.py:1,4`; Section 3.5.1 |
| Store of record | One file, `shop.db`, addressed by the relative URL `sqlite:///./shop.db`, so it follows the process working directory (`/app` in the image) | `database.py:4`; `Dockerfile:2` |
| Schema creation | `Base.metadata.create_all(bind=engine)` runs on import, before the first request | `app.py:11` |
| Tables and indexes | `users`, `products`, `orders`; four explicit indexes; thirteen columns, all `NOT NULL` | `models.py:4-24`; `sqlite_master` |
| Session lifecycle | One `SessionLocal()` per request, yielded and closed in `finally`; `autocommit=False`, `autoflush=False` | `database.py:5,8-13` |
| Write paths | Exactly three `commit()` calls in the repository | `app.py:29`, `46`, `57` |
| Read paths | Five handlers issue `SELECT` only; `GET /` and `GET /health` never touch the store | `app.py:26`, `34`, `41`, `51-52`, `62` |
| Secondary stores | None: no cache, broker, search index, object store, replica or migration tool anywhere in the tree | Repository-wide search; Section 3.5.3 |

**Table 6.2.1-2 — Artefacts the store puts on disk**

| Artefact | Contents | Lifecycle |
|---|---|---|
| `shop.db` | All rows of the three tables plus the four indexes; 32 768 bytes when freshly created, 49 152 bytes after the traffic recorded in Section 6.1 | Created by `create_all` on first import; grows monotonically because `auto_vacuum = 0` |
| `shop.db-journal` | Rollback journal of page images for the transaction in flight (`journal_mode = delete`, `synchronous = 2`) | Created and deleted per write transaction; also the mechanism that keeps commits crash-consistent |
| Container filesystem at `/app` | The only location the URL can resolve to in the image; no `VOLUME` is declared, so the file dies with the container | `Dockerfile:2,5,7` |
| `templates/` and `static/` trees | Presentation assets served by Jinja2 and the Starlette mount; not data | `app.py:13-14` |

Two configuration facts follow directly from the wiring and are load-bearing for everything below. The engine is created with no arguments beyond the URL and `connect_args={"check_same_thread": False}` (`database.py:4`), so every pool, pragma and isolation behaviour is the dialect default — observed as `QueuePool` with `pool_size` 5, `max_overflow` 10 and a 30 s checkout timeout, `busy_timeout = 5000`, `journal_mode = delete`, `foreign_keys = 0`, `cache_size = -2000`, `page_size = 4096`. And the session factory sets only `autocommit` and `autoflush` (`database.py:5`), leaving `expire_on_commit=True`, which is why each write handler follows `commit()` with `refresh()` to re-read the row it just inserted.

**Table 6.2.1-3 — Disposition of every required area**

| Required area | Where this section treats it |
|---|---|
| Entity relationships, data models and structures | 6.2.2.1, 6.2.2.2 |
| Indexing strategy; all indexes and constraints documented | 6.2.2.3 |
| Partitioning approach; replication configuration; backup architecture | 6.2.2.4, 6.2.2.5, 6.2.2.6 |
| Migration procedures; versioning strategy; archival policies | 6.2.3.1, 6.2.3.2, 6.2.3.3 |
| Data storage and retrieval mechanisms; caching policies | 6.2.3.4, 6.2.3.5 |
| Data retention rules; backup and fault tolerance policies | 6.2.4.1, 6.2.4.2 |
| Privacy controls; audit mechanisms; access controls | 6.2.4.3, 6.2.4.4, 6.2.4.5 |
| Query optimization; caching strategy; connection pooling | 6.2.5.1, 6.2.5.2, 6.2.5.3 |
| Read/write splitting; batch processing | 6.2.5.4, 6.2.5.5 |
| ERD, data flow, replication architecture diagrams | 6.2.6.1, 6.2.6.2, 6.2.6.3 |

The topics in this section that are genuinely absent — partitioning, replication, backup, migrations, retention, audit — are documented as absent with the mechanism that stands in their place, because in each case the substitute has an operational consequence an operator must know about. Sections 3.5 (storage inventory), 4.3 (transaction boundaries) and 6.1 (concurrency ceilings, recovery) establish adjacent facts; this section cites them rather than restating them.


### 6.2.2 Schema Design

The persisted schema is the whole data model: three tables, four indexes, thirteen columns, and nothing else. There are no views, triggers, sequences, stored procedures, check constraints, generated columns or partial indexes — `sqlite_master` after a fresh `create_all` contains exactly the three `table` rows and four `index` rows reproduced below. The DDL is emitted by SQLAlchemy's SQLite dialect from the three declarative classes in `models.py:4-24`, so the module-level `index=True` and `unique=True` flags are the entire schema definition language the repository uses.

```sql
CREATE TABLE orders (id INTEGER NOT NULL, user_id INTEGER NOT NULL, product_id INTEGER NOT NULL,
  quantity INTEGER NOT NULL, total FLOAT NOT NULL, PRIMARY KEY (id),
  FOREIGN KEY(user_id) REFERENCES users (id), FOREIGN KEY(product_id) REFERENCES products (id));
```

#### 6.2.2.1 Entity Relationships

Three entities and two relationships exist, both from the order row outward. `User` and `Product` are independent — neither references the other — and `Order` is the sole associative table, holding one reference to each (`models.py:21-22`). There is no many-to-many relationship anywhere: an order carries exactly one `product_id`, so a purchase of two different products is two rows, not one row with two lines.

**Table 6.2.2-1 — Relationships as declared**

| Relationship | Cardinality | Declared by | Enforced |
|---|---|---|---|
| `orders.user_id` → `users.id` | Many orders to one user; the reference is mandatory (`NOT NULL`) | `ForeignKey("users.id")`, `models.py:21` | No — `PRAGMA foreign_keys = 0` |
| `orders.product_id` → `products.id` | Many orders to one product; mandatory | `ForeignKey("products.id")`, `models.py:22` | No — `PRAGMA foreign_keys = 0` |
| `users` ↔ `products` | None — no shared key, no join table | Absence in `models.py:4-24` | Not applicable |

**Referential integrity is declared but not enforced.** SQLAlchemy does not enable SQLite's foreign-key pragma on connect, and the pysqlite driver leaves `foreign_keys` at the SQLite default of `0` (observed on the engine built by `database.py:4`). The declared keys therefore document intent only: an `orders` row referencing `user_id = 9999` and `product_id = 9999` inserted and committed successfully in a direct probe against this schema. At runtime the only referential check is the pair of lookups in the order handler, which raises `404` before the insert (`app.py:51-54`), and those lookups are separated from the insert by no transaction isolation that would prevent a concurrent delete — there is no delete path in the API, so the exposure is latent rather than observed.

The ORM adds no navigation either. `models.py` declares no `relationship()`, no `back_populates` and no cascade, so no handler can traverse from an order to its user or product without a second explicit query, and no cascade rule exists to delete or nullify children. Consequently there are zero joins in the application: every read is against a single table.

**Table 6.2.2-2 — Structures the schema cannot express**

| Absent construct | Consequence for the data model |
|---|---|
| Order line items (multi-product orders) | One row per product per order; a basket of three products is three `orders` rows with no shared identifier, so no single transaction can be read back as one purchase |
| Status, lifecycle or expiry columns | An order has no state — no `pending`/`paid`/`shipped`, no cancellation; the only states are "row exists" and "row does not exist" |
| Any temporal attribute | No `created_at`, `updated_at` or version counter on any table, so the schema stores no ordering, age or history |
| Ownership relationship | `orders.user_id` records who the row names, not who created it; nothing links a request to that identity (`app.py:32-37` issues no token) |
| Idempotency key | No unique constraint on `(user_id, product_id)` or on a request identifier, so retries can duplicate an order |
| Deletion semantics | No soft-delete flag, no `ON DELETE` action, and no delete endpoint, so rows are append-only by construction |
| Currency or price snapshot per line | `orders` stores `total` only; the unit price at purchase time is recoverable as `total / quantity` but is not stored, and no currency column exists |

#### 6.2.2.2 Data Models and Structures

All thirteen columns are `NOT NULL`; there is not one nullable column in the schema, so partial rows are impossible by construction. Column widths come from the declarative `String(n)` declarations, and the only server-side rule that survives into the DDL is the primary key.

**Table 6.2.2-3 — `users` (mapped by `User`, `models.py:4-9`)**

| Column | SQLite type | Constraints | Written by |
|---|---|---|---|
| `id` | `INTEGER` | `PRIMARY KEY`; second index `ix_users_id` | Autoincrement-by-rowid on insert |
| `name` | `VARCHAR(80)` | `NOT NULL` | `POST /users`, validated 2–80 characters (`schemas.py:4`) |
| `email` | `VARCHAR(160)` | `NOT NULL`; unique via `ix_users_email` | `POST /users`, validated as `EmailStr` (`schemas.py:5`) |
| `password_hash` | `VARCHAR(256)` | `NOT NULL` | Derived by `hash_password` as `salt_hex$digest_hex`, 97 characters (`security.py:3-6`) |

**Table 6.2.2-4 — `products` (mapped by `Product`, `models.py:11-16`)**

| Column | SQLite type | Constraints | Written by |
|---|---|---|---|
| `id` | `INTEGER` | `PRIMARY KEY`; second index `ix_products_id` | Autoincrement-by-rowid on insert |
| `name` | `VARCHAR(120)` | `NOT NULL` | `POST /products`, validated 2–120 characters (`schemas.py:9`) |
| `price` | `FLOAT` | `NOT NULL` | `POST /products`, validated `gt=0` (`schemas.py:10`) |
| `stock` | `INTEGER` | `NOT NULL`; no DEFAULT clause in DDL; Python-side `default=0` | `POST /products` only; never updated, decremented or checked afterwards |

**Table 6.2.2-5 — `orders` (mapped by `Order`, `models.py:18-24`)**

| Column | SQLite type | Constraints | Written by |
|---|---|---|---|
| `id` | `INTEGER` | `PRIMARY KEY`; second index `ix_orders_id` | Autoincrement-by-rowid on insert |
| `user_id` | `INTEGER` | `NOT NULL`; `FOREIGN KEY → users.id`, unenforced | `POST /orders`, from the request body (`schemas.py:14`) |
| `product_id` | `INTEGER` | `NOT NULL`; `FOREIGN KEY → products.id`, unenforced | `POST /orders`, from the request body (`schemas.py:15`) |
| `quantity` | `INTEGER` | `NOT NULL`; no upper bound in the contract | `POST /orders`, validated `ge=1` (`schemas.py:16`) |
| `total` | `FLOAT` | `NOT NULL`; no `CHECK` that it equals `price × quantity` | Computed in the handler as `round(product.price * quantity, 2)` (`app.py:56`) |

**Table 6.2.2-6 — How each declared type behaves at rest (all verified on this schema)**

| Declared type | SQLite behaviour | Verified observation |
|---|---|---|
| `VARCHAR(n)` | Stored as `TEXT`; the width is documentation only and is not enforced | A 300-character value inserted into `users.name` (`VARCHAR(80)`) committed and read back at full length |
| `FLOAT` | Stored as `REAL`, an 8-byte IEEE-754 double; `typeof()` returns `real` | `49.99 × 2` stored and returned as `99.98`; no decimal or currency type exists, so exact monetary arithmetic is not available |
| `INTEGER PRIMARY KEY` | Alias of the implicit `rowid`, with no `AUTOINCREMENT`, so identifiers are assigned as `max(rowid) + 1` | Deleting the highest `products.id` and inserting again reused the deleted identifier (`3 → 3`) |
| `NOT NULL` | Enforced by SQLite | An ORM insert omitting `price` failed with `IntegrityError: NOT NULL constraint failed: products.price` |
| `default=0` on `stock` | A SQLAlchemy client-side default, absent from the DDL | An ORM insert omitting `stock` sent `0` and committed; the DDL contains no `DEFAULT` clause |

Two width mismatches are worth recording because they show which layer actually enforces the contract. `UserCreate` bounds `name` to 80 and `password` to 128 characters (`schemas.py:4,6`) while `users.name` is `VARCHAR(80)` and the stored hash is 97 characters — the bounds and the widths agree, but only Pydantic enforces them. `EmailStr` imposes no maximum length, so a valid address longer than the 160 characters declared for `users.email` would be stored in full; the schema offers no protection because SQLite ignores the width.

#### 6.2.2.3 Indexing Strategy

The schema carries four explicit indexes, generated by `index=True` on each primary key plus `unique=True, index=True` on `users.email` (`models.py:6`, `8`, `13`, `20`). Three of the four are redundant with the rowid primary key, and the one index the query patterns would benefit from — on `orders.user_id` — does not exist.

**Table 6.2.2-7 — Complete index inventory**

| Index | Definition | Serves | Status |
|---|---|---|---|
| `ix_users_email` | `CREATE UNIQUE INDEX ix_users_email ON users (email)` | The only uniqueness rule in the system; the equality lookups in registration and sign-in; a covering index when only `id` is selected | Required — this is the constraint that makes duplicate registration fail |
| `ix_users_id` | `CREATE INDEX ix_users_id ON users (id)` | Nothing: primary-key lookups use the `INTEGER PRIMARY KEY` rowid path before any secondary index is considered | Redundant — duplicates the `rowid` B-tree |
| `ix_products_id` | `CREATE INDEX ix_products_id ON products (id)` | Nothing: the catalogue read's `ORDER BY id` still plans a table scan | Redundant, and not even chosen for the ordered read |
| `ix_orders_id` | `CREATE INDEX ix_orders_id ON orders (id)` | Nothing: `GET /orders/{order_id}` resolves through the rowid primary key | Redundant — duplicates the `rowid` B-tree |

**Table 6.2.2-8 — Constraint inventory and enforcement**

| Constraint | Columns | Enforced by SQLite | Evidence |
|---|---|---|---|
| `PRIMARY KEY` | `id` on all three tables | Yes — unique and non-null through the rowid alias | `sqlite_master` DDL; duplicate-id insert rejected |
| `UNIQUE` | `users.email`, as a unique index rather than a table constraint | Yes — the duplicate insert raised `IntegrityError: UNIQUE constraint failed: users.email` | `models.py:8`; direct ORM probe |
| `NOT NULL` | All 13 columns | Yes | `IntegrityError: NOT NULL constraint failed` on a missing value |
| `FOREIGN KEY` | `orders.user_id`, `orders.product_id` | No — declared in the DDL, ignored at runtime while `foreign_keys = 0` | Orphan order committed |
| `CHECK` | None | Not applicable — no range, sign, length or enum rule exists in the database | `sqlite_master` DDL |
| `DEFAULT` | None | Not applicable — the only default (`stock = 0`) is applied by the ORM | `sqlite_master` DDL |

**Query plans measured against this schema** confirm the index posture rather than assuming it.

**Table 6.2.2-9 — `EXPLAIN QUERY PLAN` for every access shape in the application**

| Access shape | Plan reported | Index used |
|---|---|---|
| `SELECT id FROM users WHERE email = ?` | `SEARCH users USING COVERING INDEX ix_users_email (email=?)` | `ix_users_email` |
| `SELECT * FROM orders WHERE id = ?` | `SEARCH orders USING INTEGER PRIMARY KEY (rowid=?)` | Rowid primary key, not `ix_orders_id` |
| `SELECT * FROM orders WHERE user_id = ?` | `SCAN orders` | None — no index on the foreign key |
| `SELECT * FROM products ORDER BY id` | `SCAN products` | None — the sort is served by the scan, and `ix_products_id` is not selected |

Three consequences follow. Every index costs an insert-time B-tree update on each of the three write paths, so the schema pays for four indexes to obtain one real constraint and one real lookup. The ordered catalogue read (`app.py:41`) will always sort the whole table, which is acceptable at the row counts an embedded demo reaches and linear in cost as it grows. And the absent `orders.user_id` index means any future "orders for a user" query would scan the fastest-growing table; the foreign-key columns are the natural indexing candidates the schema lacks. No `ANALYZE` statement exists and `sqlite_master` holds no `sqlite_stat1` table, so the planner works without statistics — immaterial for three tables, and the reason the redundant index on `products.id` is not chosen over a scan.

#### 6.2.2.4 Partitioning Approach

No partitioning is implemented, and none of the forms that a server-based database would offer is expressible in this schema. One file holds all three tables; there is no partition key, no shard map, no `ATTACH` for external files, no time-based split (there is no timestamp column to split on) and no separate archive database.

**Table 6.2.2-10 — Partitioning dimensions**

| Dimension | Implemented | Detail |
|---|---|---|
| Horizontal (row ranges or hashes) | No | Every row of a table lives in one B-tree in one file; no key ranges, no shard routing, no partitioned table syntax in SQLite |
| Vertical (table groups in separate files) | No | The single engine URL (`database.py:4`) resolves one file; `ATTACH DATABASE` is never issued |
| Time-based or archival partition | Not possible as designed | No table carries a date or timestamp, so rows cannot be aged into an archive set |
| Growth and reclamation | None | `auto_vacuum = 0` (observed) and no `VACUUM` call anywhere, so a deleted page is reused but the file never shrinks; the empty file is already 32 768 bytes and reached 49 152 bytes under the traffic recorded in Section 6.1 |

The practical answer at this scale is that partitioning is not needed for correctness and is not available without changing the engine. Size is managed by the operator: copy the file to reduce risk, or delete it to reset the store, accepting the total loss that Section 3.5.4 records.

#### 6.2.2.5 Replication Configuration

No replication exists in any form. The store is an embedded library reading a local file, so there is no server to configure as a primary or a replica, no log to ship, no apply process and no replica endpoint in the code.

**Table 6.2.2-11 — Replication mechanisms and their status**

| Mechanism | Present | Detail |
|---|---|---|
| Primary–replica streaming replication | No | Requires a database server; the URL is a file path (`database.py:4`) |
| WAL mode with concurrent readers | No | `journal_mode = delete` (observed), so no `-wal` file is produced and readers and the writer block each other; enabling WAL is a pragma away but is not set anywhere |
| Snapshot or log shipping tool (Litestream, LiteFS, rqlite) | No | Not in `requirements.txt:1-7`, not referenced in any module, no configuration file of any kind exists |
| Backup API / `.dump` / `VACUUM INTO` in a scheduled task | No | No scheduler, no background task and no admin route in the tree |
| Two processes over one shared file | Possible, and observed | Two processes on the same working directory see each other's committed rows immediately, but measured write throughput fell from 114.5 rps to 19.1 rps with median write latency rising from 267.5 ms to 1 996.1 ms (Section 6.1.3.1) |

The one property that behaves like a replica is accidental: because there is no in-process cache above the driver, a second process reading the same file sees committed rows without any propagation delay. That is shared storage, not replication — it provides no second copy, no failover target and no protection against losing the host, and it degrades the write path by roughly six times. Section 6.1.4.4 records that failover has no form available in this architecture.

#### 6.2.2.6 Backup Architecture

There is no backup architecture. The repository contains no backup script, no snapshot configuration, no volume declaration, no retention schedule and no restore utility; the file is the backup, and copying it is the whole mechanism.

**Table 6.2.2-12 — Backup capabilities**

| Capability | Present | Detail |
|---|---|---|
| Scheduled logical or physical backup | No | No cron, scheduler, background worker or CI job exists; the `Dockerfile` declares no `VOLUME`, so the store is container-local (`Dockerfile:1-7`) |
| Point-in-time recovery | No | The rollback journal is deleted at commit (`journal_mode = delete`), so no history of past states survives |
| Crash consistency | Yes, from SQLite itself | Committed transactions survived `SIGKILL` in the verification recorded in Section 6.1.4.3; `synchronous = 2` (FULL) means each commit is flushed before it returns |
| Restore verification | Manual | Requires a data-bearing request: `/health` is a constant and returned `200` throughout a verified store failure (Section 6.1.2.3) |
| Backup integrity risk at build time | Present | `COPY . .` (`Dockerfile:5`) with no `.dockerignore` would bake any `shop.db` present in the build context into the image, shipping stale data into every deployment |

The objectives that follow are therefore the operator's, not the system's: the recovery point is everything since the operator last copied `shop.db`, and the recovery time is process start-up plus the time to place the file in the working directory (Section 6.1.4.2). A safe capture observes three rules — stop the process first, so no journal is in flight and no handle serves stale pages; copy `shop.db` only, since a `shop.db-journal` left beside it belongs to a transaction that was never committed; and verify the restored file with `GET /products` or `GET /orders/{order_id}` before declaring the restore complete.


### 6.2.3 Data Management

The store has no management layer between the ORM and the file. There is no migration tool, no schema version, no archival job and no cache; what exists is `create_all` on import, three commit sites, five read shapes and the operator's filesystem. Each of the five areas below is documented from that position.

#### 6.2.3.1 Migration Procedures

The only schema operation in the repository is `Base.metadata.create_all(bind=engine)` at `app.py:11`, executed once per process import. Its behaviour is narrower than "create the schema": it inspects the database for existing tables and issues `CREATE TABLE` (with that table's indexes) only for the tables it does not find. An existing table is left untouched, and so is its index set — in a direct probe, adding an index to a mapped column and calling `create_all` against the already-created table created nothing.

**Table 6.2.3-1 — Migration capability**

| Capability | Present | Detail |
|---|---|---|
| Migration tool | No | No `alembic.ini`, no `migrations/` or `versions/` directory and no `alembic` pin in `requirements.txt:1-7` |
| Schema change on start-up | No | `create_all` never emits `ALTER TABLE`; it is equivalent to "create missing tables only" |
| Verified consequence of a model change | Divergent schema, silent until a query runs | After a column was added to a mapped class, the existing table still reported the old column list and the first `INSERT` failed with `OperationalError: table t has no column named b` |
| Index-only model change | Also ineffective on an existing table | A new `index=True` column flag created no index against the existing table |
| Migration ordering or dependency resolution | Not applicable | Three independent tables, no foreign-key-dependent creation order to manage |
| Seed or fixture loader | No | No data file, script or fixture anywhere; the tables start empty and rows arrive only through the API |
| Rollback or down-migration | No | No reversible DDL anywhere in the tree |

Because there is no tool, schema evolution is a manual procedure performed by an operator against the file. The sequence the current code supports is: stop the process; copy `shop.db` aside; apply the change with hand-written DDL — `ALTER TABLE ... ADD COLUMN` and `RENAME COLUMN` work, while a type or nullability change requires building a new table, copying rows and renaming; start one process; confirm with a data-bearing request. A change that only adds a table is the one case the application handles by itself, because the next import creates the missing table and nothing references it yet.

#### 6.2.3.2 Versioning Strategy

The schema carries no version marker of any kind. SQLite's two dedicated header slots are untouched — `PRAGMA user_version` returns `0` and `PRAGMA application_id` returns `0` on the file this schema creates — and `sqlite_master` contains no `schema_version`, `migrations` or equivalent table.

**Table 6.2.3-2 — Version markers and what each actually versions**

| Marker | Location | What it versions | Read at runtime |
|---|---|---|---|
| `1.0.0` | `FastAPI(title="Shop Demo API", version="1.0.0")`, `app.py:12` | The HTTP API surface, published in `/openapi.json` | No — no database code consults it |
| `user_version = 0` | SQLite file header | Nothing; never written | No |
| `application_id = 0` | SQLite file header | Nothing; never written | No |
| Dependency pins | `requirements.txt:1-7` (SQLAlchemy 2.0.38, FastAPI 0.115.12, …) | The library versions that generate and consume the schema | Resolved at install time only |

Two operational consequences follow. First, a process cannot detect that it is running against an older schema: a missing column surfaces as an `OperationalError` on the first request that touches it, and a table that has extra columns or tables is simply invisible. Second, because the ORM generates DDL from the model classes, the "current" schema is whatever the running code says it is — upgrading the image without migrating the file produces exactly the divergence the probe above reproduced, and downgrading the image does the same in reverse.

#### 6.2.3.3 Archival Policies

There is no archival policy, no retention window, no tombstone, no history table and no delete or update route: the eight routes in `app.py:16-64` are all reads or inserts, so rows are append-only and every one of them remains live for the life of the file.

**Table 6.2.3-3 — Data classes and their lifecycle**

| Data class | Created by | Removed by | Archived by |
|---|---|---|---|
| `users` rows | `POST /users` (`app.py:29`) | Nothing in the API; only file deletion or manual SQL | Nothing |
| `products` rows | `POST /products` (`app.py:46`) | Nothing in the API; no unpublish or price-update path exists | Nothing |
| `orders` rows | `POST /orders` (`app.py:57`) | Nothing in the API; no cancel, refund or expiry path | Nothing |

Age-based archival is not merely unimplemented — it is not expressible against this schema, because no table has a date, timestamp or monotonic sequence other than `id`, and identifier order is not a reliable proxy for time once identifiers are reused after deletion (verified: the highest `products.id` was reused after the row was deleted). Growth is therefore unbounded and irreversible in place: `auto_vacuum = 0` and no `VACUUM` statement means deleted pages are reused but the file never shrinks, and the fastest-growing table by far is `orders`, one row per purchase. The only archiving the system supports is the file copy described in 6.2.2.6, which is a backup rather than an archive — the live file keeps every row.

#### 6.2.3.4 Data Storage and Retrieval Mechanisms

Storage goes through the ORM unit of work only. No module contains hand-written SQL — `text()`, `execute()` and raw statement strings appear nowhere, and the only literal SQL-adjacent string in the tree is the connection URL (`database.py:4`). A handler receives a session from `Depends(get_db)` (`database.py:8-13`), calls `query(...).filter(...).first()` or `query(...).order_by(...).all()`, and for the three write paths calls `add`, `commit` and `refresh` (`app.py:29`, `46`, `57`).

**Table 6.2.3-4 — Every retrieval and write shape in the application**

| Operation | Shape issued | Plan / index | Handler |
|---|---|---|---|
| Email lookup for registration | `SELECT … FROM users WHERE email = ? LIMIT 1` | Covering `ix_users_email` | `app.py:26` |
| Email lookup for sign-in | Same, selecting the full row for `password_hash` | `ix_users_email` | `app.py:34` |
| Catalogue read | `SELECT … FROM products ORDER BY id` (no `LIMIT`, no projection) | Full scan plus sort | `app.py:41` |
| Order reference checks | Two primary-key lookups, `users` then `products` | Rowid `INTEGER PRIMARY KEY` | `app.py:51-52` |
| Order retrieval | Primary-key lookup on `orders` | Rowid `INTEGER PRIMARY KEY` | `app.py:62` |
| Registration insert | `INSERT INTO users …` then `COMMIT`, then `SELECT` to refresh | Unique `ix_users_email` enforced on insert | `app.py:28-29` |
| Product insert | `INSERT INTO products …` then `COMMIT`, then refresh | Three index B-tree updates | `app.py:45-46` |
| Order insert | `INSERT INTO orders …` then `COMMIT`, then refresh | Unique/constraint-free insert | `app.py:55-57` |

Three properties of this mechanism matter operationally. **No update or delete is ever issued** — not one `UPDATE` or `DELETE` statement exists in the application, so a change to `products.price` or `products.stock` is impossible through the API and the only mutable-looking data in the schema is in practice write-once. **`refresh()` costs a second round trip** — because the session factory sets `autocommit=False, autoflush=False` but leaves `expire_on_commit=True` (`database.py:5`), each commit expires the inserted instance's attributes and the following `refresh()` re-reads the row it just wrote; the returned `id` is the visible purpose of that read. **Each request is its own transaction** — the session is created per request and closed in `finally` (`database.py:8-13`), so a failed handler discards its uncommitted work rather than rolling back explicitly; Section 4.3.1 records the transaction boundaries and their verified behaviour.

Concurrency of retrieval is bounded by three fixed limits: the AnyIO thread limiter (40 tokens), the connection pool (15 connections) and the SQLite single-writer lock. A second writer waits `busy_timeout = 5000` and then fails with `OperationalError: database is locked`, measured at exactly 5.0 s. Reads are unaffected because each holds its own pooled connection, except that a writer's exclusive lock blocks new readers only for the duration of the commit itself.

#### 6.2.3.5 Caching Policies

No caching policy exists, and no cache exists at the application layer: no `redis`, `memcached`, `lru_cache` decorator, cache middleware or HTTP cache header appears anywhere in the tree, and `app.py` registers no middleware at all. Every request re-validates, re-hashes where applicable and re-queries.

**Table 6.2.3-5 — What caches, and what it caches**

| Layer | Cache | Scope | Effect on data |
|---|---|---|---|
| SQLite page cache | Yes, implicit | The connection's own pages; `cache_size = -2000` means roughly 2 000 KiB | Avoids disk reads for hot pages; not shared between connections at the application level |
| Session identity map | Yes, implicit | One request — a new `SessionLocal()` per request | Prevents duplicate reads of the same row within a request; discarded at `close()` |
| Jinja2 template cache | Yes | Process lifetime, keyed by file mtime | Caches markup, never data (`app.py:14`) |
| Starlette static mount | Yes, conditional GET | Per browser | `ETag`/`304` for `static/app.js`; no data route sets a validator or `Cache-Control` |
| Application or distributed cache | No | — | Absent by design and by dependency set |

The absence of an application cache has one deliberate-looking benefit and one measurable cost. The benefit is that an order always prices from the current row: `total` is computed from `product.price` read inside the same request (`app.py:56`), so a price change applies to the very next order with no invalidation step and no staleness window. The cost is that the largest response in the system is rebuilt on every call — `GET /products` serialises the entire table with no `LIMIT` and no projection, measured at 247 835 bytes and 76.1 ms of server time for 5 001 rows (Section 6.1.3.5). Introducing a cache would change observable semantics here, so any future cache must be keyed on a write signal the schema cannot currently produce: there is no timestamp or version column to invalidate against.


### 6.2.4 Compliance Considerations

No compliance control is written into the data layer: there is no retention rule, no erasure path, no audit trail, no encryption and no database account. What the schema does provide is narrow and worth stating precisely, because the gaps are only meaningful against it — all rows are non-null, one column is uniquely constrained, and credentials are stored only in derived form.

#### 6.2.4.1 Data Retention Rules

No retention rule is implemented, documented or configurable. There is no TTL column, no purge job, no legal-hold flag, no soft-delete marker and no delete route; the three tables accept inserts and serve reads, and nothing in the application removes a row.

**Table 6.2.4-1 — Retention by data class**

| Data class | Retention implemented | Deletion capability | Where the rule would live |
|---|---|---|---|
| Account records (`users`) | Indefinite | None in the API; manual SQL or file deletion only | No field, job or configuration exists to express a window |
| Catalogue records (`products`) | Indefinite | None; no unpublish path | Same |
| Order records (`orders`) | Indefinite | None; no cancel or expiry path | Same |

The practical consequence is that personal data accumulates for the life of the file, and that "deleting a user" is not a supported operation — an account cannot be removed without either direct SQL against `shop.db` or deleting the file and losing every other row with it. Because there is no timestamp anywhere, a size- or age-based purge cannot even be written against the current schema without adding a column first.

#### 6.2.4.2 Backup and Fault Tolerance Policies

No policy exists in the repository: no backup schedule, no snapshot configuration, no replica, no restore script and no documented recovery objective. Fault tolerance is entirely SQLite's rollback journal plus the operator's restart.

**Table 6.2.4-2 — Failure, data outcome and recovery**

| Failure | Data outcome | Recovery action |
|---|---|---|
| Process crash or `SIGKILL` | Committed rows survive; the journal is replayed or discarded on next open | Restart; `create_all` re-runs harmlessly on the existing tables (`app.py:11`) |
| Container removed without a mounted volume | Every row lost — the file lived inside the container filesystem | None; the store restarts empty, and the loss is silent because an empty schema looks like a clean start |
| Container restart with a volume mounted at `/app` | Every committed row preserved | Restart |
| Store unwritable or corrupted | Writes fail; pooled handles may keep serving stale reads | Stop the process, restore a file copy, start again (Section 6.1.4.2) |
| Schema drift after an image change | Writes fail on the missing column, reads of that table fail too | Manual DDL per 6.2.3.1 |

Two facts qualify any fault-tolerance claim. Crash consistency is real and was verified — a hard kill left the file structurally valid and the last committed order readable (Section 6.1.4.3) — but it protects a single file, not a copy of it, so host loss, volume loss or accidental deletion has no recovery. And file permissions are not a control: the image declares no `USER`, so the process runs as root, and `chmod 444` on `shop.db` did not prevent a write (Section 5.4.6). The recovery objectives are consequently the ones Section 6.1.4.2 states: recovery point equal to the last operator copy, recovery time equal to process start-up plus file placement, and a restore that is only proven by a data-bearing request.

#### 6.2.4.3 Privacy Controls

The schema stores three personal data elements and one derived credential, and it is the only copy of them.

**Table 6.2.4-3 — Personal data held, and the protection actually applied**

| Data element | Storage form | Protection | Exposed by |
|---|---|---|---|
| `users.email` | Plain `TEXT`, uniquely indexed | None at rest; the unique index makes the value a lookup key | `POST /users` response echoes it (`app.py:30`); tracebacks can carry it |
| `users.name` | Plain `TEXT`, up to 80 characters | None at rest | Same as above |
| `users.password_hash` | `salt_hex$digest_hex`, 97 characters: 16-byte random salt, PBKDF2-HMAC-SHA256 at 120 000 iterations, stored as one field per user | One-way derivation with a per-user salt and constant-time comparison (`security.py:3-14`); the clear-text password never reaches the schema | Stored in `orders`? No; reachable only through the `users` row, and a traceback on `POST /users` was observed to include the full hash (Section 5.4.2) |
| `orders.user_id` | Integer reference | None; identifies the ordering account pseudonymously | Returned by `GET /orders/{order_id}` to any caller |

Beyond credential handling, no privacy control exists. There is no encryption at rest (no SQLCipher, no encrypted volume, no key management), no column-level encryption or tokenisation, no masking or redaction on any read path, no data-classification metadata, no consent field and no data-subject export or erasure endpoint. Two mitigations are structural rather than designed: the API exposes no route that lists users and no route that returns another account's `name` or `email`, and `POST /login` returns only `user_id` (`app.py:37`), so the system issues no identifier that could be used to track a returning visitor — there is no cookie, token or session to set. The countervailing exposure is that any uncaught exception writes its full traceback, including the SQL statement and bound parameters, to the server's standard error, which for `POST /users` means a name, an email address and a password hash in a log stream nothing redacts (Section 5.4.2).

#### 6.2.4.4 Audit Mechanisms

No audit mechanism exists at the database layer. There is no audit table, no history table, no trigger, no change-data-capture stream, no database-level log configured and no `created_at`/`updated_at`/`updated_by` column on any of the three tables.

**Table 6.2.4-4 — Audit questions against available evidence**

| Question | Answerable | Why not |
|---|---|---|
| When was this account created? | No | No timestamp column anywhere; the only ordering signal is `id`, which is reused after deletion |
| When was this order placed? | No | Same; `orders` carries `id`, references, `quantity` and `total` only |
| Who placed this order? | Only as an unverified claim | `user_id` comes from the request body and no caller identity is established (`app.py:50-57`) |
| Who changed a product's price? | No | No update path exists, and no history of prior values is retained |
| Who read an order? | No | Reads are not recorded anywhere; there is no access log and no identity to record |

The only record the system produces is the ASGI server's own output — one access line per request on standard output and a traceback on failure — which lives in the container's log stream, is not written to the database, carries no correlation identifier and is not retained by anything in the repository (Section 5.4.2). Two integrity properties partially substitute for an audit trail: rows are append-only, since no `UPDATE` or `DELETE` statement exists in the application, and the `users.email` unique index prevents a duplicate account from being recorded twice. Neither establishes who did what, or when.

#### 6.2.4.5 Access Controls

Access control over the store is filesystem access control, because SQLite has no users, roles or grants: the connection URL contains no credential and no host (`database.py:4`), the file is opened by whatever Unix user runs the process, and every statement in that process has full read/write authority over all three tables.

**Table 6.2.4-5 — Control layers and their state**

| Layer | Control present | Detail |
|---|---|---|
| Database authentication and roles | Not applicable | SQLite authenticates nobody; there is no account, password, privilege set or per-table grant to configure |
| Network exposure | None — a strength | The store is an embedded library over a local file; no listener, port or connection string exists to attack |
| Transport encryption | Not applicable | No client/server hop, therefore no channel to encrypt |
| Filesystem permissions | The only real control, and weakened | The image declares no `USER`, so the process runs as root and file permissions do not restrain it (Section 5.4.6) |
| Encryption at rest | None | No key, no key store, no encrypted page format |
| Application authentication | A password check with no credential issued | `POST /login` verifies the PBKDF2 hash and returns `user_id` in the body; no token, cookie or server session follows (`app.py:32-37`) |
| Application authorization | None | No route inspects a caller identity, so `GET /orders/{order_id}` answers any client and `POST /orders` accepts any `user_id` from the body |
| Row-level filtering | None | No query constrains rows by owner; `WHERE user_id = …` appears nowhere in the application |

The two gap-shaped consequences are worth naming because they are data-layer facts rather than API facts. **Order attribution can be forged**: `user_id` is taken from the request body (`schemas.py:14`, `app.py:55`) after only an existence check (`app.py:51`), so any caller can place an order in any account, and no column records who actually submitted it. **Order contents are readable by anyone**: the retrieval route selects by primary key with no ownership predicate (`app.py:62`) and returns the full row, and an anonymous request for an existing order returned `200` in verification. Closing either requires an authenticated identity the schema has nowhere to store, which is why no access-control change is available at the database layer alone.


### 6.2.5 Performance Optimization

Performance in this data layer is decided by four fixed parameters — the index set, the pool, the single writer and the absence of pagination — and by nothing that can be tuned at runtime, since no environment variable, pragma or pool argument is read or set anywhere (`database.py:4-5`). The figures below were measured against this schema; Section 6.1.3.5 records the per-route envelope they come from.

#### 6.2.5.1 Query Optimization Patterns

**Table 6.2.5-1 — Optimization patterns present and absent**

| Pattern | Status | Effect |
|---|---|---|
| Equality lookup through a unique index | Present — `ix_users_email` | Registration and sign-in resolve in one index seek instead of a table scan |
| Primary-key lookup through the rowid B-tree | Present | Order retrieval and both order reference checks are single-row seeks |
| Server-side derivation of a stored value | Present — `total = round(product.price * quantity, 2)` (`app.py:56`) | No client value is trusted, and no read-modify-write of a total is needed |
| Projection (select only needed columns) | Absent | Every read is `SELECT *` at the entity level; the registration lookup still materialises a full `User` |
| Pagination or row cap | Absent | `GET /products` returns the whole table (`app.py:41`); there is no `LIMIT`, `OFFSET` or cursor |
| Statistics for the planner | Absent | `ANALYZE` is never run and `sqlite_master` holds no `sqlite_stat1`, so plans are chosen without row-count estimates |
| Join or eager loading | Not applicable | No `relationship()` is declared, so there is no N+1 risk and no join to optimise |
| Index on the foreign-key columns | Absent | `orders.user_id` and `orders.product_id` are unindexed; a per-user order query would scan the largest table |
| Bulk or multi-row statement | Absent | One row per `INSERT`; no `executemany`, no `bulk_insert_mappings`, no attached database |

**Table 6.2.5-2 — Measured consequence of the current access paths**

| Path | Measured cost | Binding factor |
|---|---|---|
| Catalogue read, 5 001 rows | 76.1 ms server time, 247 835 bytes, 1 240 rps at concurrency 20 | Whole-table serialisation at `app.py:41`; the cost is linear in rows and columns |
| Order write | 94.3 rps at concurrency 20, 114.5 rps at concurrency 60; p95 650.3 ms then 679.8 ms | One serialized writer; extra concurrency converts to latency, not throughput |
| Account write | 67.6 rps, p95 364.7 ms | 19.3 ms of PBKDF2 plus the 15-connection pool |
| Liveness read | 2 220 rps, p95 13.1 ms | Routing only; no store access |

The ordering of worthwhile changes follows from the tables: a page cap on the catalogue read removes the only unbounded cost in the system, and an index on `orders.user_id` is the prerequisite for the one query a real deployment would add. Both are one-line changes; neither addresses the write plateau, which is a property of the storage engine rather than of the statements.

#### 6.2.5.2 Caching Strategy

There is no caching strategy, and the performance consequence is concentrated in one endpoint. The whole catalogue is read and serialised on every call, so its latency and payload grow with the table; the browser client refetches on every click because no response carries a validator or `Cache-Control` header (`static/app.js:5`). What absorbs cost today is entirely below the application: the SQLite page cache (`cache_size = -2000`, roughly 2 000 KiB) holds the working set of a small file in memory, and the per-request session identity map avoids duplicate reads within a single request.

**Table 6.2.5-3 — Cache levers and their status**

| Lever | Present | Performance effect |
|---|---|---|
| Response cache for the catalogue | No | Every read re-executes the query and re-serialises every row |
| HTTP validators or `Cache-Control` on JSON routes | No | No `304` path and no client-side reuse; only `/static` gets an `ETag` |
| Page cache tuning (`PRAGMA cache_size`) | Default only | Fine while the file is small; not sized for growth |
| Prepared-statement reuse | ORM-level | SQLAlchemy reuses compiled statements per dialect, so repeated handler queries avoid re-compilation |
| Invalidation signal | Absent | No timestamp, version column or trigger exists that a cache could be invalidated on |

The last row is the design constraint: introducing a cache would break the property that an order prices from the current catalogue row, because there is no change signal in the schema to invalidate against. Any cache added here needs an invalidation mechanism the data model does not currently carry.

#### 6.2.5.3 Connection Pooling

Pooling is present but unconfigured. `create_engine` receives only the URL and `connect_args={"check_same_thread": False}` (`database.py:4`), so the dialect defaults apply unchanged, and those defaults are the effective concurrency limit for every route that touches the store.

**Table 6.2.5-4 — Pool parameters as observed**

| Parameter | Observed value | Where it comes from | Effect |
|---|---|---|---|
| Pool class | `QueuePool` | Dialect default for a file-backed SQLite URL | Connections are handed out per request and returned on `close()` |
| `pool_size` | 5 | Library default | Five connections kept open between requests |
| `max_overflow` | 10 | Library default | Bursts may open up to 15 connections in total |
| Checkout timeout | 30 s | Library default | The 16th concurrent data request waits up to 30 s, then fails |
| `pool_recycle` / `pool_pre_ping` | `-1` / `False` | Library defaults | Connections are never recycled or validated before use, so a file replaced underneath the process keeps serving from a stale handle (Section 6.1.4.5) |
| `check_same_thread` | `False` | Explicit in `database.py:4` | A connection may travel between the framework's worker threads, which is required because handlers are synchronous |

**The pool, not the thread pool, is the ceiling for data routes.** AnyIO admits 40 concurrent handlers, but only 15 can hold a connection, so the sixteenth data-bearing request queues on checkout for up to 30 s while `/` and `/health` remain unconstrained. Raising `pool_size` would not raise write capacity — the single SQLite writer still serializes commits — and it would increase lock contention, which is why the pool is not the first lever to pull.

#### 6.2.5.4 Read/Write Splitting

No read/write splitting exists in any form: one engine, one URL, one pool, and every handler — read or write — takes a session from the same `SessionLocal` (`database.py:5`). There is no read-only connection, no separate read model, no replica and no WAL mode.

**Table 6.2.5-5 — Splitting mechanisms and their status**

| Mechanism | Present | Detail |
|---|---|---|
| Separate read and write engines | No | A single `engine` object is created in `database.py:4` and imported everywhere it is needed |
| Read replica | No | No replica exists to point a second engine at (Section 6.2.2.5) |
| WAL mode for reader/writer concurrency | No | `journal_mode = delete` observed; readers and the writer exclude each other during a commit |
| Read-only connections or query hints | No | SQLite offers no per-session read-only flag here and none is requested |
| Second process as a de-facto reader | Possible, measured harmful | Two processes on one file share data immediately but cut write throughput from 114.5 rps to 19.1 rps (Section 6.1.3.1) |

The measured constraint is decisive: the closest available substitute for splitting — running a second process against the same file so that reads and writes land on different processes — degrades the write path roughly six-fold, because both processes serialize on the same file lock. Real splitting requires replacing the file with a server that accepts concurrent writers, which is an architecture change rather than a pool or pragma setting.

#### 6.2.5.5 Batch Processing Approach

There is no batch processing. Every write is a single row committed by a single request: three commit sites, one `INSERT` each (`app.py:29`, `46`, `57`), no loop, no `executemany`, no bulk-mapping call, no import job, no seed loader and no background worker anywhere in the tree. The test suite is the only writer that issues more than one insert in sequence, and it does so through three separate HTTP requests with no transaction spanning them (`tests/test_e2e.py:7-19`).

**Table 6.2.5-6 — Batch capabilities**

| Capability | Present | Consequence |
|---|---|---|
| Multi-row insert in one transaction | No | Each row costs one commit, one journal write and a flush (`synchronous = 2`) |
| Bulk load or seed path | No | Populating a catalogue means one `POST /products` per row |
| Batched reads or chunked export | No | No cursor iteration, no page size, no export endpoint |
| Deferred or asynchronous write queue | No | The request blocks until the commit returns |
| Write amplification per insert | Fixed at up to four index updates | Each row updates the table B-tree plus `ix_*_id` (and `ix_users_email` for users) |

The write plateau of roughly 115 rows per second is therefore a per-row commit cost, not a throughput problem a batching layer would solve on its own: the flush-per-commit behaviour of `synchronous = 2` plus the exclusive write lock set the floor. Batching would help only after the store stops being a local file, and even then the natural first step is fewer indexes — dropping the three redundant `ix_*_id` indexes would remove an index update from every insert without changing any query plan, since none of them is ever selected.


### 6.2.6 Database Design Diagrams

Three diagrams carry the design: the entity model with its unenforced keys, the path a single request takes through the session and the file, and the replication topologies that are and are not available. Each is scoped to one question and is referenced from the sub-section that depends on it.

**Table 6.2.6-1 — Figure index**

| Figure | Question it answers | Referenced from |
|---|---|---|
| Figure 6.2.6-1 | What entities exist, how are they related, and which constraints actually hold | 6.2.2.1, 6.2.2.3 |
| Figure 6.2.6-2 | How does a request reach the file, and where is data written or discarded | 6.2.3.4 |
| Figure 6.2.6-3 | What replication and redundancy options the storage topology permits | 6.2.2.5, 6.2.5.4 |

#### 6.2.6.1 Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ ORDERS : "referenced by orders.user_id"
    PRODUCTS ||--o{ ORDERS : "referenced by orders.product_id"
    USERS {
        INTEGER id PK "rowid alias; no AUTOINCREMENT; ix_users_id duplicates it"
        VARCHAR name "width 80; NOT NULL"
        VARCHAR email "width 160; NOT NULL; UNIQUE via ix_users_email"
        VARCHAR password_hash "width 256; NOT NULL; salt_hex plus digest_hex"
    }
    PRODUCTS {
        INTEGER id PK "rowid alias; ix_products_id duplicates it"
        VARCHAR name "width 120; NOT NULL"
        FLOAT price "stored as REAL; NOT NULL; no currency column"
        INTEGER stock "NOT NULL; Python-side default 0; never updated"
    }
    ORDERS {
        INTEGER id PK "rowid alias; ix_orders_id duplicates it"
        INTEGER user_id FK "NOT enforced while foreign_keys = 0"
        INTEGER product_id FK "NOT enforced while foreign_keys = 0"
        INTEGER quantity "NOT NULL; 1 or more per schemas.py"
        FLOAT total "stored as REAL; round of price times quantity"
    }
```

*Figure 6.2.6-1 — Entity-relationship diagram. Cardinality is one user to zero-or-many orders and one product to zero-or-many orders; both references are declared in the DDL and unenforced at runtime, and no `relationship()` exists on the models, so the diagram's edges describe intended integrity rather than enforced constraints.*

**Table 6.2.6-2 — Physical objects behind the diagram**

| Object | Type | Definition |
|---|---|---|
| `users`, `products`, `orders` | Table | Three `CREATE TABLE` statements, thirteen `NOT NULL` columns, three rowid primary keys, no `CHECK`, no `DEFAULT` |
| `ix_users_email` | Unique index | `ON users (email)` — the only uniqueness rule in the schema |
| `ix_users_id`, `ix_products_id`, `ix_orders_id` | Index | `ON <table> (id)` — three redundant duplicates of the rowid B-tree, none ever selected by the planner |
| *(absent)* | Index | No index on `orders.user_id` or `orders.product_id`, no composite index, no partial index, no view, no trigger |

#### 6.2.6.2 Data Flow Diagram

```mermaid
flowchart TD
    BOOT(["Process start: uvicorn imports app"]) --> META["models.py maps User / Product / Order onto Base.metadata"]
    META --> CREATE["app.py line 11: create_all emits CREATE TABLE and CREATE INDEX for absent tables only"]
    CREATE --> FILE[("shop.db in the process working directory")]
    REQ(["HTTP request"]) --> HANDLER["Synchronous handler on an AnyIO worker thread"]
    HANDLER --> VALID{"Pydantic contract valid"}
    VALID -->|"no"| R422["422 response; the store is never touched"]
    VALID -->|"yes"| DEP["get_db yields a new SessionLocal session"]
    DEP --> OP{"Read or write"}
    OP -->|"read"| READ["ORM query: filter plus first, or order_by plus all"]
    READ --> FILE
    READ --> SER["ORM entity serialised into the JSON body"]
    OP -->|"write"| TXN["add plus commit: the exclusive write lock is taken"]
    TXN --> FILE
    TXN --> JRNL[("shop.db-journal: rollback journal created per write and deleted on commit")]
    TXN --> REFRESH["refresh re-reads the inserted row for its generated id"]
    REFRESH --> SER
    SER --> CLOSE["get_db finally closes the session"]
    R422 --> CLOSE
```

*Figure 6.2.6-2 — Data flow for one request, with the import-time schema path above it. Every round trip crosses the same single file; there is no cache, queue or second store between the ORM and `shop.db`, and the only branch that does not reach the file is a validation failure.*

#### 6.2.6.3 Replication Architecture

```mermaid
flowchart TB
    subgraph Built["As built: one process, one file, no second copy"]
        P0["One uvicorn process"] --> F0[("shop.db: journal_mode delete, synchronous FULL")]
        F0 --> J0[("shop.db-journal: transient rollback journal")]
        J0 --> N0["Crash consistency only: no snapshot, no replica, no backup job"]
    end
    subgraph Shared["Option A: two processes over one file, measured"]
        PA["Process A"] --> FA[("shared shop.db")]
        PB["Process B"] --> FA
        FA --> MA["writes serialise: 114.5 down to 19.1 rps, median 267.5 up to 1996.1 ms"]
        FA --> MB["each process sees the other's committed rows immediately"]
    end
    subgraph Split["Option B: two processes, two files"]
        PC["Process A"] --> FC[("shop.db A")]
        PD["Process B"] --> FD[("shop.db B")]
        FC --> MC["divergent catalogues; order history split by file"]
    end
```

*Figure 6.2.6-3 — Replication architecture. No replication path exists: the built configuration has one file and no copy of it, and both topologies a second process could form either serialize on one file (a measured six-fold write penalty) or diverge into two independent stores. Neither provides a failover target, and neither is a backup.*


### 6.2.7 References

- `database.py` — the sole database wiring: the `sqlite:///./shop.db` URL and `check_same_thread=False` (`database.py:4`), the `sessionmaker(autocommit=False, autoflush=False)` factory whose unset `expire_on_commit` explains the post-commit `refresh()` (`5`), and the `get_db` generator whose `finally` closes each request's session (`8-13`); the file whose untouched arguments make every pool and pragma value the dialect default.
- `models.py` — the three table mappings and the whole schema definition: `index=True` on each primary key, `unique=True, index=True` on `users.email` (`6`, `8`, `13`, `20`), the `FLOAT` money columns (`15`, `24`), the Python-side `stock` default (`16`), the two `ForeignKey` declarations (`21-22`) and the total absence of `relationship()`, timestamps, status or constraints beyond those.
- `app.py` — `create_all` at import (`11`), the API version string (`12`), the six `Depends(get_db)` handlers (`25`, `33`, `40`, `44`, `50`, `61`), the three `commit()` sites (`29`, `46`, `57`), the five read shapes (`26`, `34`, `41`, `51-52`, `62`), the server-computed order total (`56`), the pre-insert reference checks (`51-54`) and the unauthenticated order retrieval (`60-64`).
- `schemas.py` — the request contracts and their bounds (`schemas.py:3-16`), the only place where column widths, price sign and quantity minimum are enforced; the source of the width-versus-contract comparison in 6.2.2.2.
- `security.py` — PBKDF2-HMAC-SHA256 at 120 000 iterations with a 16-byte salt and the `salt_hex$digest_hex` storage format (`3-6`), plus constant-time verification with its malformed-hash fallback (`8-14`); the basis of the credential-storage entry in 6.2.4.3.
- `Dockerfile` — `WORKDIR /app` that fixes where the relative URL resolves (`2`), `COPY . .` with no `.dockerignore` (`5`) and the single exec-form `CMD` (`7`); the absence of `VOLUME`, `USER` and `HEALTHCHECK` that underlies the container-local store, the root process and the manual restore path.
- `requirements.txt` — the seven exact pins, including SQLAlchemy 2.0.38 (`3`), and the absence of any migration, caching, replication or encryption dependency.
- `static/app.js` — the browser fetch of `/products` on each click (`5`), evidence that no response cache serves the catalogue.
- `tests/test_e2e.py` — the only multi-insert sequence in the repository, three separate requests with no shared transaction (`7-19`), cited for the absence of batch writes.
- repository root (`""`) — searched exhaustively for migration tooling, cache clients, replication or snapshot tooling, encryption, audit, retention, raw SQL, environment reads and volume declarations; all returned zero matches, which is the evidence behind every absence stated in this section.
- No web sources were used: every value and behaviour in this section was observed from the files above or measured against a copy of this repository outside its tree, with no repository file modified.

Specification sections relied on rather than re-derived here:

- Section 3.5 — the storage inventory, engine URL, driver, observed pragmas and the storage constraints this section extends.
- Section 4.3.1 — the transaction boundaries, persistence points and the verified discard-on-failure behaviour that 6.2.3.4 cites.
- Section 5.4.2 — the log record classes, including the traceback that carries SQL and bound parameters, cited in 6.2.4.3.
- Section 5.4.6 — the disaster-recovery scenarios, including the store-failure and file-replacement observations cited in 6.2.4.2 and 6.2.5.3.
- Section 6.1.2.3 — the constant `/health` probe that cannot gate traffic or verify a restore.
- Section 6.1.3.1 — the measured two-process penalty on one file (114.5 rps to 19.1 rps) cited in 6.2.2.5 and 6.2.5.4.
- Section 6.1.3.5 — the per-route envelope (2 220 / 1 240 / 114.5 / 67.6 rps, 19.3 ms PBKDF2, 247 835 bytes for 5 001 rows) used in 6.2.5.1 and 6.2.5.2.
- Section 6.1.4.2 and 6.1.4.3 — the recovery objectives and the crash-consistency verification cited in 6.2.2.6 and 6.2.4.2.
- Section 6.1.4.5 — the stale pooled handle after a file replacement, cited in 6.2.5.3.


## 6.3 Integration Architecture

### 6.3.1 Applicability Assessment

**Integration Architecture is applicable to this system in one direction only.** The service is an integration *provider* and not an integration *consumer*: it publishes eight HTTP operations to any client that can reach port 8000, and it calls nothing. No application module opens a socket to another host, no SDK or API-key configuration exists, no queue or broker is referenced, and the seven pinned dependencies are all inbound-side libraries (`requirements.txt:1-7`). The one apparent outbound client, `httpx`, is the transport inside `TestClient` and is imported only by `tests/test_api.py:1` and `tests/test_e2e.py:1`.

That asymmetry decides how this section is written. **API Design applies in full**, because the eight operations are a real contract with a real protocol, real authentication semantics (none), a real versioning posture (none) and a real generated specification. **Message Processing is not applicable** in the event, queue, stream or batch sense — the searchable evidence for that is total, not partial — but the error-handling half of that area does apply, because every consumer of this API meets the error contract on its first failed call. **External Systems is applicable only as an inventory of absence**: four external parties exist, three of them are reached by a browser opening a documentation page and two more are build-time only (Section 5.1.4 records the same inventory).

**Table 6.3.1-1 — Evidence of the integration surface as built**

| Property | Observation | Evidence |
|---|---|---|
| Operations published | Eight: three `GET` on application resources, four `POST`, one parameterised `GET` | `app.py:16-64`; live `/openapi.json` |
| Operations consumed | None. Zero outbound calls in application code | Import graph is `fastapi`, `sqlalchemy`, `pydantic`, stdlib only |
| Contract machine-readable | Yes — OpenAPI 3.1.0 generated at runtime, Swagger UI and ReDoc served | `/openapi.json`, `/docs`, `/redoc`; `app.py:12` |
| Authentication scheme | None declared and none implemented | No `components.securitySchemes` in the served document; `POST /login` issues no credential |
| Middleware of any kind | None — no CORS, auth, rate-limit, gzip or request-id layer | `app.user_middleware == []` (observed) |
| Messaging infrastructure | None | Zero matches repo-wide for queue, topic, broker, event, stream, batch, scheduler, webhook |
| Deployment edge | `uvicorn` bound to `0.0.0.0:8000` directly, no proxy or gateway in the tree | `Dockerfile:6-7` |

**Table 6.3.1-2 — Disposition of each required area**

| Required area | Applicability | Where this section treats it |
|---|---|---|
| API design: protocol, authentication, authorization, rate limiting, versioning, documentation | Applicable — this is the system's only integration surface | 6.3.2.1 to 6.3.2.6 |
| Message processing: event patterns, queues, streams, batch | Not applicable — no such construct exists in code, dependency or configuration | 6.3.3.1 to 6.3.3.4, each stating the substitute and its cost |
| Message processing: error handling strategy | Applicable — it is the wire contract every consumer meets | 6.3.3.5, 6.3.3.6 |
| External systems: third-party patterns, legacy interfaces, gateway, service contracts | Applicable as an inventory of what is absent and who must supply it | 6.3.4.1 to 6.3.4.4 |
| Required diagrams | Applicable — three structural diagrams plus two sequence diagrams for the flows a client actually performs | 6.3.5.1 to 6.3.5.5 |

Three consequences follow from the table, and each is load-bearing for the rest of the section.

**The integration burden sits with the caller.** Because the service does not consume anything, every distributed-systems concern that an integration architecture normally assigns to the service — retry with backoff, circuit breaking, idempotency keys, request correlation, rate limiting — has no implementation here and must be supplied by the client or by infrastructure in front of the container. The next sub-sections say precisely which of those the caller must supply and why.

**Absence is the finding, not an omission from it.** A consumer integrating today gets an unversioned, anonymous, unmetered JSON API over plain HTTP with a documented request shape and an undocumented response shape. That is a usable contract, and it is the contract this section documents rather than an aspirational one.

**The only cross-process state is a file.** Nothing in the integration surface is backed by anything but `shop.db` (`database.py:4`), so the fidelity of the integration is the fidelity of a single SQLite transaction; Sections 6.1.3 and 6.2.5 record that transaction's measured envelope.


### 6.3.2 API Design

The API is the system's entire integration surface: eight operations on six paths, one request format, no middleware between the socket and the handler. Everything a client can rely on is either declared in `schemas.py` or produced by FastAPI's defaults, and everything a client cannot rely on is stated below.

#### 6.3.2.1 Protocol Specifications

**Transport and binding.** The application is an ASGI callable (`app.py:12`) served by `uvicorn` 0.34.0 as one process bound to `0.0.0.0:8000` (`Dockerfile:7`; `EXPOSE 8000` at `Dockerfile:6` is metadata only). The server speaks HTTP/1.1 over h11 with no TLS: the image contains no certificate, the start command passes no `--ssl-*` arguments, and no reverse proxy exists in the tree to terminate TLS. An HTTP/1.0 request is answered with an HTTP/1.1 status line; HTTP/2 is not available on this stack, and neither gRPC, GraphQL, SOAP nor XML appears anywhere in the repository.

**Message format.** Request bodies are JSON only. A `multipart/form-data` attempt against `POST /products` returned `422`, so there is no form-encoded path into any handler. Responses are `application/json` for every application route, with three exceptions: `GET /` returns `text/html`, the `/static` mount returns `text/javascript`, and an unhandled server error returns `text/plain; charset=utf-8`. There is no content negotiation — `Accept: text/html` on `GET /health` still returned `application/json`.

**Headers.** A JSON response carries exactly `HTTP/1.1`, `date`, `server: uvicorn`, `content-length` and `content-type`. It carries no `Cache-Control`, no `ETag`, no `Access-Control-Allow-Origin`, no security header, no `X-Request-Id`, no `X-RateLimit-*`, no `Retry-After`, and — on a `401` — no `WWW-Authenticate`. A `201` carries no `Location`, so a client cannot discover the created resource's URI and must read the identifier from the body.

**Path and parameter conventions.** Paths are flat, resource-named and unversioned. A trailing slash is not tolerated by the handler: `GET /products/` returned `307 Temporary Redirect` with an absolute `location` header pointing at `/products`, so a client that appends a slash sees a redirect rather than a response. One path parameter exists, `order_id`, typed `integer`; a non-integer value returns `422`. No operation declares a query parameter, and unknown ones are ignored — `GET /products?limit=1&page=2` returned the full, unpaginated array. Unknown JSON body fields are dropped silently, so `POST /users` with an extra `"role":"admin"` returned `201` and the caller received no signal that the field was discarded.

**Methods.** Only `GET` and `POST` exist; no `PUT`, `PATCH` or `DELETE` decorator appears in `app.py`. `HEAD` is not supported on any application route — `HEAD /health` and `HEAD /products` both returned `405`, because each route declares only its own method — which matters to health checkers and to caches. A cross-origin `OPTIONS` preflight returned `405` as well (6.3.4.3). There is no request-body size limit, no server-side request timeout and no keep-alive tuning; uvicorn's defaults apply.

**Table 6.3.2-1 — Operation inventory**

| Operation | Request body | Success | Failure |
|---|---|---|---|
| `GET /` | None | `200` `text/html` from `templates/index.html` | — |
| `GET /health` | None | `200` `{"status":"ok"}`, no store access | — |
| `POST /users` | `UserCreate` | `201` `{"id","name","email"}` | `409` duplicate email, `422` |
| `POST /login` | `UserCreate` | `200` `{"message","user_id"}` | `401` invalid credentials, `422` |
| `GET /products` | None | `200` array of full product rows, unpaginated | — |
| `POST /products` | `ProductCreate` | `201` full product row | `422` |
| `POST /orders` | `OrderCreate` | `201` full order row | `404` user or product, `422` |
| `GET /orders/{order_id}` | None | `200` full order row, no ownership check | `404`, `422` non-integer |

**Table 6.3.2-2 — Protocol properties and their values**

| Property | Value as observed | Evidence |
|---|---|---|
| Wire protocol | HTTP/1.1 over TCP, plaintext, one process | `Dockerfile:6-7`; live probe |
| Body encoding | JSON in, JSON out; form bodies rejected with `422` | Probe against `POST /products` |
| Negotiation | None — one representation per route | Probe with `Accept: text/html` |
| Path style | Flat, unversioned, trailing-slash redirect `307` | Probe on `GET /products/` |
| Optionality signalling | Unknown fields and unknown query parameters ignored without warning | Probe on `POST /users`, `GET /products` |

#### 6.3.2.2 Authentication Methods

**No operation authenticates its caller.** The served OpenAPI document contains no `components.securitySchemes` at all, no module reads an `Authorization` header, and no dependency resolves a principal — the single `Request` parameter in the tree exists only to satisfy the Jinja2 template context (`app.py:17`). HTTP Basic, Bearer tokens, API keys, signed requests, mTLS and cookie sessions are all absent, and so are the framework hooks that would implement them: `app.user_middleware` is empty.

**`POST /login` verifies a password and issues nothing.** The handler looks the account up by email and compares the stored digest with `hmac.compare_digest` over a PBKDF2-HMAC-SHA256 recomputation at 120 000 iterations (`app.py:34-35`; `security.py:8-14`). On success it returns `{"message": "Login successful", "user_id": <id>}` (`app.py:37`). No `Set-Cookie`, no token in the body, no header, no server-side session row — nothing a subsequent request could present. The endpoint is therefore a credential *check* for the caller's own use, not an authentication service.

**The failure response is not a usable challenge.** `401` returns `{"detail":"Invalid credentials"}` with no `WWW-Authenticate` header, which means an HTTP client library or SDK generator cannot discover the intended scheme, and a human-readable prompt is the only challenge the API produces. The `401` is also deliberately indistinguishable between an unknown email and a wrong password, which is good for account enumeration and unhelpful for a client trying to guide the user.

**The sign-in contract is the registration contract.** `login` declares `payload: UserCreate` (`app.py:33`), so a caller must send a valid `name` of 2–80 characters to sign in; omitting it returns `422` and never reaches the credential comparison. The bounds on `password` (8–128) apply at sign-in too, so a stored account with a shorter legacy password would be rejected at the contract layer rather than at the comparison — a coupling that a future identity provider would have to keep in mind.

**Table 6.3.2-3 — Authentication mechanisms and their status**

| Mechanism | Implemented | Evidence | Consequence for an integrator |
|---|---|---|---|
| HTTP Basic | No | No `WWW-Authenticate`, no header parsing | Cannot send credentials per request |
| Bearer / JWT | No | No `securitySchemes`, no token issuance or verification | Cannot obtain or present a token |
| API key | No | No key header, no key store, no `ENV` in the image | Cannot identify itself as a client |
| Cookie session | No | No `Set-Cookie`, no session store, no cookie parsing | No state to carry between calls |
| Password verification | Yes, `POST /login` only | `app.py:32-37`; `security.py:8-14` | Result must be enforced by the caller; the API itself ignores it thereafter |

#### 6.3.2.3 Authorization Framework

**No authorization decision is made anywhere in the API.** There is no role, scope, claim, tenant, ownership predicate or row filter in the tree: `models.py` has no role column, no route takes a guard dependency, and no query is constrained by a caller identity. The only two access-shaped decisions in the code are a uniqueness pre-check that returns `409` (`app.py:26-27`) and the password comparison that returns `401` (`app.py:35`).

**Two concrete exposures follow, and both are verified.** `GET /orders/{order_id}` selects by primary key with no ownership predicate (`app.py:62`) and returned `200` with the full order row — `user_id`, `product_id`, `quantity`, `total` — to a request carrying no credentials. `POST /orders` takes `user_id` from the body, checks only that the row exists (`app.py:51`), and inserts (`app.py:55`), so any caller can create an order in any account. Since `POST /login` issues no credential (6.3.2.2), the caller of either operation is unidentifiable even in principle.

**The practical boundary is the network.** Because every operation is anonymous, the only control that restricts an integrating client is reachability of port 8000 — the container publishes it on all interfaces (`Dockerfile:7`) with no proxy in front (6.3.4.3). Any consumer that can open a TCP connection has the full privilege set the API defines.

**Table 6.3.2-4 — Authorization controls and their status**

| Control | Present | Evidence | Effect |
|---|---|---|---|
| Per-operation guard dependency | No | No `Depends` other than `get_db` in `app.py` | Every operation is public |
| Ownership predicate on reads | No | `app.py:62` filters on `id` only | Any client reads any order |
| Caller identity on writes | No | `app.py:50-55` trusts the body's `user_id` | Orders can be attributed to any account |
| Role or scope model | No | No role column in `models.py`, no claims anywhere | No privilege tier exists to enforce |

#### 6.3.2.4 Rate Limiting Strategy

**There is no rate limiting in the service or in the repository.** No limiter library is pinned (`requirements.txt:1-7`), no counter or quota store exists, no `429` branch appears in any handler, no `X-RateLimit-*` or `Retry-After` header is emitted on any route, and no proxy, gateway or ingress configuration file exists — a filename sweep of the whole tree for `compose`, `yaml`, `tf`, `nginx`, `traefik`, `kong`, `caddy` and `conf` returns only `Dockerfile` and `README.md`.

**What bounds the service instead is capacity, and capacity answers with latency rather than refusal.** Four fixed limits stand between a client and the store: 40 AnyIO handler threads, a 15-connection pool (5 plus 10 overflow, 30 s checkout timeout), one SQLite writer, and a 5 s busy timeout. Surplus traffic therefore queues on a thread, then on a connection checkout, then on the file lock, and surfaces either as slow responses or as an unhandled `500` once a commit waits past five seconds. Measured behaviour in Section 6.1.4.5 is exactly that: write throughput plateaus near 115 rps while `/orders` p95 rises to about 650 ms with every response still `201`, and only past the busy timeout does the status change.

**The workload makes a limiter worth having outside the container.** The two most expensive operations are also the two cheapest to flood: a credential call costs 19.3 ms of CPU inside a worker thread (Section 5.4.5), and `GET /products` returns the whole table with no `LIMIT` — 247 835 bytes for 5 001 rows (Section 6.1.3.5). A limiter keyed on those two paths would protect capacity far more effectively than one applied uniformly, and because the middleware stack is empty, an in-process ASGI limiter would be a single `app.add_middleware` call with nothing to interact with.

**What a consumer should assume.** No quota exists, no `429` will arrive, and no `Retry-After` will tell a client when to come back. Concurrency must be self-limited by the client, and the numbers to limit against are the ones in Section 6.1.3.5 rather than any published rate.

**Table 6.3.2-5 — Rate-limiting elements and their state**

| Element | Present | Consequence |
|---|---|---|
| Request admission control | No | Every request is attempted; nothing sheds load |
| `429` / `Retry-After` signalling | No | A throttled client is told nothing |
| Quota or counter store | No | No budget can be shared between replicas |
| Edge or gateway limiter | No | The container's port is the only boundary |
| Binding limits that do exist | 40 threads, 15 connections, 1 writer, 5 s busy wait | Overload appears as latency, then `500` |

#### 6.3.2.5 Versioning Approach

**The only version marker is a display string.** `FastAPI(title="Shop Demo API", version="1.0.0")` (`app.py:12`) publishes `info.version` in `/openapi.json`; no route, handler or module reads it. Paths carry no version segment — the complete path space is `/`, `/health`, `/users`, `/login`, `/products`, `/orders`, `/orders/{order_id}` plus the framework's `/docs`, `/redoc`, `/openapi.json` and `/docs/oauth2-redirect`. No header-based or media-type versioning exists, no deprecation or sunset policy is written, and no compatibility statement appears in `README.md`, which holds only `# PIT_7651`.

**The consequence is that only additive change is safe.** Two incompatible payloads cannot be served side by side, because every path has exactly one handler and the handler's contract is fixed in `schemas.py`. There is no negotiation dimension a client could use to select a behaviour.

**A second constraint makes additive change riskier than it looks.** No route declares `response_model`, so response bodies are serialized straight from the ORM instances (`app.py:41`, `47`, `58`, `64`) and the JSON keys *are* the mapped column names. Adding a column to `models.py` therefore changes the response of three operations without touching `app.py`, and — because `create_all` never alters an existing table (Section 6.2.3.1) — the schema and the wire contract must move together in one deploy. A consumer's safest posture is to read only the keys it needs, tolerate unknown keys, and pin against the exact path set rather than against `info.version`.

**Table 6.3.2-6 — Versioning mechanisms and their status**

| Mechanism | Present | Evidence |
|---|---|---|
| Document version string | Yes — `1.0.0`, informational only | `app.py:12`; `/openapi.json` `info.version` |
| URL path prefix | No — no `/v1` segment on any route | `app.py:16-64` |
| Header or media-type versioning | No | No custom `Accept` handling, no vendor media type |
| Deprecation signalling | No | No `Deprecation`/`Sunset` header, no policy document |

#### 6.3.2.6 Documentation Standards

**The contract document is generated, not written, and it is served live.** `/openapi.json` returns OpenAPI 3.1.0; `/docs` returns Swagger UI; `/redoc` returns ReDoc; `/docs/oauth2-redirect` exists for OAuth flows the API does not implement. All four are FastAPI defaults — `app.py:12` passes only `title` and `version` — so nothing about the document is curated.

**What the document gets right.** All eight operations appear with auto-generated summaries (`List Products`, `Create Order`) and operationIds (`list_products_products_get`); the three request models are published with their bounds (`name` 2–80, `password` 8–128, `price` exclusive minimum 0, `stock` minimum 0, `quantity` minimum 1); the path parameter is typed `integer`; and `422` is documented with the `HTTPValidationError` schema.

**What it omits, verified against the served JSON.** Every `200` and `201` response declares `"schema": {}`, so a generated client types every successful response as `Any` — the payloads that carry the actual data are the undocumented ones. The business responses a consumer must handle — `401`, `404` and `409` — do not appear in the document at all, because the handlers raise `HTTPException` without declaring `responses=` (`app.py:27`, `36`, `53`, `54`, `63`). There is no `description`, no `tags` grouping, no `servers` entry (so no base URL for a client generator), no example payloads, no `externalDocs`, no contact or licence, and no `securitySchemes`. An integrator therefore learns the request shapes from the document and must learn the response shapes from a live call.

**The docs pages depend on a CDN.** `/docs` loads `swagger-ui-dist@5` CSS and JavaScript from `cdn.jsdelivr.net`; `/redoc` loads the `redoc@next` bundle from the same host plus a Montserrat/Roboto stylesheet from `fonts.googleapis.com`; both reference a favicon at `fastapi.tiangolo.com`. In a network-restricted environment the pages render unstyled or non-interactive, while `/openapi.json` remains fetchable because it is generated in-process.

**Repository-level documentation is effectively absent.** `README.md` is ten bytes, there is no `docs/` directory, no changelog, no example client and no usage guide; the only worked example of the API in the tree is the end-to-end test at `tests/test_e2e.py:7-19`.

**Table 6.3.2-7 — Documentation artefacts and their gaps**

| Artefact | What it conveys | Gap |
|---|---|---|
| `/openapi.json` | Paths, methods, request schemas with bounds, `422` shape | Response schemas empty; `401`/`404`/`409` absent; no `servers` |
| `/docs`, `/redoc` | Interactive exploration of the above | CDN assets required; documents the same omissions |
| `README.md` | Nothing | Ten bytes, no usage or deployment guidance |
| `tests/test_e2e.py` | The one executable example of the purchase flow | Test code, not documentation; no error paths shown |


### 6.3.3 Message Processing

No message-processing infrastructure exists in this system. There is no broker dependency, no queue configuration, no producer, no consumer, no stream, no scheduled job and no batch loader: a keyword sweep of every Python, JavaScript, HTML, Markdown, requirements and Docker file in the tree returns zero matches for `queue`, `kafka`, `rabbit`, `celery`, `redis`, `amqp`, `broker`, `topic`, `webhook`, `pubsub`, `event`, `stream`, `batch`, `schedul`, `cron`, `background`, and zero matches for `StreamingResponse`, `WebSocket`, `BackgroundTasks`, `EventSource`, `lifespan`, `on_event`, `asyncio`, `threading` or `multiprocessing`. The one importable async primitive in the repository is the browser's `fetch` promise at `static/app.js:5`.

The five areas below are therefore documented as absences, each paired with the mechanism that stands in its place and the cost that mechanism imposes on an integrating client, because in every case the substitute is not a weaker version of the same guarantee — it is the absence of it, made visible.

#### 6.3.3.1 Event Processing Patterns

**Nothing is published and nothing is subscribed.** The three write handlers commit and return: `db.add(user); db.commit(); db.refresh(user)` followed by a literal response body (`app.py:29-30`), the same shape at `app.py:45-47` and `app.py:55-58`. No handler takes a `BackgroundTasks` parameter, no post-commit hook exists, no outbox table is mapped, and no domain event type is defined anywhere. The write is observable only as the HTTP response to the caller that caused it.

**There is no subscription surface either.** No route accepts a callback URL, `models.py` has no column for one, and no client library for a message bus is pinned. An integrating system cannot register interest in an event, so the only possible pattern is polling — and polling has nothing to poll with: there is no order-list route, no product-change feed, and no timestamp or version column on any table (Section 6.2.3.3). A third party can re-read an order whose identifier it already holds via `GET /orders/{order_id}`, and cannot discover that a new order, product or account exists at all.

**Table 6.3.3-1 — Event patterns and their status**

| Pattern | Present | Substitute in this system | Consequence for an integrator |
|---|---|---|---|
| Publish/subscribe | No | The HTTP response to the writing caller | No second party learns of a write |
| Webhook or callback | No | None | No push integration is possible |
| Post-commit hook or outbox | No | None — the commit is the last step | No side effect can be attached without new code |
| Change discovery (polling) | No | `GET /orders/{id}` and `GET /products`, both unversioned and untimestamped | A client can only re-read ids it already knows |

#### 6.3.3.2 Message Queue Architecture

**No queue exists at any layer**: no broker host, no topic or exchange name, no consumer group, no acknowledgement mode, no dead-letter destination, no retry queue and no worker process. The single `CMD` launches the web server only (`Dockerfile:7`), so there is no second process that could drain anything.

**The unit of work is the request, and its durability is one SQLite transaction.** A session is created per request, the handler issues `add` → `commit` → `refresh`, and `get_db` closes the session in `finally` so uncommitted work is discarded (`database.py:8-13`). That is the entire delivery mechanism: the work is done inline, in the caller's thread, or it is not done.

**Where back-pressure goes instead of into a queue.** A producer that outruns the writer does not hand work off; it occupies a handler thread (40 available), then a pooled connection (15 available with a 30 s checkout), then the single writer's lock (5 s busy timeout). The measured result is that surplus write load converts into latency and eventually into `500` rather than into a growing backlog (Section 6.1.4.5). The system therefore has no way to absorb a burst, only a way to slow it down and then fail it.

**Delivery semantics available to a client are at-most-once.** There is no acknowledgement, no deduplication key and no redelivery, so an ambiguous failure leaves the caller unable to determine whether its write committed — the property 6.3.3.6 quantifies per operation. Ordering is whatever SQLite commit order produced, and `orders.id` is not a reliable sequence indicator because it is a rowid alias that is reused after a deletion (Section 6.2.2.2).

**Table 6.3.3-2 — Queue capabilities and their status**

| Capability | Present | Substitute |
|---|---|---|
| Producer / consumer decoupling | No | Synchronous request; the caller waits for the commit |
| Durable buffer or backlog | No | The 40-thread limiter, then the 15-connection pool |
| Acknowledgement and redelivery | No | The transaction commits or the request fails |
| Dead-letter handling | No | The traceback goes to stderr and the client receives a bare `500` |

#### 6.3.3.3 Stream Processing Design

**No streaming construct exists.** No module imports `StreamingResponse`, declares an `async def` handler, yields from a generator, uses `text/event-stream`, opens a `WebSocket` or long-polls. All eight handlers are synchronous `def` functions that return a complete body, and every JSON response carries a `content-length` header, which means the framework buffers the whole body before the first byte leaves.

**The consequence is bounded by the largest response in the system.** `GET /products` serializes the entire table with no `LIMIT` and no projection (`app.py:41`), measured at 247 835 bytes and 76.1 ms of server time for 5 001 rows (Section 6.1.3.5). A client cannot consume that incrementally, cannot request a page, and cannot resume an interrupted transfer with a range or cursor — it receives the array once, in full.

**The only consumer in the tree behaves accordingly.** `static/app.js` awaits `fetch("/products")`, checks `response.ok`, then materialises the entire payload with `response.json()` and stringifies it into a text node (`static/app.js:5-7`). There is no incremental render, no partial failure path and no timeout on the request.

**Table 6.3.3-3 — Streaming constructs and their status**

| Construct | Present | Effect on an integrator |
|---|---|---|
| `StreamingResponse` / chunked body | No | Whole payload buffered; `content-length` always set |
| Server-sent events or WebSocket | No | No push channel; a client must poll |
| Pagination, cursor or range | No | The catalogue response is unbounded and non-resumable |
| `async def` handler or async driver | No | Each request holds a worker thread for its full duration |

#### 6.3.3.4 Batch Processing Flows

**There is no batch path in either direction.** On the write side, every request inserts exactly one row and commits once; the three commit sites (`app.py:29`, `46`, `57`) are each reached by a single `INSERT`, with no loop, no `executemany`, no bulk mapping call and no attached database. On the read side, no route accepts a list of identifiers, exports a dataset or iterates a cursor.

**No scheduled or offline processing exists**: no cron entry, no worker, no startup job, no seed loader and no fixture file. The tables start empty, and population happens one `POST /products` at a time.

**The only multi-write sequence in the repository is a test.** `tests/test_e2e.py:7-19` performs registration, sign-in, product publication, order placement and read-back as five separate HTTP calls with no shared transaction and no teardown, so even the test suite demonstrates that a logical unit of work is not expressible across requests.

**The cost is per-row and it is measurable.** Each row costs one commit with a full flush (`synchronous = 2`), one exclusive write lock, and up to four index B-tree updates (Section 6.2.5.5). Aggregate write throughput plateaus near 115 rows per second (Section 6.1.3.5), so a bulk load of 10 000 catalogue rows is roughly a 90-second sequence of individual requests with no progress reporting and no rollback boundary.

**Table 6.3.3-4 — Batch capabilities and their status**

| Capability | Present | Consequence |
|---|---|---|
| Multi-row write in one transaction | No | One commit, one lock acquisition and one flush per row |
| Bulk endpoint or import job | No | Callers must loop over single-row operations |
| Scheduled or offline job | No | Nothing runs except in response to a request |
| Batched or chunked read | No | The only bulk read is the unbounded catalogue response |

#### 6.3.3.5 Error Handling Strategy

Error handling is the half of message processing that genuinely applies here, because it defines what a consumer receives when a call does not succeed. Three tiers exist, and they are distinguished by who produces the response rather than by any taxonomy in the application — no error code, reason constant or correlation identifier is defined anywhere in the tree.

**Tier 1 — contract validation, before the handler runs.** Pydantic rejects the body and FastAPI answers `422` with a list of `{type, loc, msg, input, ctx}` objects, one per violation, naming the offending field. This is the most informative error the API produces: a body with a one-character name, a zero price and a negative stock returned three separate entries pinpointing `body.name`, `body.price` and `body.stock`.

**Tier 2 — business refusal, raised explicitly.** Five `HTTPException` sites produce four status codes with a literal human-readable string: `409 "Email already registered"` (`app.py:27`), `401 "Invalid credentials"` (`app.py:36`), `404 "User not found"` and `404 "Product not found"` (`app.py:53-54`), and `404 "Order not found"` (`app.py:63`). The body is always `{"detail": "<string>"}`. There is no machine-readable code, so a client that needs to branch on *why* a call failed must match on English text.

**Tier 3 — unhandled, converted by the framework.** Any exception the handler does not catch reaches Starlette's server-error middleware, which returns `500` with `content-type: text/plain; charset=utf-8` and the literal body `Internal Server Error` — 21 bytes, no JSON, no identifier, and nothing an automated client can act on. The corresponding traceback is written to the server's standard error and includes the failing SQL statement with its bound parameters, which for `POST /users` means an email address and the full 97-character password hash (Section 5.4.2). The verification recorded in 6.3.3.6 shows this path is reachable by ordinary concurrent load, not only by a defect in the store.

**A router-level path exists alongside these three.** A method mismatch on an existing path returns `405` with an `allow` header and the JSON body `{"detail":"Not Found"}`, and an unknown path returns `404` with the same JSON body. The `405` body therefore reports "Not Found", which is a small inconsistency a client must not rely on.

**Table 6.3.3-5 — Status-code contract for an integrating client**

| Status | Produced by | Body shape | Client action it supports |
|---|---|---|---|
| `401` | `HTTPException` at `app.py:36` | `{"detail":"Invalid credentials"}` | Do not retry; credentials are wrong |
| `404` | `HTTPException` at `app.py:53-54`, `63`; router for unknown paths | `{"detail":"<string>"}` | Do not retry; the reference does not exist |
| `405` | Router, method not declared on the path | `{"detail":"Not Found"}` plus `allow` | Fix the method |
| `409` | `HTTPException` at `app.py:27` | `{"detail":"Email already registered"}` | Do not retry; the account exists |
| `422` | FastAPI validation, before the handler | `{"detail":[{type, loc, msg, input, ctx}]}` | Fix the payload fields named |
| `500` | Server-error middleware, any uncaught exception | `Internal Server Error`, `text/plain` | Unknown — cannot distinguish transient from permanent |

**Nothing in the error path is instrumented.** No error is logged by application code (there is no `logging` import), no request identifier is echoed back or recorded, and no metric counts failures. A consumer reporting a `500` can supply only a timestamp and a payload; the server side holds a traceback with no key tying it to that consumer's call.

#### 6.3.3.6 Retry and Idempotency Contract

**Retry safety is not uniform, and the difference is decided by the schema rather than by any policy.** Two write operations can safely be repeated because a database constraint prevents duplication, and two cannot because nothing does.

**Registration is protected, but its retry response is inconsistent.** `users.email` carries a unique index (`models.py:8`), so a repeated `POST /users` cannot create a second account. What it returns depends on timing: a sequential duplicate reaches the pre-check at `app.py:26-27` and returns `409`, while eight simultaneous registrations of one address produced one `201` and **seven `500`s** — the pre-check passes for every concurrent caller, the unique index rejects seven inserts, and no handler catches the resulting `IntegrityError`, whose traceback names the password hash. The same logical outcome therefore has two wire representations, and a retrying client must treat `409` and `500` as the same condition.

**Order placement is not protected at all.** `orders` has no unique constraint and no request key (`models.py:18-24`), and the handler computes `total` and inserts unconditionally once the two referenced rows exist (`app.py:55-57`). A client that retries `POST /orders` after a timeout can therefore create a second purchase, and repeated `POST /products` creates duplicate catalogue rows for the same name. No mechanism exists to detect this after the fact: there is no order-list route to reconcile against and no idempotency column to compare.

**Timing makes premature retries likely.** A write request can legitimately occupy a worker for a 30 s connection checkout plus a 5 s busy wait before failing, and the API sends no `Retry-After`. A client with a short timeout will retry while its first attempt is still queued, doubling the load that is causing the delay — the failure mode Section 6.1.3.1 measures as throughput collapse.

**Table 6.3.3-6 — Retry safety by operation**

| Operation | Safe to retry | Basis | Guidance for a client |
|---|---|---|---|
| `GET /`, `/health`, `/products`, `/orders/{id}` | Yes | No state change | Retry freely; bound the concurrency |
| `POST /login` | Yes | Read-only, but costs 19.3 ms of CPU per attempt | Retry with caution; a burst starves reads |
| `POST /users` | Yes, with two outcomes | Unique index on `users.email` (`models.py:8`) | Treat both `409` and `500` as "may already exist", then verify by sign-in |
| `POST /products` | No | No uniqueness on `products.name` | Never retry blind; duplicates are undetectable |
| `POST /orders` | No | No request key, no unique constraint | Retry only after an out-of-band reconciliation, which the API does not provide |

**Three changes would make retries safe, and each is small.** A `409` translation for the integrity error would give registration one representation; a unique constraint or request-key column on `orders` would make order creation replayable; and mapping store errors to `503` would let a client distinguish "retry later" from "do not retry". All three are code and schema changes, not configuration — and each requires a manual migration, because `create_all` never alters an existing table (Section 6.2.3.1).


### 6.3.4 External Systems

The system calls no third-party service while serving a request. What follows is therefore an inventory of the parties it touches, when it touches them, and — the part that matters to whoever deploys it — which of them must be supplied externally because the repository does not supply them. Section 5.1.4 records the same inventory from the architecture angle and Section 3.4 from the dependency angle; the treatment here is contractual.

#### 6.3.4.1 Third-Party Integration Patterns

**No integration pattern is implemented, because there is no integration to pattern.** The tree contains no SDK import, no OAuth client, no API-key header, no request-signing routine, no webhook receiver with a verification step, no retry-with-backoff wrapper and no circuit breaker. The import graph reaches exactly four third-party roots — `fastapi`, `sqlalchemy`, `pydantic` and the standard library — and none of them is a client for a remote service (`requirements.txt:1-7`).

**The complete set of external parties is five, and only two are reachable at request time — both inbound.** Two are contacted at image build: the PyPI default index, by `pip install --no-cache-dir -r requirements.txt` (`Dockerfile:4`), and the container registry, by `FROM python:3.12-slim` on a mutable tag with no digest pin (`Dockerfile:1`). Three are contacted by a browser opening a documentation page, and by nothing else: `cdn.jsdelivr.net` for the Swagger UI bundle at `/docs` and the ReDoc bundle at `/redoc`, `fonts.googleapis.com` for ReDoc's stylesheet, and `fastapi.tiangolo.com` for the favicon both pages reference. None of the API's eight operations causes an outbound connection, so the service integrates outward zero times per request.

**Every prerequisite a drop-in third-party integration normally relies on is also absent.** Nothing reads the environment — there is no `os.environ`, `getenv` or settings class in the tree, and the database URL, bind host and port are literals (`database.py:4`, `Dockerfile:7`). The image declares no `ENV` or `ARG`, so there is no place to inject a credential, and no `USER`, so there is no privilege boundary to scope one to. There is no outbound HTTP client in application code, no logging or metrics to make a failing external call visible, and no token, claim or session to propagate, because `POST /login` issues nothing (6.3.2.2). There is also no column in which to store a provider's subject identifier, and adding one requires a manual migration because `create_all` never alters an existing table (Section 6.2.3.1). Any third-party integration is therefore new code, not configuration.

**Table 6.3.4-1 — External parties, direction and failure impact**

| Party | Direction and timing | Contract in the repository | Impact if unreachable |
|---|---|---|---|
| PyPI default index | Outbound, image build only | Seven exact `==` pins, no hashes, no index override | Build fails; nothing at runtime is affected |
| `python:3.12-slim` registry | Outbound, image build only | Mutable tag, no digest | Build fails; the base image can change silently |
| `cdn.jsdelivr.net` | Browser-originated, at `/docs` or `/redoc` view time | FastAPI default `swagger_js_url`/`redoc_js_url`, unconfigured | Docs pages render unstyled or inert; `/openapi.json` still served |
| `fonts.googleapis.com` | Browser-originated, at `/redoc` view time | Default ReDoc page markup | ReDoc falls back to system fonts |
| `fastapi.tiangolo.com` | Browser-originated, at either docs page | Default favicon reference | Cosmetic only |

#### 6.3.4.2 Legacy System Interfaces

**No legacy system is integrated**, and nothing in the tree is versioned for backward compatibility: there is no adapter module, no translation layer, no protocol bridge and no compatibility shim. Three interfaces nonetheless have the property that makes a legacy discussion necessary — they are consumed by something outside the deployable or outlive it — and each constrains change.

**The wire contract is consumed by a client that performs no validation.** `static/app.js` is the repository's only client code: it issues a same-origin `fetch("/products")`, checks `response.ok` and nothing else, and writes `JSON.stringify` of the payload into a text node (`static/app.js:5-8`). It does not validate a schema, check a version, or read a field by name beyond that. A change to the response shape therefore produces no error in the client, only a silently different rendering — which is the practical definition of an interface with no compatibility contract. The page and the script are themselves coupled by two DOM identifiers, `#load` and `#output` (`templates/index.html:4`; `static/app.js:2-3`), an internal interface that breaks silently if either side is renamed.

**The SQLite file is the one artefact that outlives the process.** It is the system's only persisted state, and it is also the only realistic migration path for a successor system: there is no export endpoint, no API that lists users or orders, and no schema document beyond the Python classes in `models.py`. Because `create_all` creates missing tables and never alters existing ones (Section 6.2.3.1), an external reader must treat the current DDL as the contract and expect it to drift from the code with no version marker to detect the drift — `PRAGMA user_version` and `application_id` are both `0` and are never written (Section 6.2.3.2).

**The ASGI object is consumed in-process by the test suite.** `tests/test_api.py:4` and `tests/test_e2e.py:5` hand `app` to `TestClient`, so both modules are callers of the same contract a network client sees, minus the socket. They are the only regression signal in the repository — three assertions across the two files — so any status-code or payload change is "tested" only to the extent those three cases cover it.

**Table 6.3.4-2 — Interfaces that outlive a deploy and what protects them**

| Interface | Consumer | Protection present | Failure mode on change |
|---|---|---|---|
| JSON wire contract | `static/app.js`, and any external client | None — status check only, no versioning (6.3.2.5) | Silent behaviour change, no error raised |
| `shop.db` schema | Any future reader; the running process | None — no migration tool, no version marker | `OperationalError` on the first query touching a changed column |
| ASGI `app` object | `tests/test_api.py`, `tests/test_e2e.py` | Three assertions total | Test failure, or no failure at all if uncovered |
| DOM identifiers `#load`, `#output` | `templates/index.html` ↔ `static/app.js` | None | Console error in the browser; the button stops working |

#### 6.3.4.3 API Gateway Configuration

**No gateway exists in the repository.** The container runs `uvicorn` on `0.0.0.0:8000` and terminates HTTP itself (`Dockerfile:7`); there is no proxy, ingress, service-mesh sidecar, path-rewrite rule, TLS terminator or routing table anywhere in the tree — a filename sweep for `compose`, `yaml`, `tf`, `nginx`, `traefik`, `kong`, `caddy` and `conf` returns only `Dockerfile` and `README.md`. Consequently every function a gateway would normally provide is either entirely absent or must be applied by infrastructure the repository does not describe.

**Four constraints decide what a gateway in front of this service can and cannot do.**

*Readiness cannot be gated on the built-in probe.* `GET /health` returns a constant `{"status":"ok"}` without touching the store (`app.py:20-22`), and it returned `200` throughout a verified store failure (Section 5.4.1). The image also declares no `HEALTHCHECK` (`Dockerfile:1-7`). A gateway or orchestrator therefore has no signal that distinguishes a working instance from one whose data path has failed; the only honest readiness probe is a data-bearing request such as `GET /products`.

*Edge retries must be confined to reads.* `POST /orders` and `POST /products` are not idempotent (6.3.3.6), so a gateway that retries a timed-out `POST` can duplicate a purchase or a catalogue row. Any retry policy must be limited to `GET`, and must not be configured before the 5 s busy wait and 30 s pool checkout are accounted for.

*CORS must be terminated at the edge, because the origin emits none.* No `Access-Control-Allow-Origin` header appears on any response, and a preflight `OPTIONS` carrying `Origin` and `Access-Control-Request-Method` returned `405 Method Not Allowed`. A browser application served from a different origin therefore cannot call this API at all until a gateway (or newly registered middleware) answers the preflight.

*Proxy-header trust is left at the server default and defaults to loopback.* `uvicorn` 0.34.0 installs `ProxyHeadersMiddleware` with `proxy_headers=True` and `forwarded_allow_ips` defaulting to `127.0.0.1` unless `FORWARDED_ALLOW_IPS` is set; the image sets no `ENV` and passes no proxy flags (`Dockerfile:1-7`). A gateway running on a different host or container address would therefore have its `X-Forwarded-For` and `X-Forwarded-Proto` headers ignored, so client-IP-based policy at the edge cannot be reconstructed by the application as deployed.

**Table 6.3.4-3 — Gateway functions and where they must live**

| Function | Provided in the repository | Must be supplied externally | Binding constraint |
|---|---|---|---|
| TLS termination | No — plaintext `uvicorn` | Yes | Image carries no certificate and no `--ssl-*` argument |
| CORS | No — no headers, preflight `405` | Yes | Verified: cross-origin browser call is impossible today |
| Authentication at the edge | No — no identity issued (6.3.2.2) | Yes, for any real access control | The API cannot verify a caller even if one is asserted |
| Rate limiting and quota | No (6.3.2.4) | Yes | No client identity exists to key a limit on |
| Readiness gating | Constant `/health` only | Yes, using a data-bearing probe | `/health` cannot see a failed store (Section 5.4.1) |
| Retries and circuit breaking | No | Yes, `GET` only | Non-idempotent writes (6.3.3.6) |
| Request correlation | No — no `X-Request-Id` | Yes | No identifier is echoed or logged by the application |
| Body-size limits and timeouts | No | Yes | No limit or server timeout is configured anywhere |

#### 6.3.4.4 External Service Contracts

**Only inbound contracts exist, and they are defined in two places.** Request payloads are declared once, in `schemas.py:3-16`, and published in the OpenAPI document. Response payloads are not declared at all: every handler returns an ORM instance or a literal dictionary, no route declares `response_model`, and FastAPI serializes whatever attributes the mapped class carries (`app.py:30`, `41`, `47`, `58`, `64`). The response contract is therefore the set of column names in `models.py`, which the OpenAPI document reflects as an empty schema (6.3.2.6).

**Five asymmetries in the inbound contract are worth stating explicitly, because each has surprised a caller in verification.**

`POST /login` reuses `UserCreate`, so `name` is a required field for sign-in even though the handler ignores it. `POST /orders` ignores any client-supplied total and computes `total = round(product.price * quantity, 2)` from the stored row (`app.py:56`). `quantity` has a lower bound of 1 and no upper bound, and `products.stock` is never read, checked or decremented during order creation, so an order for 99 units of a product with 1 in stock returns `201` and leaves stock at 1. Money is stored and returned as an IEEE-754 double — `49.99 × 2` returns `99.98` — with no decimal type and no currency column, so arithmetic across rows can drift. Unknown JSON body fields are silently discarded rather than rejected, so a mistyped field name produces a successful write with a default rather than an error.

**No outbound service contract exists.** The nothing-to-specify answer is itself the finding: the system has no contract with any remote provider, no timeout, no SLA and no version dependency on a third party at runtime. The only external commitments the repository does make are the seven exact dependency pins in `requirements.txt:1-7` — which fix FastAPI, Starlette's range, Uvicorn, SQLAlchemy, Pydantic, Jinja2, and the test tooling — and the unpinned `python:3.12-slim` base image. The pins bind behaviour the integration surface depends on, notably OpenAPI 3.1.0 generation and the `422` error shape, while the base image can move without any change in the repository.

**Table 6.3.4-4 — Request contract as declared**

| Model | Field | Bound | Contract quirk |
|---|---|---|---|
| `UserCreate` | `name`, `email`, `password` | 2–80 chars, `EmailStr`, 8–128 chars | Also the sign-in body, so `name` is required at login |
| `ProductCreate` | `name`, `price`, `stock` | 2–120 chars, `price > 0`, `stock >= 0` | `stock` is stored and returned but never enforced on order |
| `OrderCreate` | `user_id`, `product_id`, `quantity` | integers; `quantity >= 1`, no upper bound | No idempotency key; `total` is ignored if supplied |

**Table 6.3.4-5 — Contract elements and the guarantee behind each**

| Contract element | Defined at | Guarantee |
|---|---|---|
| Request payloads and bounds | `schemas.py:3-16` | Enforced per call with `422` and field-level detail |
| Response payloads | ORM classes in `models.py:4-24` | None — undocumented schema; any mapped column is emitted |
| Status codes | Handlers plus framework defaults | `2xx` and `422` documented; `401`/`404`/`409` undocumented |
| Dependency versions | `requirements.txt:1-7` | Seven exact pins; transitives unpinned |
| Runtime base image | `Dockerfile:1` | None — mutable tag, no digest |


### 6.3.5 Integration Diagrams

Five diagrams carry the integration architecture: three structural views and two sequence diagrams for the flows a client actually performs. Each answers one question, and each is referenced from the sub-section that depends on it.

**Table 6.3.5-1 — Figure index**

| Figure | Question it answers | Referenced from |
|---|---|---|
| Figure 6.3.5-1 | Who talks to this system, when, and in which direction | 6.3.1, 6.3.4.1 |
| Figure 6.3.5-2 | How a request traverses the API, and which layers are absent | 6.3.2.1, 6.3.2.3 |
| Figure 6.3.5-3 | Where a write travels when there is no broker to hand it to | 6.3.3.2, 6.3.3.6 |
| Figure 6.3.5-4 | What registration and sign-in return, and why nothing authenticates the next call | 6.3.2.2 |
| Figure 6.3.5-5 | What a purchase does to the store, and what a retry does to it | 6.3.3.6, 6.3.4.4 |

#### 6.3.5.1 Integration Flow Diagram

The diagram separates the three moments at which the system touches another party. Build time requires network access for the seven pins and the base image; request time requires none in either direction; and view time reaches a CDN from the browser only, never from the service.

```mermaid
flowchart TB
    subgraph BuildTime["Build time — network required"]
        PYPY["PyPI default index<br/>seven exact pins"]
        REG["python:3.12-slim<br/>mutable tag, no digest"]
    end
    IMG["Container image<br/>one uvicorn process"]
    subgraph Inbound["Request time — inbound only"]
        BR["Web browser<br/>templates/index.html + static/app.js"]
        API["API consumer<br/>curl, generated SDK, TestClient"]
    end
    subgraph Service["Application process — app.py"]
        RT["Eight operations<br/>GET and POST only"]
        VAL["Pydantic contracts<br/>schemas.py"]
        ERR["Error tiers<br/>422, 401/404/409, 500"]
    end
    DOC["Generated contract<br/>/openapi.json, /docs, /redoc"]
    DB[("shop.db<br/>single file, single writer")]
    subgraph ViewTime["View time — browser egress only"]
        CDN["cdn.jsdelivr.net<br/>Swagger UI and ReDoc bundles"]
        FONTS["fonts.googleapis.com<br/>ReDoc stylesheet"]
        FAV["fastapi.tiangolo.com<br/>favicon"]
    end
    PYPY --> IMG
    REG --> IMG
    IMG --> RT
    BR -->|"HTTP/1.1, JSON and HTML"| RT
    API -->|"HTTP/1.1, JSON"| RT
    RT --> VAL
    RT --> ERR
    RT --> DOC
    RT -->|"SELECT, or INSERT then COMMIT"| DB
    BR -->|"opens /docs or /redoc"| CDN
    CDN --> FONTS
    CDN --> FAV
```

*Figure 6.3.5-1 — Integration flow. Only two edges point at the service and both are inbound; the single outbound edge at request time is the store write, which never leaves the process. The three view-time edges are initiated by a browser, so the API keeps working when the CDN does not.*

#### 6.3.5.2 API Architecture Diagram

The request path has one transport edge, one generated contract layer and eight handlers. Everything an API gateway or an authentication framework would normally contribute is drawn beneath the path as a list of what the stack does not contain.

```mermaid
flowchart TB
    CL["Client request"]
    subgraph Edge["Transport edge — no TLS, no proxy"]
        UV["uvicorn 0.34.0<br/>HTTP/1.1 plaintext on port 8000"]
        PH["ProxyHeadersMiddleware<br/>trusts 127.0.0.1 unless configured"]
    end
    subgraph Absent["Absent from the stack"]
        AB["No authentication scheme<br/>no authorization guard<br/>no rate limiter<br/>no CORS, no version prefix"]
    end
    subgraph Routes["Path space — flat and unversioned"]
        R1["/ and /health"]
        R2["/users and /login"]
        R3["/products"]
        R4["/orders and /orders/{order_id}"]
    end
    subgraph Contract["Request contract — schemas.py"]
        C1["UserCreate<br/>name, email, password"]
        C2["ProductCreate<br/>name, price, stock"]
        C3["OrderCreate<br/>user_id, product_id, quantity"]
    end
    subgraph Handlers["Handlers — app.py, all synchronous"]
        H1["home, health<br/>no store access"]
        H2["create_user, login"]
        H3["list_products, create_product"]
        H4["create_order, get_order"]
    end
    DOC["OpenAPI 3.1.0 document<br/>generated from routes and models"]
    ST[("shop.db")]
    CL --> UV
    UV --> PH
    PH --> R1
    PH --> R2
    PH --> R3
    PH --> R4
    R2 --> C1
    R3 --> C2
    R4 --> C3
    R1 --> H1
    R2 --> H2
    R3 --> H3
    R4 --> H4
    H2 --> ST
    H3 --> ST
    H4 --> ST
    Routes -.->|"decorators and models"| DOC
    UV -.->|"nothing in between"| Absent
```

*Figure 6.3.5-2 — API architecture. Every request reaches a handler through the transport edge and the contract layer with nothing in between; the four absent concerns are drawn apart because no middleware is registered (`app.user_middleware` is empty), and the document is generated from the same decorators rather than written.*

#### 6.3.5.3 Message Flow Diagram

There is no message flow in the queued sense, so the diagram shows where a write goes instead: into the caller's own thread, through one transaction, and back as the response. The lower branch is the consequence — a retry after an ambiguous failure creates a second row because nothing in the schema can recognise the first.

```mermaid
flowchart LR
    subgraph Caller["Caller"]
        P["API client<br/>POST /orders"]
    end
    subgraph Missing["No messaging layer"]
        X["No broker, no topic, no queue<br/>no consumer, no acknowledgement<br/>no dead-letter path"]
    end
    subgraph Inline["Service — work happens inline"]
        H["Handler on an AnyIO worker thread<br/>validates, then queries"]
        T["One SQLite transaction<br/>add, commit, refresh"]
    end
    DB[("shop.db")]
    R["201 with the created row"]
    D1["Response lost or timed out"]
    D2["Second identical order row<br/>no idempotency key to prevent it"]
    P -->|"synchronous, blocking"| H
    H --> T
    T --> DB
    T --> R
    R --> P
    P -.->|"would be buffered here"| X
    P --> D1
    D1 -->|"client retries"| D2
    D2 --> DB
```

*Figure 6.3.5-3 — Message flow. The producer waits for the commit; the dashed edge marks the buffer that does not exist, which is why surplus load becomes latency rather than backlog, and why the retry path writes a second row.*

#### 6.3.5.4 Sequence Diagram: Registration and Sign-In

The two credential operations are shown together because the second is the reason the first is not enough: the sign-in response carries an identifier and nothing else, so no subsequent call can be attributed to the user who signed in.

```mermaid
sequenceDiagram
    autonumber
    participant C as API client
    participant A as FastAPI and handlers
    participant K as security.py
    participant D as shop.db
    C->>A: POST /users with name, email, password
    A->>A: Pydantic validates bounds and email format
    A-->>C: 422 with the offending fields when invalid
    A->>D: SELECT users WHERE email
    D-->>A: existing row or none
    A-->>C: 409 Email already registered when found
    A->>K: hash_password over 120000 PBKDF2 iterations
    K-->>A: salt_hex plus digest_hex
    A->>D: INSERT, COMMIT, refresh
    A-->>C: 201 with id, name and email
    C->>A: POST /login with the same UserCreate body
    A->>D: SELECT users WHERE email
    A->>K: verify_password with constant-time compare
    A-->>C: 200 with message and user_id, no token or cookie
    Note over C,A: nothing returned by sign-in can authenticate the next call
```

*Figure 6.3.5-4 — Registration and sign-in. The contract layer rejects a bad payload before any handler line runs, and the sign-in response terminates the identity story: the API never issues a credential, so every later request in the sequence would be anonymous.*

#### 6.3.5.5 Sequence Diagram: Purchase and Read-Back

The purchase flow exercises the widest path in the system — two reference lookups, a server-computed total, one commit — and the read-back that follows it is unauthenticated. The final exchange shows what a client retry does in the absence of an idempotency key.

```mermaid
sequenceDiagram
    autonumber
    participant C as API client
    participant A as app.py handlers
    participant D as shop.db
    C->>A: POST /orders with user_id, product_id, quantity
    A->>D: SELECT users WHERE id
    A->>D: SELECT products WHERE id
    A-->>C: 404 User not found or Product not found
    Note over A: total comes from the stored price, stock is never read
    A->>D: INSERT orders, COMMIT, refresh
    A-->>C: 201 with user_id, product_id, quantity and total
    C->>A: GET /orders/{order_id} with no credentials
    A->>D: SELECT orders WHERE id
    A-->>C: 200 with the full row, no ownership check
    C->>A: POST /orders repeated after a timeout
    A->>D: INSERT a second orders row, COMMIT
    A-->>C: 201 with a second order and the same total
```

*Figure 6.3.5-5 — Purchase and read-back. Both reference lookups precede the insert and neither is a transaction guard, the read-back needs no credentials, and the repeated call at the end commits a duplicate because `orders` carries no request key or unique constraint (`models.py:18-24`).*


### 6.3.6 References

- `app.py` — the entire inbound integration surface: the ASGI application and its `1.0.0` version string (`app.py:12`), the `/static` mount and Jinja2 environment (`13-14`), and all eight operations (`16-64`). Source of the response bodies (`30`, `41`, `47`, `58`, `64`), the five `HTTPException` sites that define the business error contract (`27`, `36`, `53`, `54`, `63`), the three commit sites (`29`, `46`, `57`), the server-computed order total that overrides any client value (`56`), the unauthenticated order read (`60-64`), and the absence of any `response_model`, `responses=`, `tags` or `description` on any route.
- `schemas.py` — the three request models and their bounds (`3-16`); the only written part of the API contract, the reason `UserCreate` is required at sign-in, and the source of every `422` response body.
- `models.py` — the three mapped classes (`4-24`) whose column names are the de facto response contract; the `users.email` unique index (`8`) that makes concurrent registration fail with an integrity error, and the `orders` table with no unique constraint or idempotency key (`18-24`) that makes order retries unsafe.
- `database.py` — the single-file store URL and session wiring (`4-13`); the reason the integration has no second hop, and the boundary at which the concurrency limits that substitute for a rate limiter take effect.
- `security.py` — PBKDF2-HMAC-SHA256 at 120 000 iterations with constant-time comparison (`3-14`); the mechanism behind `POST /login`, which verifies a password and issues no credential, and the source of the 19.3 ms per-call cost.
- `Dockerfile` — the seven-instruction image (`1-7`): `python:3.12-slim` on a mutable tag with no digest, `EXPOSE 8000`, the exec-form `CMD` that binds `0.0.0.0:8000` with no TLS, no `--workers` and no proxy flags, and the absence of `ENV`, `ARG`, `USER`, `VOLUME` and `HEALTHCHECK` that leaves every gateway and secret-injection concern to the operator.
- `requirements.txt` — the seven exact pins (`1-7`) that fix the framework versions behind the generated OpenAPI document and the `422` shape, and that name no queue, cache, HTTP client or cloud SDK; `httpx` is present only as the `TestClient` transport.
- `static/app.js` — the repository's only client code (`1-9`): a same-origin `fetch("/products")`, a status-only check, no schema validation, no timeout, no retry, and a catch block that prints a message. Evidence for the documentation and legacy-interface findings.
- `templates/index.html` — the landing page and its two DOM identifiers `#load` and `#output` (`2-4`), which couple the page to `static/app.js`; also the only statement of the system's purpose in the tree.
- `tests/test_api.py` — in-process `TestClient` dispatch against the ASGI object (`1-11`), showing the second consumer of the wire contract and the only assertions on status codes outside a live call.
- `tests/test_e2e.py` — the single executable example of the purchase flow (`7-19`), three requests with no shared transaction; evidence for the absence of batch processing and for the only documented usage sequence.
- `static/` — the single static asset served through the Starlette mount, returned with `text/javascript`.
- `templates/` — the single Jinja2 template directory configured at `app.py:14`; source of the only `text/html` response.
- `tests/` — the only in-process consumer of the application object; no test covers an external integration, because none exists.
- repository root (`""`) — searched exhaustively with keyword and filename sweeps for messaging, streaming, outbound clients, authentication schemes, CORS, rate limiting, gateway or proxy configuration, IaC and CI manifests; returning zero matches is the evidence behind every absence stated in 6.3.3 and 6.3.4.

Specification sections relied on rather than re-derived here:

- Section 3.4 — the third-party service inventory and the list of prerequisites any future integration would lack; 6.3.4.1 extends it with direction, timing and failure impact.
- Section 5.1.4 — the external integration points table this section treats contractually, including the CDN and font sources reached only by a browser.
- Section 5.4.1 — the verified fact that `/health` returned `200` during a store failure, which is why a gateway cannot gate readiness on it.
- Section 5.4.2 — the traceback that carries the SQL statement and its bound parameters, cited in 6.3.3.5 as the reason a `500` can leak an email address and a password hash.
- Section 5.4.3 — the absence of retry, backoff, circuit breaking and idempotency, which 6.3.3.5 and 6.3.3.6 quantify per operation.
- Section 5.4.5 — the 19.3 ms credential cost and the 40-token thread limiter used in the rate-limiting and retry analyses.
- Section 6.1.2.3 — the constant `/health` probe and the absence of health-gated routing.
- Section 6.1.3.1 and 6.1.3.5 — the measured write plateau near 115 rps, the 247 835-byte catalogue payload and the per-route latency envelope that substitute for a published quota.
- Section 6.1.4.5 — the observed degradation ladder (latency first, then `500` past the 5 s busy wait) used in 6.3.2.4 and 6.3.3.2.
- Section 6.2.2.2 — the rowid reuse and unenforced foreign keys, cited where response identity and delivery ordering are discussed.
- Section 6.2.3.1 and 6.2.3.2 — `create_all` never altering an existing table, and the zeroed schema version markers, cited in 6.3.2.5, 6.3.3.6 and 6.3.4.2.
- Section 6.2.3.3 — the absence of any temporal attribute on any table, which is why no change feed or age-based polling is expressible.
- Section 6.2.5.5 — the per-row commit cost and the four index updates per insert, cited for the batch-processing analysis.

Source used for one external fact:

- Installed `uvicorn` 0.34.0 package (`uvicorn/config.py`) — confirms `proxy_headers` defaults to `True` and `forwarded_allow_ips` defaults to `FORWARDED_ALLOW_IPS` or `127.0.0.1`, the basis of the proxy-header trust statement in 6.3.4.3.

No web sources were used: every protocol, status-code, header, payload and version claim in this section was observed from the files above or measured against a copy of this repository running its own pinned dependency set, outside the repository tree, with no repository file modified.


## 6.4 Security Architecture

### 6.4.1 Applicability Assessment and Security Posture

**The system implements exactly one security control of its own, and this section documents it precisely: password derivation and verification in `security.py`.** Every other area this section is asked to cover — authentication enforcement, session and token management, multi-factor authentication, role-based access control, policy enforcement, key management, encryption in transit, audit logging — is absent from the repository rather than thin. `security.py` is the only file that imports a cryptographic module (`hashlib`, `hmac`, `os` at `security.py:1`); `app.py` reads no request header and holds no credential state (`app.py` contains none of the strings `Authorization`, `headers`, `cookies` or `Security`); `requirements.txt` pins no authentication, authorization, cryptography, rate-limiting or logging library (`requirements.txt:1-7`); and no secret store, certificate, policy file or identity-provider reference exists anywhere in the twelve tracked files.

**Detailed Security Architecture is therefore not applicable to the session, token, authorization, key-management and audit areas of this system**, and the standard practices that stand in their place are stated per area below rather than invented. What *is* applicable — credential storage, the single credential check that consumes it, and the exposure of both over plaintext HTTP — is documented in full, because that control carries the whole of the security value the system possesses.

**Table 6.4.1-1 — Security-relevant surface as built**

| Component | Security function | Status |
|---|---|---|
| `security.py:3-14` | PBKDF2-HMAC-SHA256 derivation and constant-time verification | Implemented — the only custom control |
| `app.py:32-37` | Credential check at `POST /login` | Implemented; issues no credential of any kind |
| `app.py:24-30` | Identity creation and email-uniqueness pre-check | Implemented; 409 on duplicate |
| `schemas.py:3-16` | Request validation and the password length policy | Implemented; length only, no strength rules |
| `database.py:4-13`, `shop.db` | Storage of credential digests and personal data | Plaintext SQLite file, mode `0644`, no encryption |
| `Dockerfile:1-7` | Image and runtime hardening | Absent — root user, mutable base tag, no `HEALTHCHECK` |
| `templates/index.html`, `static/app.js` | Browser-rendered surface | No injection sink: no interpolation, `textContent` only |
| `tests/` | Verification of security behaviour | None — no test exercises authentication or authorization |
| FastAPI defaults | `/docs`, `/redoc`, `/openapi.json`, `/docs/oauth2-redirect` | Served anonymously; no `securitySchemes` declared |

**Table 6.4.1-2 — Disposition of each required area**

| Required area | What exists in the system | Treated in |
|---|---|---|
| Authentication framework: identity, MFA, session, token, password policy | Password verification only; no identity assertion, no MFA, no session, no token | 6.4.2.1 to 6.4.2.5 |
| Authorization system: RBAC, permissions, resource authorization, enforcement points, audit logging | Nothing; every operation is anonymous and unguarded | 6.4.3.1 to 6.4.3.5 |
| Data protection: encryption, key management, masking, secure communication, compliance controls | Hashing at rest for passwords only; no transport encryption, no key management, no masking | 6.4.4.1 to 6.4.4.5 |
| Security control matrix | Consolidation of the above against a baseline | 6.4.5 |
| Compliance requirements | Requirements mapped to observed controls and gaps | 6.4.6 |
| Required diagrams | Authentication flow, authorization flow, security zones, threat surface | 6.4.7 |

**The assets are three, and each maps to one control and one residual exposure.**

**Table 6.4.1-3 — Assets, their controls and their residual exposure**

| Asset | Where it lives | Control in place | Residual exposure |
|---|---|---|---|
| Password equivalent | `users.password_hash`, 97-character `salt$digest` (`models.py:9`) | PBKDF2-HMAC-SHA256, 120 000 iterations, 16-byte per-password salt, constant-time compare | Sent in cleartext over HTTP; printed in full by unhandled-error tracebacks |
| Personal data: name and email | `users.name`, `users.email` (`models.py:7-8`) | None beyond a unique index on `email` | World-readable `shop.db`; exposed in tracebacks; existence confirmed by `409` |
| Order and catalogue records | `orders`, `products` (`models.py:11-24`) | None | Any party reaching the port can create, read and price orders |

**Data classification follows from those three assets.** The store holds personal data (name, email addresses), a credential verifier and commercial transaction records. It holds no payment-instrument data of any kind — there is no card, bank or billing field in `models.py`, no payment dependency in `requirements.txt` and no payment route in `app.py` — and no special-category data such as health, biometric or government identifiers. The security obligations the data does create are confidentiality and integrity of the user table and integrity of the order table, and neither is enforced by a control inside the process.

**One assumption carries the entire architecture, and the repository does not implement it.** Every control that would normally sit between a network peer and the handlers is placed outside the repository: TLS termination, authentication at the edge, rate limiting and client-identity propagation are all expected to be supplied by infrastructure that the tree neither contains nor describes (Section 5.5.1 records the same assumption as A-6, and Section 6.3.4.3 lists the gateway functions that must be supplied externally). Because `POST /login` returns no credential (`app.py:37`), no control inside the process can attribute a request to a user even if the edge were to assert one — a header asserting identity would be silently ignored, since `app.py` never reads one. The boundary of this system's security is therefore the socket: any peer that can open a TCP connection to port 8000 holds every privilege the API defines, and the only remaining constraint on that peer is what the API declines to do on its own.

**Three absences are load-bearing enough to name before the detail.** There is no audit trail of any kind — no authentication event, authorization decision or data change is recorded by application code (6.4.3.5). There is no encryption in transit — the image carries no certificate, the start command passes no `--ssl-*` argument, and a TLS handshake against the running server fails (`Dockerfile:1-7`; measured). And there is no secret material to manage, which removes key-management risk but also removes the mechanism by which one could be introduced, because the image declares no `ENV` or `ARG` and no module reads the environment.


### 6.4.2 Authentication Framework

Authentication exists in this system as two halves that never meet: an identity record that is created and stored, and a credential comparison that confirms a password against it and then discards the result. Nothing connects the second half to any later request. The five areas below document each half, the policy that governs it, and the exact point at which the chain terminates.

#### 6.4.2.1 Identity Management

**An identity is one row in `users`.** `models.py:4-9` maps `id` (integer primary key), `name` (`String(80)`, not null), `email` (`String(160)`, not null, unique index) and `password_hash` (`String(256)`, not null; observed to hold 97 characters). Registration writes that row through `POST /users` (`app.py:24-30`); no other operation creates, reads, updates or deletes one — there is no `GET /users`, and `PUT`, `PATCH` and `DELETE` decorators appear nowhere in `app.py`.

**Email is the sole login identifier and the only uniqueness key.** `login` filters on `User.email == payload.email` (`app.py:34`). The `name` column is stored and echoed at registration but is never used in a lookup, a comparison or an authorization decision.

**Identity is case-sensitive, and this produces duplicate accounts for one mailbox.** `EmailStr` normalises only the domain, so the local part keeps its case, and SQLite's unique index compares the full string. Measured against the running application: `Case-Test@Example.com`, `case-test@example.com` and `CASE-TEST@EXAMPLE.COM` each returned `201` and stored as three distinct accounts, and a login attempt with `LOWER-54BAFD@…` against an account registered as `lower-54bafd@…` returned `401`. Nothing in the code lowercases, trims or canonicalises the local part.

**No identity lifecycle operation exists.** There is no password change, no password reset, no email verification, no account deactivation and no administrative role. `EmailStr` validates syntax only — no message is ever sent, because no mail transport is imported or pinned anywhere in the tree. Changing a password today requires direct database access.

**Registration is the one place the system reveals whether an identity exists.** A duplicate address returns `409 "Email already registered"` (`app.py:26-27`), which is an account-existence oracle usable by anyone; the `401` from `login` deliberately does not distinguish an unknown email from a wrong password (`app.py:35-36`), so the enumeration channel the login path closes is reopened by the registration path. Under concurrency the oracle changes shape: eight simultaneous registrations of one address returned one `201` and seven `500`s, because the pre-check passes for every caller and the unique index then raises an `IntegrityError` that no handler catches.

**Responses are hygienic about the credential verifier.** `POST /users` returns only `{"id","name","email"}` (`app.py:30`) and `POST /login` returns only `{"message","user_id"}` (`app.py:37`); no response body in the system ever contains `password_hash`. The verifier leaves the process only through the unhandled-error traceback described in 6.4.3.5 and through direct reads of the store described in 6.4.4.1.

**Table 6.4.2-1 — Identity operations and their status**

| Operation | Route | Status | Evidence |
|---|---|---|---|
| Create identity | `POST /users` | Implemented, anonymous | `app.py:24-30` |
| Verify credential | `POST /login` | Implemented, returns `user_id` only | `app.py:32-37` |
| Read identity | — | Absent — no `GET /users` | Route table; `GET /users` returned `405` |
| Update, delete, deactivate | — | Absent | No `PUT`/`PATCH`/`DELETE` decorator in `app.py` |
| Verify email ownership | — | Absent — syntax validation only | `schemas.py:5`; no mail client in the tree |

#### 6.4.2.2 Multi-Factor Authentication

**No second factor exists in any form.** There is no TOTP secret column, no WebAuthn credential table, no push or SMS path, no recovery-code store and no device binding: `models.py` maps three tables and none of them carries a factor column, `requirements.txt` pins no OTP, WebAuthn or SMS library, and `app.py` contains no enrolment, challenge or verification route. Authentication is a single knowledge factor — a password — and the login response proves nothing afterwards anyway (6.4.2.3).

**The consequence is a policy consequence, not only a control gap.** Because the password is used as a single-factor authenticator, NIST SP 800-63B-4 requires a minimum length of 15 characters for it and permits 8 only when the password is one factor of several. The repository's floor is 8 (6.4.2.5), which is the correct floor for a system that has MFA and is five characters short of the floor for one that does not.

**Adding a factor is a schema change as well as a code change.** A factor secret needs a column on `users` or a new table, and `Base.metadata.create_all` creates missing tables but never alters an existing one (Section 6.2.3.1), so enrolment cannot be deployed without a hand-run migration against every existing `shop.db`.

**Table 6.4.2-2 — Factor inventory**

| Factor class | Present | Evidence |
|---|---|---|
| Knowledge (password) | Yes — the only factor | `schemas.py:6`; `security.py:3-14` |
| Possession (TOTP, WebAuthn, push) | No | No column, library or route |
| Inherence (biometric) | No | No integration of any kind |
| Recovery or backup factor | No | No recovery route or code store |

#### 6.4.2.3 Session Management

**No user session exists, in the application or in the store.** The identifier `Session` appears throughout the codebase but always means a SQLAlchemy database session: `SessionLocal = sessionmaker(...)` at `database.py:5`, the `db: Session = Depends(get_db)` parameter on six handlers, and the `get_db` generator that opens and closes one per request (`database.py:8-13`). That session's lifetime is the request's, not a user's, and it carries no identity.

**The login response terminates the authentication story.** Measured headers on `POST /login` were exactly `content-length: 42` and `content-type: application/json` — no `Set-Cookie`, no `Authorization` header, no body field other than `message` and `user_id`. There is no session table in the schema, no cache or token store to hold server-side state, and therefore no expiry, idle timeout, renewal, revocation, logout or concurrent-session limit, because there is nothing that could expire or be revoked. No `/logout` route exists.

**The effects are dual, and both matter.** Session-fixation, cookie-theft and cookie-borne CSRF are not applicable today, because no cookie exists to fix, steal or replay — the browser client at `static/app.js` sends no credentials and receives none. The cost is that "signed in" is not a state this system can represent: every subsequent request is anonymous, which is why the authorization findings in 6.4.3 are structural rather than an oversight in a guard.

**Introducing a session would require four controls that are all currently absent**: cookie attributes (`HttpOnly`, `Secure`, `SameSite`), a CSRF token for state-changing routes, a server-side store with expiry and revocation, and an authentication dependency on each protected route. The middleware stack is empty (`app.user_middleware` is `[]`), so none of them has a place to attach today.

**Table 6.4.2-3 — Session controls and their status**

| Control | Present | Evidence |
|---|---|---|
| Session identifier issued at login | No | `app.py:37`; header dump shows no `Set-Cookie` |
| Server-side session store, expiry, revocation | No | Three tables in `models.py`, none session-related |
| Logout | No | No `/logout` route in `app.py` |
| Cookie flags (`HttpOnly`, `Secure`, `SameSite`) | Not applicable — no cookie is set | Measurement |

#### 6.4.2.4 Token Handling

**The system issues, accepts and validates no token.** No module parses an `Authorization` header, no dependency resolves a bearer credential, and the served OpenAPI document declares no security scheme: `components` contains the key `schemas` and nothing else, and there is no top-level `security` object. HTTP Basic, bearer/JWT, HMAC-signed requests, mTLS and API keys are all absent, and so are the libraries that would implement them — `requirements.txt` pins seven packages, none of them an authentication or JWT library. A `401` carries no `WWW-Authenticate` header, so a client cannot even discover which scheme the server might accept.

**The `user_id` in the login response is an identifier, not a credential.** It is a sequential integer (`app.py:37`; `models.py:6`), it is echoed back by the client rather than proven, and it is exactly what `POST /orders` accepts in its body to attribute an order (`app.py:50-55`). Anyone can present any `user_id`, so the value functions as a public row number rather than as proof of identity.

**One documentation artefact suggests a capability the system lacks.** FastAPI registers `/docs/oauth2-redirect` (verified `200`) for the Swagger UI authorization flows, although no OAuth2 scheme is declared anywhere — so an integrator reading the docs UI may reasonably conclude that OAuth2 is available when it is not.

**Table 6.4.2-4 — Token mechanisms and their status**

| Mechanism | Present | Evidence |
|---|---|---|
| JWT or bearer token issuance/verification | No | No library pinned; no claim parsing; no `securitySchemes` |
| API key or HMAC request signing | No | No header read; no key store |
| `Authorization` header processing | No | The string `Authorization` does not occur in `app.py` |
| Client certificate (mTLS) | No | No TLS listener; no certificate in the image |

#### 6.4.2.5 Password Policies

**The policy is a length range and nothing else.** `UserCreate.password` is `Field(min_length=8, max_length=128)` (`schemas.py:6`), enforced by Pydantic before any handler line runs. Measured boundaries: 7 characters → `422 string_too_short`, 8 → `201`, 128 → `201`, 129 → `422 string_too_long`.

**No strength rule is applied, deliberately or otherwise.** All-lowercase (`aaaaaaaa`), all-digit (`12345678`) and eight-space passwords were each accepted with `201`, which satisfies NIST's prohibition on composition rules but not its requirement to compare prospective passwords against a blocklist of known, expected or compromised values — a check the code does not perform, so the most common passwords in circulation are accepted. There is no reuse history, no expiry (consistent with NIST's prohibition on periodic rotation) and no forced change on compromise, because there is no password-change operation to force.

**The 8-character floor is below the applicable single-factor minimum.** NIST SP 800-63B-4 requires 15 characters where a password is the only factor and 8 only where it is one of several; this system has no second factor (6.4.2.2), so the current floor is five characters short of the requirement that applies to it. The 128-character ceiling is comfortably above the recommended 64-character minimum, and because PBKDF2 has no input-length limit (unlike bcrypt's 72 bytes) no password is silently truncated.

**Stored verifiers are salted, slow and compared in constant time — the strongest part of the system.** `hash_password` generates a 16-byte salt from `os.urandom` per password, derives `hashlib.pbkdf2_hmac("sha256", password, salt, 120_000)` and stores `salt_hex + "$" + digest_hex`, 97 characters in total (`security.py:3-6`). Two hashes of the same password differ, confirming the salt is per-record. The 128-bit salt exceeds NIST's 32-bit minimum and RFC 8018's 64-bit recommendation. Verification recomputes the digest and compares it with `hmac.compare_digest` (`security.py:8-12`), so digest comparison leaks no timing signal about how many leading bytes matched.

**Four properties of the stored format limit what it can do later.**

*The iteration count is a fifth of current guidance.* 120 000 PBKDF2-HMAC-SHA256 iterations is measured at 19.6 ms per derivation on ordinary server hardware, while the OWASP Password Storage Cheat Sheet recommends 600 000 for this function (and OWASP ASVS 5.0 requires at least 600 000). The stored string records no algorithm or cost marker, so a future increase cannot be applied selectively: `verify_password` hardcodes `120_000` (`security.py:11`), and there is no re-hash-on-login path, so raising the cost requires every user to reset a password the system has no reset flow for.

*There is no pepper and no application secret.* The digest is a function of the password and the stored salt only, so the sole defence against offline cracking of a leaked file is the iteration count — 120 000, at roughly 20 ms per guess per core.

*The malformed-input guard is incomplete.* `verify_password` wraps its work in `except (ValueError, TypeError)` (`security.py:13`), which returns `False` for a truncated or non-hex digest; a stored value that is not a string at all raises `AttributeError` outside that tuple (measured with `None` and with an integer), which would surface as an unhandled `500`. The `NOT NULL` constraint on the column makes this unreachable through normal writes, but the guard does not cover the case it appears to.

*The password itself travels and is echoed in cleartext.* Registration and login bodies are JSON over plain HTTP (6.4.4.4), and when a submitted password fails validation the `422` body reflects the rejected value verbatim: a seven-character submission returned `{"type":"string_too_short","loc":["body","password"],"input":"short7!"}`. Anything that records response bodies — a proxy, an APM agent, a client-side log — records the password in the clear.

**Table 6.4.2-5 — Password policy and its comparison to guidance**

| Policy element | Implemented value | Guidance | Assessment |
|---|---|---|---|
| Minimum length | 8 characters | 15 for a single factor (NIST 800-63B-4) | Below the applicable floor |
| Maximum length | 128 characters | At least 64 permitted | Satisfies guidance |
| Composition rules | None | Composition rules prohibited | Aligns with guidance |
| Blocklist / breach check | None | Comparison required at set time | Absent |
| Rotation or expiry | None | Periodic rotation prohibited | Aligns with guidance |

**Table 6.4.2-6 — Credential storage parameters**

| Parameter | Value | Evidence |
|---|---|---|
| Algorithm | PBKDF2-HMAC-SHA256 | `security.py:5`, `11` |
| Iterations | 120 000 (OWASP recommends 600 000) | `security.py:5` |
| Salt | 16 bytes / 128 bits from `os.urandom`, per password | `security.py:4` |
| Storage format | `salt_hex$digest_hex`, 97 characters, no algorithm or cost marker | `security.py:6`; `models.py:9` |


### 6.4.3 Authorization System

No authorization decision is made anywhere in this system. There is no principal to authorize, no permission to check and no guard to consult: the six FastAPI dependencies in `app.py:25,33,40,44,50,61` are all `get_db`, the string `403` does not occur in any file, and `app.user_middleware` is empty. The two access-shaped checks that do exist — `409` for a duplicate email (`app.py:26-27`) and `401` for a failed password comparison (`app.py:35-36`) — are an input precondition and an authentication result respectively, and neither governs access to a resource. The five areas below state that absence precisely, because an operator reading this section needs to know which exposures the code guarantees rather than which it merely leaves unconfigured.

#### 6.4.3.1 Role-Based Access Control

**No role, group, scope, tenant or claim exists in the data model or the code.** `models.py` maps three tables and none carries a role or privilege column; `schemas.py` defines no field that could accept one; no handler branches on a caller attribute; and no claim is ever parsed, because no credential is ever presented (6.4.2.4). A registration payload carrying `"role":"admin"` and `"is_admin":true` returned `201` with the ignored fields silently dropped — Pydantic's default behaviour — so the request neither granted a privilege nor produced an error a caller could notice.

**The system therefore has exactly one effective role, and it is implicit: "_any network peer_".** Every operation in the API is in that role's permission set. This is not a degenerate RBAC configuration that a flag could correct; there is no subject, so there is nothing to attach a role to.

**Privilege separation has no destructive surface to protect, but the absence still costs.** Because no `PUT`, `PATCH` or `DELETE` route exists (`DELETE /products/{id}` and `PATCH /users/{id}` both returned `404`), there is no administrative operation to restrict. What remains unrestricted is the commercial surface: any peer can publish catalogue entries and place orders, which are the two operations a real deployment would most want tiered.

**Table 6.4.3-1 — Role model inventory**

| Element | Present | Evidence |
|---|---|---|
| Role or privilege column | No | `models.py:4-24` maps `id`, `name`, `email`, `password_hash`, `price`, `stock`, `total` only |
| Role grant or assignment operation | No | No route or schema field accepts one; extra fields are dropped |
| Role check in a handler | No | No handler reads a caller attribute |
| Administrative tier | No | No destructive or administrative route exists |

#### 6.4.3.2 Permission Management

**No permission is defined, granted, stored or administered.** There is no policy table, no grant table, no permission constant, no admin API and no configuration file that names a rule; the tree contains no policy engine and no policy document of any kind. Permissions are therefore not "default allow due to misconfiguration" in the usual sense — there is no permission model in which a default could be corrected.

**The effective permission set is total, and it is verifiable operation by operation.** Each row below was exercised against the running application with no credential of any kind.

**Table 6.4.3-2 — Effective permission set for an anonymous caller**

| Operation | Anonymous caller | Evidence |
|---|---|---|
| `GET /`, `GET /health`, `GET /products` | Allowed | `200` on each without credentials |
| `POST /users`, `POST /login` | Allowed | `201` and `200` respectively |
| `POST /products` | Allowed — catalogue write with no identity | `201` (measured) |
| `POST /orders`, `GET /orders/{id}` | Allowed — arbitrary `user_id` accepted; any order readable | `201`; `200` with the full row |

**One integrity control does hold, and it is worth naming because it is the system's only anti-tampering measure.** `POST /orders` ignores any client-supplied total and computes `total = round(product.price * payload.quantity, 2)` from the stored price (`app.py:56`). A request carrying `"total": 0.01` for two units of a 10.50 product returned `201` with `total: 21.0`, so a caller cannot set the price it pays. What the same handler does not check is *who* is paying, and `products.stock` is never read, so quantity is unbounded (an order for 99 units of a 1-in-stock product returned `201` and left stock at 1).

**Table 6.4.3-3 — Permission-management artefacts**

| Artefact | Present | Consequence |
|---|---|---|
| Policy or grant store | No | No rule can be changed without new code |
| Permission check on any route | No | Every route is callable by every peer |
| Administration interface | No | Grants cannot be managed at runtime |
| Client-supplied price honored | No — recalculated server-side | Confirmed: `0.01` in the body became `21.0` |

#### 6.4.3.3 Resource Authorization

**Object-level authorization is absent, and the exposures are concrete rather than theoretical.** `GET /orders/{order_id}` selects by primary key alone (`app.py:62`) with no ownership predicate; against the running server a request carrying no credentials received `200` and the full row — `{"id":1,"user_id":23,"quantity":2,"product_id":1,"total":20.0}` — for an order belonging to another account. `POST /orders` takes `user_id` from the request body, verifies only that the row exists (`app.py:51`) and inserts (`app.py:55`), so any peer can create a purchase in any account and the record will be indistinguishable from one the account owner made.

**Identifiers are small sequential integers, so the exposure is enumerable rather than merely guessable.** `id` is an `INTEGER` primary key that aliases SQLite's rowid (`models.py:6,13,20`), assigned in commit order and reused after deletion (Section 6.2.2.2). Walking `/orders/1…n` with no credentials therefore reads every order the system has ever recorded, and the `404` for a missing identifier versus the `200` for an existing one is a clean existence oracle.

**No query in the system is scoped to a caller.** The complete set of predicates is `User.email == payload.email` (`app.py:26`, `34`), `User.id == payload.user_id`, `Product.id == payload.product_id` and `Order.id == order_id` — every one an identifier lookup, none a tenant, owner or visibility filter. There is no tenant concept to scope to: no `tenant_id`, `org_id` or `account_id` column exists.

**Integrity of the catalogue is likewise unprotected.** `POST /products` accepts any payload that satisfies `ProductCreate` (`name` 2–120 characters, `price > 0`, `stock >= 0`) and inserts without a duplicate check (`app.py:43-47`). Because order totals derive from the stored price (6.4.3.2), a peer that can write the catalogue can set the price at which every subsequent order is computed.

**Table 6.4.3-4 — Resource authorization by operation**

| Resource and operation | Authorization predicate in code | Verified result |
|---|---|---|
| `orders` read by id | None — `filter(Order.id == order_id)` | `200` and full row for an anonymous caller |
| `orders` create | User existence only — body `user_id` trusted | `201` for an order attributed to another account |
| `products` create | None | `201` for an anonymous caller; no duplicate check |
| `products` read | None | `200`; all rows, including `stock` |

**Table 6.4.3-5 — Object-identifier properties**

| Property | Value | Effect |
|---|---|---|
| Type and generation | Sequential `INTEGER` rowid alias | Every identifier is predictable |
| Scope | Global per table, no owner prefix | No identifier encodes its owner |
| Existence signalling | `404` when absent, `200` when present | Enumerable existence oracle |
| Reuse after deletion | Yes — rowid alias without `AUTOINCREMENT` | Historical identifiers can point at new records |

#### 6.4.3.4 Policy Enforcement Points

**Two enforcement points exist, and neither is authorization.** `app.py:26-27` enforces the uniqueness precondition on `email` and answers `409`; `app.py:35-36` enforces the credential comparison and answers `401`. Everything else that rejects a request is framework machinery: Pydantic validates request shape and bounds before the handler runs and answers `422`, the router enforces path existence (`404`) and method (`405`).

**The layers where an authorization PEP would normally live are all empty.** There is no ASGI middleware (`app.user_middleware` is `[]`, so nothing can inspect a request before routing), no router-level dependency (`FastAPI(...)` at `app.py:12` is constructed with `title` and `version` only), no per-route dependency guard, and no decorator that could wrap a handler. Adding one is architecturally cheap — a single `app.add_middleware` call has nothing to interact with — but it would have nothing to decide on, because no caller identity exists (6.4.2.3).

**One enforcement point has an inconsistent outcome under load.** The duplicate-email pre-check at `app.py:26-27` is a read followed by a write with no transaction guard, so under concurrency the check passes for every caller and the unique index rejects the losers: eight simultaneous registrations of one address produced one `201` and seven `500`s rather than seven `409`s. The policy is enforced in both cases — no duplicate was created — but the enforcement point reports two different outcomes for one decision.

**Table 6.4.3-6 — Enforcement-point inventory**

| Location | Policy enforced | Outcome |
|---|---|---|
| `app.py:26-27` | Email uniqueness precondition | `409`, or an uncaught `500` under concurrency |
| `app.py:35-36` | Credential correctness | `401`, identical for unknown email and wrong password |
| `schemas.py:3-16` (Pydantic) | Request shape and value bounds | `422` with field-level detail |
| Router, no middleware or route guard | Path and method existence only | `404` / `405`; no access policy anywhere |

#### 6.4.3.5 Audit Logging

**There is no audit trail.** No file in the repository imports `logging`, and the strings `logger`, `audit` and `print` do not occur in application code; no table records an event, and — decisively — no table has a timestamp column at all (`users`, `products` and `orders` carry only `id`, `name`, `email`, `password_hash`, `price`, `stock`, `user_id`, `product_id`, `quantity` and `total`). Even the stored data cannot answer *when* a record was created, let alone *who* created it or whether they were entitled to.

**The only record the system produces is uvicorn's access line.** One line per request goes to standard output in the form `INFO: 127.0.0.1:43670 - "POST /login HTTP/1.1" 401 Unauthorized` — client address, method, path and status. It carries no user identity (none exists to record), no request body, no authorization outcome and no correlation identifier, and the repository configures no format, destination, rotation or retention for it; anything durable depends entirely on the platform that captures container output.

**The error path emits sensitive data instead of evidence.** An unhandled exception produces a SQLAlchemy traceback on standard error that includes the failing statement and every bound parameter; a concurrent registration collision printed `[parameters: ('Leak2', 'leak-04c35a@example.com', 'd076cb6a9a3015e5f51167414e2147a1$fda1d88418524e196bd784235e0fb944c4b7ef0c8a5956442e484e60c2090f2f')]` — the registrant's name, email address and complete password verifier. The `422` path leaks similarly in the other direction, reflecting the rejected value — including a plaintext password — back in the response body (6.4.2.5). Neither is an audit record, and both are exactly what a compliant log hygiene rule forbids.

**Four consequences follow for anyone operating this service.**

*No authentication outcome is recorded.* Failed logins are counted nowhere, so credential-stuffing traffic is invisible; forty consecutive failures against one account returned forty `401`s and left no trace beyond forty access lines that do not name the account.

*No change history exists.* There is no way to reconstruct who created an order, repriced a product or registered an account, and no tamper evidence — SQLite runs in `journal_mode=delete` with no write-ahead log or external change stream (Section 6.2.2.2), so a modification leaves no durable trail.

*Attribution is unprovable by construction.* `POST /orders` writes whatever `user_id` the caller typed (`app.py:51-55`), so the one attribution field in the schema records a claim, not a verified actor.

*Forensics would have to start from the access log.* The only artefacts available after an incident are the uvicorn lines, the current row state of `shop.db`, and any stderr traceback the platform retained — and the traceback is itself a disclosure risk that would need handling as personal data.

**Table 6.4.3-7 — Audit requirements and their status**

| Requirement | Status | Evidence |
|---|---|---|
| Authentication event log (success and failure) | Absent | No logging import; only uvicorn's status line |
| Authorization decision log | Absent | No decision is made to log |
| Data-change history with actor and time | Absent | No timestamp column on any table; no audit table |
| Log hygiene — no credentials or PII in logs | Violated | Traceback printed the full password verifier and email; `422` echoes the password |


### 6.4.4 Data Protection

Data protection in this system consists of one one-way transform — password hashing — applied to one field. Nothing protects data in transit, nothing protects the store at rest, no key exists to manage, nothing is masked in responses or logs, and no compliance control reaches beyond what the framework does by default. Each area below states what is present, what is absent, and the exposure that results.

#### 6.4.4.1 Encryption Standards

**Nothing is encrypted in transit.** The application is served as plaintext HTTP/1.1 by `uvicorn` bound to `0.0.0.0:8000` (`Dockerfile:7`); the image contains no certificate, the start command passes no `--ssl-keyfile` or `--ssl-certfile`, `requirements.txt` pins no TLS library, and no reverse proxy, ingress or load balancer exists in the tree to terminate TLS. A TLS handshake against the running server fails at the protocol level, which is the observable form of "there is no TLS listener". Every password, name, email address and order therefore crosses the network in the clear, and so does every response.

**Nothing is encrypted at rest.** `shop.db` is a SQLite file at a path hardcoded in `database.py:4`, created by the process with mode `0644` and owned by the container's user; its contents are plain text. Reading the file directly returns email addresses verbatim alongside the digests — `1 alice@example.com 8ae06eaa492e31ceca16…` — with no encryption layer, no SQLCipher, no volume encryption and no column-level protection anywhere in the deployment. Nothing in the repository specifies file permissions, so the `0644` mode is simply the process umask applied to a file any local user could read.

**The one cryptographic construction is a verifier, not an encryption scheme, and the distinction matters for breach impact.** `security.py` derives PBKDF2-HMAC-SHA256 digests from a per-record salt (`security.py:3-6`) and compares them in constant time (`security.py:8-12`). That makes the stored value non-reversible but not confidential: anyone who obtains the file can attack it offline at the cost of one PBKDF2 evaluation per guess, measured here at 19.6 ms per evaluation on one core, with GPU parallelism multiplying attempts far beyond that. At 120 000 iterations this is a fifth of the OWASP-recommended 600 000 for the same function (6.4.2.5), so the resistance of the one protected field is lower than current guidance by that factor.

**No other cryptographic primitive is used, and the randomness source is correct.** There is no AES, RSA, ECDSA or TLS code because there is no key to use one with; and the salt is drawn from `os.urandom` (`security.py:4`), the operating system CSPRNG, rather than from the non-cryptographic `random` module — so the one place randomness is required is handled properly.

**Table 6.4.4-1 — Encryption coverage by data state**

| State | Requirement | As built |
|---|---|---|
| In transit | TLS for credentials and personal data | None — plaintext HTTP; TLS handshake fails |
| At rest | Encryption of the store or the sensitive columns | None — plaintext `shop.db`, mode `0644` |
| Credential fields | One-way verifier with salt and cost | Yes — PBKDF2-HMAC-SHA256, 120 000 iterations, 128-bit salt |
| Backups and exports | Encryption of copies | Not applicable — no backup or export mechanism exists |

**Table 6.4.4-2 — Cryptographic primitives in use**

| Primitive | Use | Location |
|---|---|---|
| PBKDF2-HMAC-SHA256, 120 000 iterations | Password verifier derivation | `security.py:5`, `11` |
| `os.urandom(16)` | Per-record salt | `security.py:4` |
| `hmac.compare_digest` | Constant-time verifier comparison | `security.py:12` |
| Symmetric or asymmetric encryption, signatures, TLS | — | Not used anywhere in the tree |

#### 6.4.4.2 Key Management

**There is no key material in this system, and no mechanism to introduce any.** No symmetric key, signing key, pepper, API credential, certificate or private key exists in the tree; no module reads the environment (`os.environ` and `getenv` do not occur in any file), there is no `.env` file, no settings class, no vault or KMS client, and the `Dockerfile` declares no `ENV` or `ARG` in which a value could be supplied (`Dockerfile:1-7`). The single secret-adjacent value the code produces is the per-record salt, which is stored beside the digest in plain text and is public by design.

**Two configuration values are literals, which is both the absence of key management and a small hardening concern.** The database URL is the hardcoded relative string `"sqlite:///./shop.db"` (`database.py:4`), so which file the process opens is decided by its working directory at start-up; and the listen address is fixed in `CMD` (`Dockerfile:7`). There is no rotation, custody, separation-of-duties or revocation question to answer, because nothing is held — but equally there is no safe place to put a value that must be held.

**Introducing a secret would be a code change with a leak risk.** A token-signing key, an encryption key or a password pepper would have to arrive through a new `ENV` declaration in the image or a new configuration read in code, and any value baked into the image is recoverable from its layers — a risk this image amplifies, because `COPY . .` runs with no `.dockerignore` and therefore copies `.git` (244 KB of history) and the test suite into the runtime image. Environment injection at run time is the only path that does not embed the value, and the process would first have to be given code that reads it.

**Table 6.4.4-3 — Secret and key inventory**

| Material | Present | Consequence |
|---|---|---|
| Password pepper or application secret | No | Digests are attackable from the file alone |
| Token signing or encryption key | No | No token can be issued or verified (6.4.2.4) |
| TLS private key or certificate | No | No HTTPS endpoint can be served |
| Salt | Yes, per record, stored in clear | Public by design; correct usage |

**Table 6.4.4-4 — Key-lifecycle capabilities**

| Capability | Present | Note |
|---|---|---|
| Configuration or secret injection | No | No `ENV`/`ARG` in the image; no environment read in code |
| Rotation or revocation | No | Nothing to rotate |
| Custody, access audit or split control | No | No store of record exists |
| Separation of the store from the image | No | `.git` and tests ship inside the image; the database is a container-path file |

#### 6.4.4.3 Data Masking Rules

**No masking or redaction is applied anywhere.** Every value the system handles is either stored and returned verbatim, echoed back to the sender, or written to a log in full. There is no redaction helper, no field-level serializer, no log filter and no `response_model` that could project a subset of columns — handlers return ORM instances directly (`app.py:41`, `47`, `58`, `64`), so the JSON keys are the column names.

**Three leakage channels are verified, and each is reachable by an ordinary caller.**

*Rejected input is reflected back in full.* A `422` body carries the offending value under `input`, so a password that fails the length rule comes back as `{"type":"string_too_short","loc":["body","password"],"input":"short7!"…}`. Any proxy, APM agent or client-side logger that stores response bodies stores the password.

*Account existence is disclosed on demand.* `409 "Email already registered"` (`app.py:27`) confirms that an address is registered, which converts the registration endpoint into an enumeration oracle that the deliberately uniform `401` on the login path (`app.py:35-36`) was designed to avoid.

*Unhandled errors print the whole row being written.* The traceback for a concurrent duplicate registration printed the SQL parameters verbatim, including the name, the email address and the complete 97-character verifier (6.4.3.5).

**Two response-minimisation behaviours do hold, and they are the reason the API surface is not itself a bulk PII source.** `POST /users` returns only `id`, `name` and `email` (`app.py:30`) — never the verifier — and `POST /login` returns only a message and a `user_id` (`app.py:37`). There is no `GET /users` and no order-listing route, so no endpoint returns a collection of identities: the personal data in the store is reachable through the API only one registration at a time, and through the file directly.

**Table 6.4.4-5 — Data classification and handling by field**

| Field | Classification | Exposure channel | Masking applied |
|---|---|---|---|
| `users.password_hash` | Credential verifier (sensitive) | Store file; stderr traceback | None — printed in full in tracebacks |
| `users.email` | Personal data | Registration response; `409` oracle; stderr traceback; store file | None — verbatim in every channel |
| `users.name` | Personal data | Registration response; stderr traceback; store file | None |
| `orders.*`, `products.*` | Commercial records | Full rows to any anonymous caller | None |

**Table 6.4.4-6 — Masking controls and their status**

| Control | Present | Evidence |
|---|---|---|
| Response field projection (`response_model`) | No | Handlers return ORM instances directly |
| Redaction of credentials in error bodies | No | `422` echoes the rejected password |
| Redaction of SQL parameters in logs | No | Traceback printed name, email and verifier |
| Alias or pseudonymisation of identifiers | No | Sequential integer primary keys returned as-is |

#### 6.4.4.4 Secure Communication

**Every response header a hardened service would send is absent.** A measured response carries exactly `date`, `server: uvicorn`, `content-length` and `content-type`: no `Strict-Transport-Security`, no `Content-Security-Policy`, no `X-Content-Type-Options`, no `X-Frame-Options`, no `Referrer-Policy` and no `Permissions-Policy`. There is no middleware in the stack that could add them — `app.user_middleware` is empty — and no proxy in the tree to add them at the edge.

**The `server: uvicorn` banner is the only information disclosure the headers make**, and it is a minor one next to what the routes disclose: `/openapi.json`, `/docs`, `/redoc` and `/docs/oauth2-redirect` are all served anonymously (`200`), publishing the complete operation set, request schemas and bounds to any peer. The Swagger UI page additionally loads `https://cdn.jsdelivr.net/npm/swagger-ui-dist@5/swagger-ui-bundle.js` at view time, so opening the docs in a browser executes third-party script in the API's own origin.

**CORS is absent and therefore fails closed, which is the safer default.** No `Access-Control-Allow-*` header appears on any response and a preflight `OPTIONS` carrying `Origin` and `Access-Control-Request-Method` returned `405`, so a browser page served from another origin cannot call this API. The in-repo client is unaffected because it is same-origin (`static/app.js:5` fetches `/products`).

**The browser-facing surface itself has no injection sink, and that is verifiable rather than assumed.** `templates/index.html` contains no Jinja expression at all — zero occurrences of `{{` or `{%` — and the environment Starlette builds has `autoescape` enabled, so server-side template injection and reflected HTML injection have no path; `static/app.js` writes every server value through `textContent` and never `innerHTML` (`static/app.js:7-8`), so the JSON returned by `/products` renders as inert text. Path traversal through the static mount is blocked: `/static/../app.py`, `/static/..%2fapp.py` and `/static/%2e%2e/app.py` each returned `404`.

**Request handling has no protective limits.** There is no body-size limit, no server-side request timeout and no concurrency limiter; `GET /products` serializes the whole table with no `LIMIT` (`app.py:41`), whose measured size and cost are recorded in Section 6.1.3.5. A peer cannot be slowed down, refused or timed out by anything inside the process.

**Table 6.4.4-7 — Transport and header controls**

| Control | Status | Evidence |
|---|---|---|
| TLS / HTTPS | Absent | Plaintext listener; TLS handshake fails |
| HSTS, CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` | Absent | Header dump shows four headers only |
| CORS | Absent, failing closed | No `Access-Control-*`; preflight `405` |
| Information disclosure via headers and docs | Present | `server: uvicorn`; anonymous `/docs`, `/redoc`, `/openapi.json` |

**Table 6.4.4-8 — Application-level injection and input defences**

| Defence | Status | Evidence |
|---|---|---|
| Parameterised SQL (no string-built queries) | Present | SQLAlchemy ORM only; no raw SQL or `text()` in the tree |
| Request validation with bounds | Present | `schemas.py:3-16`; `422` with field detail |
| Template autoescaping, no interpolation | Present | `autoescape` is True; template has no expressions |
| DOM output encoding | Present | `textContent` only in `static/app.js` |
| Static path traversal | Blocked | Three traversal encodings returned `404` |
| Body-size, timeout and rate limits | Absent | No limiters, no timeouts anywhere |

#### 6.4.4.5 Compliance Controls

**The controls a data-protection regime expects are almost entirely absent, and the absences are structural rather than misconfigured.** There is no access control (6.4.3), no encryption in transit or at rest (6.4.4.1), no audit trail (6.4.3.5), no retention or erasure mechanism, no consent record, no breach-detection capability and no way to demonstrate any of them. What the system does have is data minimisation by accident of scope — it collects a name, an email address and a password, and nothing else — plus a correctly salted credential verifier (6.4.2.5) and a browser surface with no injection sink (6.4.4.4).

**Retention and erasure are not merely unconfigured; they are unexpressible.** No `DELETE` route exists, there is no cascade or purge job, no archival policy and no timestamp on any record, so a stored row cannot be aged, expired or removed through the application at all — only by editing the database file directly, which no interface supports.

**The payment-compliance question is answered by the schema.** `models.py` maps no card, billing, bank or payment field, and `requirements.txt` pins no payment SDK, so no cardholder data is stored, processed or transmitted and the system has no payment-data scope. That is a property of the current feature set rather than a control: if a payment field were added to `orders`, the existing design would violate every protection requirement a card regime imposes, because the data would be plaintext at rest, plaintext in transit, unlogged and unguarded.

**Three controls would move the posture furthest, and each is small.** TLS termination in front of the container closes the cleartext credential channel without a code change (Section 6.3.4.3 lists the gateway functions that must be supplied externally); suppressing the SQL parameter tuple in error output closes the log-leak channel; and removing the reflected `input` value from `422` responses closes the third. The remaining gaps — authorization, audit, retention — are code and schema changes, not configuration.

**Table 6.4.4-9 — Compliance-oriented controls and their status**

| Control area | Status | Evidence |
|---|---|---|
| Access control over personal data | Absent | Every operation anonymous; store file mode `0644` |
| Encryption in transit and at rest | Absent | Plaintext HTTP; plaintext `shop.db` |
| Audit trail and accountability | Absent | No logging import; no timestamp column on any table |
| Retention, erasure and consent | Absent | No `DELETE` route; no consent field; no retention rule |


### 6.4.5 Security Control Matrix

The matrices below consolidate every control this section has examined into one place, so a reader can answer "is control X present?" without reading the analysis. Status values are **Implemented** (the code performs the control), **Partial** (a mechanism exists but does not achieve the control's purpose), **Framework default** (the behaviour comes from FastAPI, Starlette or uvicorn without application intent), and **Absent** (nothing performs it).

**Table 6.4.5-1 — Control posture by domain**

| Domain | Controls implemented | Controls absent | Net assessment |
|---|---|---|---|
| Authentication | Credential derivation and verification | MFA, session, token, lockout, reset, blocklist | One control, then the chain ends |
| Authorization | None beyond server-side price computation | RBAC, ownership, route guards, enforcement points | Every operation is public |
| Data protection | Salted hashing, parameterised SQL, autoescaping, traversal block | TLS, at-rest encryption, key management, masking | Credentials protected in the file, exposed on the wire |
| Logging and audit | Framework access log to stdout | Audit trail, event logging, log hygiene | The only log output can carry credentials |
| Platform | None in the image | Non-root user, digest pinning, `.dockerignore`, `HEALTHCHECK` | Runs as root from a mutable base |

#### 6.4.5.1 Authentication Controls

**Table 6.4.5-2 — Authentication control matrix**

| Control | Status | Evidence |
|---|---|---|
| Password stored as a salted, slow digest | Implemented | `security.py:3-6`; PBKDF2-HMAC-SHA256, 120 000 iterations, 128-bit salt |
| Constant-time verifier comparison | Implemented | `security.py:12` — `hmac.compare_digest` |
| Uniform failure response for login | Implemented | `app.py:35-36` — one `401` for unknown email and wrong password |
| Uniform failure timing for login | Absent | Measured 21.5 ms vs 1.7 ms (~13x) from the `or` short-circuit at `app.py:35` |
| Password strength or blocklist check | Absent | `12345678` and eight spaces accepted with `201` |
| Multi-factor authentication | Absent | No factor column, library or route |
| Session establishment, expiry, revocation | Absent | No `Set-Cookie`; no session table; no `/logout` |
| Token issuance or verification | Absent | No `securitySchemes`; no `Authorization` handling |
| Brute-force throttling or account lockout | Absent | 40 consecutive failures returned 40 `401`s; the account still authenticated |
| Password reset or change | Absent | No such route; no mail transport in the tree |
| Email ownership verification | Absent | `EmailStr` syntax validation only |

#### 6.4.5.2 Authorization Controls

**Table 6.4.5-3 — Authorization control matrix**

| Control | Status | Evidence |
|---|---|---|
| Caller identification on any request | Absent | No dependency resolves a principal; every `Depends` is `get_db` |
| Route-level access guard | Absent | No route guard, no router dependency, no middleware |
| Object-level ownership check | Absent | Anonymous `GET /orders/{id}` returned `200` with the full row |
| Caller-asserted identity on writes | Absent — the body is trusted | `POST /orders` accepted another account's `user_id` and returned `201` |
| Role or permission model | Absent | No role column or table; `role` fields silently dropped |
| Administrative interface | Absent | No destructive route exists to protect |
| Server-side price computation | Implemented | Client-supplied `total` ignored; `0.01` became `21.0` (`app.py:56`) |
| `403` response path | Absent | The string `403` does not occur in any file |

#### 6.4.5.3 Data-Protection Controls

**Table 6.4.5-4 — Data-protection control matrix**

| Control | Status | Evidence |
|---|---|---|
| TLS in transit | Absent | Plaintext listener; TLS handshake fails |
| Encryption at rest | Absent | Plaintext `shop.db`, mode `0644` |
| Key or secret management | Absent | No secret read, no `ENV`, no vault or KMS client |
| Response field projection | Absent | No `response_model`; ORM instances serialised directly |
| Redaction in error bodies and logs | Absent | `422` echoes the password; traceback printed the verifier |
| Security response headers | Absent | Four headers only: `date`, `server`, `content-length`, `content-type` |
| CORS policy | Absent — fails closed | No `Access-Control-*`; preflight `405` |
| Parameterised database access | Implemented | SQLAlchemy ORM only; no raw SQL or `text()` in the tree |
| Template and DOM output encoding | Implemented | `autoescape` True; no interpolation; `textContent` only |
| Static path traversal protection | Framework default | Three traversal encodings returned `404` |
| Request size, timeout and rate limits | Absent | No limiter, no timeout, no body cap |

#### 6.4.5.4 Platform and Operational Controls

**Table 6.4.5-5 — Platform control matrix**

| Control | Status | Evidence |
|---|---|---|
| Non-root runtime user | Absent | No `USER` directive in `Dockerfile:1-7` |
| Immutable base image | Absent | `FROM python:3.12-slim`, mutable tag, no digest |
| Build-context exclusion | Absent | No `.dockerignore`; `.git` and the test suite enter the image |
| Dependency pinning | Partial | Seven exact pins in `requirements.txt`, transitive versions unconstrained |
| Runtime health signalling | Absent | No `HEALTHCHECK`; `/health` is a constant that ignores the store |
| Audit logging and retention | Absent | No logging import, no audit table, no log configuration |
| Secrets in the environment | Implemented (by absence) | Nothing to leak, because nothing reads a secret |

**Table 6.4.5-6 — Gap register, ranked by exposure**

| Gap | Exposure it creates | Effort to close | Reference |
|---|---|---|---|
| No TLS and no edge proxy | Every credential and record travels in cleartext | Infrastructure only, no code change | 6.4.4.1, 6.4.4.4 |
| No caller identity on any request | Any peer reads any order and writes in any account | Code, schema and a session or token design | 6.4.2.3, 6.4.3.3 |
| No rate limiting, lockout or throttling | Unauthenticated CPU exhaustion at ~20 ms per credential call; unlimited `401` guessing | Middleware plus a counter store | 6.4.2.5, 6.4.5.1 |
| Credentials and PII in logs and `422` bodies | Disclosure through any log or APM pipeline | Small code and configuration change | 6.4.3.5, 6.4.4.3 |
| No audit trail and no timestamps | Incidents are unattributable and unsequenceable | Schema change plus logging | 6.4.3.5 |
| Root container, mutable base, no `.dockerignore` | Larger blast radius; unpinned upstream; history in the image | Dockerfile edits | 6.4.5.4 |
| No retention or erasure path | Personal data is永久 retained with no removal interface | New routes plus schema | 6.4.4.5 |


### 6.4.6 Compliance Requirements

No certification, audit programme or regulatory regime is implemented or referenced anywhere in this repository: there is no licence, no policy document, no data-processing record, no privacy notice and no control mapping, and `README.md` is ten bytes. The requirements below are therefore the ones the system would inherit from the data it handles — personal data, credential verifiers and commercial records — rather than requirements it has adopted. Each is stated with the observed control and the gap, so the section answers "what would an assessor find" rather than "what is claimed".

#### 6.4.6.1 Regulatory Scope

**Three families of requirement apply by virtue of the data, and one does not apply by virtue of the feature set.** The store holds names and email addresses, which are personal data under the GDPR and comparable US state privacy statutes, and credential verifiers, which are security-sensitive personal data under the same regimes. It holds commercial transaction records but no cardholder data, so no payment-card regime reaches it (6.4.4.5). It holds no health, biometric or government identifier, so no sectoral health regime reaches it, and it performs no financial reporting function, so no financial-control regime reaches it.

**Table 6.4.6-1 — Regimes in scope and why**

| Regime family | In scope | Basis |
|---|---|---|
| Personal-data protection (GDPR, UK GDPR, US state privacy laws) | Yes, wherever such data subjects are served | Names, email addresses and credential verifiers are stored |
| Payment card (PCI DSS) | No — no card data exists | No card, billing or payment field in `models.py` |
| Sectoral (HIPAA, financial reporting controls) | No | No health data, no financial-reporting function |
| Contractual or assurance frameworks (ISO 27001, SOC 2) | Not held | No policy, control or audit artefact in the tree |

#### 6.4.6.2 Personal-Data Requirement Status

**Table 6.4.6-2 — Requirement-by-requirement status**

| Requirement | Status | Observed control or gap |
|---|---|---|
| Lawful-basis and purpose records (GDPR Art. 30) | Absent | No processing record, no privacy notice, no purpose statement beyond `templates/index.html:3` |
| Data protection by design (Art. 25) | Absent | Authorization and encryption are both missing from the design, not only from the deployment |
| Security of processing (Art. 32) | Partial | Salted PBKDF2 verifiers exist; no TLS, no at-rest encryption, no access control |
| Encryption of personal data (Art. 32(1)(a)) | Absent | Plaintext HTTP and a plaintext `0644` store |
| Confidentiality and integrity (Art. 5(1)(f)) | Absent | Any peer may read any order and write to any account |
| Breach detection and notification (Arts. 33-34) | Absent | No audit trail, no alerting, no ability to determine what was accessed |
| Subject access (Art. 15) | Absent | No route returns a user's own record; no `GET /users` exists |
| Erasure (Art. 17) | Absent | No `DELETE` route; no purge or retention mechanism |
| Data minimisation (Art. 5(1)(c)) | Implemented | Only `name`, `email` and a credential verifier are collected |

**Three of these deserve emphasis because they cannot be remediated by operations alone.** Subject access and erasure require routes the application does not have and a schema that records nothing about when data arrived; breach detection requires an audit trail the application never writes. Each is a code and schema change, and each requires a hand-run migration because `Base.metadata.create_all` never alters an existing table (Section 6.2.3.1).

#### 6.4.6.3 Application-Security Baseline Mapping

**Table 6.4.6-3 — OWASP Top 10 (2021) position**

| Category | Position in this system |
|---|---|
| A01 Broken access control | Fully exposed — anonymous read of any order, anonymous writes to any account (6.4.3.3) |
| A02 Cryptographic failures | Plaintext transport and store; PBKDF2 at 120 000 iterations, one fifth of the recommended cost (6.4.4.1) |
| A03 Injection | Mitigated — SQLAlchemy ORM only, no raw SQL, autoescaped templates, `textContent` DOM writes (6.4.4.4) |
| A04 Insecure design | No authorization model at all; no session or token design; no threat model in the repository |

**Table 6.4.6-4 — OWASP Top 10 (2021) position, continued**

| Category | Position in this system |
|---|---|
| A05 Security misconfiguration | Root container, mutable base tag, docs exposed anonymously, no security headers, no `.dockerignore` (6.4.5.4) |
| A06 Vulnerable and outdated components | Seven exact direct pins, transitives unpinned, no scanning or CI in the tree |
| A07 Identification and authentication failures | Enumeration via `409` and via a 13x timing difference; no lockout; 8-character floor without a second factor (6.4.2) |
| A08 Software and data integrity failures | `.git` and tests ship in the image; no dependency hashes; no integrity check on the store |
| A09 Security logging and monitoring failures | No application logging, no audit trail, no timestamps, and the one error path prints credentials (6.4.3.5) |
| A10 Server-side request forgery | Not applicable — the application makes no outbound request |

#### 6.4.6.4 Attestation Readiness

**An assessor would ask for seven artefacts, and the repository can produce none of them in usable form.** The table records what exists for each request, because "we have no record" is the finding an operator needs before selecting this service for regulated data.

**Table 6.4.6-5 — Evidence an assessment would request**

| Requested artefact | Available | What exists instead |
|---|---|---|
| Access-control matrix or role model | No | No roles, no permissions, no guards (6.4.3.1) |
| Encryption statement (transit and rest) | No | Plaintext HTTP; plaintext `shop.db` |
| Audit-log sample and retention policy | No | uvicorn access lines only, unconfigured and unattributed |
| Change history with approvals | No | Two commits in git; no CI, no review record, no tag |
| Dependency and image vulnerability report | No | Seven exact pins; no scanner, no lock file, no digest pin |
| Security test evidence | No | Three tests, none of which touches authentication or authorization |
| Incident-response or backup procedure | No | No backup, no restore procedure, no failover (Section 5.4.6) |

#### 6.4.6.5 Minimum Baseline Before Handling Real Personal Data

**Six controls must be in place before this service can hold production personal data, and they are ordered by the exposure each removes.** TLS termination in front of the container removes cleartext credentials and records without touching code. Caller authentication with a session or token, plus a guard on each route, removes anonymous access to other accounts' orders. Ownership predicates on `GET /orders/{id}` and on order attribution remove object-level authorization failures. Rate limiting and lockout on the two credential routes removes unauthenticated guessing and CPU exhaustion. Log and error-payload hygiene removes the credential and PII disclosure channels. An audit trail with timestamps removes the unattributable-state problem that blocks every other assurance question.

**Table 6.4.6-6 — Baseline controls and the requirement each satisfies**

| Baseline control | Requirement satisfied | Effort class |
|---|---|---|
| TLS at the edge | Art. 32(1)(a) encryption in transit; PCI-style transport rule if scope ever grows | Infrastructure only |
| Authentication plus route guards | Art. 32 confidentiality; OWASP A01 and A07 | Code, schema, migration |
| Ownership checks on order read and create | Art. 5(1)(f) integrity; OWASP A01 | Code only |
| Throttling and lockout on credential routes | Art. 32 availability; OWASP A07 | Code plus counter store |
| Log and `422` redaction, no SQL parameters in output | Art. 5(1)(f); OWASP A09 | Small code and configuration change |
| Audit trail with timestamps | Arts. 30, 33; OWASP A09 | Schema, migration, logging |


### 6.4.7 Security Diagrams

Four diagrams carry the security architecture. The first two trace the flows the section is required to document — authentication and authorization — and in both the finding is where the flow terminates. The third maps the security zones and the controls that exist at each boundary, and the fourth follows the credential itself to every place it comes to rest or escapes.

**Table 6.4.7-1 — Figure index**

| Figure | Question it answers | Referenced from |
|---|---|---|
| Figure 6.4.7-1 | What the two credential operations do, and where identity stops | 6.4.2.1, 6.4.2.3, 6.4.5.1 |
| Figure 6.4.7-2 | Why no request is ever authorized, and what the API does instead | 6.4.3.2, 6.4.3.4, 6.4.5.2 |
| Figure 6.4.7-3 | Which zones exist, what separates them, and what is missing at each boundary | 6.4.1, 6.4.4.4, 6.4.5.4 |
| Figure 6.4.7-4 | Where a password and its verifier travel, and where they leak | 6.4.4.1, 6.4.4.3, 6.4.5.3 |

#### 6.4.7.1 Authentication Flow

Both credential operations end in the same place: a response that proves nothing. Registration creates an identity and returns its public fields; login verifies a password and returns an identifier. Neither path sets a cookie, issues a token or opens a session, which is why the diagram terminates with an explicit note rather than with an authenticated state.

```mermaid
flowchart TD
    Start(["Peer submits a credential payload"]) --> Op{"Which operation"}
    Op -->|"POST /users"| RegValid{"UserCreate valid"}
    RegValid -->|"No — name, email or password out of bounds"| E422A["422 with the rejected input echoed<br/>a plaintext password appears in the body"]
    RegValid -->|"Yes"| Dup{"Email already registered"}
    Dup -->|"Yes"| E409["409 Email already registered<br/>confirms that the account exists"]
    Dup -->|"No"| Hash["security.hash_password<br/>16-byte salt, PBKDF2-SHA256 120000 iterations, 19.6 ms"]
    Hash --> Store[("INSERT users row<br/>salt and digest, 97 characters")]
    Store --> Created["201 id, name, email<br/>no credential is issued"]
    Op -->|"POST /login"| LogValid{"UserCreate valid"}
    LogValid -->|"No"| E422B["422 — name is required because<br/>the login body reuses UserCreate"]
    LogValid -->|"Yes"| Lookup["SELECT users WHERE email<br/>case-sensitive exact match"]
    Lookup --> Found{"Row found"}
    Found -->|"No"| E401Fast["401 Invalid credentials at 1.7 ms<br/>no hash computation runs"]
    Found -->|"Yes"| Verify["verify_password<br/>PBKDF2 recompute plus hmac.compare_digest"]
    Verify --> Match{"Digest matches"}
    Match -->|"No"| E401Slow["401 Invalid credentials at 21.5 ms<br/>identical body, 13x the unknown-email cost"]
    Match -->|"Yes"| Ok["200 message and user_id<br/>no cookie, no token, no session"]
    Ok --> End(["Identity stops here: every later request is anonymous"])
    Created --> End
```

*Figure 6.4.7-1 — Authentication flow. The duplicate-email branch and the two login timing branches are the enumeration surface described in 6.4.2.1; the single terminal node is the architectural fact the rest of this section rests on.*

#### 6.4.7.2 Authorization Flow

There is no authorization decision to draw, so the diagram shows the decision points that do exist — the router, the request contract and the handler — and what each of them checks. The three resource branches at the bottom are where an ownership or role predicate would sit, and each is recorded with the check the code actually performs.

```mermaid
flowchart TD
    Req(["Inbound request from any peer"]) --> Route{"Path and method exist"}
    Route -->|"No"| RErr["404 for an unknown path<br/>405 with an allow header for a wrong method"]
    Route -->|"Yes"| Contract{"Request contract satisfied"}
    Contract -->|"No"| VErr["422 from Pydantic<br/>field-level detail"]
    Contract -->|"Yes"| H["Handler runs with Depends(get_db) only<br/>no principal, no role, no scope resolved"]
    H --> Res{"Which resource"}
    Res -->|"POST /products"| C1["No check of any kind<br/>catalogue write is open"]
    Res -->|"POST /orders"| C2["Body user_id and product_id are trusted<br/>existence is verified, ownership is not"]
    Res -->|"GET /orders with an id"| C3["Lookup by primary key only<br/>no ownership predicate"]
    C1 --> W[("COMMIT to shop.db")]
    C2 --> W
    C3 --> R[("Read from shop.db")]
    R --> Out200["200 with the full order row"]
    W --> Out201["201 with the created row"]
    Out200 --> Consequence["Any peer reads any account's order"]
    Out201 --> Consequence2["Any peer writes into any account"]
```

*Figure 6.4.7-2 — Authorization flow. The router and the request contract are the only gates a request passes; both are framework mechanisms, and the handler layer adds no access predicate on any resource (6.4.3.3, 6.4.3.4).*

#### 6.4.7.3 Security Zones

The system has one deployment unit and therefore one trust zone inside it. Everything that would separate an untrusted peer from the store — a TLS terminator, a gateway, an identity provider — sits outside the repository and is not implemented here, so the diagram draws that boundary as empty and labels what each existing boundary does and does not enforce.

```mermaid
flowchart LR
    subgraph Untrusted["Untrusted zone"]
        Peer["Any network peer<br/>no credential, no identity"]
        Guess["Enumeration and guessing<br/>sequential ids, unlimited attempts"]
    end
    subgraph Edge["Edge zone — absent from the repository"]
        Gap["No TLS terminator, no gateway<br/>no rate limiter, no auth proxy"]
    end
    subgraph Container["Container zone — python:3.12-slim, runs as root"]
        Server["uvicorn on 0.0.0.0:8000<br/>plaintext HTTP/1.1"]
        subgraph Process["Application process"]
            Routes["Eight route handlers<br/>no guard, no session, no logger"]
            Crypto["security.py<br/>PBKDF2-HMAC-SHA256 verifier only"]
        end
        Store[("shop.db, mode 0644<br/>names, emails and digests in clear")]
    end
    subgraph Browser["Browser zone — same origin"]
        Page["index.html and app.js<br/>textContent only, sends no credential"]
    end
    subgraph External["Third-party zone — view time only"]
        Cdn["cdn.jsdelivr.net<br/>Swagger UI bundle"]
    end
    Guess -.-> Peer
    Peer -->|"cleartext credentials and records"| Gap
    Gap -->|"nothing is enforced here"| Server
    Server --> Routes
    Routes --> Crypto
    Routes --> Store
    Page -->|"same-origin fetch of /products"| Server
    Page -->|"opens /docs or /redoc"| Cdn
```

*Figure 6.4.7-3 — Security zones. The edge zone is drawn as a node rather than omitted so that the absence of every boundary control is visible in one place; inside the container the only cryptographic component is the verifier, and the store it protects is a world-readable file beside it.*

#### 6.4.7.4 Credential Exposure Path

The verifier is protected by salt and iteration count, and it is still exposed in three other places: on the wire when the password is submitted, in any log that captures a rejected request body, and in the traceback of any unhandled error that includes the failing SQL parameters.

```mermaid
flowchart TD
    Pw(["Password typed by a user"]) --> Wire["POST body over plaintext HTTP<br/>no TLS on port 8000"]
    Wire --> Hash["security.hash_password<br/>PBKDF2-SHA256, 120000 iterations"]
    Hash --> Stored[("users.password_hash<br/>salt and digest in a plaintext file")]
    Wire --> Reject{"Payload valid"}
    Reject -->|"No"| Echo["422 body echoes the rejected value<br/>the password itself is returned"]
    Stored --> Crash["Unhandled error traceback on stderr<br/>full digest with name and email"]
    Stored --> Offline["Offline attack if the file is read<br/>about 20 ms per guess per core"]
    Echo --> Sink["Any proxy, APM or client log<br/>that records response bodies"]
    Crash --> Sink
```

*Figure 6.4.7-4 — Credential exposure. Two of the four escape paths are code-level and cheap to close (the `422` echo at 6.4.2.5 and the traceback at 6.4.3.5); the other two are transport encryption (6.4.4.1) and host-level access to the store file (6.4.4.3).*


### 6.4.8 References

- `security.py` — the repository's only cryptographic module (14 lines). `hash_password` builds a 16-byte `os.urandom` salt and a PBKDF2-HMAC-SHA256 digest at 120 000 iterations, storing `salt_hex + "$" + digest_hex` (`security.py:3-6`); `verify_password` recomputes the digest, compares with `hmac.compare_digest` and returns `False` on `(ValueError, TypeError)` (`security.py:8-14`). Source of every credential-storage parameter in 6.4.2.5 and of the measured 19.6 ms derivation cost.
- `app.py` — the entire enforcement surface. `POST /users` with the uniqueness pre-check and its `409` (`app.py:24-30`); `POST /login` with the single uniform `401` and the identity-free `200` response (`app.py:32-37`); the open catalogue write and unpaginated read (`app.py:39-47`); `POST /orders` taking `user_id` from the body and computing `total` server-side (`app.py:49-58`); `GET /orders/{order_id}` with no ownership predicate (`app.py:60-64`). Also the evidence that no `Authorization` header, cookie, `Security()` dependency or `403` exists anywhere in the module.
- `schemas.py` — the password policy as implemented: `min_length=8`, `max_length=128`, no strength rule (`schemas.py:6`), the `EmailStr` field that normalises only the domain (`schemas.py:5`), and the three request models whose validation produces the `422` bodies discussed in 6.4.2.5 and 6.4.4.3.
- `models.py` — the three mapped tables (`models.py:4-24`): `users` with the unique `email` index and the 256-character `password_hash` column, `products`, and `orders`. Evidence for the absence of any role, timestamp, session or audit column, and for the absence of payment or card data.
- `database.py` — the hardcoded `sqlite:///./shop.db` engine URL (`database.py:4`), the request-scoped `SessionLocal` (`database.py:5`) and the `get_db` generator that closes it (`database.py:8-13`). Source of the finding in 6.4.2.3 that `Session` in this codebase always denotes a database session, and of the store path used in 6.4.4.1.
- `Dockerfile` — the seven-instruction image (`Dockerfile:1-7`): `python:3.12-slim` on a mutable tag, `pip install` of the pinned requirements, `COPY . .` with no `.dockerignore`, `EXPOSE 8000`, and an exec-form `CMD` binding `0.0.0.0:8000` with no TLS flags, no `USER`, no `ENV`, no `ARG` and no `HEALTHCHECK`. Basis of the platform-control findings in 6.4.4.2 and 6.4.5.4.
- `requirements.txt` — the seven exact pins (`requirements.txt:1-7`) that establish the absence of any authentication, JWT, cryptography, rate-limiting or logging library, and that `httpx` exists only as the `TestClient` transport.
- `templates/index.html` — the four-line landing page, containing no Jinja expression and no interpolated data, which establishes that the template layer offers no injection sink (6.4.4.4).
- `static/app.js` — the nine-line browser client that fetches `/products` same-origin and writes every value through `textContent` (`static/app.js:1-9`); evidence that the client sends and stores no credential, and that the DOM layer has no XSS sink.
- `tests/test_api.py` — `test_health` and `test_product_validation` (`tests/test_api.py:1-11`); evidence that no test asserts an authentication or authorization behaviour.
- `tests/test_e2e.py` — the registration, login, product, order and read-back sequence (`tests/test_e2e.py:7-19`), which exercises the credential path only on its success branch and asserts nothing about the absence of a session or token.
- `README.md` — ten bytes (`# PIT_7651`); cited as evidence that no security policy, disclosure process or usage restriction is documented in the repository.
- `static/`, `templates/`, `tests/` — the three non-root folders; together they contain the browser surface and the whole test suite, and none of them holds a certificate, key, policy or configuration file.
- repository root (`""`) — searched exhaustively for `.blitzyignore`, `.env` files, secrets, credentials, certificates, keys, policy documents, proxy or gateway configuration, CI manifests and IaC. Twelve tracked files and no other artefact exist, which is the basis of the absence statements throughout 6.4.1 to 6.4.6.

Specification sections relied on rather than re-derived here:

- Section 5.5.1 — assumption A-6 that TLS termination and edge controls are supplied outside the repository, cited in 6.4.1.
- Section 5.4.6 — the absence of backup, restore and failover procedures, cited in 6.4.6.4.
- Section 6.1.3.5 — the measured cost and size of the unbounded `GET /products` response, cited in 6.4.4.4.
- Section 6.2.2.2 — rowid reuse and unenforced foreign keys, cited for identifier predictability in 6.4.3.3 and the absence of a change stream in 6.4.3.5.
- Section 6.2.3.1 — `Base.metadata.create_all` never altering an existing table, cited wherever a security fix requires a migration.
- Section 6.3.4.3 — the gateway functions that must be supplied externally, cited in 6.4.4.5 and 6.4.6.5.

External sources used for benchmarks, not for repository behaviour:

- [web] OWASP Password Storage Cheat Sheet (cheatsheetseries.owasp.org) — PBKDF2-HMAC-SHA256 recommendation of 600 000 iterations, against which the repository's 120 000 is compared in 6.4.2.5 and 6.4.4.1.
- [web] OWASP Application Security Verification Standard 5.0 (May 2025) — the same 600 000-iteration floor, confirming the figure for the 2024-2025 window.
- [web] NIST SP 800-63B-4, Digital Identity Guidelines: Authentication and Authenticator Management (final 2025-07-31, superseding the 2020 revision) — the 15-character single-factor minimum and 8-character MFA-only minimum, the prohibition on composition rules and periodic rotation, the blocklist requirement, and the 32-bit salt minimum applied in 6.4.2.2, 6.4.2.5 and 6.4.6.5.
- [web] RFC 8018 (PKCS #5 v2.1) and RFC 9106 (Argon2) — the 64-bit and 16-byte salt guidance used to assess the 128-bit salt in 6.4.2.5.
- [web] OWASP Top 10 (2021) — the category set mapped to observed behaviour in 6.4.6.3 and 6.4.6.4.

Every other claim in this section was observed directly from the files above or measured against a copy of this repository running its own pinned dependency set outside the repository tree, with no repository file modified.


## 6.5 Monitoring and Observability

### 6.5.1 Applicability Assessment

**Detailed Monitoring Architecture is not applicable for this system.** The repository implements no metrics collection, no log pipeline, no trace propagation, no alert rule, no dashboard and no incident process, and it pins no library that would supply any of them: `requirements.txt` lists seven exact pins (`fastapi==0.115.12`, `uvicorn[standard]==0.34.0`, `sqlalchemy==2.0.38`, `pydantic[email]==2.10.6`, `jinja2==3.1.5`, `pytest==8.3.4`, `httpx==0.28.1`) and not one of them is a monitoring, tracing, metrics or logging framework. What the system provides is the minimum a host platform can observe from outside the process: a constant liveness endpoint at `GET /health` (`app.py:20-22`) and the two plain-text streams uvicorn writes to the container's console. Everything this section's prompt asks for — metrics collection, log aggregation, distributed tracing, alert management, dashboard design, SLA monitoring, escalation, runbooks and post-mortems — is therefore documented below as *absent with a named substitute*, and every threshold, objective and dashboard panel this section states is labelled as an operator-side proposal derived from measured behaviour, never as a capability the code possesses.

**The absence is a property of the whole repository, not of a single layer.** A case-insensitive sweep of all twelve files for `logging`, `logger`, `structlog`, `loguru`, `prometheus`, `opentelemetry`, `jaeger`, `zipkin`, `datadog`, `sentry`, `statsd`, `grafana`, `metric`, `telemetry`, `trace_id`, `correlation`, `HEALTHCHECK`, `alert`, `dashboard`, `monitor`, `sla`, `slo`, `uptime` and `audit` returned zero matches, and the search covered the HTML, JavaScript, Dockerfile and requirements files as well as the Python modules, so nothing is hiding in a data or template artefact. No `prometheus_client`, `opentelemetry-*`, `sentry-sdk`, `python-json-logger` or APM agent is installed, and no code path opens a socket, writes a file or calls a `logging` method.

**Table 6.5.1-1 — Absence proofs across the whole repository**

| Check | Scope searched | Result |
|---|---|---|
| Monitoring term sweep | All 12 files, including `static/app.js`, `templates/index.html`, `Dockerfile`, `requirements.txt` | Zero matches for 25 monitoring terms; no `logging` import anywhere |
| Route inventory | Eight `@app.` decorators in `app.py:16-64` | Eight routes, none of them `/metrics`, `/healthz`, `/readyz` or a status page |
| Image instructions | Seven instructions in `Dockerfile:1-7` | No `HEALTHCHECK`, no `--log-config`, no `--workers`, no `ENV` in which to inject one |
| Deployment and pipeline manifests | Repository root, full git history, and `origin/main`, `origin/2611_01`, `origin/0112_01` | No CI, Kubernetes, Compose, Terraform or logging configuration; all four refs hold the same 12 paths |
| History sweep | `git log --all --diff-filter=D` | No file has ever been deleted, so no monitoring artefact was removed before this documentation |

**Table 6.5.1-2 — Observability surface as built**

| Signal | Producer and location | Measured form | Limitation |
|---|---|---|---|
| Liveness answer | `GET /health`, `app.py:20-22` — a dict literal with no session, no query, no version | `200 {"status":"ok"}`, 15 bytes, 0.17 ms median | Returned `200` in 0.8 ms while `POST /users` was failing with `500`; proves only that the ASGI router answers |
| Access record | `uvicorn.access` → stdout | `INFO:     127.0.0.1:39418 - "GET /health HTTP/1.1" 200 OK` | Client socket, method, path, status only — no duration, no response size, no request identifier, no user |
| Lifecycle record | `uvicorn.error` → stderr | Four startup lines, then nothing until shutdown | No readiness distinction, no build or version stamp, no configuration echo |
| Exception record | Starlette error middleware re-raising to `uvicorn.error` → stderr | `ERROR:    Exception in ASGI application` plus a 113-line traceback containing `[SQL: …]` and `[parameters: …]` | The traceback is the only detailed record, and it carries request data (Section 5.4.2, 6.4.3.5) |
| Interface contract | FastAPI defaults: `/openapi.json`, `/docs`, `/redoc` (`app.py:12`) | OpenAPI 3.1.0 describing the eight operations | Describes the interface, never the system's state |
| Metric, span, event, dashboard | Nobody | None | Latency, throughput, saturation, error rate and business volume cannot be derived from the process |

**The basic monitoring practices followed instead are five, and each is achievable with what the system already exposes.** They are stated as the substitute the prompt calls for, in the order a platform would apply them.

**Table 6.5.1-3 — Basic practices adopted instead of a monitoring architecture**

| Practice | Mechanism the system already provides | Where applied | Coverage gap it cannot close |
|---|---|---|---|
| Process liveness probe | `GET /health` returning `200 {"status":"ok"}` | Container probe or uptime check every 15–30 s; probes must tolerate an absolute `200` match, as `tests/test_api.py:6-7` does | A dead or locked store still passes, so it cannot gate readiness |
| Data-plane readiness probe | `GET /products`, which reaches the database through `Depends(get_db)` | Load-balancer or orchestrator readiness check, interval 30 s, failure threshold 3 | Cost grows with catalogue size — 10,565 bytes at 200 rows — so the probe is not free |
| Container log capture | Two unconfigured uvicorn streams: access on stdout, errors and tracebacks on stderr | Platform log driver collecting both streams, retention 7–30 days | No rotation, no structure, no shipping and no redaction exist inside the repository |
| Status-code and latency derivation | One access line per request carrying method, path and status | External parser building request rate, `5xx` ratio and per-path status mixes | Duration and response size are absent from the line and cannot be recovered |
| Restart on exit | Single foreground process under `CMD ["uvicorn", "app:app", …]` (`Dockerfile:7`) | Platform restart policy (`unless-stopped` or equivalent) with a backoff limit | Restart re-creates an empty schema if no volume is mounted (Section 5.4.6), so restart is a data decision |

**Two boundaries define the scope of that substitute practice.** The first is transport: the image declares no TLS listener and the start command passes no `--ssl-*` flag, so any probe, collector or log shipper reaches the service over plain HTTP on port 8000, and the control that would normally front it — gateway, TLS terminator, authenticating proxy — is expected from infrastructure the repository neither contains nor describes (Section 5.5.1, assumption A-6). The second is instrumentation: because the process exports nothing, every metric in this section is either *derived* from access lines, *probed* against an HTTP route, or *read* from the SQLite file and its tables. No figure here comes from an application counter, and any future addition of one is a code change to `app.py` plus a new pin in `requirements.txt`.

**What this section therefore does not claim.** It does not claim the system is unmonitorable — an external collector can measure availability, request rate and status distribution today. It does not claim the measured values below are production baselines — they were taken on a 64-core host against a 200-row catalogue and describe the code's behaviour, not a deployment's capacity. And it does not claim any objective, threshold or escalation path below is agreed policy: no SLA, SLO, error budget, on-call rotation, runbook or post-mortem template exists in the tree or in its history, so those elements are specifications an operator would adopt, marked as proposed wherever they appear.


### 6.5.2 Monitoring Infrastructure

The five layers of a monitoring infrastructure — metrics, logs, traces, alerts and dashboards — are examined here one at a time, and in each the finding is the same shape: the layer does not exist in the repository, the platform supplies a partial substitute, and the gap has a measurable consequence. `app.py` registers no middleware (`FastAPI(title="Shop Demo API", version="1.0.0")` at `app.py:12` is constructed with those two arguments only, and `app.user_middleware` is empty), so there is no instrumentation hook inside the request path at all, and the only records the process emits are the two streams uvicorn opens for itself.

#### 6.5.2.1 Metrics Collection

**No metric is collected, and no metric can be collected without a code change.** There is no counter, gauge, histogram or summary in the tree; `prometheus_client`, `statsd`, `opentelemetry-sdk`, `datadog` and every other client library are absent from the seven pins in `requirements.txt`; no `/metrics` route exists among the eight decorated handlers (`app.py:16`, `20`, `24`, `32`, `39`, `43`, `49`, `60`); and `create_engine("sqlite:///./shop.db", …)` leaves `echo` at its default, so SQLAlchemy logs no statement and no pool event (`database.py:4`; `engine.echo` is `None`).

**The access line is therefore the only quantitative record, and it supports exactly four derivations.** Each line carries a client socket, a method, a path and a status, so a parser can produce request rate, status-class distribution, per-path traffic mix and source-address cardinality — and nothing else. The table states each derivation with the precision it can reach.

**Table 6.5.2.1-1 — Signals derivable from the uvicorn access stream**

| Derived signal | Definition over access lines | Precision limit | Verified example line |
|---|---|---|---|
| Request rate | Lines per path per interval | 1-second granularity at best; no sub-request sampling | `INFO:     127.0.0.1:39418 - "GET /health HTTP/1.1" 200 OK` |
| Status distribution | Share of `2xx`, `4xx`, `5xx` per interval | Cannot distinguish a handled `404` from a routing miss | `"GET /nonexistent HTTP/1.1" 404 Not Found` |
| Endpoint mix | Count per method and path | `/orders/{id}` appears with the literal id, so the path is high-cardinality | `"POST /products HTTP/1.1" 201 Created` |
| Source cardinality | Distinct client sockets per interval | Ephemeral ports inflate the count; proxies collapse it to one address | `127.0.0.1:39418` on every line |

**Four properties a monitoring system needs are unrecoverable from that record, which is why no metric in this section can be computed today.** The access line carries no duration, no response size, no request identifier and no database timing, so latency percentiles, throughput in bytes, saturation and slow-query detection have no source. The consequence is concrete: the credential paths cost 20.27 ms median against 0.17 ms for the liveness route, and a ratios-only view of the access log cannot see that difference at all.

**Table 6.5.2.1-2 — Signals with no source in the system**

| Signal | Why it cannot be produced | Operational consequence |
|---|---|---|
| Request latency (p50/p95/p99) | No duration field in the access line; no timing in any handler | A 20 ms login and a 0.17 ms probe look identical in the log |
| Response size | No byte count is logged | The unbounded `GET /products` payload (10,565 bytes at 200 rows) is invisible |
| Error rate beyond status class | Tracebacks are unstructured text on stderr; no exception counter | Repeated failures can only be counted by grepping stderr |
| Database and pool saturation | `echo` is off and the `QueuePool` (`pool_size` 5, `max_overflow` 10, `timeout` 30.0, observed on the engine) emits nothing | The pool can exhaust at 15 concurrent connections and report nothing |

**Where instrumentation would attach, and what it must avoid.** The empty middleware stack makes an instrumented request path cheap to add — a single `app.add_middleware` call has nothing to interact with — and the eight declared routes bound the label space. The one trap the route table reveals is `/orders/{order_id}` (`app.py:60`): a `path` label taken from the raw URL would create one time series per order identifier, so any future histogram must label with the route template (`/orders/{id}`) rather than the resolved path. The table below specifies the metrics a deployment would need, marked as proposals because none of them exists.

**Table 6.5.2.1-3 — Proposed metric definitions for future instrumentation**

| Metric | Type and labels | Definition | Why it is the right first metric |
|---|---|---|---|
| `http_requests_total` | Counter; `method`, route template, `status` | One increment per completed request | Supplies rate and error ratio that the access line already implies, at scrape resolution |
| `http_request_duration_seconds` | Histogram; route template, `method` | Wall time from request receipt to response completion | Exposes the 20 ms credential cost and the catalogue read growth that the log cannot |
| `db_write_failures_total` | Counter; `operation` | Commit or flush failures, including `database is locked` | The measured `500` after a 5.005 s busy timeout is the system's most likely production failure |
| `app_info` | Gauge; `version` | Constant `1` labelled with `1.0.0` from `app.py:12` | Makes the running version visible, which no current signal does |

#### 6.5.2.2 Log Aggregation

**No aggregation layer exists inside the repository.** No module imports `logging`, calls `print`, defines a logger, sets a level or configures a handler; the image passes no `--log-config`; and there is no file handler, rotation policy, syslog target, JSON encoder or shipper. Both streams terminate at the container's console, and everything durable about them is whatever the host platform does with container output.

**Table 6.5.2.2-1 — Log classes as measured on a running instance**

| Stream | Format | Content | Volume observed |
|---|---|---|---|
| stdout, `uvicorn.access` | `%(levelprefix)s %(client_addr)s - "%(request_line)s" %(status_code)s` | Client socket, method, path, status phrase | Exactly one line per request — 273 lines for 273 requests |
| stderr, `uvicorn.error` | `INFO:     <message>` | `Started server process`, `Waiting for application startup.`, `Application startup complete.`, `Uvicorn running on http://0.0.0.0:8000` | Four lines per process start, then silence until shutdown |
| stderr, `uvicorn.error` via Starlette's error middleware | `ERROR:    Exception in ASGI application` plus a traceback | Full SQLAlchemy stack, `[SQL: …]` statement, `[parameters: …]` values | 113 lines for a single unhandled exception |

**The stream split is the single most consequential fact for aggregation: access records go to stdout and every exception record goes to stderr.** A platform log driver configured to capture only stdout — a common default — would collect a complete request history and lose every traceback, so the aggregate would show `500 Internal Server Error` lines with no accompanying detail. Both streams must be captured, and the container's log retention becomes the system's only retention policy, because nothing in the repository rotates, truncates or ages a log file.

**Table 6.5.2.2-2 — Aggregation capabilities and their status**

| Capability | Present | Substitute available |
|---|---|---|
| Single sink for both streams | No | Platform log driver collecting stdout and stderr together |
| Structured (JSON) records | No | None — output is uvicorn's fixed plain-text format; parsing must be regex over the access line |
| Levels and configuration | No — only uvicorn's default `INFO` for all three loggers | `--log-level` flag on the existing `CMD`, which the image does not pass |
| Rotation, retention, shipping | No | Container log driver settings; no in-process mechanism exists |
| Redaction before storage | No | None — the traceback can contain a name, an email and a 97-character password verifier (Section 6.4.3.5) |

**One leakage finding changes what an aggregation design must require.** The traceback renders bound SQL parameters verbatim, and a failed `INSERT INTO users` prints them, so any log store that retains stderr holds personal data and credential verifiers. Measured, the rejected `422` body does *not* appear in either stream, so validation failures are safe to aggregate; only the unhandled-exception path is not. A log pipeline for this service therefore needs either a redaction stage between the container and the store, or a retention limit short enough to bound the exposure — the repository provides neither.

#### 6.5.2.3 Distributed Tracing

**Distributed tracing is not applicable to this system, and its preconditions are absent rather than unconfigured.** The application is a single process serving one SQLite file: `Dockerfile:7` runs `uvicorn app:app` with no `--workers`, no sidecar and no outbound HTTP client, and no module in the tree imports `httpx`, `requests` or any other client — `httpx` exists only as the `TestClient` transport for `tests/test_api.py` and `tests/test_e2e.py`, which never run in the container's request path. With no downstream call, there is no remote span to join and no trace to propagate.

**Nothing generates, propagates or returns a correlation identifier.** No handler reads a header (`app.py` contains no reference to `headers`, `request.headers` or `Request` beyond the template render at `app.py:17-18`), no response carries a request id, and no middleware exists in which one could be minted. Two identical `POST /users` requests one millisecond apart are indistinguishable in the access log except by their ephemeral client ports.

**Table 6.5.2.3-1 — Tracing capability inventory**

| Capability | Status | Evidence |
|---|---|---|
| Correlation or request identifier | Absent | No header read, no generated id, no response header on any route |
| OpenTelemetry SDK, exporter or collector | Absent | Not among the seven pins in `requirements.txt:1-7` |
| Span creation around handler or database work | Absent | Handlers call `db.query`/`add`/`commit` directly with no wrapper (`app.py:25-64`) |
| Cross-service trace context | Not applicable | No outbound call exists; the browser client (`static/app.js:5`) is the only remote caller and sends no trace header |

**The nearest available substitute is the client socket plus the timestamp the platform stamps on each line**, which supports per-request correlation only in the weak sense of a unique address-port pair within a short window. When the credential path fails, the operator has a `401` line naming neither the account nor the reason (both failure causes share one status by design, `app.py:35-36`), and no identifier ties that line to the traceback of an adjacent `500`. Because the middleware stack is empty, adding a correlation id is a small, non-invasive change — a middleware that mints a UUID, writes it into the response header and prefixes the log line — and it is the single tracing investment this architecture can justify.

#### 6.5.2.4 Alert Management

**No alert rule, receiver, route, silencing rule, on-call rotation or escalation policy exists.** There is no Alertmanager configuration, no cloud monitoring resource, no PagerDuty or Opsgenie integration, no notification channel and no threshold anywhere in the tree or in its history. The system cannot raise an alert about itself by any mechanism; the substitute is a platform rule evaluated against the five signals of Table 6.5.1-3.

**The matrix below is a proposal, and it is the complete set of conditions the available signals can evaluate.** Each row names a signal the platform can actually observe today, the threshold at which the condition is worth paging on, and the severity that its blast radius justifies. Thresholds are calibrated against measured behaviour: the `500` that follows a lock contention takes 5.005 s, so a probe timeout must exceed that before it can distinguish contention from unavailability, and the catalogue read grows with row count (2.71 ms and 10,565 bytes at 200 rows), so a latency threshold must be set against a size the catalogue has actually reached.

**Table 6.5.2.4-1 — Alert threshold matrix (proposed)**

| Signal and source | Condition | Severity | Rationale from measured behaviour |
|---|---|---|---|
| Liveness probe on `GET /health` | Three consecutive failures at 30 s interval | P1 | The only endpoint that proves the router answers; its absence means the process is gone or wedged |
| Data-plane probe on `GET /products` | Three consecutive non-`2xx` at 30 s interval | P1 | Catches the store failure that `/health` cannot: `GET /health` returned `200` while every write returned `500` |
| `5xx` ratio from access lines | More than 5% of requests over 5 minutes, minimum 20 requests | P1 | A single unhandled exception produces one `500` line and a 113-line traceback; a ratio catches repetition |
| Write-path failures | Any `5xx` on `POST /users`, `POST /products` or `POST /orders` | P2 | The measured failure mode is `database is locked` after the 5 s busy timeout, which affects every writer |
| Access-line silence | No access line for 5 minutes while the platform reports the container running | P1 | The request path is the only evidence of liveness; silence with a live container means a hung event loop |
| Container restarts | More than 3 in one hour | P2 | Restart without a mounted volume re-creates an empty schema (Section 5.4.6), so restarts are data events |
| Store volume free space | Less than 10% free on the volume holding `shop.db` | P2 | `shop.db` was 32,768 bytes at 200 products and 2 users, so growth is slow but has no compaction or retention |
| Rate of `401` on `POST /login` | More than 50 per minute from one source address | P3 | Login failures are visible by status only; no account is named in any line, so the alert cannot identify a target |

**Three limits on alert quality follow from what the log can carry, and they should be stated rather than discovered during an incident.** First, no alert can be keyed on a user, an order or an account, because no log line contains one and no response is correlated with a later request. Second, no alert can be based on latency or saturation, because neither is measured; the nearest proxy is an external probe's own duration, which includes network time. Third, every alert above is evaluated from outside the process, so a failure of the platform's collector is silently indistinguishable from a healthy system — the absence of alerts is not evidence of health, which is why the access-line-silence row exists.

#### 6.5.2.5 Dashboard Design

**No dashboard exists.** There is no Grafana or equivalent export, no HTML status page and no operational view; the application's single rendered page, `templates/index.html`, is four lines of product-list scaffolding (`<h1>Shop Demo</h1>`, a paragraph, a `#load` button, a `#output` `<pre>` and the `app.js` script) that displays the catalogue and nothing about the system's state. `GET /openapi.json` is the only self-describing document the service publishes, and it describes the interface rather than its health.

**Three dashboards are worth building against the signals that exist, and the panels below are their complete specification.** Each panel names its source so that no panel implies a metric the system does not produce.

**Table 6.5.2.5-1 — Dashboard A, availability and error budget (proposed)**

| Panel | Signal | Source | Rendering |
|---|---|---|---|
| Liveness state | Success ratio of the `/health` probe | External prober, 30 s interval | Single-stat with a 24 h timeline |
| Data-plane state | Success ratio of the `/products` probe | External prober, 30 s interval | Single-stat beside the liveness panel |
| Error ratio | `5xx` share of access lines | Parsed stdout stream | Time series with a 5% threshold line |
| Status mix | Counts per status class | Parsed stdout stream | Stacked bars per 5-minute bucket |

**Table 6.5.2.5-2 — Dashboard B, request flow and traffic shape (proposed)**

| Panel | Signal | Source | Rendering |
|---|---|---|---|
| Request rate by path | Lines per route template per interval | Parsed stdout stream | Time series, one series per route |
| Write versus read mix | Counts per method | Parsed stdout stream | Stacked area over the read volume |
| Credential traffic | Volume of `POST /login` and its `401` share | Parsed stdout stream | Dual axis, volume and failure share |
| Client diversity | Distinct source addresses per interval | Parsed stdout stream, socket field | Time series with a warning on a single-source collapse |

**Table 6.5.2.5-3 — Dashboard C, capacity and data plane (proposed)**

| Panel | Signal | Source | Rendering |
|---|---|---|---|
| Store size | Bytes of `shop.db` | Filesystem or volume metric | Time series with the volume's free space beside it |
| Row counts | `users`, `products`, `orders` totals | Read-only SQL against the store | Stat per table, refreshed hourly |
| Probe duration | External probe wall time for `/products` | External prober | Time series; the only latency proxy available |
| Container restarts | Restart count | Platform container metric | Event overlay on the availability timeline |

**The panels that cannot be built are as important to record as the ones that can.** There is no request-latency histogram, no pool-saturation gauge, no database-time panel, no queue-depth panel and no business-conversion funnel, because the process produces none of those numbers; a dashboard that displayed them would be displaying fabricated data. Two design constraints follow. Every panel sourced from parsed logs inherits the log pipeline's retention, so the dashboard's history is the platform's log retention and nothing longer. And no panel should chart traceback content: the stderr stream carries names, email addresses and password verifiers on the unhandled-exception path, so dashboards must aggregate its line count and never its text.


### 6.5.3 Observability Patterns

The five observability patterns are treated here as questions an operator would ask of the running service — is it healthy, how fast is it, is the business working, are we meeting our promises, and how close to the ceiling are we — and each is answered with what the system can actually prove. Every figure below was measured against the pinned dependency set (`fastapi==0.115.12`, `uvicorn==0.34.0`, `sqlalchemy==2.0.38`) on a 64-core host over loopback HTTP, so the numbers describe the code's behaviour rather than a production deployment's.

#### 6.5.3.1 Health Checks

**One health check exists, and it answers one question.** `GET /health` (`app.py:20-22`) returns the literal `{"status": "ok"}`; it opens no session, runs no query, reads no configuration and reports no version, so it proves only that the module imported and the router is serving. `tests/test_api.py:6-7` asserts equality with that exact body, which fixes the shape as a contract: any future probe that adds a field breaks the test as well as every external check that matches on the body.

**The image declares no `HEALTHCHECK`** (`Dockerfile:1-7` — seven instructions, none of them a health directive), so nothing inside the container ever calls the route. Whether the service is probed at all is decided entirely outside the repository, and the route's cost is negligible when it is: 15 bytes and a 0.17 ms median.

**The gap between liveness and readiness is the operational finding of this subsection, and it was measured twice.** With an exclusive lock held on `shop.db` by a second connection, `POST /users` returned `500` after 5.005 s while `GET /health` returned `200` in 0.8 ms in the same window. An orchestrator whose liveness probe targets `/health` therefore never restarts the process during a store failure, and an orchestrator whose readiness probe targets `/health` keeps routing traffic to an instance that cannot complete a single write.

**Table 6.5.3.1-1 — Probe candidates and what each establishes**

| Probe | Implementation | What it proves | What it cannot detect |
|---|---|---|---|
| Liveness | `GET /health`, `app.py:20-22` | The ASGI router answers and the process is scheduled | A dead, locked or replaced store; a saturated thread pool; a wrong working directory |
| Data-plane readiness | `GET /products`, `app.py:39-41`, reaching the database through `Depends(get_db)` | The engine can open a session and read a table | Write-path contention, which is the measured failure mode |
| Single-record readiness | `GET /orders/{id}`, `app.py:60-64`; `200` and `404` both prove the read path | A read reaches the store without serializing the whole catalogue | Anything about capacity or write availability |
| Startup gate | `Base.metadata.create_all(bind=engine)` at import (`app.py:11`) | The schema exists; an unwritable directory aborts the start | Schema drift, because `create_all` never alters an existing table |

**Table 6.5.3.1-2 — Proposed probe configuration (external, since the image has none)**

| Probe | Interval, timeout, threshold | Action on failure | Reason for the settings |
|---|---|---|---|
| Liveness on `/health` | 30 s, 2 s timeout, 3 consecutive failures | Restart the container | The route costs 0.17 ms; three failures cannot be a transient blip |
| Readiness on `/products` | 30 s, 5 s timeout, 3 consecutive failures | Remove the instance from rotation | Must exceed the 5.005 s busy timeout, or lock contention reads as unavailability |
| Synthetic read on `/orders/1` | 60 s, 5 s timeout, 2 consecutive failures | Page the on-call engineer | Accepting `404` separates "database reachable" from "record exists" |

#### 6.5.3.2 Performance Metrics

**No performance metric is exported, so every figure in this subsection comes from an external client and every production figure would come from a probe or a parsed access line.** The measurements below establish the shape a monitoring system would need to watch, and the ratio between them is the property most worth an instrument.

**Table 6.5.3.2-1 — Measured performance baseline**

| Endpoint and load | Concurrency | Result | Dominant cost |
|---|---|---|---|
| `GET /health` | 25 sequential | 0.17 ms median, 15 bytes | Nothing — no database access |
| `GET /products`, 200 rows | 25 sequential | 2.71 ms median, 10,565 bytes | Serialization, linear in catalogue size |
| `POST /products` | 100 sequential | 4.58 ms median, p95 4.86 ms, ~210 req/s | One commit per request |
| `POST /login`, valid credential | 10 sequential | 20.27 ms median, 42 bytes | PBKDF2 at 120 000 iterations |
| `POST /login`, wrong password | 10 sequential | 20.31 ms median, 32 bytes | The same derivation — the cost does not depend on the outcome |
| `POST /products` | 16 concurrent | All `201`, 0.12 s wall, max 115.03 ms | Write serialization, no lock errors |
| `POST /login` | 16 concurrent | All `200`, 0.06 s wall, max 56.40 ms | Parallel derivation across cores |
| `POST /users` with the store locked | 1 | `500` after 5.005 s | The `busy_timeout` default, then an unhandled `OperationalError` |

**A factor of 119 separates the cheapest and the most expensive request** — 0.17 ms for liveness against 20.27 ms for a credential operation — and no signal in the system records it. That is the single strongest argument for the latency histogram proposed in Table 6.5.2.1-3: without it, an increase in login latency caused by a saturation of the 40-token thread pool is invisible until it becomes an outage.

**Table 6.5.3.2-2 — Service-level indicators and their measurability**

| Indicator | Definition available today | Measurable now | Blocker |
|---|---|---|---|
| Availability | Share of successful external probes | Yes | Only for the route the probe targets |
| Error rate | `5xx` share of parsed access lines | Yes | Cannot separate handled from unhandled `5xx` |
| Throughput | Access lines per second | Yes | No byte throughput, because response size is not logged |
| Latency | External probe wall time only | Partial | No per-request duration, so no percentiles across real traffic |
| Write success rate | `5xx` share on `POST /users`, `/products`, `/orders` | Yes | Cannot attribute a failure to the path that raised it |
| Saturation | — | No | No pool, thread or CPU instrumentation exists |

#### 6.5.3.3 Business Metrics

**No business event is emitted anywhere; the only record a business action leaves is a database row.** Registration writes a `users` row, publication writes a `products` row, and an order writes an `orders` row with its computed `total` (`app.py:24-58`), while a login writes nothing at all — its only trace is the `200` or `401` status in the access line.

**The decisive limitation is the absence of a time dimension.** No table in `models.py` declares a date or timestamp column: `users` holds `id`, `name`, `email`, `password_hash`; `products` holds `id`, `name`, `price`, `stock`; `orders` holds `id`, `user_id`, `product_id`, `quantity`, `total` (`models.py:4-24`). A business metric read from the store can therefore only ever be a cumulative total — never a rate, a trend, a conversion or a cohort, because nothing records when anything happened.

**Table 6.5.3.3-1 — Business events and where each is recorded**

| Business event | Where it is recorded | Time dimension | Metric derivable today |
|---|---|---|---|
| Registration | `users` row, `app.py:24-30` | None | Cumulative `COUNT(*)` only |
| Login success or failure | Nothing persisted; access line status only | Line timestamp | Global success ratio, with no account attribution |
| Product publication | `products` row, `app.py:43-47` | None | Cumulative `COUNT(*)` only |
| Order placement | `orders` row with `total`, `app.py:49-58` | None | Cumulative count and sum, no rate |
| Order read | Access line only, `app.py:60-64` | Line timestamp | Read volume, not distinct orders |

**Table 6.5.3.3-2 — Business metrics available and blocked**

| Metric | Definition | Source | Available today |
|---|---|---|---|
| Registered users | `SELECT COUNT(*) FROM users` | Store | Yes |
| Catalogue size | `SELECT COUNT(*) FROM products` | Store | Yes |
| Orders placed | `SELECT COUNT(*) FROM orders` | Store | Yes |
| Gross order value | `SELECT SUM(total) FROM orders` | Store | Yes |
| Average order value and orders per user | `AVG(total)`, count divided by `COUNT(DISTINCT user_id)` | Store | Yes, as cumulative averages |
| Registrations or orders per hour | Event counts bucketed by time | — | No — requires a timestamp column |
| Inventory position | Units available by product | `products.stock` | No — `stock` is written once and never decremented |

**Three caveats qualify even the cumulative figures.** Gross order value over-counts, because `orders` has no idempotency key (`models.py:18-24`) and a resent request creates a second row; the funnel beyond the order is unknowable, because no payment, shipment or cancellation concept exists in the schema; and `products.stock` is read by nothing in the order path (`app.py:49-58` never references it), so inventory is a stored number rather than an observed quantity. The one longitudinal business signal available without a schema change is the login success ratio from `POST /login` status codes, and it is global rather than per-account because no log line names a user.

#### 6.5.3.4 SLA Monitoring

**The repository declares no service-level agreement, objective, indicator or error budget** — not in `README.md` (ten bytes, `# PIT_7651`), not in a document, not in a configuration file, and not in either commit. The requirements below are therefore documented as the specification an operator would adopt for this service, with the measurement basis and the caveat that makes each achievable or not. They follow from measured behaviour and from the structural limits in Tables 5.4.5 and 6.5.3.5.

**Table 6.5.3.4-1 — Documented SLA requirements (proposed)**

| Objective | Target | Measurement basis | Achievable as built |
|---|---|---|---|
| Liveness availability | 99.5% per calendar month | `/health` probe success ratio, 30 s interval | Yes, if the platform restarts on failure; 3 h 39 m of budget |
| Data-plane availability | 99.0% per calendar month | `/products` probe success ratio | Yes, but a locked store consumes the budget in one incident |
| Catalogue read latency | p95 ≤ 250 ms | External probe wall time | Yes at present — 2.71 ms at 200 rows — until the payload dominates |
| Credential latency | p95 ≤ 500 ms | External probe wall time against `/login` | Yes — 20.27 ms median consumes about 4% of the target |
| Write success rate | ≥ 99.5% of write requests | `5xx` share of parsed access lines on `POST` routes | Conditional — one lock-contention event produces a `500` after 5.005 s |
| Durability | RPO ≤ 24 hours | Presence and age of an external copy of `shop.db` | No — no backup mechanism exists (Section 5.4.6) |

**Table 6.5.3.4-2 — Error budgets for a 30-day month**

| Objective | Budget at target | Failure mode that consumes it | Detection today |
|---|---|---|---|
| Liveness 99.5% | 3 h 39 m | Container exit, node loss, hung event loop | External probe only |
| Data plane 99.0% | 7 h 12 m | Lock contention, corrupt or missing store file | External probe only |
| Write success 99.5% | 0.5% of write calls | `database is locked` after the 5 s busy timeout | Parsed access lines only |
| Catalogue p95 250 ms | 5% of samples | Payload growth with catalogue size | Probe timing only |

**Two properties keep these objectives honest.** The first is that the only latency SLI available is an external probe's wall time, which includes network and proxy time and samples one route at a time; a true p95 across real traffic would need the duration histogram of Table 6.5.2.1-3. The second is that the durability objective cannot be met by any configuration inside the repository, because the store is a single file at a path resolved from the process's working directory (`database.py:4`) with no snapshot, replica or export path — the objective is met only by an external backup the tree does not contain.

#### 6.5.3.5 Capacity Tracking

**Capacity is tracked by nothing today, and the limits that matter are structural rather than elastic.** The service is one process (`Dockerfile:7` passes no `--workers`), writing one SQLite file in rollback-journal mode (`journal_mode` verified as `delete`) through a pool, and deriving passwords on the CPU. Each limit has a first symptom an operator would observe, and the table pairs them.

**Table 6.5.3.5-1 — Structural limits and their first symptoms**

| Resource | Limit | Evidence | First symptom |
|---|---|---|---|
| SQLite writer | One concurrent writer | `journal_mode` is `delete` on `shop.db` | `500 database is locked` 5.005 s after contention begins |
| Connection pool | 15 connections (5 retained, 10 overflow) | `QueuePool` observed on the engine from `database.py:4-5` | Requests queue, then fail at the 30 s checkout timeout |
| Worker threads | 40 AnyIO tokens | Section 5.4.1 | Queueing of synchronous handlers, latency climbs without CPU pressure |
| CPU for credentials | About 50 derivations per second per core at 20.16 ms each | Measured `hash_password` and `verify_password` medians | Login latency rises once credential traffic exceeds available cores |
| Catalogue read payload | Unbounded — about 50 bytes per row | 10,565 bytes at 200 rows, 5,649 bytes at 116 rows | Response time and memory grow with every row added |
| Process count | Exactly one, with no replica or failover | `Dockerfile:7` | No scale-out inside the deployment unit; a second replica would serve a different file |

**Table 6.5.3.5-2 — Capacity indicators and the threshold that triggers action**

| Dimension | Driver | Observed today | Action threshold |
|---|---|---|---|
| Catalogue rows | Product creation, no pagination | 200 rows = 10,565 bytes, 2.71 ms | About 20,000 rows reaches a 1 MB response on every read |
| Store size | One row per event, no retention | 32,768 bytes at 116 products, quantized in 4 KB pages | Volume free space below 10%, the alert condition in Table 6.5.2.4-1 |
| Access-log volume | One line of about 62 bytes per request | 62 MB per million requests | Platform log retention or ingest budget exhausted |
| Traceback volume | One 113-line record of about 7 KB per unhandled exception | Zero in a clean 16-way write test | Any sustained traceback rate, because each also carries request data |
| Concurrent writes | Single writer, one commit per mutation | 210 req/s from one client; 16 concurrent writes all succeeded in 0.12 s | Any `5xx` on a write route |
| Concurrent credential work | 40 tokens against about 50 derivations per core-second | 16 concurrent logins completed in 0.06 s on 64 cores | Concurrency above the token count, which queues rather than fails |

**The two ceilings an operator should plan against are not the same kind of limit.** The write ceiling is a property of the storage choice — a single file with a rollback journal admits one writer at a time, whatever the pool size — so it cannot be raised by adding threads, connections or replicas, and any capacity plan expressed in orders per second is bounded by commit latency on that file. The credential ceiling is a property of the algorithm and the core count: at 20.16 ms per derivation the process consumes about 50 core-seconds per thousand logins, so the plan for a burst of sign-ups is a CPU plan, not a database plan. Neither ceiling is currently observable from inside the process, which is why the capacity indicators above must be derived from filesystem, container and parsed-log sources.


### 6.5.4 Incident Response

Incident response is the layer with the thinnest substrate in this system: there is no alert route, no escalation ladder, no runbook, no post-mortem template and no improvement record, and the repository's only documentation is a ten-byte `README.md` (`# PIT_7651`). What follows states that absence, then specifies the minimum process the observable signals can support, marking every proposed element as such. Two structural facts shape all of it: the only detector available is outside the process (Section 6.5.2.4), and the only durable evidence an incident leaves is container log output plus the current state of `shop.db`.

#### 6.5.4.1 Alert Routing

**No signal is routed anywhere.** There is no receiver, no webhook, no notification channel, no ticket integration and no severity taxonomy in the tree or in either commit. Each signal's actual fate is stated below, because an operator needs to know what happens to a failure without a routing layer: it is written and forgotten.

**Table 6.5.4.1-1 — Fate of each signal without a routing layer**

| Signal | Destination as built | Who is notified | Delay |
|---|---|---|---|
| Access line | stdout, captured by the platform's log driver | Nobody — stored only | Indefinite, until someone reads the log store |
| Traceback | stderr, same log driver | Nobody | Indefinite |
| Probe failure | The probe's own platform, which the repository does not configure | Nobody, unless a rule is added | Never, until configured |
| User-visible failure | An HTTP status the caller sees; a `500` body carries no detail | Only the caller | Immediate to that caller, invisible to the operator |
| Policy violation (Section 6.4) | Nowhere | Nobody | Never |

**Table 6.5.4.1-2 — Proposed alert routing**

| Severity | Route | Owner | Acknowledgement target |
|---|---|---|---|
| P1 — service down or writes failing | Page the on-call engineer immediately, telephone and chat in parallel | On-call engineer | 5 minutes |
| P2 — degraded or at risk (restarts, disk, write contention) | Chat channel plus a ticket | On-call engineer in business hours, next hour outside | 30 minutes |
| P3 — informational (login failure rate, single-source bursts) | Daily digest and a backlog ticket | Service owner | 1 business day |

**The routing rule that matters most is the one that cannot be written in code:** because every detector sits outside the process, an alert route is a platform configuration change, and a deployment of this service that does not configure one has no incident-detection capability regardless of what the application does. In practice today the most reliable detector is a user reporting a failure, since a `500` reaches the caller in 21 bytes and reaches nobody else.

#### 6.5.4.2 Escalation Procedures

**No escalation path, contact list, ownership record or service catalogue entry exists.** There is no `CODEOWNERS`, no `MAINTAINERS`, no `SECURITY.md`, no licence file and no issue template; the two commits (`Initial commit` and `Add files via upload`, both on 2026-11-26) name no process. Escalation therefore cannot begin, because there is no first responder to fail to respond.

**Table 6.5.4.2-1 — Escalation ladder (proposed)**

| Level | Trigger | Holder of the role | Time bound |
|---|---|---|---|
| L1 — on-call engineer | A P1 or P2 alert fires | Engineer with platform and database access | Acknowledge in 5 minutes for P1, 30 for P2 |
| L2 — service owner | No acknowledgement in 15 minutes, or no fix in 60 minutes | Owner of `app.py` and the schema | Engage within 30 minutes |
| L3 — platform owner | Cause is host, volume, network or orchestrator | Infrastructure owner | Engage within 1 hour |
| L4 — dependency owner | Cause is in a pinned dependency or the base image | Maintainer of the dependency upgrade | Engage within 1 business day |

**Table 6.5.4.2-2 — Prerequisites for escalation that do not exist**

| Prerequisite | Status in repository | Consequence |
|---|---|---|
| Named service owner | Absent — no ownership file in history | No L1 or L2 candidate exists to escalate to |
| Contact roster and out-of-hours path | Absent | An alert cannot reach a person |
| Severity definitions agreed with stakeholders | Absent | Every severity in this section is a proposal |
| Access inventory (who can read logs, `shop.db`, the host) | Absent | Restore and forensic steps may be blocked at the moment they are needed |

#### 6.5.4.3 Runbooks

**No runbook exists, and no operational instruction of any kind appears in the repository.** The four procedures below are therefore written from the failure modes that were reproduced during this documentation, and each uses only surfaces the system itself provides — an HTTP probe, the two log streams and the store file — so that no step depends on tooling the tree does not contain.

**Table 6.5.4.3-1 — Runbook inventory for observed failure modes**

| Failure mode | Detection signal | First action | Verification |
|---|---|---|---|
| Writes failing with `database is locked` | `5xx` on `POST /users`, `/products`, `/orders`; traceback `sqlite3.OperationalError` | Confirm no second process or tool holds the file; check the volume's health; restart the process | `POST /products` returns `201`; retry the failed request only if idempotency is acceptable |
| Process gone or wedged | Liveness probe fails three times; no access lines for 5 minutes | Inspect restart count and last stderr lines; restart the container | `/health` returns `200` **and** `GET /products` returns `200` |
| Store empty or missing after a restart | Catalogue read returns `[]`; `shop.db` absent or 0 bytes at start-up | Check whether the volume is mounted; restore the last copy of `shop.db`; restart after placing it | Row counts match the last known totals; probe the read path |
| Login latency climbing | Credential probe duration rises; CPU saturated; queueing visible as latency, not errors | Confirm credential concurrency against the 40-token pool; shed load at the edge | Credential probe returns to the measured 20 ms baseline |
| Traceback flood | stderr volume rising with `Exception in ASGI application` | Capture the tracebacks **before** retention discards them; treat the content as personal data | New alerts absent for one full probe interval |

**Three steps in those runbooks carry a verification detail that was established by measurement rather than assumed.** Restoring `shop.db` under a live process does not work: reads continue to return the pre-replacement data through the pooled connection while writes fail, so the process must be restarted after the file is placed (Section 5.4.6). A restart without a mounted volume re-creates an empty schema at import (`Base.metadata.create_all` at `app.py:11`), so restart is a data-loss operation unless the volume is present. And `/health` cannot gate any of these steps, because it answered `200` throughout a store failure; verification must include a data-plane request.

#### 6.5.4.4 Post-Mortem Processes

**No template, review, timeline reconstruction or blameless-review practice exists**, and no artefact supports one. The table records what an investigator would actually have, which is the practical constraint on any post-mortem of this service.

**Table 6.5.4.4-1 — Forensic artefacts available after an incident**

| Artefact | Retained by | Contains | Limits |
|---|---|---|---|
| Access lines | Platform log store, for the platform's retention window | Timestamp, client socket, method, path, status | No duration, size, request id or user, so requests cannot be correlated or attributed |
| Tracebacks | Same store, stderr stream | Stack, SQL statement, bound parameter values | Personal data and password verifiers; no request identifier linking it to a line |
| Store state in `shop.db` | The volume | Current rows in `users`, `products`, `orders` | No timestamp on any row, so the data cannot be sequenced or aged |
| Code history | Git — two commits, zero tags | What the code contained, and when it was uploaded | No deploy record, so no way to tie a change to an incident |
| Container lifecycle events | Platform | Start, stop and restart times | No cause, no preceding request, no configuration snapshot |

**Table 6.5.4.4-2 — Post-mortem questions and whether they can be answered**

| Question | Answerable today | What would be needed |
|---|---|---|
| When did the failure begin? | Yes, within log retention | Nothing further for the start time |
| Which requests failed? | Partially — status lines only, unattributable to a path of cause | A duration field and a correlation id in the log |
| Which users or orders were affected? | No | User attribution in a log line and a timestamp on the rows |
| What changed beforehand? | No | A deployment record or a version stamp in the process output |
| How many attempts failed before success? | No | A request identifier, because retries are indistinguishable |

**The recommendation that follows from that table is narrow and cheap.** A post-mortem for this service can currently establish *when* something broke and *what status* it produced, and nothing else. Adding a request identifier to the log line and a `created_at` column to each table would lift it to "which records were affected and in what order" — the two changes with the highest forensic return in the whole system.

#### 6.5.4.5 Improvement Tracking

**Nothing tracks improvement: there is no issue tracker export, no backlog, no changelog, no release note, no version tag (zero tags), no deployment record and no defect convention in the code.** A search of all twelve files for `TODO`, `FIXME`, `XXX` and `HACK` returns nothing, so even the informal in-code marker that a small project usually carries is absent. The only version artefact the system has is the literal `version="1.0.0"` passed to `FastAPI(...)` at `app.py:12`, which is not surfaced in any log line, header or health response and therefore cannot be used to confirm what is running.

**Table 6.5.4.5-1 — Improvement-tracking artefacts and their status**

| Artefact | Present | Effect while absent |
|---|---|---|
| Defect or task backlog | No | Findings have no home and are re-discovered rather than fixed |
| Changelog or release notes | No — `README.md` is ten bytes | Nobody can tell what a version contains |
| Version tags or deployment record | No — zero tags, two commits | A running instance cannot be matched to a commit |
| Error-budget or SLO review cadence | No | Reliability decisions have no evidence base |
| Known-issues list for operators | No | The liveness-versus-readiness gap must be rediscovered by each operator |

**The vehicle for tracking improvement already exists in this specification**, and using it is cheaper than building a new process: the gap register in Section 6.4.5.6 ranks the security and platform gaps by exposure, and the limits in Tables 6.5.2.1-2 and 6.5.3.5-1 give the observability side the same treatment. Each entry is small and independently verifiable — a `duration` and `request_id` field on the access line, a `created_at` column on the three tables, a `/metrics` route with the four metrics of Table 6.5.2.1-3, and a `HEALTHCHECK` in the image — and each closes a gap this section has named with evidence rather than with opinion. The improvement loop such an operator would run is therefore: detect with an external probe and parsed access lines, record the finding in the gap register, make one small code or schema change, and verify it against the measured baselines in Table 6.5.3.2-1, which give the system its only current definition of "no worse than before".


### 6.5.5 Required Diagrams

Three diagrams are required of this section and all three serve the same purpose: they show where a signal originates, how far it travels, and exactly where the chain stops. Because the stopping point is the finding, each diagram renders the missing components as named nodes rather than omitting them — a reader can see that the application emits two streams and nothing else, that the evaluator and the route are platform configuration, and that the dashboards can only display what an external parser can recover.

**Table 6.5.5-1 — Figure index**

| Figure | Question it answers | Where the chain stops | Referenced from |
|---|---|---|---|
| Figure 6.5.5-1 | What emits a signal, what consumes it, and what separates them | At the container boundary — no consumer exists inside it | 6.5.1, 6.5.2.1, 6.5.2.2 |
| Figure 6.5.5-2 | How a failure becomes a page, and what is skipped on the way | At rule evaluation, which lives entirely outside the repository | 6.5.2.4, 6.5.4.1, 6.5.4.2 |
| Figure 6.5.5-3 | Which panels the available signals can fill, and which they cannot | At latency, saturation and business-rate panels, which have no source | 6.5.2.5, 6.5.3.2, 6.5.3.3 |

#### 6.5.5.1 Monitoring Architecture

The process boundary is the whole architectural story: inside it are eight routes, one SQLite file and uvicorn's two stream handlers; outside it are every collector, evaluator and viewer that a monitoring architecture would normally contain. The diagram draws both sides and marks the two edges that matter — access records leave on stdout, exception records on stderr, so a driver that captures only stdout loses every traceback.

```mermaid
flowchart LR
    subgraph Proc["Application process — python:3.12-slim, one uvicorn worker"]
        Router["FastAPI router<br/>8 routes, empty middleware stack"]
        Health["GET /health<br/>handlers health, constant body"]
        Data["GET /products and the write routes<br/>Depends get_db"]
        Store[("shop.db<br/>SQLite, journal_mode delete")]
        AccessLog["uvicorn.access handler<br/>access formatter"]
        ErrorLog["uvicorn.error handler<br/>default formatter"]
    end
    subgraph Plat["Platform — configured outside the repository"]
        Driver["Container log driver<br/>must capture stdout and stderr"]
        LogStore[("Log store<br/>retention equals platform policy")]
        Prober["External prober<br/>liveness and readiness"]
        Rules["Alert rules<br/>evaluation only, no rule shipped"]
    end
    subgraph Ops["Operator"]
        Dash["Dashboards A, B and C<br/>Section 6.5.2.5"]
        OnCall["On-call engineer<br/>Section 6.5.4.2"]
    end
    Router --> Health
    Router --> Data
    Data --> Store
    Router --> AccessLog
    Data -->|"unhandled exception, 113 lines"| ErrorLog
    AccessLog -->|"stdout, one line per request"| Driver
    ErrorLog -->|"stderr, traceback with SQL parameters"| Driver
    Driver --> LogStore
    Health -->|"probe every 30 s"| Prober
    Data -->|"probe every 30 s"| Prober
    Prober --> Rules
    LogStore --> Rules
    LogStore --> Dash
    Prober --> Dash
    Store -.->|"file size and row counts"| Dash
    Rules -->|"P1 page"| OnCall
```

*Figure 6.5.5-1 — Monitoring architecture. Nothing inside the process collects, aggregates, evaluates or displays; the only two egress paths are uvicorn's handlers, and the dotted edge from the store is the filesystem read a capacity dashboard would need. The alert-rule node is drawn even though no rule exists, because that absence is the architectural fact.*

#### 6.5.5.2 Alert Flow

The flow below follows a failure from the moment it occurs to the moment a human acts, and it marks the two points where the chain breaks in the system as built: rule evaluation has no rules, and routing has no receiver or roster. The upper branch is what exists; the lower branch is the silence that a missing rule produces, which is indistinguishable from health.

```mermaid
flowchart TD
    Sig(["Failure occurs in the process"]) --> Emit{"What the system emits"}
    Emit -->|"every request"| AccessLine["Access line on stdout<br/>method, path, status"]
    Emit -->|"unhandled exception"| Trace["Traceback on stderr<br/>SQL statement and bound parameters"]
    Emit -->|"nothing else"| NoSignal["No metric, no span, no event"]
    AccessLine --> Collect["Platform log driver"]
    Trace --> Collect
    Collect --> LogStore[("Log store<br/>no rotation or retention in the repository")]
    LogStore --> Parse["Parser derives request rate<br/>and status mix"]
    Probe["External prober<br/>liveness and readiness"] --> Eval{"Alert rule evaluation<br/>no rule shipped"}
    Parse --> Eval
    Eval -->|"rule fires"| Sev{"Assigned severity"}
    Eval -->|"no rule configured"| Silent["Silence<br/>indistinguishable from health"]
    NoSignal --> Silent
    Sev -->|"P1"| Page["Page on-call<br/>acknowledge in 5 minutes"]
    Sev -->|"P2"| Ticket["Channel plus ticket<br/>acknowledge in 30 minutes"]
    Sev -->|"P3"| Digest["Daily digest<br/>triage in 1 business day"]
    Page --> Respond["Respond with Table 6.5.4.3-1 runbook"]
    Ticket --> Respond
    Digest --> Respond
    Respond --> Verify{"Data-plane request succeeds"}
    Verify -->|"no"| Escalate["Escalate L2 then L3<br/>Table 6.5.4.2-1"]
    Escalate --> Respond
    Verify -->|"yes"| Record["Record in the gap register<br/>Section 6.5.4.5"]
    Silent --> Record
```

*Figure 6.5.5-2 — Alert flow. Every node after the log store and the prober is proposed process rather than implemented behaviour; the `Silent` branch is what the repository produces today for every condition, including the store failure that returned `500` on writes while `/health` returned `200`.*

#### 6.5.5.3 Dashboard Layouts

The three layouts below place the panels specified in Tables 6.5.2.5-1 to 6.5.2.5-3 in the order an operator would read them, most urgent first. No latency, saturation or business-rate panel appears, because no source for one exists; adding such a panel to these layouts without the instrumentation proposed in Table 6.5.2.1-3 would display a fabricated series.

```mermaid
flowchart TB
    subgraph DashA["Dashboard A — availability and error budget"]
        A1["Row 1 left: liveness success ratio<br/>single stat over 24 hours"]
        A2["Row 1 right: data-plane success ratio<br/>single stat over 24 hours"]
        A3["Row 2: error ratio time series<br/>threshold line at 5 percent"]
        A4["Row 3: status mix<br/>stacked bars per 5 minutes"]
        A1 --- A2
        A2 --- A3
        A3 --- A4
    end
    subgraph DashB["Dashboard B — request flow and traffic shape"]
        B1["Row 1: request rate per route template<br/>one series per path"]
        B2["Row 2: read versus write mix<br/>stacked area"]
        B3["Row 3 left: credential traffic volume<br/>with its 401 share"]
        B4["Row 3 right: distinct client addresses<br/>warn on single-source collapse"]
        B1 --- B2
        B2 --- B3
        B3 --- B4
    end
    subgraph DashC["Dashboard C — capacity and data plane"]
        C1["Row 1 left: store size in bytes<br/>with volume free space"]
        C2["Row 1 right: row counts<br/>users, products, orders"]
        C3["Row 2: probe duration for /products<br/>the only latency proxy"]
        C4["Row 3: container restarts<br/>event overlay"]
        C1 --- C2
        C2 --- C3
        C3 --- C4
    end
    DashA --> DashB
    DashB --> DashC
```

*Figure 6.5.5-3 — Dashboard layouts. Dashboard A answers whether the service is up and within its error budget, B answers what traffic it is serving, and C answers how close it is to the limits in Table 6.5.3.5-1; the three are ordered so that a reader moves from the most urgent question to the slowest-moving one.*

**Two constraints apply to all three layouts.** Every panel sourced from parsed logs inherits the platform's log retention, so no layout can show a window longer than the log store keeps. And no panel may chart traceback text: the stderr stream carries names, email addresses and password verifiers on the unhandled-exception path (Section 6.4.3.5), so a dashboard over that stream must aggregate its line count and never its content.


### 6.5.6 References

Every claim in this section was observed directly from the twelve tracked files or measured against an unmodified copy of the repository running its own pinned dependency set (`fastapi==0.115.12`, `uvicorn==0.34.0`, `sqlalchemy==2.0.38`, `pydantic==2.10.6`) in an isolated virtual environment outside the checkout. Nothing in the repository was modified.

Repository files cited as evidence:

- `app.py` — the whole application surface. `GET /health` returning the constant `{"status": "ok"}` with no session (`app.py:20-22`); the eight route decorators (`app.py:16`, `20`, `24`, `32`, `39`, `43`, `49`, `60`); the write handlers whose commits produce the `500` path (`app.py:24-30`, `43-47`, `49-58`); the unbounded catalogue read (`app.py:39-41`); the single-record read used as a readiness candidate (`app.py:60-64`); `FastAPI(title="Shop Demo API", version="1.0.0")` constructed without `docs_url`, `openapi_url`, middleware or exception handler (`app.py:12`), which is the basis of the empty instrumentation hook and of `app_info`; and the import-time `Base.metadata.create_all` that doubles as a startup gate (`app.py:11`).
- `database.py` — the engine and session wiring: `create_engine("sqlite:///./shop.db", connect_args={"check_same_thread": False})` with `echo` unset (`database.py:4`), the `sessionmaker` (`database.py:5`) and the request-scoped `get_db` generator (`database.py:8-13`). Source of the observed `QueuePool` limits (5 retained, 10 overflow, 30 s timeout), of the working-directory-dependent store path, and of the absence of SQL logging.
- `models.py` — the three tables and their columns (`models.py:4-24`), cited for the finding that no table carries a date or timestamp column, that `stock` is stored but never read on the order path, and that `orders` has no idempotency key.
- `security.py` — `hash_password` and `verify_password` (`security.py:3-14`), the source of the measured 20.16 ms derivation and 20.15 ms verification medians that drive the credential latency ratio and the CPU capacity ceiling.
- `Dockerfile` — the seven instructions (`Dockerfile:1-7`), cited for the absence of `HEALTHCHECK`, `--log-config`, `--workers`, `USER` and TLS flags, and for the single foreground process in `CMD`.
- `requirements.txt` — the seven exact pins (`requirements.txt:1-7`), the evidence that no metrics, tracing, logging, alerting or APM library is installed and that `httpx` exists only as the test transport.
- `static/app.js` — the browser client that fetches `/products` same-origin and sends no trace or correlation header (`static/app.js:1-9`).
- `templates/index.html` — the four-line landing page with a `#load` button and a `#output` panel (`templates/index.html:1-4`), cited to show that no operational status page or dashboard exists in the application.
- `tests/test_api.py` — `test_health` asserting exact equality with `{"status": "ok"}` (`tests/test_api.py:6-7`), which fixes the liveness body as a contract any probe must match, plus the `422` validation test.
- `tests/test_e2e.py` — the register, login, product, order and read-back sequence (`tests/test_e2e.py:7-19`), cited as the only end-to-end exercise of the request path and as evidence that no monitoring behaviour is asserted anywhere.
- `README.md` — ten bytes, `# PIT_7651`, cited as evidence that no operational or incident documentation exists.
- `static/`, `templates/`, `tests/` — the three folders in the tree; between them they hold the browser surface and the entire test suite, and none contains a dashboard, runbook, alert rule or configuration file.
- repository root (`""`) — searched exhaustively for `.blitzyignore`, CI, Kubernetes, Compose, Terraform, logging configuration, dashboard exports, runbooks and alert definitions. No `.blitzyignore` exists; the tree holds twelve files; no monitoring artefact exists on any of the four refs (`origin/main`, `origin/2611_01`, `origin/0112_01`, local `0112_01`), which all list the same twelve paths; `git log --all --diff-filter=D` shows no file was ever deleted; there are zero tags and two commits.

Specification sections relied on rather than re-derived here:

- Section 5.4.1 — the two runtime-supplied signals and the liveness-versus-readiness gap, extended here with probe configuration, thresholds and runbook steps.
- Section 5.4.2 — the log-class table, the stdout/stderr split and the traceback's bound-parameter exposure, extended here with aggregation requirements and redaction constraints.
- Section 5.4.5 — the performance envelope (40 AnyIO tokens, one SQLite writer, `busy_timeout` 5000 ms), used as the basis of the capacity tables in 6.5.3.5.
- Section 5.4.6 — the recovery findings that a restored `shop.db` needs a restart and that a restart without a volume re-creates an empty schema, both used in 6.5.4.3.
- Section 5.5.1 — assumption A-6, that TLS termination and edge controls are supplied outside the repository, cited in 6.5.1.
- Section 6.4.3.5 — the audit-logging absence and the credential and personal data carried by tracebacks, cited wherever log aggregation or dashboard content is constrained.
- Table 6.4.5-6 — the security and platform gap register, adopted in 6.5.4.5 as the existing vehicle for tracking observability improvements and cited there as the gap register of Section 6.4.5.

External sources used for framework defaults, not for repository behaviour:

- [web] uvicorn 0.34.0 `uvicorn/config.py` and `uvicorn/logging.py` (0.34.0-tagged source) — the `LOGGING_CONFIG` that installs the `uvicorn`, `uvicorn.error` and `uvicorn.access` loggers, the stderr destination for server and error records, the stdout destination for access records, and the access format `%(levelprefix)s %(client_addr)s - "%(request_line)s" %(status_code)s`, all confirmed by the measured output in 6.5.2.2.
- [web] uvicorn 0.34.0 lifespan handler — the `Waiting for application startup.` and `Application startup complete.` lines emitted on `uvicorn.error` without any application logging configuration.
- [web] FastAPI 0.115.12 `fastapi/applications.py` — the default `docs_url="/docs"`, `redoc_url="/redoc"` and `openapi_url="/openapi.json"`, cited for the interface-contract row of Table 6.5.1-2.
- [web] SQLAlchemy 2.0 SQLite dialect and connection-pooling documentation — that a file-based SQLite engine uses `QueuePool` with `pool_size` 5, `max_overflow` 10 and a 30 s checkout timeout, and that `echo=False` is the default, which together establish that no SQL or pool event reaches any log.


## 6.6 Testing Strategy

### 6.6.1 Applicability Assessment and Baseline Test Inventory

**A comprehensive, multi-layer testing programme is not applicable to this system.** The repository is one FastAPI application of 65 lines with eight routes (`app.py:16-64`), three tables (`models.py:4-24`), one 4-line Jinja2 template (`templates/index.html`) and one 9-line browser script (`static/app.js`); it runs as a single process with no peers, opens no outbound connection, and has no CI pipeline to run a pipeline-shaped test strategy. There is no service contract to verify between deployables (Section 6.1.1), no external dependency to stub, and no browser application to drive.

What *is* applicable — and what the rest of this section documents in full — is the pytest baseline the repository actually ships, the exact behaviour it does and does not assert, and the concrete gaps between that baseline and a defensible quality gate for this code. Every figure below was taken from a copy of this repository running its own pinned dependency set; the working tree was not modified.

**Table 6.6.1-1 — What the repository ships for testing**

| Artifact | Location | Observed state |
|---|---|---|
| Test runner | `requirements.txt:6` | `pytest==8.3.4`, exact pin, no plugin pinned alongside it |
| Test HTTP client | `requirements.txt:7` | `httpx==0.28.1`; imported only by Starlette's `TestClient` (`starlette/testclient.py:30`), never by application code |
| Test package | `tests/` | Flat: two modules, no `__init__.py`, no `conftest.py`, no fixtures, no markers |
| Test modules | `tests/test_api.py` (11 lines), `tests/test_e2e.py` (19 lines) | Three test functions in total |
| Test configuration | — | None: no `pytest.ini`, `pyproject.toml`, `setup.cfg`, `tox.ini`, `noxfile.py` or `.coveragerc` |
| CI pipeline | — | None: no `.github/`, `.gitlab-ci.yml`, `Jenkinsfile`, `.circleci/` or Azure pipeline |
| Coverage tooling | — | None: `pytest-cov` is absent from `requirements.txt` |
| Load or performance tooling | — | None: no Locust, k6 or `pytest-benchmark` |
| Browser automation | — | None: no Playwright, Cypress or Selenium, and no `package.json` in the tree |
| Suite documentation | `README.md` | A single line, `# PIT_7651`; no invocation instructions |

**Table 6.6.1-2 — Current test inventory (3 tests)**

| Node ID | Assertion | Behaviour it covers |
|---|---|---|
| `tests/test_api.py::test_health` | Body equals `{"status": "ok"}` | The constant liveness route (`app.py:20-22`); no store access |
| `tests/test_api.py::test_product_validation` | `422` for `price: -1` | The `gt=0` bound in `schemas.py:10` |
| `tests/test_e2e.py::test_customer_purchase_workflow` | Six requests; `201`, `200`, `201`, `201`, `200`, and `total == 99.98` | Identity, catalogue and ordering happy path (`tests/test_e2e.py:7-19`) |

Both modules construct a module-level client — `client = TestClient(app)` at `tests/test_api.py:4` and `tests/test_e2e.py:5` — so all three tests dispatch in process through the ASGI callable, never over a socket.

**Table 6.6.1-3 — Verified execution behaviour**

| Invocation | Observed result |
|---|---|
| `python -m pytest -v` from the repository root | `3 passed`, exit 0, 0.41 s, one upstream `DeprecationWarning` (anyio `BlockingPortal` alias, raised at `starlette/testclient.py:37`) |
| Same command run a second time | `3 passed`, exit 0 — repeatable only because the registered email carries a `uuid4` fragment (`tests/test_e2e.py:8`) |
| `pytest` console script from the repository root | exit 2, `ModuleNotFoundError: No module named 'app'` for both modules |
| `python -m pytest` from the parent directory | exit 2, same import error |

Two distinct constraints produce those failures, and both must be documented for anyone running the suite. First, because `tests/` has no `__init__.py`, pytest's default `prepend` import mode places the `tests/` directory on `sys.path`, not the repository root; only `python -m pytest` puts the current directory — the repository root — there as well. Second, `app.py:13-14` resolve `static` and `templates` relative to the working directory, so importing the module from anywhere else raises `RuntimeError: Directory 'static' does not exist` before a single test is collected. The working invocation is therefore `cd <repository root> && python -m pytest`, and the more obvious `pytest` fails; `README.md` documents neither.

**Table 6.6.1-4 — Coverage baseline, measured with `pytest-cov` against a clean copy**

| Module | Statement coverage | Branch coverage | Behaviour left unexecuted |
|---|---|---|---|
| `app.py` | 93% (54 statements, 4 missed) | 86% | `GET /` (line 18), the `409` raise (27), the `401` raise (36), `GET /products` (41), and the three `404` raises (53, 54, 63) |
| `security.py` | 83% (2 missed) | n/a | The malformed-hash `except (ValueError, TypeError)` branch (`security.py:13-14`) |
| `database.py`, `models.py`, `schemas.py` | 100% | 100% | None by line count — see the caveat below |
| **Total** | **96%** of 135 statements | **92%** | 6 missed lines, 5 partial branches |

`pytest-cov` is not a repository dependency; it was installed in a scratch virtual environment solely to take this measurement, and the numbers describe the suite that exists today.

The `schemas.py` figure must not be read as validation coverage. Every statement in that module executes when the models are imported, so line coverage reaches 100% while only one of the three schemas' bounds is actually asserted — `ProductCreate.price` (`schemas.py:10`). `UserCreate`'s `min_length`/`EmailStr` constraints (`schemas.py:4-6`) and `OrderCreate.quantity`'s `ge=1` (`schemas.py:16`) are exercised by no test, which is why 6.6.2.1 treats constraint coverage as a separate matrix rather than trusting the percentage.

**Table 6.6.1-5 — Disposition of each required testing area**

| Required area | Applicability | Treated in |
|---|---|---|
| Unit testing | Applicable — a runner, a client and three tests exist | 6.6.2.1 |
| Integration testing | Partially — HTTP-contract and SQLite integration exist; no service-to-service integration is possible | 6.6.2.2 |
| End-to-end testing | Partially — one in-process journey; no browser, UI automation or performance tooling | 6.6.2.3 |
| Test automation | Not applicable as built — no pipeline, triggers, parallelism or machine-readable reporting | 6.6.5 |
| Quality metrics | Not applicable as built — no coverage gate, thresholds or documentation; the measured baseline stands in | 6.6.6 |
| Security testing | Not applicable as built — no test targets credential handling, authorisation or input abuse; requirements given | 6.6.2.1, 6.6.6 |

Security deserves one explicit finding up front because it is the largest single gap: `security.py` holds the only security-relevant code in the system, and no test addresses either its malformed-hash branch or the credential-storage format it defines (`salt_hex$digest_hex`, `security.py:6`). Authentication itself is unverified — `POST /login` returns a `200` for a correct password, but no test asserts the `401` that a wrong password produces, and no route in the system checks a session or token, so there is no authorisation boundary to test (Section 6.4).


### 6.6.2 Testing Approach

The approach is thin by design and consistent with the stack: one Python test runner, one in-process HTTP transport, real cogs everywhere else. What follows separates the three layers the prompt asks about, and for each states what exists, what it verifies, and what the code would need to verify more. Every recommended pattern is marked as absent from the repository, and each was checked to work against this code before being written down.

#### 6.6.2.1 Unit Testing

**Frameworks and tools.** Six components participate, and only two of them are test-specific.

**Table 6.6.2-1 — Test tooling in use**

| Tool | Version | Role in this suite | Evidence |
|---|---|---|---|
| pytest | 8.3.4 | Collection, fixture machinery (unused), assertion rewriting, terminal reporting, exit codes | `requirements.txt:6` |
| Starlette `TestClient` | Bundled with FastAPI 0.115.12 | Builds an in-process ASGI transport, so a test call is a function call, not a socket round-trip | `tests/test_api.py:1-4`, `tests/test_e2e.py:2-5` |
| httpx | 0.28.1 | The HTTP implementation the `TestClient` drives; imported only inside Starlette (`starlette/testclient.py:30`) | `requirements.txt:7` |
| Pydantic | 2.10.6 | The validation under test on every `422` assertion | `schemas.py:1-16` |
| SQLAlchemy | 2.0.38 | Session and ORM layer under test; its engine creates the store at import | `database.py:4-13`, `app.py:11` |
| CPython | 3.12 | Runtime for the suite, matching the image base `python:3.12-slim` | `Dockerfile:1` |

**Test organization structure.** Two flat modules under one directory, no package markers, no shared fixtures, and a client object constructed at import time in each module:

```text
tests/
├── test_api.py   # 2 tests: liveness and one validation bound
└── test_e2e.py   # 1 test: the six-request purchase journey
```

**Table 6.6.2-2 — Organization conventions observed**

| Element | Observed | Assessment |
|---|---|---|
| Directory depth | One level, `tests/`, no sub-packages | Adequate for eight routes; a `unit/` and `integration/` split would carry no information at this size |
| Module naming | `test_api.py` for route-level checks, `test_e2e.py` for the journey | `test_e2e.py` is a misnomer: it uses the same in-process `TestClient` as `test_api.py` and touches no browser and no server |
| Shared setup | None; each module builds its own module-level `client` | A single `conftest.py` fixture would remove the duplication and supply isolation (see below) |
| Fixtures, classes, markers, parametrization | All absent — plain module-level functions | Every test is a function; pytest's parametrize would collapse the validation matrix in 6.6.2.1 |
| Collection outcome | Exactly three node IDs, as recorded in `.pytest_cache/v/cache/nodeids` | Confirms nothing is skipped, xfailed or conditionally collected |

**Mocking strategy: none, and that is the design.** Every collaborator a test touches is the production implementation. No `unittest.mock`, `monkeypatch`, `responses` or `vcr` import exists anywhere in the tree.

**Table 6.6.2-3 — What is real in every test today**

| Collaborator | Test double | Consequence for the suite |
|---|---|---|
| SQLite store | None — the real `sqlite:///./shop.db` from `database.py:4` | Tests write to a persistent file in the working directory; rows survive the run and accumulate across runs |
| Credential derivation | None — real PBKDF2-HMAC-SHA256 at 120 000 iterations (`security.py:5`, `11`) | Costs roughly 19.3 ms per call (Section 6.1.3.4); the journey test pays it twice |
| Request validation | None — real Pydantic models | `422` assertions test the actual contract, not a stub of it |
| Template engine | Real `Jinja2Templates` (`app.py:14`) | Instantiated at import, never exercised, because no test requests `GET /` |
| Clock and randomness | Real | The only non-determinism in the suite, confined to the `uuid4` email and the salt in `hash_password` |

The code exposes exactly one seam that mocking would use, and the suite does not use it: six handlers declare `db: Session = Depends(get_db)` (`app.py:25`, `33`, `40`, `44`, `50`, `61`), so FastAPI's `app.dependency_overrides` can substitute an isolated session. That substitution was verified against this application — an in-memory engine held open by `StaticPool`, `Base.metadata.create_all` against it, and the override installed — producing a `201` on first registration and the correct `409` on the duplicate, with `shop.db` untouched. The pattern a `conftest.py` would carry:

```python
engine = create_engine("sqlite://", connect_args={"check_same_thread": False}, poolclass=StaticPool)
app.dependency_overrides[database.get_db] = lambda: iter([TestingSession()])
```

**Code coverage requirements: none are declared.** No `pytest-cov`, no `.coveragerc`, no `--cov` argument, no threshold in any file. The measured baseline is in Table 6.6.1-4, and the more useful view for this code is per constraint and per branch rather than per file:

**Table 6.6.2-4 — Constraint-level test matrix**

| Constraint | Source | Asserted | Note |
|---|---|---|---|
| `ProductCreate.price > 0` | `schemas.py:10` | Yes | The only negative assertion in the suite (`tests/test_api.py:9-11`) |
| `UserCreate.name` length 2–80 | `schemas.py:4` | No | Only valid values pass through the journey test |
| `UserCreate.email` format | `schemas.py:5` | No | `EmailStr` rejection is unverified |
| `UserCreate.password` length 8–128 | `schemas.py:6` | No | The valid-path literal `StrongPass123` satisfies the bound but never tests it |
| `OrderCreate.quantity >= 1` | `schemas.py:16` | No | Zero and negative quantities are unverified |
| `users.email` uniqueness | `app.py:26-27` | No | The sequential `409` was verified by hand, not by a test |
| Credential mismatch | `app.py:35-36` | No | The `401` path is unexercised |
| Missing `user_id` / `product_id` | `app.py:53-54` | No | Both `404`s are unexercised |
| Missing order | `app.py:63` | No | Unexercised |
| Malformed stored hash | `security.py:13-14` | No | The only defensive branch in `security.py` |

Two behavioural gaps in that matrix are worth naming precisely, because each is a bug waiting to be found by a user rather than a test. `POST /login` reuses `UserCreate` (`app.py:33`), so the schema demands a `name` field at sign-in; a login body without it returns `422`, verified. And concurrent duplicate registration is still unhandled: eight simultaneous `POST /users` requests carrying one email produced one `201` and seven `IntegrityError` raises inside the `TestClient`, the in-process form of the seven `500`s recorded in Section 6.1.4.1. Neither condition has a regression test, and both are one function away from one:

```python
def test_duplicate_email_sequential_returns_409(client): ...
def test_concurrent_duplicate_email_returns_409_not_500(client): ...
def test_verify_password_rejects_malformed_hash(): ...
```

**Test naming conventions.** Modules are `test_*.py` and functions `test_*`, giving node IDs of the form `tests/test_api.py::test_health`. No class grouping, no `test_` duplication inside names, and no naming convention that distinguishes the validation test from the journey test beyond its module. A convention that would scale past three tests — `test_<route or function>_<condition>_<expected>` — reads directly from the matrix above: `test_create_user_duplicate_email_returns_409`, `test_get_order_missing_id_returns_404`, `test_verify_password_malformed_hash_returns_false`.

**Test data management.** All data is inline literals inside the test functions; there are no factories, no seed fixtures, no JSON fixtures and no database snapshots.

**Table 6.6.2-5 — Test data in use and its lifecycle**

| Data | Defined at | Lifecycle |
|---|---|---|
| Email `buyer-<uuid4 hex[:8]>@example.com` | `tests/test_e2e.py:8` | Unique per run — the only isolation mechanism in the suite |
| Password `StrongPass123` (13 characters) | `tests/test_e2e.py:9` | Satisfies `schemas.py:6`; a valid-path value, never a boundary value |
| Product `Test Keyboard`, price 49.99, stock 10 | `tests/test_e2e.py:14` | New row per run; the suite never removes it |
| Order quantity 2, asserted total 99.98 | `tests/test_e2e.py:16-18` | Exercises server-side rounding at `app.py:56` |
| User, product and order rows | `shop.db` in the working directory | Persist after the run; every execution adds three rows and one product to the catalogue |

The accumulation is observable: importing `app.py` runs `Base.metadata.create_all` (`app.py:11`) against a relative URL (`database.py:4`), so a test run creates a 32 KB `shop.db` in the repository root if none exists and appends to it if one does. A manual `POST /products` between two suite runs measurably changed `GET /products` from one row to two. Teardown that would contain this — a `tmp_path`-backed URL, a transaction rollback per test, or the in-memory override above — exists in none of the three tests.


#### 6.6.2.2 Integration Testing

Two boundaries can be integrated against in this system, and both are already crossed by the existing tests: the HTTP contract in front of the ASGI application, and the SQLAlchemy session in front of the SQLite file. There is no third. Section 6.1.2.2 records that no module opens a socket, so there is no service-to-service surface for an integration suite to cover, and no consumer contract to verify.

**Service integration test approach.** Integration testing here means asserting that the route, the schemas, the session dependency and the ORM agree about the same request — which is precisely what a `TestClient` call proves, since it traverses the full application stack in process.

**Table 6.6.2-6 — Integration surface and its current coverage**

| Surface | Exercised by tests | Mechanism | Evidence |
|---|---|---|---|
| HTTP contract to handler | Yes, for five of eight routes | `TestClient` dispatch through the ASGI callable | `tests/test_api.py:1-4`, `tests/test_e2e.py:5` |
| Handler to session to SQLite | Yes, for three write paths and two reads | Real `get_db` generator, real engine, real file | `database.py:8-13`, `app.py:11` |
| Handler to credential functions | Partially | Real `hash_password` and a successful `verify_password` | `app.py:28`, `35` |
| Application to external service | Not applicable — none exists | Zero outbound clients in the tree | No `requests`, `urllib`, `socket`, `httpx` or `aiohttp` import outside Starlette's `TestClient` |
| Application to template engine | No | Real `Jinja2Templates` instantiated, never rendered in a test | `app.py:14`, `18` |

**API testing strategy.** The eight routes are covered unevenly. Table 6.6.2-7 states, per route, what a test asserts today and what the route does that no test observes; the unasserted column was produced by calling each path against this application and recording the real response.

**Table 6.6.2-7 — Route-level API coverage**

| Route and handler | Asserted today | Verified but unasserted behaviour |
|---|---|---|
| `GET /` (`app.py:16-18`) | Nothing | Returns `200` with the rendered `index.html` |
| `GET /health` (`app.py:20-22`) | Body equals `{"status": "ok"}` | — (fully covered; note it does not touch the store) |
| `POST /users` (`app.py:24-30`) | `201` and the returned `id` | Duplicate email returns `409 "Email already registered"`; concurrent duplicates raise unhandled |
| `POST /login` (`app.py:32-37`) | `200` only | Wrong password returns `401 "Invalid credentials"`; a body without `name` returns `422` because the schema is `UserCreate` |
| `GET /products` (`app.py:39-41`) | Nothing | Returns `200` with every row, unpaginated; no test reads the catalogue |
| `POST /products` (`app.py:43-47`) | `422` for `price: -1` | The `201` path is exercised only as a step inside the journey test |
| `POST /orders` (`app.py:49-58`) | `201` and `total == 99.98` | Missing user returns `404 "User not found"`; missing product returns `404 "Product not found"` |
| `GET /orders/{order_id}` (`app.py:60-64`) | `200` for the order just created | Missing order returns `404 "Order not found"` |

The shape of the gap is consistent: every happy path that the journey test walks is asserted, and every branch that a guard or a schema rejection introduces is not. A route-level suite that parametrizes those branches covers the matrix in nine cases without touching production code:

```python
@pytest.mark.parametrize("path,payload,status", [
    ("/users", {"name": "A B", "email": "bad-email", "password": "StrongPass123"}, 422),
    ("/login", {"email": "x@example.com", "password": "WrongPass123"}, 422),  # name required
    ("/orders", {"user_id": 999999, "product_id": 1, "quantity": 1}, 404),
])
```

**Database integration testing.** The store is the same in tests as in production — a file, created on import, with no migration layer.

**Table 6.6.2-8 — Database integration as it stands**

| Aspect | Current behaviour | Consequence for tests |
|---|---|---|
| Store identity | `sqlite:///./shop.db`, relative to the working directory (`database.py:4`) | A test run creates or appends to the developer's file; deleting it is the only reset |
| Schema creation | `Base.metadata.create_all` at import (`app.py:11`) | Any process that imports `app` creates the schema; no test asserts a missing-table failure |
| Migrations | None — no Alembic, no version table | Schema drift cannot be detected by the suite |
| Foreign-key enforcement | Not enforced at runtime (`PRAGMA foreign_keys` observed at `0`, Section 6.1.4.3) | Orphan-order integrity rests on the handler lookups, which have no `404` test |
| Transaction boundaries | One commit per write (`app.py:29`, `46`, `57`); `get_db` closes in `finally` (`database.py:10-13`) | The rollback-on-error path is never asserted |
| Test isolation | None | Row counts grow with every run; assertions survive only because they reference returned IDs |

An isolated database needs no production change: overriding the `get_db` dependency with an in-memory engine bound to `StaticPool` was verified to serve the full write path — registration, duplicate rejection and catalogue read — while leaving `shop.db` untouched. Combined with `Base.metadata.create_all` against a fresh engine per test, that yields the per-test teardown the suite currently lacks.

**External service mocking: not applicable.** There is nothing external to stub. The only non-Python dependency in the request path is the SQLite library, which is embedded, and the only outbound reference in the whole system is the browser-side `fetch("/products")` in `static/app.js:5`, which is same-origin and is not executed by `TestClient`. FastAPI's documentation pages load assets from a CDN (Section 5.1.4), but no test requests `/docs`, so no asset fetch is attempted. If an outbound dependency is added later, the mock belongs at the `httpx` transport level, since `httpx` is already pinned and is the client the test stack already uses.

**Test environment management.** Three environments exist on paper, and only two are usable.

**Table 6.6.2-9 — Test environments**

| Environment | How it is realized | Suitability for the suite |
|---|---|---|
| Developer virtual environment | `pip install -r requirements.txt` under CPython 3.12; verified working with the seven pins | Fully suitable, provided the working directory is the repository root |
| Container image | `python:3.12-slim` with the same `requirements.txt`, so `pytest` and `httpx` are installed in the shipped image (`Dockerfile:4-5`) | Suitable — the image carries its own test tooling, at the cost of shipping it in production (Section 6.1.3.3) |
| CI runner | No pipeline file of any kind exists | Absent — nothing invokes the suite automatically |

No environment variable participates: no module in the tree reads `os.environ` or `getenv`, so the suite cannot be pointed at a different database, a different host or a different iteration count through configuration. Locality is fixed twice over — by the relative SQLite URL (`database.py:4`) and by the relative `static` and `templates` directories (`app.py:13-14`).

**Resource requirements for execution.** The suite needs one CPU, no network, a writable working directory and about 32 KB for the database it creates. Measured cost is 0.41 s for three tests, of which roughly 40 ms is the two PBKDF2 derivations the journey test performs at 120 000 iterations each (`security.py:5`, `11`). Adding the branch-level matrix above would raise the derivation count with each credential test, because the iterations are hard-coded rather than injectable — the reason a real unit test of `hash_password` should assert format and verification behaviour once rather than per route.


#### 6.6.2.3 End-to-End Testing

One end-to-end scenario exists, and it is a genuine journey rather than an alias for a route test: it drives registration, sign-in, product creation, order placement and order retrieval through the public API in the order a customer would, and it asserts the money value the system computes.

**Table 6.6.2-10 — The end-to-end scenario (tests/test_e2e.py:7-19)**

| Step | Request | Assertion |
|---|---|---|
| 1 | `POST /users` with a `uuid4`-suffixed email | `201`, and an `id` is returned |
| 2 | `POST /login` with the same credentials | `200` |
| 3 | `POST /products` `Test Keyboard`, 49.99, stock 10 | `201`, and an `id` is returned |
| 4 | `POST /orders` referencing both IDs, quantity 2 | `201` |
| 5 | Inspect the order body | `total == 99.98`, the server-computed value from `app.py:56` |
| 6 | `GET /orders/{id}` | `200` |

**Scope of that scenario.** Because it runs through `TestClient` (`tests/test_e2e.py:5`), the journey covers everything above the socket and nothing below it: request parsing, validation, the session dependency, ORM mapping, the commit, the serialized response and the status codes are all real, while the ASGI server, the port binding, the `/static` mount and the browser are not exercised at all. It therefore validates the application end to end and the deployment not at all.

**UI automation approach: not applicable as built.** The entire client is one template and one script.

**Table 6.6.2-11 — UI surface and automation status**

| Component | Size | Behaviour | Automation |
|---|---|---|---|
| `templates/index.html` | 4 lines | Renders a heading, a paragraph, a `#load` button and a `#output` block; loads `/static/app.js` | None |
| `static/app.js` | 9 lines | One click listener: `fetch("/products")`, render the JSON into `#output`, or render the error text | None |
| Browser automation stack | — | No Playwright, Cypress or Selenium; no `package.json`; no headless browser in the image | Absent |

Automating that page would add a Node runtime, a browser binary and a test framework to a project whose only client-side behaviour is a single `fetch` and a `textContent` assignment. The proportion is wrong, and the behaviour it would cover — a catalogue read that the API suite already asserts — is already covered one layer down. If the page grows a form, the decision inverts; the two behaviours that would then need a browser to verify are the click handler's success render and its `catch` branch at `static/app.js:8`, neither of which any Python test can reach.

**Test data setup and teardown.** Setup is a single generated value; teardown does not exist.

**Table 6.6.2-12 — Data lifecycle in the journey test**

| Phase | Mechanism | Adequacy |
|---|---|---|
| Setup | `email = f"buyer-{uuid.uuid4().hex[:8]}@example.com"` (`tests/test_e2e.py:8`) | Sufficient to make re-runs pass; insufficient to make them independent — the product name is a fixed literal and each run adds another `Test Keyboard` row |
| Exercise | Six requests against the real store | Faithful to production behaviour |
| Teardown | None | Rows persist in `shop.db`; the catalogue accumulates one product per run, and nothing truncates users or orders |
| Cleanup of the store itself | Manual deletion of `shop.db` | Undocumented in `README.md`, which contains a single line |

A journey suite that could be trusted in a pipeline would need the isolation pattern from 6.6.2.2 — an in-memory engine per test via `app.dependency_overrides[get_db]` — plus a deterministic product fixture, so that a failure identifies a defect rather than the residue of a previous run.

**Performance testing requirements: no tooling and no thresholds, but a measured envelope to write them against.** No load generator, no `pytest-benchmark`, no latency assertion appears anywhere in the tree; the only performance evidence in this specification comes from measurements taken outside it (Section 6.1.3). Those figures are sufficient to define the ceilings a performance test should enforce for a single process:

**Table 6.6.2-13 — Proposed performance thresholds, derived from measured behaviour**

| Route | Proposed p95 ceiling | Basis |
|---|---|---|
| `GET /health` | 25 ms | Measured 13.1 ms at concurrency 20, 2 220 rps (Section 6.1.3.4) |
| `GET /products` | 35 ms for 5 000 rows | Measured 20.1 ms, 1 240 rps; grows linearly with the unpaginated payload |
| `POST /orders` | 900 ms at concurrency 20 | Measured 650.3 ms; the tail is commit serialization, so a tighter ceiling would fail on a busy host |
| `POST /users` | 500 ms at concurrency 20 | Measured 364.7 ms, of which 19.3 ms is the PBKDF2 derivation |

Three properties of these thresholds matter when someone turns them into tests. They are relative, because the credential routes are CPU-bound and the numbers came from a 64-core host. They are concurrency-qualified, because write latency at concurrency 1 says nothing about the plateau near 115 writes per second. And they are single-process, because a second process against the same file measured six times slower (Section 6.1.3.1) and would fail any threshold derived from one.

**Cross-browser testing: not applicable.** No browser is launched by any test, the page uses only `fetch` and `textContent` (`static/app.js:5-8`), and the document declares a viewport meta tag without any feature that diverges across engines (`templates/index.html:2-4`). A browser matrix would test the engines' implementations of two long-standardized APIs against a page that renders one heading, one paragraph and one button. The genuinely browser-dependent risk is absent rather than untested: there is no layout, no CSS, no focus management and no navigation to verify.


### 6.6.3 Test Automation

Nothing in this repository runs a test automatically. The suite is invoked by hand, reports to a terminal, and is not referenced by any build, release or deployment artefact. What follows is the exact automation surface — which is empty — and the smallest set of additions that would make it real, each of which is compatible with the pinned stack.

**Table 6.6.3-1 — Automation surface**

| Automation element | Present | Evidence |
|---|---|---|
| Pipeline definition | No | No `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`, `.circleci/` or Azure pipeline in the tree |
| Task runner | No | No `Makefile`, `tox.ini`, `noxfile.py` or `pyproject.toml` |
| Pre-commit hooks | No | No `.pre-commit-config.yaml`, no `.git/hooks` script in the repository |
| Machine-readable report | No | No `--junit-xml`, no coverage report, no HTML reporter configured |

**CI/CD integration.** The image is already a viable test container, which is the one piece of the pipeline that exists in substance: `Dockerfile:4-5` installs `requirements.txt` into `python:3.12-slim`, and that file includes `pytest` and `httpx` (`requirements.txt:6-7`), so a job can run the suite inside the same image that serves traffic without installing anything.

**Table 6.6.3-2 — What a pipeline would need, and what is already there**

| Stage | Status | Basis |
|---|---|---|
| Dependency install | Available | Seven exact pins in `requirements.txt`; no lock file needed because every pin is exact |
| Test execution | Available, manual | `cd <repo root> && python -m pytest` — the working directory requirement is absolute (`app.py:13-14`) |
| Test isolation | Missing | No `conftest.py`, no database reset, so parallel jobs or repeated runs share and mutate `shop.db` |
| Coverage reporting | Missing | `pytest-cov` is not a dependency and no threshold exists |

A single-job pipeline would be four lines — check out, `pip install -r requirements.txt`, `python -m pytest -q`, publish the exit code — and would immediately catch the regression class the suite already guards. Adding `--junit-xml=report.xml` and `--cov=app --cov=security` needs only the two packages, both of which were verified to install alongside the existing pins without conflict.

**Automated test triggers.** None exists at any tier.

**Table 6.6.3-3 — Triggers and their status**

| Trigger | Status | Consequence |
|---|---|---|
| Commit or pull request | Absent | A change that breaks `GET /health` or the purchase journey reaches the branch unverified |
| Pre-merge gate | Absent | Nothing blocks a merge on a red suite |
| Pre-deployment | Absent | The `Dockerfile` build runs no test step; `COPY . .` (`Dockerfile:5`) ships whatever is in the tree |
| Scheduled run | Absent | No nightly job exists, which matters because the suite's dependence on a persistent `shop.db` means an unattended run would behave differently from a developer's |
| Manual invocation | The only trigger | Verified: `python -m pytest` from the repository root |

**Parallel test execution.** Not configured and not useful. `pytest-xdist` is not installed, no `-n` argument is used, and the three tests run in 0.41 s — parallelizing them would cost more in worker startup than it saves. The reason to keep it that way is structural rather than economic: every test in the suite writes to the same `shop.db` file through the real `get_db` (`database.py:8-13`), and SQLite admits one writer at a time, so parallel workers would contend on the same file the production process contends on. Isolation (6.6.2.2) is the prerequisite for parallelism, not the reverse.

**Test reporting requirements.** The only output is pytest's terminal summary plus the exit code; there is no artefact a dashboard could read.

**Table 6.6.3-4 — Reporting outputs**

| Output | Available | Where it would come from |
|---|---|---|
| Terminal summary and per-test PASSED/FAILED lines | Yes | Default pytest reporter; observed with `-v` |
| Exit code | Yes | `0` for a green run; `2` for a collection error; both measured |
| JUnit XML for a CI UI | No | `--junit-xml=` is a pytest built-in, requiring no new dependency |
| Coverage summary | No | Requires `pytest-cov`; the figures in Table 6.6.1-4 were produced that way in a scratch environment |

**Failed test handling.** The failure semantics are pytest's defaults, and one of them was measured in the field: a collection error exits `2` rather than `1`, which a naive pipeline that only checks `!= 0` handles correctly but a pipeline that greps for `FAILED` does not — the console-script invocation fails at import with no `FAILED` line at all (`ModuleNotFoundError: No module named 'app'`). There is no retry, no rerun-on-failure, no quarantine mechanism and no failure budget: a red test stays red until a human edits it, which is the correct default for a suite with three deterministic tests.

**Flaky test management.** No flake has been observed, and the suite has little room for one: the assertions are on status codes and one computed total, with no timing, ordering or external dependency involved. Three risks exist and each has a specific mitigation.

**Table 6.6.3-5 — Flake risks and mitigations**

| Risk | Current exposure | Mitigation |
|---|---|---|
| Row accumulation in `shop.db` across runs | Real; each run adds a user, a product and an order | Per-test in-memory engine via `app.dependency_overrides[get_db]` |
| `uuid4` collision in the email suffix | 8 hex characters, negligible | Keep; the alternative is a fixture that truncates `users` |
| Concurrent duplicate registration raising instead of returning `409` | Real and reproducible (7 of 8 requests raise) | Fix the handler to translate the integrity error, then assert it in a regression test |

The third row is the important one: a suite that exercised concurrency today would be flaky by construction, because the defect is in the application, not in the test. That is the honest reason no concurrency test exists — and the reason one should be added only together with the fix.


### 6.6.4 Quality Metrics

No quality metric is defined, computed or enforced anywhere in this repository: the only number the suite emits is its exit code. The metrics below therefore come in two columns — what was measured against this code, and what a gate should require — so that the gap is explicit rather than implied.

**Table 6.6.4-1 — Measured baseline versus proposed targets**

| Scope | Measured today | Proposed target | Rationale |
|---|---|---|---|
| Whole suite | 96% statements, 92% branches (Table 6.6.1-4) | Hold statement floor at 95%, raise branch floor to 95% | The existing three tests already clear a statement floor; branch coverage is where the guards live |
| `app.py` handlers | 86% branch; five guards unexecuted | 100% of the seven `raise` sites and the `GET /` render | Each unexecuted line is a client-visible status code (`409`, `401`, three `404`s) |
| `security.py` | 83%; malformed-hash branch unexecuted | 100% statements and branches | It is the only security-relevant module and has 12 statements |
| `schemas.py` constraints | One of nine bounds asserted | Every bound rejected at least once | Line coverage reports 100% here while exercise is near zero (6.6.1) |
| Schema, migration, route inventory | Not measured | A test asserting the eight routes and three tables are present | There is no migration layer, so a silent schema change has no other detector |

**Test success rate requirements.** The suite must be green, and it currently is: three of three pass, exit code `0`, measured repeatedly including from a clean copy with no `shop.db` present. The rate that matters for a gate is not the pass percentage but the failure semantics — a collection error exits `2` and a failed assertion exits `1`, so a gate must treat any non-zero exit as failure rather than counting reported results, because the most likely breakage in this repository (the wrong working directory, or the `pytest` console script) produces zero test results rather than zero passes.

**Performance test thresholds.** No performance test exists, and Section 6.6.2.3 derives the thresholds one would assert from the measurements in Section 6.1.3. For gating purposes the rule matters as much as the number:

**Table 6.6.4-2 — Performance gate shape**

| Gate element | Requirement | Basis |
|---|---|---|
| Metric | p95 latency per route, measured at a stated concurrency | Measured p50 alone hides the commit-serialized tail (Section 6.1.3.4) |
| Comparison | Fail when p95 exceeds the Table 6.6.2-13 ceiling on two consecutive runs | Removes single-run noise without weakening the ceiling |
| Environment | One process, one database file, the pinned dependency set | Any other configuration measures a different system (Section 6.1.3.1) |
| Scope | `GET /health`, `GET /products`, `POST /orders`, `POST /users` | The four routes with measured baselines; the rest are unmeasured |

**Quality gates.** None is configured; the table states the gate a change should have to pass, and how far the repository is from supporting it.

**Table 6.6.4-3 — Proposed gates and current status**

| Gate | Threshold | Current status |
|---|---|---|
| Suite executes | Non-zero test count, exit `0` | Met manually; no trigger exists |
| No unhandled server error on a tested path | No `500` from any asserted route | Unverifiable today — no test asserts a `500`-free path under concurrency, and the duplicate-registration race produces them (Section 6.1.4.1) |
| Coverage floor | 95% statements, 95% branches | 96% / 92% measured, no enforcement |
| Credential safety | No response body contains `password` or `password_hash` | True by inspection (`app.py:30`, `37` return id, name, email and user id only) but asserted by no test |
| Schema stability | The eight routes and three tables exist | No test; nothing else guards it |

**Documentation requirements.** The suite is undocumented, and the omission is costly precisely because the obvious command fails.

**Table 6.6.4-4 — Test documentation status**

| Document | Required content | Status |
|---|---|---|
| `README.md` | How to install, how to run the suite, the working-directory requirement, how to reset state | Absent — the file contains the single line `# PIT_7651` |
| Test configuration | Any deviation from pytest defaults | Nothing to document; no configuration file exists |
| Isolation or fixture convention | How a new test obtains a clean database | Absent — each test currently inherits whatever `shop.db` holds |
| Performance baseline | The measured envelope and the environment it was measured in | Absent from the repository; recorded in Section 6.1.3 of this specification |

**Security testing requirements.** No test in the suite addresses security, and four assertions would cover the surface that exists.

**Table 6.6.4-5 — Required security tests and their current status**

| Required assertion | Status | Why it matters |
|---|---|---|
| A response body never carries the credential or its hash | Untested | `password_hash` is stored (`models.py:9`) and never serialized today; a future `response_model` or raw-entity leak would change that silently |
| `verify_password` rejects a malformed stored hash instead of raising | Untested | The `except (ValueError, TypeError)` at `security.py:13-14` is the only thing standing between a corrupt row and a `500` |
| A wrong password yields `401`, never a `200` or a `500` | Untested (verified by hand) | Authentication is the only security control in the system |
| Concurrent duplicate registration yields `409`, not an unhandled error | Untested — and currently failing | Reproduced: one `201` and seven `IntegrityError`s |

The last row is a security requirement as well as a correctness one: an unhandled `IntegrityError` surfaces as a `500` whose traceback carries the SQL statement and its bound parameters (Section 5.4.3), which discloses the schema and the attempted values to the caller. A regression test for the `409` translation is therefore the cheapest security control available in this codebase.


### 6.6.5 Testing Diagrams

Three diagrams carry the testing picture. Each answers one question and is referenced from the sub-section that depends on it.

**Table 6.6.5-1 — Figure index**

| Figure | Question it answers | Referenced from |
|---|---|---|
| Figure 6.6.5-1 | What happens between the command and the exit code, including the two ways collection fails | 6.6.1, 6.6.5 |
| Figure 6.6.5-2 | What a test run requires and what it writes, and where the automation is missing | 6.6.2.2, 6.6.3 |
| Figure 6.6.5-3 | Where the test data comes from and where it stays after the run | 6.6.2.1, 6.6.2.3 |

**Figure 6.6.5-1 — Test execution flow**

The two failure paths on the left are not hypothetical: both were reproduced, and both exit `2` with no test result at all. The green path is the only one that reaches the three collected tests.

```mermaid
flowchart TD
    DEV["python -m pytest -v from the repository root"]
    DEV --> IMP["pytest imports app.py"]
    IMP --> CREATE["create_all builds the schema, app.py:11"]
    CREATE --> FILE[("shop.db created in the working directory")]
    IMP --> MOUNT{"static and templates<br/>resolvable from the working directory?"}
    MOUNT -->|"no"| RT["RuntimeError: Directory 'static' does not exist<br/>exit 2"]
    MOUNT -->|"yes"| COL{"can the tests import app?"}
    COL -->|"no: pytest console script or wrong CWD"| MN["ModuleNotFoundError: No module named 'app'<br/>exit 2"]
    COL -->|"yes: 3 tests collected"| RUN["TestClient dispatches in process over ASGI"]
    RUN --> H["Handler executes with a session from get_db"]
    H --> DB[("same shop.db, rows persist across runs")]
    DB --> AS{"assertion holds?"}
    AS -->|"yes"| PASS["PASSED, exit 0"]
    AS -->|"no"| FAIL["FAILED, exit 1"]
```

*Figure 6.6.5-1 — Test execution. Collection precedes greenness, which is why the working directory and the invocation form are part of the test contract.*

**Figure 6.6.5-2 — Test environment architecture**

Three execution environments exist on paper, two are usable, and only one is wired to anything automatic — none. The harness never opens a socket, and the dotted seam is the isolation hook the suite does not yet use.

```mermaid
flowchart TB
    subgraph ENVS["Execution environments"]
        VENV["Developer venv<br/>CPython 3.12 plus the seven exact pins"]
        IMG["Container image<br/>python:3.12-slim with pytest shipped inside"]
        NOCI["CI pipeline<br/>absent, no workflow file"]
    end
    subgraph HARNESS["In-process harness, no socket"]
        RUNNER["pytest 8.3.4"]
        CLIENT["TestClient<br/>Starlette over httpx 0.28.1"]
        APPO["ASGI app object from app.py:12"]
        OVERRIDE["Unused seam<br/>dependency_overrides for get_db"]
    end
    subgraph STATE["State written by a run"]
        DBFILE[("shop.db<br/>resolved against the working directory")]
        CACHE[(".pytest_cache")]
    end
    VENV --> RUNNER
    IMG --> RUNNER
    NOCI -.->|"would invoke"| RUNNER
    RUNNER --> CLIENT
    CLIENT --> APPO
    APPO --> DBFILE
    OVERRIDE -.->|"available, not used"| APPO
    RUNNER --> CACHE
```

*Figure 6.6.5-2 — Test environment architecture. The harness is entirely in process; the only durable state is one SQLite file that every test shares.*

**Figure 6.6.5-3 — Test data flow**

The single journey test's data moves left to right through the real store. The dotted edges are the part no test controls: nothing removes what the run inserted, so each execution leaves three rows behind.

```mermaid
flowchart LR
    EMAIL["uuid4 hex suffix<br/>tests/test_e2e.py:8"] --> U["POST /users<br/>hash_password, 120k PBKDF2 iterations"]
    U --> ROWU[("users row")]
    ROWU --> L["POST /login<br/>verify_password"]
    PROD["Inline literal<br/>Test Keyboard, 49.99, stock 10"] --> P["POST /products"]
    P --> ROWP[("products row")]
    L --> O["POST /orders<br/>total is 49.99 times 2"]
    ROWP --> O
    O --> ROWO[("orders row")]
    ROWO --> G["GET /orders with the returned id<br/>asserts total 99.98"]
    ROWU -.->|"no teardown"| RES[("shop.db accumulates<br/>one user, product and order per run")]
    ROWP -.-> RES
    ROWO -.-> RES
```

*Figure 6.6.5-3 — Test data flow. Setup is one generated email; teardown is absent, so the store grows with every execution.*


### 6.6.6 References

- `tests/test_api.py` — the two route-level tests (11 lines): the `/health` body assertion (`:6-7`) and the single validation assertion that `price: -1` returns `422` (`:9-11`); source of the module-level `client = TestClient(app)` pattern (`:4`) and of the in-process dispatch claim.
- `tests/test_e2e.py` — the one end-to-end journey (19 lines): the `uuid4` email that provides the suite's only isolation (`:8`), the six-request sequence (`:9-19`), and the `total == 99.98` assertion that exercises server-side computation (`:18`).
- `tests/` — the test package as a whole: two modules, no `__init__.py`, no `conftest.py`, no fixtures, no markers, and no database reset — the structural facts behind every isolation gap in this section.
- `app.py` — the eight routes (`:16`, `20`, `24`, `32`, `39`, `43`, `49`, `60`), the schema creation that makes a test run create `shop.db` (`:11`), the relative `static` and `templates` paths that require the repository root as working directory (`:13-14`), the six `Depends(get_db)` seams (`:25`, `33`, `40`, `44`, `50`, `61`), the guard raises left unexecuted by the suite (`:27`, `36`, `53`, `54`, `63`), the server-computed order total (`:56`), the `UserCreate` reuse on `/login` (`:33`), and the two response bodies that omit the credential (`:30`, `37`).
- `schemas.py` — the nine field bounds that the constraint matrix in 6.6.2.1 grades: `UserCreate` (`:4-6`), `ProductCreate` (`:9-11`) and `OrderCreate` (`:14-16`), of which only `price > 0` is asserted.
- `security.py` — `hash_password` with a 16-byte salt and 120 000 PBKDF2 iterations (`:3-6`), the stored `salt_hex$digest_hex` format, the constant-time verification (`:8-12`) and the malformed-hash `except` branch (`:13-14`) that no test executes.
- `database.py` — the relative SQLite URL that makes the test store a file in the working directory (`:4`), the session factory (`:5`), and the `get_db` generator (`:8-13`) whose dependency is the only available test seam.
- `models.py` — the three tables the suite does and does not assert (`:4-24`), the `users.email` unique index behind the duplicate-registration `409` (`:8`), and the `password_hash` column that must never be serialized (`:9`).
- `requirements.txt` — the seven exact pins that define the test toolchain: `pytest==8.3.4` (`:6`) and `httpx==0.28.1` (`:7`) as the only test dependencies, and the absence of any coverage, parallelism, mocking or browser package.
- `Dockerfile` — the single-stage `python:3.12-slim` image whose `pip install -r requirements.txt` (`:4`) installs the test tooling into the shipped image, and whose `COPY . .` (`:5`) runs no test step.
- `static/app.js` — the nine-line browser script (`:1-9`), including the same-origin `fetch("/products")` (`:5`) and the error branch (`:8`) that no Python test can reach.
- `templates/index.html` — the four-line page that constitutes the entire client (`:2-4`), the basis for the cross-browser and UI-automation applicability findings.
- `README.md` — the single line `# PIT_7651`; evidence that neither the working-directory requirement nor the invocation form is documented.
- `.pytest_cache/v/cache/nodeids` — the recorded three node IDs, confirming the collected suite is exactly `test_health`, `test_product_validation` and `test_customer_purchase_workflow` with nothing skipped.
- `.pytest_cache/v/cache/lastfailed` — the two recorded collection-time failures (`tests/test_api.py::TestClient`, `tests/test_e2e.py::TestClient`), the artefact of running the suite where the application package was not importable.
- `static/` — the single static asset served through the Starlette mount; no test requests it.
- `templates/` — the single Jinja2 template directory configured at `app.py:14`; instantiated in every test, rendered by none.
- repository root (`""`) — searched exhaustively for CI definitions, coverage configuration, browser automation, load generators, linting and type-checking configuration, environment-variable reads and outbound HTTP clients; none exists, which is the basis for every absence claim in this section.

Cross-referenced specification sections, relied on rather than re-derived here:

- Section 5.1.4 — the external integration inventory, including the CDN assets behind the documentation pages that no test fetches.
- Section 5.4.3 — the traceback that carries SQL and bound parameters into a `500`, the reason the untranslated `IntegrityError` is a disclosure as well as a defect.
- Section 6.1.1 and 6.1.2.2 — the single-process, single-store topology and the absence of inter-service communication, which make service-level integration testing inapplicable.
- Section 6.1.3.1, 6.1.3.3 and 6.1.3.4 — the measured throughput, latency, pool and thread figures from which the proposed performance thresholds in 6.6.2.3 are derived.
- Section 6.1.4.1 — the verified concurrent duplicate-registration defect (one `201`, seven unhandled errors) that the reproduced in-process race in this section corresponds to.
- Section 6.1.4.3 — the observation that foreign keys are not enforced at runtime, which leaves order integrity to the two untested handler lookups.
- Section 6.4 — the security architecture, against which the absence of any authentication test is stated.

No web sources were used. Every figure in this section was measured against a copy of this repository running its own pinned dependency set in a scratch virtual environment; the working tree was not modified, and `pytest-cov`, used only to produce the coverage figures, is not a repository dependency.


# 7. User Interface Design

## 7.1 Core UI Technologies

The project defines a user interface: one server-rendered HTML page that carries a single button and a text output panel, plus a 9-line browser script. It is the smallest possible browser layer for a FastAPI service — no styling, no build step, no client framework. A whole-tree search for `*.html`, `*.css`, `*.js`, `*.jsx`, `*.ts`, `*.tsx`, `*.vue`, `*.svelte`, `*.scss`, `*.svg`, `*.png`, `*.jpg`, `*.ico` and `*.woff*` returned exactly two files: `templates/index.html` and `static/app.js`. Everything else the browser touches is generated by the framework at request time.

| Technology | Version | Role in the UI | Evidence |
|---|---|---|---|
| Jinja2, via Starlette's `Jinja2Templates` | `jinja2==3.1.5` | Renders the only page; the template directory is fixed once at start-up and resolved per request | `app.py:14`, `app.py:16-18`, `requirements.txt` |
| HTML5 | — | The page itself: doctype, `lang="en"`, `charset=utf-8`, viewport meta | `templates/index.html:1-4` |
| Starlette `StaticFiles` | Bundled with FastAPI 0.115.12 | Serves `/static/app.js` from the `static/` directory under the mount name `static` | `app.py:13` |
| Vanilla browser JavaScript (classic script, no modules) | — | The entire client-side behaviour layer: one click listener, one `fetch`, one text write | `static/app.js:1-9` |
| Fetch API, DOM API, `JSON.stringify` | Browser intrinsic | Ambient, undeclared dependencies of the script — no import, export, class or third-party library | `static/app.js:2`, `5`, `7` |
| Uvicorn + FastAPI | `uvicorn[standard]==0.34.0`, `fastapi==0.115.12` | Delivers the page, the asset and the JSON API from one process on port 8000, so the browser sees a single same-origin endpoint | `Dockerfile:7`, `app.py:12` |
| FastAPI auto-documentation UI | FastAPI 0.115.12 defaults | Swagger UI at `/docs`, ReDoc at `/redoc`, OpenAPI 3.1.0 document at `/openapi.json` — an unlisted but reachable interactive surface for every API operation | `app.py:12` (only `title` and `version` passed, so defaults apply); confirmed present in the running route table |

**Rendering model.** Every page is produced on the server. `GET /` calls `templates.TemplateResponse("index.html", {"request": request})` and returns it as `HTMLResponse` (`app.py:16-18`). The template is fully static — it contains no Jinja2 expression, variable, loop, block, `include` or `extends`, and the `request` value passed in the context is never referenced in the markup. The rendered body is therefore byte-identical for every caller, a property established by rendering the template directly and by calling the route: the response is `200 text/html; charset=utf-8` with the four lines of `templates/index.html` unchanged.

**Client model.** `static/app.js` is a single top-level statement that attaches one anonymous async arrow function to the `click` event of `#load` (`static/app.js:1`). It is a classic script loaded with `<script src="/static/app.js">` at the end of `<body>` (`templates/index.html:4`), so it runs after the two elements it addresses already exist and needs no `DOMContentLoaded` guard. There is no module graph, no transpilation, no bundler, no polyfill and no dependency resolution.

**No frontend toolchain.** The repository contains no `package.json`, `node_modules`, lock file, bundler config, CSS preprocessor, linter or DOM test harness; the `Dockerfile` installs only Python packages (`Dockerfile:4-5`). Adding a UI asset means adding a file under `static/` and referencing it from `templates/index.html` — that is the whole extension path.


## 7.2 UI Use Cases

The browser layer supports exactly one use case end to end. Every other capability of the service is reachable from a browser only through the framework's documentation UI at `/docs` (Swagger UI "Try it out") or by an API client, not through an authored screen. The table below separates what the UI implements from what the API implements with no UI.

| ID | Use case | Actor | Entry point in UI | Status |
|---|---|---|---|---|
| UC-UI-1 | Load the product catalogue and read it as raw JSON | Shopper or validation engineer | `#load` button on `GET /` | Implemented (`templates/index.html:4`, `static/app.js:1-9`) |
| UC-UI-2 | Confirm the service is up | Operator | None — API only | No screen; `GET /health` returns `{"status": "ok"}` (`app.py:20-22`) |
| UC-UI-3 | Register a user | Prospective customer | None — API or `/docs` only | No screen; `POST /users`, 201 on success, 409 `"Email already registered"` (`app.py:24-30`) |
| UC-UI-4 | Sign in | Registered customer | None — API or `/docs` only | No screen; `POST /login` returns `{"message": "Login successful", "user_id": …}` with no token or cookie (`app.py:32-37`) |
| UC-UI-5 | Publish a product | Catalogue administrator | None — API or `/docs` only | No screen; `POST /products`, 201 (`app.py:43-47`) |
| UC-UI-6 | Place an order | Customer | None — API or `/docs` only | No screen; `POST /orders`, total computed server-side (`app.py:49-58`) |
| UC-UI-7 | Retrieve an order | Customer | None — API or `/docs` only | No screen; `GET /orders/{order_id}`, 404 `"Order not found"` when absent (`app.py:60-64`) |
| UC-UI-8 | Inspect or exercise the API interactively | Developer or tester | `/docs`, `/redoc`, `/openapi.json` | Generated by FastAPI; no project code customizes it |

**UC-UI-1 — Load the product catalogue.** This is the only authored user journey, and it is deliberately a diagnostic probe rather than a shopping flow.

| Element | Detail |
|---|---|
| Trigger | The user clicks the `Load products` button (`templates/index.html:4`) |
| Precondition | The FastAPI process is serving on the same origin; `shop.db` exists — importing `app.py` creates it as a side effect of `Base.metadata.create_all(bind=engine)` (`app.py:11`) |
| Main flow | Click → panel shows `Loading...` → `fetch("/products")` → on `response.ok`, the parsed payload is written pretty-printed with two-space indentation into `#output` (`static/app.js:3-7`) |
| Alternate flow | Any non-2xx status raises `HTTP <status>` inside the script and is written as `Unable to load products: HTTP <status>` (`static/app.js:6`, `8`) |
| Alternate flow | Network failure or malformed JSON throws before or during `response.json()` and lands in the same catch block with the browser's message (`static/app.js:5`, `7-8`) |
| Postcondition | No server state changes: `GET /products` is a pure read (`app.py:39-41`). The only state change is the text content of `#output` |
| Repeatability | Unlimited; the button is never disabled and the handler keeps no state |

**Why the surface is this narrow.** The project is a validation harness — the page's own subtitle reads "Sample application for Proactive Insights Testing validation." (`templates/index.html:3`) — and the automated end-to-end journey is driven at the API level, not the DOM level (`tests/test_e2e.py:7-19`). The UI therefore exists to demonstrate that the service serves markup, serves an asset and answers a same-origin JSON read, not to transact business.


## 7.3 UI / Backend Interaction Boundaries

The browser and the backend meet at three HTTP surfaces, all served by the same process and the same origin, and the client code crosses only one of them with data.

| # | Surface | Request | Handler / owner | Response | Consumed by |
|---|---|---|---|---|---|
| 1 | HTML document | `GET /` | `home` → `TemplateResponse` (`app.py:16-18`) | `text/html; charset=utf-8` | Browser parser |
| 2 | Static asset | `GET /static/app.js` | `StaticFiles` mount (`app.py:13`) | `text/javascript` | `<script src>` (`templates/index.html:4`) |
| 3 | JSON read | `GET /products` | `list_products` (`app.py:39-41`) | `application/json` array | `fetch` in `static/app.js:5` |

**Contract at the boundary.** The client's request is fixed and minimal: same-origin `fetch("/products")` with no method override, no headers, no body, no query string, no credentials and no timeout (`static/app.js:5`). The server's answer is whatever FastAPI's default encoder produces from the ORM instances returned by `db.query(Product).order_by(Product.id).all()` (`app.py:41`) — unpaginated, unfiltered, ordered by ascending `id`. Because no route declares a `response_model`, no serializer sits between the mapped columns and the wire, so the persistence model is the response contract (see 7.4).

**What the client validates of the server.** Exactly one thing: `response.ok` (`static/app.js:6`). It does not check `Content-Type`, does not assert that the payload is an array, does not read any field, does not look for an error envelope in a non-2xx body, and does not distinguish a `500` from a `404` — every non-2xx answer collapses to the message `Unable to load products: HTTP <status>` (`static/app.js:8`). There is no retry, no backoff, no cancellation and no timeout.

**Identity at the boundary.** None. No cookie, bearer token, authorization header, CSRF token or session identifier exists anywhere in the tree, and the page carries no login state; `POST /login` returns a `user_id` in a JSON body and persists nothing client-side (`app.py:32-37`). `GET /products` is therefore an unauthenticated read, and the UI has no concept of a signed-in user.

**Cross-origin and middleware posture.** The browser talks to the origin it loaded the page from, so no CORS is configured: `app.py` registers no middleware at all, and `app.user_middleware` is empty. There is no compression, no security-header, no rate-limit and no exception-handling middleware, so the UI receives whatever the framework's defaults produce — including the framework's own 404 body for an unknown path.

**Error and edge-case mapping at the boundary.**

| Condition | Server behaviour | What the user sees |
|---|---|---|
| Catalogue empty | `200` with body `[]` | `[]` in the output panel, indented |
| Catalogue populated | `200` with an array of product objects | Pretty-printed JSON text, two-space indent |
| Handler raises (unhandled) | `500` | `Unable to load products: HTTP 500` |
| Server process down | No response; `fetch` rejects | `Unable to load products: Failed to fetch` (browser-supplied message) |
| Reverse proxy path missing | `404` from the framework | `Unable to load products: HTTP 404` |
| Malformed JSON body | `response.ok` true, `response.json()` rejects | `Unable to load products: <parse error message>` |
| Template missing at render time | `500` on `GET /` | Blank page with the framework's error body; the script never runs |

```mermaid
flowchart LR
    subgraph Browser["Browser — same origin"]
        Page["templates/index.html<br/>#load, #output"]
        Script["static/app.js<br/>click handler"]
    end
    subgraph Process["One uvicorn process, port 8000"]
        Tpl["Jinja2 TemplateResponse<br/>GET /"]
        Stat["StaticFiles mount<br/>/static"]
        Api["list_products<br/>GET /products"]
        Orm["Product ORM rows"]
    end
    Store[("shop.db")]
    Page -->|"1: GET /"| Tpl
    Tpl -->|"2: 200 text/html"| Page
    Page -->|"3: GET /static/app.js"| Stat
    Stat -->|"4: 200 text/javascript"| Script
    Script -->|"5: click → GET /products"| Api
    Api --> Orm
    Orm -->|"6: SELECT products ORDER BY id"| Store
    Api -->|"7: 200 JSON array (no response_model)"| Script
    Script -->|"8: textContent = JSON.stringify(...,2)"| Page
```

*Figure 7.1 — The three UI boundaries. Only step 5 carries a data request, and its answer re-enters the page as an inert text node.*


## 7.4 UI Schemas

Three schemas govern the UI: the payload schema the client renders, the DOM schema the markup and script share, and the request schemas the API validates but no screen collects. Only the first is a data contract; it is implicit, because nothing between the ORM and the wire declares it.

**7.4.1 Rendered payload schema — a product array.** `GET /products` returns a JSON array of `Product` rows, each object carrying every mapped column in declaration order (`models.py:11-16`). Field names, types and bounds below are the persistence model's, emitted verbatim by FastAPI's default encoder.

| Field | JSON type | Constraints | Source | Present in UI |
|---|---|---|---|---|
| `name` | string | 1–120 characters in the column, 2–120 enforced only on create | `models.py:14` | Rendered as text inside the JSON blob |
| `price` | number | float, greater than 0 on create | `models.py:15` | Rendered unformatted — no currency symbol or decimal rounding |
| `stock` | integer | ≥ 0 on create; defaults to 0 | `models.py:16` | Rendered as a bare integer |
| `id` | integer | server-assigned primary key | `models.py:13` | Rendered as a bare integer |

Observed responses from the running application: an empty catalogue returns the literal body `[]`; after one insert the body was `[{"name":"UI Probe","price":9.5,"stock":3,"id":1}]`.

**7.4.2 What the payload schema does not declare.** `list_products` returns ORM instances directly and declares no `response_model` (`app.py:39-41`), so the generated OpenAPI document describes the success response with an empty schema:

```json
"200": { "description": "Successful Response",
         "content": { "application/json": { "schema": {} } } }
```

Consequences that matter to the UI: the payload's shape is nowhere specified for a consumer to read, the browser script cannot and does not rely on a described contract, and any future change to `models.Product` — renaming, reordering, adding a column, or adding a password-like field — reaches the browser with no change anywhere in the UI code. Only failure responses (`422`) carry a declared schema.

**7.4.3 DOM schema.** The markup and the script share exactly two identifiers, and each is coupled to an element type and to a write method.

| Selector | Element | Initial content | Manipulated by | Contract if changed |
|---|---|---|---|---|
| `#load` | `<button>` | `Load products` | `addEventListener("click", …)` (`static/app.js:1`) | If the id changes, the listener attaches to `null` and the page throws at load; if the element is not a button, native keyboard activation is lost |
| `#output` | `<pre>` | `Click to load products.` | `textContent` writes on three paths (`static/app.js:3`, `7`, `8`) | If the id changes, the handler throws inside the callback; if the element is not `pre`, the pretty-printed JSON loses monospace and whitespace preservation |

Both writes use `textContent`, never `innerHTML`, so any server or database string — including a product name containing markup — is inserted as inert text and cannot become a script or element. This is the only sanitization mechanism in the UI, and it is structural rather than explicit.

**7.4.4 Request schemas with no screen.** The three write contracts in `schemas.py` are validated by the API but collected by no UI form; they are reachable only from `/docs` or an API client.

| Schema | Fields and bounds | Consumed by |
|---|---|---|
| `UserCreate` | `name` string 2–80, `email` `EmailStr`, `password` string 8–128 (`schemas.py:3-6`) | `POST /users`, and reused as the sign-in body of `POST /login` |
| `ProductCreate` | `name` string 2–120, `price` float > 0, `stock` int ≥ 0 (`schemas.py:8-11`) | `POST /products` |
| `OrderCreate` | `user_id` int, `product_id` int, `quantity` int ≥ 1 (`schemas.py:13-16`) | `POST /orders` |

Because these bounds are the API's only guard and the UI offers no form, a browser user who wants to create data must use the Swagger UI at `/docs`, which renders one input per Pydantic field and surfaces `422` validation details verbatim.


## 7.5 Screens Required

One screen exists in the repository. `templates/index.html` is the sole authored view; every other browser-reachable page is generated by the framework, and there is no client-side router, no second view, no partial and no layout to inherit from.

**7.5.1 Authored screens**

| # | Screen | Route | Template | Title | Purpose | Elements | Evidence |
|---|---|---|---|---|---|---|---|
| S-1 | Shop Demo landing / catalogue probe | `GET /` | `templates/index.html` (4 lines) | `Shop Demo` | Show that the service serves markup and that the catalogue endpoint answers from the browser | `<h1>Shop Demo</h1>`, one descriptive `<p>`, `<button id="load">Load products</button>`, `<pre id="output">` prefilled `Click to load products.`, `<script src="/static/app.js">` | `app.py:16-18`, `templates/index.html:1-4` |

The complete screen, as rendered by the server (verified identical through the template and through the route):

```html
<!doctype html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Shop Demo</title></head>
<body><h1>Shop Demo</h1><p>Sample application for Proactive Insights Testing validation.</p>
<button id="load">Load products</button><pre id="output">Click to load products.</pre><script src="/static/app.js"></script></body></html>
```

**7.5.2 Framework-generated screens (not authored by the project)**

| Screen | Route | Origin | Customization |
|---|---|---|---|
| Swagger UI — interactive console for all eight operations | `/docs` | FastAPI default `docs_url` | None: `app.py:12` passes only `title` and `version`; the page loads its CSS and script from a CDN |
| OAuth2 redirect helper used by Swagger UI | `/docs/oauth2-redirect` | FastAPI default | None |
| ReDoc — read-only reference rendering of the contract | `/redoc` | FastAPI default `redoc_url` | None |
| OpenAPI 3.1.0 document (`application/json`) | `/openapi.json` | FastAPI default `openapi_url` | None; contains `Shop Demo API` version `1.0.0` |

All four answered `200` when the application was exercised in-process, which means the documentation UI is part of the shipped surface even though no file in the repository mentions it.

**7.5.3 Screens that are absent.** The following screens would exist in a storefront UI and have no counterpart in this repository. Their absence is a design decision, not an oversight: each corresponding capability is served by a JSON endpoint only.

| Missing screen | Capability it would carry | Endpoint that carries it instead |
|---|---|---|
| Catalogue table or product grid | Browsable products with formatted price and stock | `GET /products` (rendered as raw JSON in S-1) |
| Product detail page | Single product view | None — no `GET /products/{id}` exists |
| Registration form | Account creation with field-level validation messages | `POST /users` |
| Sign-in form | Authentication and signed-in state | `POST /login` |
| Cart / checkout | Order composition | `POST /orders` |
| Order confirmation and order lookup | Order status by identifier | `GET /orders/{order_id}` |
| Administration / product management | Creating and editing products | `POST /products` (create only; no update or delete endpoint) |
| Custom error page | Branded 404 / 500 | Framework default responses |

**Single-screen architecture.** The template tree has no `base.html`, macro or partial, so there is no shared chrome between views, and the client script performs no navigation — it neither changes `location`, pushes history state, nor swaps DOM regions beyond the text of `#output`. From the browser's point of view the application is one document that stays put while its output panel changes.


## 7.6 User Interactions

The UI exposes exactly one interaction — a button click — and the whole of the user-visible behaviour is the sequence of texts that click produces in the output panel.

| Interaction | Trigger | Before | During | After (success) | After (failure) |
|---|---|---|---|---|---|
| Load products | Click, or Enter/Space while `#load` has focus | `Click to load products.` or the previous result | `Loading...` | Pretty-printed JSON array, two-space indent | `Unable to load products: <message>` |
| Read the result | Text selection over `#output` | — | — | Monospace text can be selected and copied | Same |
| Re-run the read | Click again | Previous result | `Loading...` | Replaced with a fresh payload | Previously shown data is replaced by the error text |
| Reload the page | Browser reload | — | — | Panel resets to `Click to load products.`; no state is restored, because the page is stateless | — |

**7.6.1 The click sequence.** One handler performs six steps in order (`static/app.js:1-9`): resolve `#output`; write the `Loading...` placeholder so the click feels acknowledged; issue the same-origin `GET /products`; convert a non-2xx status into a thrown `Error` so it cannot be mistaken for data; parse the body and re-serialize it with two-space indentation; and on any thrown value, write the failure message including the error's own text. The handler holds no state, returns a `Promise<void>` per click, and never guards against a second click arriving mid-flight.

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant B as Button #load
    participant S as static/app.js
    participant P as Panel #output
    participant A as GET /products
    U->>B: click (or Enter / Space)
    B->>S: dispatch click event
    S->>P: textContent = "Loading..."
    S->>A: fetch("/products"), same origin, no options
    alt response.ok
        A-->>S: 200 JSON array
        S->>S: JSON.stringify(payload, null, 2)
        S->>P: textContent = indented JSON
    else non-2xx
        A-->>S: status ≥ 400
        S->>S: throw new Error("HTTP <status>")
        S->>P: textContent = "Unable to load products: HTTP <status>"
    else network or parse failure
        A--xS: rejection / invalid JSON
        S->>P: textContent = "Unable to load products: <browser message>"
    end
```

**7.6.2 Output panel state model.** The panel has three reachable texts plus the failure variant, and every transition is caused by a click and by the outcome of that click's request.

```mermaid
stateDiagram-v2
    state "Placeholder: Click to load products." as Placeholder
    state "Loading..." as Loading
    state "Catalogue JSON" as Catalogue
    state "Failure message" as Failure
    [*] --> Placeholder
    Placeholder --> Loading : click
    Catalogue --> Loading : click
    Failure --> Loading : click
    Loading --> Catalogue : 2xx and valid JSON
    Loading --> Failure : non-2xx, network error, or parse error
    Catalogue --> Catalogue : another click that succeeds
    Failure --> Failure : another click that fails
```

**7.6.3 Concurrency and timing behaviour.** No spinner, progress indicator or skeleton exists; the only progress cue is the `Loading...` text. The button is never disabled, so clicks can overlap. Each click writes `Loading...` immediately and then overwrites the panel with its own outcome when its promise settles, which means the last response to arrive wins — not the last click — and a slow earlier request can overwrite a fast later one. There is no `AbortController`, no request de-duplication, no timeout, and no debounce anywhere in the script.

**7.6.4 Keyboard, pointer and assistive-technology behaviour.** The single control is a native `<button>`, so it is focusable and activates on Enter and Space without custom key handling, and it shows the browser's focus ring and active/pressed styling by default. Focus remains on the button after activation, and no keyboard shortcut, tab order beyond the two-element document, or focus management exists. Because the output region is a plain `<pre>` with no `role`, `aria-live`, `aria-busy` or `aria-atomic` attribute, the text changes on load, success and failure are silent to screen readers: a user relying on assistive technology must navigate back to the panel to discover the outcome. The static heading and paragraph give the page a single top-level heading and a readable document outline.

**7.6.5 Interactions deliberately not present.** No hover or focus-driven effects beyond browser defaults, no drag-and-drop, no scrolling behaviour, no form submission, no validation feedback, no toast or modal, no pagination control, no filtering or sorting, and no click on a product to drill in. The page cannot mutate server state, so no destructive or confirmable interaction exists.


## 7.7 Visual Design Considerations

The page has no visual design layer: no stylesheet, no `<style>` block, no `style` attribute, no CSS framework, no icon, image, logo or webfont. Every visual property the user sees comes from the browser's own default stylesheet applied to four semantic elements. This makes the page consistent everywhere and trivially cacheable, and it also means no design decision in this project is expressed in code.

| Visual aspect | Implementation in the repository | Resulting appearance |
|---|---|---|
| Colour palette | None declared; no CSS file exists in the tree | Browser default text and background colours (black on white in a light default theme); no accent, hover tint, or button colour beyond native chrome |
| Typography | No `font-family`, size, weight or line-height declaration | `<h1>` and `<p>` in the browser's default serif/sans stack at default sizes; `<pre>` in the browser's monospace stack at a smaller default size |
| Layout | No container, grid, flex, max-width or spacing rules | Single-column block flow, full viewport width, browser default margins around the heading, paragraph and panel |
| Responsive behaviour | `<meta name="viewport" content="width=device-width,initial-scale=1">` (`templates/index.html:2`) — declared, but there are no media queries or fluid units to use it | The page scales to the device width rather than showing a zoomed-out desktop layout; the button stays shrink-to-fit and the panel spans the content width |
| Component styling | Native `<button>` and `<pre>` only | Browser-rendered button with default border, padding, focus ring and pressed state; a bordered-free monospace block for output |
| Data presentation | Raw `JSON.stringify(payload, null, 2)` (`static/app.js:7`) | A developer-oriented JSON dump: no table headers, no currency formatting for `price`, no column alignment, no truncation, no highlighting |
| Iconography and branding | The wordmark is the `<h1>Shop Demo</h1>`, repeated as `<title>Shop Demo</title>`; no logo or favicon is declared and no route serves `/favicon.ico` | A plain heading; the browser's implicit favicon request receives the framework's `404` |
| Dark mode | No `color-scheme` meta and no `prefers-color-scheme` rule | The page does not opt into a dark palette; it renders in the browser's light defaults |
| Motion | No transition, animation or keyframe rule | Instant text replacement; no fade or spinner |

**Visual hierarchy as written.** The document reads top to bottom as title, purpose, action, result: the `<h1>` names the product, the paragraph states the page's validation purpose ("Sample application for Proactive Insights Testing validation."), the button is the only affordance and carries an explicit verb-and-object label (`Load products`), and the `#output` panel is prefilled with an instruction (`Click to load products.`) so the empty state tells the user what to do. That is the extent of the visual design: hierarchy through element order and wording, with no styling to reinforce it.

**Foreseeable visual defects.** Three follow directly from the markup as written. First, `<pre>` defaults to `white-space: pre`, so JSON lines never wrap: a product name of up to 120 characters (`models.py:14`) plus two-space indentation can exceed a narrow viewport and introduce horizontal scrolling. Second, the panel has no fixed height or scroll region, so a large catalogue grows the page without bound — and `GET /products` is unpaginated (`app.py:41`), so the dump is the whole table every time. Third, with no width constraint, the panel stretches to the full window on a wide display, producing very long text lines that are hard to track.

**Accessibility posture of the visual layer.** Positive: valid HTML5 with `lang="en"`, a UTF-8 charset, a single `<h1>`, and a real button whose label describes its action; colour contrast follows the user agent and therefore meets it in the default theme. Negative: the output panel is not a landmark, has no accessible name, and — as noted in 7.6.4 — announces nothing when its text changes, so progress and failure states are conveyed visually only. The `Loading...` state in particular has no non-visual equivalent and no `aria-busy` marker.

**Where styling would attach.** The extension seam is already in place: `StaticFiles` is mounted at `/static` (`app.py:13`) and the template already loads a script from that mount (`templates/index.html:4`), so a stylesheet added under `static/` and linked from the template's `<head>` would be served with no server change. Adding a CSS framework or a preprocessor, by contrast, would require tooling the repository does not have — there is no `package.json` and no build stage in the `Dockerfile` (`Dockerfile:1-7`).


## 7.8 References

- `templates/index.html` — the only authored screen: 4 lines of static HTML5 with `<h1>Shop Demo</h1>`, one descriptive paragraph, `<button id="load">`, `<pre id="output">` and the `/static/app.js` script tag; establishes the full markup, the empty-state text and the two DOM identifiers.
- `templates/` — the Jinja2 template root configured by `Jinja2Templates(directory="templates")`; contains one file, no `base.html`, partial, macro or asset.
- `static/app.js` — the entire client behaviour layer: one click listener on `#load`, `fetch("/products")`, `response.ok` guard, `JSON.stringify(payload, null, 2)` into `#output` via `textContent`, and the `Unable to load products: …` failure path.
- `static/` — the `StaticFiles` mount target, holding only `app.js`; establishes that no stylesheet, image, font or bundle exists.
- `app.py` — the ASGI entry point: `FastAPI(title="Shop Demo API", version="1.0.0")` (line 12) with default docs URLs, the `/static` mount (line 13), the Jinja2 environment (line 14), `GET /` rendering `index.html` (lines 16-18), the eight JSON routes, and the absence of `response_model`, middleware or authentication.
- `schemas.py` — the three Pydantic request contracts (`UserCreate` 3-6, `ProductCreate` 8-11, `OrderCreate` 13-16) that the UI collects in no form.
- `models.py` — the `Product` mapping (lines 11-16) whose column names and types are the response schema the browser renders, since no serializer intercepts them.
- `requirements.txt` — the exact pins that fix the UI stack: `fastapi==0.115.12`, `uvicorn[standard]==0.34.0`, `jinja2==3.1.5`, plus `httpx==0.28.1` for the in-process test client.
- `Dockerfile` — the single-stage image and `CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]` that makes the page, the asset and the API same-origin on one port; also establishes the absence of any frontend build stage.
- `tests/test_e2e.py` — the only end-to-end journey, driven entirely at the API level (lines 7-19), confirming that no test exercises the template or the script.
- `tests/test_api.py` — route-level assertions for `GET /health` and a `422` product rejection only (lines 6-11), confirming the UI has no automated coverage.
- `tests/` — the flat pytest suite; contains no `conftest.py`, no DOM harness and no browser automation.
- Runtime verification performed against the pinned dependency set in an isolated virtual environment: importing `app.py` and enumerating `app.routes` confirmed `/openapi.json`, `/docs`, `/docs/oauth2-redirect`, `/redoc` and the `/static` mount alongside the eight API routes; `app.docs_url`, `app.redoc_url` and `app.openapi_url` resolved to their FastAPI defaults; `GET /`, `/docs`, `/redoc`, `/openapi.json` and `/static/app.js` each returned `200`; `GET /products` returned `[]` for an empty catalogue and `[{"name":"UI Probe","price":9.5,"stock":3,"id":1}]` after one insert; and the generated OpenAPI document declared an empty schema for the `GET /products` success response.
- Cross-reference: Section 5.1 High-Level Architecture — the layered view, the presentation-layer components and the browser data-flow figure that this section details from the interface side.


# 8. Infrastructure

## 8.1 Deployment Environment

The repository defines exactly one deployable unit: the container image built from `Dockerfile` (seven instructions) that runs `uvicorn app:app --host 0.0.0.0 --port 8000`. It defines no target environment — no IaC, no manifest, no compose file, no per-environment configuration and no environment variable read anywhere in the twelve tracked files. Everything below therefore separates what the artefact requires from what a host must supply on its own.

### 8.1.1 Target Environment Assessment

**Environment type.** The repository does not select on-premises, cloud, hybrid or multi-cloud. What it produces is a portable OCI image whose only environmental couplings are a writable working directory at `/app` (`WORKDIR /app`, `Dockerfile:2`, which fixes the relative path in `create_engine("sqlite:///./shop.db", …)`, `database.py:4`), one inbound TCP port, and the absence of any external service to reach. Any host able to run a `python:3.12-slim` container satisfies it, so the choice is a host-supply decision, not a repository property.

| Dimension | Finding as built | Evidence |
|---|---|---|
| Declared target | None — no Terraform, CloudFormation, Pulumi, Helm, Kubernetes, Ansible or `docker-compose` file on any of the four refs | Twelve tracked files, two commits; full-text search over all of them for infra terms returned zero matches |
| Implied hosting model | Single host, single container, single process: `CMD` passes no `--workers`, `--reload`, `--ssl-*` or `--proxy-headers` | `Dockerfile:7` |
| Statefulness | Stateful in the filesystem sense only: one SQLite file resolved from the process working directory; no session, cache, queue or object store | `database.py:4`; Section 3.5.3 |
| Portability | Total: no `ENV`, no `ARG`, no `.env` file, no `getenv`/`os.environ` read anywhere, so the same image runs unchanged in every environment | `Dockerfile:1-7`; zero keyword matches across all files |
| Multi-environment readiness | Absent: there is no staging tier, no namespace, no separate store per environment and no way to point one image at a second database without editing `database.py` | `database.py:4`; Section 5.5.1 assumption A-1 |

**Geographic distribution.** Distribution is not supported by the architecture rather than merely unconfigured. Every replica of the image opens its own `shop.db` relative to its own working directory, and `Base.metadata.create_all(bind=engine)` (`app.py:11`) creates an empty schema if the file is absent, so two instances in two regions serve two divergent catalogues. `journal_mode` is `delete`, which admits a single writer per file (Section 3.5.1), so even a shared network volume would not permit concurrent writers. The system is therefore single-region and single-instance by construction; there is no CDN, no read replica and no cache to distribute.

**Compliance and regulatory requirements.** None is declared — no `LICENSE`, `SECURITY.md`, DPA, retention policy or data-classification note exists in the tree or in either commit. The posture below is what a host inherits, stated so that a compliance review can size the gaps instead of assuming controls.

| Requirement area | Posture in this system | Evidence |
|---|---|---|
| Data at rest | Unencrypted SQLite file, created root-owned on the host filesystem; no encryption, ACL or column-level protection | `database.py:4`; `Dockerfile` declares no `USER` |
| Credential handling | PBKDF2-HMAC-SHA256, 120,000 iterations, 16-byte random salt per password, stored as `salt$digest`; no rehash-on-login path | `security.py:3-14` |
| Transport security | No TLS listener and no `--ssl-*` flag in the image; termination is an external concern the repository assumes away | `Dockerfile:7`; Section 5.5.1 assumption A-6 |
| Personal data | Names, email addresses and order history persist with no timestamp, no deletion route and no retention or erasure mechanism | `models.py:4-24`; Section 3.5.4 |
| Software provenance | No image scan, SBOM, signature or digest pin; the base tag `python:3.12-slim` is mutable | `Dockerfile:1`; Section 5.5.1 assumption A-8 |

**Resource requirements.** The figures below were measured on a 64-core host against an isolated virtual environment built from the seven exact pins in `requirements.txt`, with `uvicorn app:app` serving over loopback. They describe the code's footprint, not a capacity plan.

| Resource | Measured | Sizing implication |
|---|---|---|
| Resident memory | 73.3 MiB idle (75,092 KB) with 5 threads; 76.5 MiB after a few writes; 78.8 MiB (80,700 KB) with 16 threads under 32-way concurrency | 256 MiB is the practical floor; 512 MiB leaves headroom for page cache and tracebacks |
| CPU | Single process; 128 credential operations (64 registrations plus 64 logins) at 32-way concurrency completed in 3.28 s — 39 requests/s — dominated by PBKDF2 at 120,000 iterations per call | CPU-bound on the credential path: 0.5 vCPU suits a demo, 1 vCPU for steady registration and login traffic |
| Threads | 5 at idle, 16 under that load, against the framework's 40-token worker ceiling | Concurrency is bounded by tokens, not by container CPU quota |
| Image size | Base image ≈43 MB compressed and ≈130–150 MB unpacked (Docker Hub registry data, checked 2026-12-01); the seven pins resolve to 30 distributions totalling 89 MB of site-packages in a clean virtual environment | ≈200–250 MB on disk per image; ~43 MB per pull |
| Storage | `shop.db` = 32,768 bytes after three products and 45,056 bytes after 64 users, quantized in 4 KB pages; source tree 108 KB, `.git` 244 KB | A 1 GB volume is generous; 10 GB removes any growth concern (no retention or archival path exists) |
| Network | One inbound TCP port (8000) over plain HTTP; no egress at runtime for API traffic; egress needed at build time (Docker Hub, PyPI) and, only when `/docs` or `/redoc` is viewed, `cdn.jsdelivr.net` and `fonts.googleapis.com` | No outbound allow-list, credential, proxy or NAT rule is required for the service itself |

### 8.1.2 Environment Management

**Infrastructure as Code.** There is none. The only machine-readable infrastructure artefact in the repository is the `Dockerfile`; the host, network, volume, DNS, TLS material and restart policy exist outside the tree and are recreated by hand or not at all. A search of all twelve files, all four refs and both commits for Terraform, CloudFormation, Pulumi, Helm, Kubernetes, Ansible and Compose found nothing, and `git log --all --diff-filter=D` shows no such file was ever deleted.

| IaC layer | Present | Consequence for an operator |
|---|---|---|
| Image definition | Yes — `Dockerfile:1-7`, single stage, no build args | The only reproducible artefact; identical output from identical context |
| Host and network provisioning | No | Servers, firewall rules and DNS must be built and documented outside the repository |
| Volume and storage definition | No | The mount at `/app` — without which every restart loses all rows — is an undocumented operator obligation |
| Runtime configuration files | No | Nothing to template: no config file, no `.env`, no secrets file is read by any module |
| Environment inventory | No | Dev, staging and production are not named or distinguished anywhere |

**Configuration management.** Configuration is compiled into the code rather than injected, which is a deliberate deviation from twelve-factor factor III (Section 5.5.3) and the reason one image promotes unchanged. The complete configuration surface is six literals.

| Setting | Value and location | Changed by |
|---|---|---|
| Database URL | `sqlite:///./shop.db` — `database.py:4` | Editing source and rebuilding |
| Bind address and port | `0.0.0.0`, `8000` — `Dockerfile:7` | Editing the `CMD` and rebuilding |
| Working directory | `/app` — `Dockerfile:2` | Editing the Dockerfile; also relocates `shop.db` |
| Base image | `python:3.12-slim`, mutable tag — `Dockerfile:1` | Editing the Dockerfile; moves the interpreter and bundled SQLite |
| Advertised version | `1.0.0` — `app.py:12`, surfaced only in `/openapi.json` | Editing source; not visible in logs or headers |
| Pinned dependencies | Seven exact `==` pins — `requirements.txt:1-7` | Editing the file and rebuilding |

**Environment promotion strategy.** Three tiers exist in practice and only the first is defined by the repository.

| Tier | How it runs | What differs from production |
|---|---|---|
| Local development | `pip install -r requirements.txt`, `pytest`, `uvicorn app:app` from the repository root; `shop.db` lands beside the sources | No volume, no container; the host interpreter (3.12.3 observed) replaces the image's Python |
| Image build | `docker build` in a Docker-capable host with registry access and network to PyPI | Adds dependency install and layer caching; produces the only artefact |
| Production | `docker run -p 8000:8000 -v <volume>:/app <image>` plus an external reverse proxy for TLS | Adds a mounted volume (required for data survival) and the edge controls the repository assumes |

Promotion is a manual act: because no configuration varies, "promotion" means running the same image with a volume attached and a proxy in front. Nothing records which image reached which tier — no tag, changelog or deployment record exists (zero git tags, two commits).

**Backup and disaster recovery.** No backup mechanism, schedule, snapshot, replica or restore script exists; copying, replacing or deleting `shop.db` is the entire management toolkit (Section 3.5.4). Two measured recovery behaviours constrain any plan: restoring a `shop.db` under a live process leaves reads serving the old data through pooled connections while writes fail, so the process must be restarted after the file is placed; and a restart without a mounted volume re-creates an empty schema at import (`app.py:11`), making restart a data-loss operation.

| Objective | Achievable as built | Required procedure |
|---|---|---|
| RPO ≤ 24 h | Only by an external file copy; the system itself writes no backup | Scheduled copy of `shop.db` while the writer is quiescent, or a filesystem snapshot of the volume |
| RTO ≤ 1 h | Yes, for a small file, once a copy exists | Stop the container, place the copy at `/app/shop.db`, start the container, verify with `GET /products` |
| Schema rollback | No | `create_all` creates missing tables but never alters existing ones; a model change against a populated file diverges silently |
| Point-in-time recovery | No | `journal_mode = delete` keeps no WAL to replay and no row carries a timestamp, so no intermediate state can be reconstructed |
| Restore verification | Partial | `/health` returns `200` regardless of the store, so verification must include a data-plane request and a write |


## 8.2 Cloud Services

**Cloud services are not used by this system, and none is referenced anywhere in the repository.** The application imports only the standard library, FastAPI/Starlette, SQLAlchemy, Pydantic and Jinja2 (`app.py:1-9`, `database.py:1-2`, `models.py:1-2`, `security.py:1`); no cloud SDK, client library or endpoint appears among the seven pins in `requirements.txt`, and a case-insensitive sweep of all twelve tracked files for provider, storage, queue, database, monitoring and secret-manager terms returned zero matches. There is no cloud account, region, IAM role, key, bucket or managed resource described or consumed.

**Why it does not need any.** The system's only external dependency at runtime is its own filesystem: state lives in one SQLite file opened by relative path (`database.py:4`), passwords are derived locally with PBKDF2 from the standard library (`security.py:5`), templates and static files are baked into the image container (`app.py:13-14`), and the browser client calls the same origin it was served from (`static/app.js:5`). With no database server, cache, broker, object store, identity provider or third-party API in the design, there is no managed service for a cloud provider to substitute for, and the image is deliberately configuration-free so that the same artefact deploys anywhere.

**Services a host still has to supply.** These are the platform capabilities the code assumes exist outside the repository. None is provisioned by it; each is listed with the minimum acceptable version so a provider choice can be evaluated.

| Capability | Minimum requirement | Provider-agnostic options |
|---|---|---|
| Container runtime | Any OCI-compatible runtime able to run a `python:3.12-slim` image and bind a host port; Docker Engine 20.10+ or Podman 4+ suffices | Managed container host, single VM, or bare-metal node |
| Persistent volume | Block or file volume mounted at `/app`, ≥1 GB, with no encryption requirement imposed by the code | Cloud block storage (e.g. AWS EBS gp3, Hetzner Cloud Volume, Fly.io volume) |
| Ingress and TLS | A reverse proxy or load balancer terminating TLS in front of port 8000 and forwarding plain HTTP; the image sets no `--proxy-headers` | Cloud L7 load balancer, or nginx/Caddy/Traefik on the host |
| Log sink | Capture of both the container's stdout and stderr — the access stream and the exception stream are split across them | Platform log driver with 7–30 day retention |
| External prober | HTTP prober for `GET /health` and, because the route ignores the database, for a data-plane route as well | Provider uptime check or any external monitor |

**High availability.** No HA design is possible without changing the application. A second instance opens a second `shop.db` and serves a divergent catalogue (Section 5.5.1 assumption A-2), and `journal_mode = delete` admits a single writer per file (Section 3.5.1), so active-active, read replicas and shared-volume clustering are all unavailable. What a host can offer is serial restart: a supervised single instance with a restart policy and a health-gated redeploy, which converts an instance failure into a short outage rather than data divergence. The `GET /health` blind spot found in Section 6.5.3.1 — `200` while every write returned `500` — means the restart trigger must include a data-plane probe to be meaningful.

**Cost optimisation.** The only levers available are instance size and image pull volume, and both are small: measured resident memory is 73.3 MiB idle and 78.8 MiB under load, so a shared-CPU 512 MB instance fits; the image is ≈43 MB compressed, so pulls are cheap on a single host; and there is no managed-database, cache, queue, CDN or API-gateway line item to optimise because none is used. The one cost the architecture does *not* avoid is the observability and backup stack it omits — those must be bought or the service runs unwatched (Section 6.5).

**Security and compliance considerations for a cloud host.** Because the repository supplies none of these controls, they are entirely the provider's: TLS termination (the image serves plain HTTP on 8000), network access control (the port is exposed on `0.0.0.0` inside the container), volume encryption (the SQLite file is plaintext and root-owned), image registry controls (no scan, SBOM, signature or digest pin — `Dockerfile:1` uses a mutable tag), backup encryption and data residency (nothing in the code selects a region, and a volume placed in a jurisdiction decides the location of all personal data), and audit logging of administrative access to the volume, which holds `users.email` and `password_hash` (`models.py:4-9`).


## 8.3 Containerization

Containerisation is the only packaging mechanism the repository provides, and it is complete enough to run and too incomplete to operate safely. The whole definition is `Dockerfile`, seven instructions, single stage.

**Container platform selection.** Any OCI-compatible runtime will run the image. The `CMD` is in exec form (`Dockerfile:7`), so `SIGTERM` from `docker stop` and from a Kubernetes or ECS runtime reaches uvicorn directly and shuts it down gracefully; there is no shell wrapper, no entrypoint script and no PID-1 reaper concern. The image binds `0.0.0.0:8000`, which is what a mapped port or a pod network requires; `EXPOSE 8000` documents the port but publishes nothing on its own.

| Instruction | Deployment consequence | Gap it leaves |
|---|---|---|
| `FROM python:3.12-slim` | Ships CPython 3.12 and its bundled SQLite; slim carries no compiler toolchain | Mutable tag, no digest pin: the interpreter and SQLite version move without a repository change |
| `WORKDIR /app` | Fixes the import root for `app:app` and the location of `shop.db` | A different working directory at run time silently creates a second, empty database |
| `COPY requirements.txt .` then `RUN pip install --no-cache-dir -r requirements.txt` | Dependency layer stays cached across source edits; installs site-wide as root with no virtual environment | `--no-cache-dir` reduces layer size but nothing else; no hash verification of the download |
| `COPY . .` | Places `app.py`, templates and static assets at `/app` | No `.dockerignore`, so `tests/`, `.pytest_cache/`, `__pycache__/` and any local `shop.db` enter the image |
| `EXPOSE 8000` | Metadata only | No port is actually published without `-p 8000:8000` |
| `CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]` | One foreground process, exec form, signals delivered | No `--workers`, `--reload`, `--log-level`, `--log-config`, `--proxy-headers` or TLS flag; no `HEALTHCHECK`, `USER`, `ENV`, `ARG` or label anywhere in the file |

**Base image strategy.** One stage from `python:3.12-slim`, unpinned by digest (assumption A-8): the tag resolves to a `3.12.x` interpreter whose bundled SQLite determines the observed `journal_mode = delete` and `foreign_keys = 0` behaviour (Section 3.5.1). A distroless or Alpine base would shrink the image further but is not used, and the slim variant's lack of a compiler means any dependency that ever needs an sdist build fails at `pip install` rather than at run time. Multi-stage pruning is absent, so the test-only pins `pytest==8.3.4` and `httpx==0.28.1` ship into the runtime image along with the whole of `requirements.txt`.

**Image versioning.** There is no image versioning in the repository: zero git tags, no changelog, no `LABEL org.opencontainers.image.*`, no build number and no digest recorded anywhere. The only version string is the literal `version="1.0.0"` passed to `FastAPI(...)` (`app.py:12`), which appears in `/openapi.json` but not in any log line, header or health response — so a running container cannot be matched to a commit. Image tags are therefore chosen by the operator and carry no provenance.

| Versioning artefact | Present | Effect |
|---|---|---|
| Git tag or release | No — zero tags, two commits | No immutable reference to build from |
| Image label with revision | No | `docker inspect` cannot reveal the source revision |
| Version in `/health` or headers | No — `GET /health` returns the constant `{"status": "ok"}` | No runtime confirmation of deployed version |
| Version in OpenAPI document | Yes — `1.0.0` in `/openapi.json` | Only visible to a caller who fetches the schema |

**Build optimisation techniques.** The one technique used is deliberate and correct: `COPY requirements.txt .` precedes `RUN pip install` and `COPY . .`, so the dependency layer survives source edits (`Dockerfile:3-5`). `--no-cache-dir` keeps pip's wheel cache out of the layer. Everything else worth doing is absent: no `.dockerignore` (build context is the entire repository plus any local `shop.db` and caches), no multi-stage split to keep test dependencies out of production, no `--mount=type=cache` for the pip cache, no compression of templates or static assets (there are none to compress beyond a 9-line script), no pinned digest for reproducibility, and no `HEALTHCHECK` to shorten failure detection. Measured for scale: the source tree is 108 KB and `.git` 244 KB, while the base image dominates at ≈43 MB compressed and ≈130–150 MB unpacked, and the seven pins resolve to 30 distributions totalling 89 MB of site-packages.

**Security scanning requirements.** Nothing is scanned, signed or verified today — no Trivy/Grype/Snyk invocation, no SBOM, no cosign signature, no admission policy, and the image runs as root because no `USER` instruction exists. A minimum viable control set for this image is short and can be applied without changing the application.

| Control | Current state | Requirement |
|---|---|---|
| Base image digest pin | Mutable `python:3.12-slim` tag | Pin the digest and refresh deliberately; the interpreter carries the SQLite version the code depends on |
| Vulnerability scan | None | Scan the built image in the pipeline; block on critical findings in the base layers and in the 30 pinned-and-transitive distributions |
| SBOM | None | Generate at build (SPDX or CycloneDX) and store beside the image; the dependency set is small enough to review |
| Signature and provenance | None | Sign the pushed image and record the source commit as a label |
| Runtime user | Root, no `USER` instruction | Add a non-root user and `chown` the `/app` volume, or accept root and rely on namespace isolation |
| Registry access | No registry integration exists | Push to a private registry with immutable tags and pull credentials held by the host |


## 8.4 Orchestration

**Orchestration is not applicable to this system.** The deployable unit is one container running one process (`Dockerfile:7` declares no `--workers`), and the application's storage model forbids scale-out: each replica resolves `sqlite:///./shop.db` (`database.py:4`) to its own working directory, `create_all` creates an empty schema on a missing file (`app.py:11`), and `journal_mode = delete` permits one writer per file (Section 3.5.1). A scheduler that placed two replicas of this image would serve two divergent catalogues, so there is nothing for a Kubernetes Deployment, ECS Service or Nomad job to usefully scale. No orchestration manifest of any kind exists in the repository or in its history.

**What the platform must still provide.** Single-container supervision covers the operational needs that orchestration would otherwise address, and each control maps to a specific measured behaviour.

| Control | Setting for this image | Reason |
|---|---|---|
| Restart policy | `unless-stopped`, with a backoff limit (e.g. 3 restarts/hour alerts) | Replaces crash recovery; each restart re-creates an empty schema unless the volume is present |
| Port mapping | `-p 8000:8000`, or an L7 proxy in front of it | `EXPOSE 8000` publishes nothing; TLS is external (assumption A-6) |
| Volume mount | A named volume or host path at `/app` | The only way `shop.db` survives a container replacement |
| Liveness probe | `GET /health`, interval 30 s, 2 s timeout, 3 failures | The route is 15 bytes and ~0.17 ms, so a short timeout costs nothing |
| Readiness probe | `GET /products` or `GET /orders/1` (accepting `404`), interval 30 s, 5 s timeout | `/health` answers `200` while every write returns `500`, so it cannot gate traffic |
| Resource limits | 1 vCPU, 512 MiB memory (measured 73–79 MiB resident) | A limit below the credential workload's CPU need queues requests rather than failing them |
| Concurrency ceiling | Accept the framework's 40-token worker ceiling; one writer to SQLite | Both limits are structural, so autoscaling on CPU would only add divergent stores |
| Log capture | Both streams (`docker logs` includes stdout and stderr) | Access lines go to stdout, tracebacks to stderr; capturing one loses the other |

**Auto-scaling configuration.** Not applicable in any dimension: horizontal scaling is unsound for the data model, and vertical scaling has one measured lever — the PBKDF2 workload at 120,000 iterations per credential operation, which consumed 3.28 s of wall time for 128 credential operations at 32-way concurrency on a 64-core host (39 requests/s). A container CPU quota below one core turns that into queueing that nobody can observe, because no latency metric is exported (Section 6.5.3.2). The only defensible scaling rule today is a manual one: monitor the external probe duration and raise the CPU allocation when credential latency climbs.

**Resource allocation policies.** None exist in code, and none can be expressed there: the image declares no `ENV`, no `ARG` and no configuration file, so every allocation is a run-time flag on the host. The three that matter are memory (512 MiB), CPU (1 core) and the volume size (1–10 GB), and all three are host-side decisions recorded nowhere in the repository.


## 8.5 CI/CD Pipeline

No CI/CD pipeline exists. There is no `.github/workflows`, no `Jenkinsfile`, no `.gitlab-ci.yml`, no `.circleci`, no `azure-pipelines.yml`, no `Makefile` and no task runner on any of the four refs; the history is two commits (`Initial commit` adding the one-line `README.md`, then `Add files via upload` adding the other eleven files) and the work arrived by direct upload rather than by review. Everything a pipeline would automate is performed by hand, and the two sub-sections below separate what is missing from what a pipeline for this artefact would have to do.

### 8.5.1 Build Pipeline

**Source control triggers.** None. Nothing runs on push, pull request, tag or schedule. The four refs (`main`, `origin/main`, `origin/2611_01`, `origin/0112_01`) hold the same twelve paths, there are no tags, and the remote is a single GitHub repository used as a file host. The consequence is direct: a commit that breaks the application is indistinguishable from one that does not until someone runs the commands below.

| Stage | Present | Evidence |
|---|---|---|
| Trigger on push or pull request | No | No CI configuration on any ref |
| Automated test run | No — `pytest` is run by hand; measured 3 tests in 0.37 s (0.62 s wall) from the repository root | `tests/test_api.py`, `tests/test_e2e.py` |
| Lint, format or type check | No — no `ruff`, `black`, `flake8`, `isort`, `mypy` or `pyright` configuration or pin | `requirements.txt` holds seven runtime and test pins only |
| Coverage measurement | No | No coverage tool pinned |
| Image build | No — `docker build` is manual | `Dockerfile:1-7` |
| Image push or registry login | No | No registry reference anywhere |

**Build environment requirements.** Two build paths exist and both are minimal. The container path needs a Docker-capable host with network access to Docker Hub (base image) and PyPI (seven pins resolving to 30 distributions), no compiler toolchain on the host, and no credentials — nothing in the build authenticates to a private index. The local path needs CPython 3.12 (3.12.3 observed), `pip install -r requirements.txt`, and a writable working directory because importing `app.py` creates `shop.db` as a side effect (`app.py:11`). `pytest` must run from the repository root so that `from app import app` resolves; there is no `conftest.py`, `pytest.ini` or `pyproject.toml` to fix paths.

**Dependency management.** Seven exact pins in one flat file and no lock: `fastapi==0.115.12`, `uvicorn[standard]==0.34.0`, `sqlalchemy==2.0.38`, `pydantic[email]==2.10.6`, `jinja2==3.1.5`, `pytest==8.3.4`, `httpx==0.28.1`. Direct versions are reproducible, transitive versions are not — a resolution performed today produced `starlette 0.46.2`, `pydantic_core 2.27.2`, `anyio 4.16.0`, `httptools 0.9.0`, `uvloop 0.23.0`, `watchfiles 1.3.0`, `websockets 17.4`, `email-validator 2.4.0` and 21 further distributions, none of them constrained by the repository. There are no hashes, no index URL, no constraints file and no `-r` include, and crucially no dev/production split: `pytest` and `httpx` are installed in the runtime image, so exactly what is tested is what ships.

**Artifact generation and storage.** The image is the only artefact. It is never pushed, archived, labelled with a revision or signed; a rebuild from the same context at a later date can differ because the base tag is mutable and transitive dependencies float. No wheel, sdist, SBOM or checksum is produced.

**Quality gates.** One gate exists in substance and none in automation: the three tests in `tests/`, which cover `GET /health`, the `422` rejection of a negative price and one end-to-end register → login → create product → create order → read order sequence. They raise `TestClient(app)` in-process, so they exercise routing, validation, dependency injection, hashing and persistence without a server or socket — a good trigger for a pipeline and a thin gate for a release.

| Proposed gate | Command or check | Rationale from observed behaviour |
|---|---|---|
| Tests | `pytest -q` from the repository root | Costs under a second; catches route, schema and persistence regressions |
| Migration-safety check | Fail the build when `models.py` changes without a documented store migration | `create_all` never alters an existing table (`app.py:11`); today such a change ships silently |
| Image build and scan | `docker build`, then a vulnerability scan and SBOM generation | The image runs as root from a mutable base tag with no scan or SBOM |
| Configuration-drift check | Assert that no environment variable is read, so the image stays portable | The whole promotion model depends on the image being configuration-free |
| Health contract check | Assert `GET /health` returns exactly `{"status": "ok"}` | `tests/test_api.py:6-7` already fixes the body as a contract that probes depend on |

### 8.5.2 Deployment Pipeline

**Deployment strategy.** Manual, single-instance replacement: `docker build`, `docker run -p 8000:8000 -v <volume>:/app <image>`, with a reverse proxy supplying TLS. Blue-green and canary are both unavailable in a meaningful form. A canary would run a second instance against a second `shop.db`, so the two versions would not share data and the comparison would measure nothing; a blue-green switch would have to move the volume or restart the process anyway, because the store is a file inside one instance's working directory. What remains is stop-and-replace with a short interruption, which is the only strategy the storage model supports.

| Strategy | Feasible | Why |
|---|---|---|
| Recreate (stop, start) | Yes | One process, one file; brief downtime, no divergence |
| Rolling | No | Overlap requires two instances, hence two stores |
| Blue-green | No — nominal only | The idle colour would hold a stale copy of the database, not a warm standby |
| Canary | No | Two versions, two stores, no comparable traffic |
| Rollback via image tag | Yes, operator-chosen tag | The previous tag must have been recorded by hand; no deployment record exists |

**Environment promotion workflow.** There is no automated promotion and no definition of environments to promote between (Section 8.1.2). Promotion is: build once, run the same image in the next tier with a volume and a proxy. Because no configuration varies, nothing has to be promoted *with* the image, which is simultaneously the design's strength (no per-environment drift) and its weakness (no way to point a staging instance at a separate database without editing `database.py:4` and rebuilding).

**Rollback procedures.** Rollback is a manual re-run of the previous image tag plus, when the change touched `models.py`, a restore of `shop.db` from a copy taken before the deploy — the only schema rollback available, since `create_all` cannot alter or drop anything. That copy is not produced by anything in the repository, so a rollback to an earlier schema is only possible if the operator took it. Verified restoration sequence: stop the container, place the file at `/app/shop.db`, start the container, then confirm with a data-plane read and a write — `/health` alone is insufficient because it returns `200` regardless of store state (Section 6.5.3.1).

**Post-deployment validation.** Four checks, in order, all against the deployed instance.

| Check | Command | Pass condition |
|---|---|---|
| Liveness | `GET /health` | `200` with body `{"status":"ok"}` |
| Data plane | `GET /products` | `200` with a JSON array, proving a session opens and a table reads |
| Write path | `POST /products` with a valid body (`name` ≥2 chars, `price` >0, `stock` ≥0) | `201` — proves the store is writable, which `/health` cannot show |
| Persistence | Restart the container and repeat `GET /products` | The created product is still present, proving the volume is mounted at `/app` |

**Release management process.** None exists. There is no version tag, changelog, release note, deployment log or approval step; `version="1.0.0"` is a literal in `app.py:12` that no deploy changes. Two release-hygiene items would remove most of the ambiguity at negligible cost: a git tag per release mirrored into an image tag and an `org.opencontainers.image.revision` label, and a one-line deployment record (image tag, commit, host, time) kept outside the repository.


## 8.6 Infrastructure Monitoring

Infrastructure monitoring is entirely platform-side. The repository contains no agent, exporter, sidecar, probe configuration, metric route, alert rule or log configuration, and nothing in the image instructs the runtime to check itself — the closest artefact is the liveness route `GET /health` returning a constant (`app.py:20-22`), which the image never calls because `Dockerfile` declares no `HEALTHCHECK`. The application-level observability picture is documented in Section 6.5; this sub-section covers only the infrastructure signals a host must produce to run the container, and it deliberately separates what is measurable from what is not.

**Resource monitoring.** Visibility into the process is limited to what the container runtime reports. Measured baselines make the thresholds meaningful: resident memory 73.3 MiB idle and 78.8 MiB under 32-way credential load, 5 to 16 threads, one process, and a store file of 32–45 KB.

| Resource signal | Source | Available today | Threshold worth alerting on |
|---|---|---|---|
| Memory (RSS) and limit | Container runtime cgroup metrics | Yes, from the host | Above 400 MiB sustained against a 512 MiB limit |
| CPU usage and throttling | Container runtime cgroup metrics | Yes, from the host | Any sustained throttling on the credential path, where latency rises silently |
| Restarts and exit codes | Container runtime events | Yes, from the host | More than 3 restarts in an hour — each restart without a volume re-creates an empty schema |
| Volume free space | Filesystem metric on the mounted volume | Yes, from the host | Below 10% free; no retention or compaction exists inside the application |
| Store size and row counts | `stat` on `shop.db`; read-only SQL against `users`, `products`, `orders` | Yes, from the host | Growth with no corresponding traffic, which would indicate a retry loop |
| In-process counters (requests, latency, errors) | Would have to be added to `app.py` | No | Not available: no middleware, no exporter, no `/metrics` route |

**Performance metrics collection.** The only per-request record the container emits is uvicorn's access line on stdout — client socket, method, path and status, with no duration and no response size — while startup lines and tracebacks go to stderr. A host that captures both streams can derive request rate and status mix; it cannot derive latency percentiles, saturation or database timing. The nearest latency proxy is an external prober's own wall-clock measurement, which includes network and proxy time. Measured reference points for sizing an expectation: `GET /health` at 15 bytes and ~0.17 ms, `GET /products` at 2.71 ms and 10,565 bytes at 200 rows, `POST /login` at 20.27 ms median from PBKDF2, and a 39 requests/s combined credential throughput at 32-way concurrency on this host (Section 6.5.3.2).

**Cost monitoring and optimisation.** No cost instrument exists — no resource tags, no budget alarm, no billing export, no per-environment labelling — because nothing in the repository provisions or names resources. Because the workload is a single container plus one volume with no managed services, the cost surface is small enough to track in a spreadsheet; the two figures that matter are instance-hours for the host and volume GB-months (Section 8.7). The one cost that grows silently is log ingest, since access lines accumulate at roughly one line per request with no rotation, retention or sampling anywhere in the application.

**Security monitoring.** Nothing is monitored, logged or rate-limited at the infrastructure layer: no WAF, no ingress rate limit, no audit log of administrative access, and no record of who started or replaced the container. Inside the application, `POST /login` returns one undifferentiated `401` for both an unknown email and a wrong password (`app.py:35-36`), so the only detectable credential signal is a per-source burst of `401` status codes in the access stream; no rate limit, lockout or CAPTCHA exists to slow such a burst. Tracebacks on stderr carry bound SQL parameters, so a log store fed from stderr holds names, email addresses and password verifiers (Section 6.5.2.2) — an exposure that must be handled by redaction or short retention at the platform.

| Security control (host-side) | Present in image | Host requirement |
|---|---|---|
| Non-root execution | No — no `USER` instruction | Run with a dropped capability set or a user namespace; the volume must then be writable by that uid |
| Network exposure | `0.0.0.0:8000`, plain HTTP | Restrict ingress to the proxy; never publish 8000 to the internet |
| TLS | No listener, no flag | Terminate at the proxy; forward `X-Forwarded-*` only if a proxy header flag is added |
| Secrets | None needed at runtime | No secret store integration exists; adding one requires a code change since no environment variable is read |
| Image integrity | Mutable base tag, no signature | Scan and pin at the registry, since nothing in the build verifies either |
| Administrative audit | None | Record container start/stop/replace and volume access at the platform |

**Compliance auditing.** No audit trail of data access or change exists in the application — no `created_at`, no soft delete, no history table, no admin route and no delete route (`models.py:4-24`), and no request identifier links a log line to a record. Auditing is therefore limited to what the platform retains: container lifecycle events, and the two uvicorn streams for as long as the log driver keeps them. Any requirement for who-changed-what cannot be met without a schema change and an application logging change, both of which this section can specify but neither of which is present.


## 8.7 Resource Sizing, Cost Estimates and External Dependencies

Sizing and cost follow from two facts: the process is small (73.3 MiB idle, 78.8 MiB under load, single worker) and its expensive operation is CPU-bound password derivation (20.27 ms per credential call, PBKDF2 at 120,000 iterations). Storage is a single SQLite file that grows in 4 KB pages, and network need is one inbound plain-HTTP port.

**Resource sizing guidelines.** Allocations below are derived from the measured footprint, not from vendor guidance, and each leaves the headroom the observability gaps demand.

| Profile | vCPU / memory / volume | Basis and caveat |
|---|---|---|
| Demo, single user | 0.25–0.5 vCPU, 256 MiB, 1 GB | Fits the 73–79 MiB resident footprint; credential latency degrades first because every `POST /login` holds a thread for ~20 ms |
| Small production | 1 vCPU, 512 MiB, 10 GB | Absorbs a burst of registrations (about 50 derivations per core-second) and removes any volume concern; the image needs ≈200–250 MB of the disk beside the store |
| Ceiling to plan against | Write throughput bounded by one SQLite writer; concurrency bounded by 40 worker tokens | Neither ceiling rises with more replicas, since a second replica serves a second database |
| Memory floor | 128 MiB is the practical minimum | The interpreter plus the 30 pinned distributions need ~73 MiB before any request; below that the kernel kills the process on the first traceback |

**Infrastructure cost estimates.** Figures are monthly list prices for continuous operation (730 hours) at public rates checked on 2026-12-01 and rounded to the cent; they exclude bandwidth egress, registry storage and any monitoring or backup service, which the repository also does not provide.

| Hosting option | Monthly compute | Monthly volume (10 GB) | Monthly total |
|---|---|---|---|
| Fly.io `shared-cpu-1x`, 512 MB | $3.69 | $1.50 | $5.19 |
| AWS Fargate, x86, 0.5 vCPU / 1 GB | $18.02 | $0.80 (EBS gp3) | $18.82 |
| AWS Fargate, ARM, 0.5 vCPU / 1 GB | $14.42 | $0.80 (EBS gp3) | $15.22 |
| Hetzner Cloud CX23 (2 vCPU / 4 GB / 40 GB) | €5.99 including IPv4 | €0.57 (volume rate) | ≈ €6.56, subject to stock availability |

Rates used: Fargate us-east-1 Linux $0.04048 per vCPU-hour and $0.004445 per GB-hour (ARM $0.03238 / $0.003556), Fargate including 20 GB ephemeral storage per task; EBS gp3 $0.08 per GiB-month; Fly.io machines $3.69 per 512 MB month and volumes $0.15 per GB-month; Hetzner volumes €0.0572 per GB-month. The spread between the cheapest and most expensive option is roughly 3.6×, and it buys portability and provider tooling rather than capacity — the workload does not justify a larger instance at any tier.

**Costs the gaps would add.** Nothing in the repository spends money beyond compute and disk, which is exactly why it is unmonitored and unbacked-up. Closing those gaps adds line items a real budget must carry: a log sink retaining both streams for 7–30 days (access lines at roughly one per request and ~62 bytes each, plus 7 KB tracebacks on the unhandled-exception path), a private registry holding each ≈43 MB image tag, encrypted backup storage for `shop.db` copies with its retention window, and an external prober or uptime service. They are small in absolute terms and entirely absent from the system as built.

**External dependencies.** Four external things are contacted and none of them at request time for API traffic, which is what keeps the runtime free of egress requirements.

| Dependency | Used at | Pin or version | Effect if unavailable |
|---|---|---|---|
| Docker Hub `python:3.12-slim` | Image build only | Mutable tag, no digest; ≈43 MB compressed | Builds fail; a moved tag changes the interpreter and bundled SQLite behaviour |
| PyPI default index | Image build and local install only | Seven exact `==` pins resolving to 30 distributions | Builds and fresh installs fail; running containers are unaffected |
| `cdn.jsdelivr.net` | Browser view of `/docs` and `/redoc` | FastAPI defaults, unpinned | Documentation UI fails to render; `/openapi.json` and all API routes keep working |
| `fonts.googleapis.com` | Browser view of `/docs` and `/redoc` | FastAPI defaults, unpinned | Swagger UI fonts fall back; no functional impact |

Not dependencies: there is no database server, cache, message broker, identity provider, payment gateway, email sender, object store, DNS-based service discovery or third-party API call anywhere in the twelve tracked files. The service's only runtime peer is its own filesystem.


## 8.8 Infrastructure Diagrams

Four diagrams record the infrastructure as built. Each renders the components the repository does *not* contain as named nodes, because the omissions are the operative facts: no orchestrator, no pipeline, no staging tier and no edge layer inside the tree.

### 8.8.1 Infrastructure Architecture Diagram

The whole runtime is one container holding one process and one file, built from a repository with two commits and no tags, and fronted by a proxy the code assumes exists (`Dockerfile:7`, assumption A-6).

```mermaid
flowchart TB
    subgraph BuildPlane["Build plane — operator workstation"]
        Repo["Git repository<br/>12 tracked files, 108 KB<br/>2 commits, 0 tags"]
        DockerBuild["docker build<br/>single stage, 7 instructions"]
        PyPI[("PyPI default index<br/>7 pins, 30 distributions")]
        Hub[("Docker Hub<br/>python:3.12-slim, about 43 MB")]
    end
    subgraph EdgePlane["Edge — supplied outside the repository"]
        Proxy["Reverse proxy / TLS terminator<br/>assumption A-6"]
        Browser["Browser<br/>index.html and app.js, same origin"]
    end
    subgraph HostPlane["Host plane — one container host"]
        Container["Container: python:3.12-slim plus /app<br/>root user, no HEALTHCHECK, no USER"]
        Uvicorn["uvicorn app:app<br/>0.0.0.0:8000, one worker<br/>RSS 73 to 79 MiB"]
        Volume[("Volume mounted at /app<br/>shop.db, 32 to 45 KB measured")]
        Streams["stdout access lines<br/>stderr tracebacks"]
    end
    Repo --> DockerBuild
    Hub --> DockerBuild
    PyPI --> DockerBuild
    DockerBuild --> Container
    Container --> Uvicorn
    Uvicorn --> Volume
    Uvicorn --> Streams
    Browser --> Proxy
    Proxy --> Uvicorn
```

*Figure 8.8.1-1 — Infrastructure architecture. Everything left of and above the container is manual; the only durable state is the volume, and the only telemetry egress is the two uvicorn streams. No orchestrator, registry, log store or prober appears because none exists in the repository.*

### 8.8.2 Deployment Workflow Diagram

The workflow is a sequence of manual steps with three gates that distinguish a working deployment from one that will lose data. The gates exist because `GET /health` cannot see the store: it answers `200` while every write returns `500`.

```mermaid
flowchart TD
    Commit["Commit uploaded to origin/main<br/>no trigger fires"] --> Test["pytest run by hand<br/>3 tests, 0.37 s"]
    Test --> Build["docker build -t tag ."]
    Build --> Run["docker run -v vol:/app -p 8000:8000"]
    Run --> Live{"GET /health returns 200?"}
    Live -->|no| Stop["Stop container<br/>manual rollback only"]
    Live -->|yes| Data{"GET /products returns 200?"}
    Data -->|no| Stop
    Data -->|yes| Write{"POST /products returns 201?"}
    Write -->|no| Stop
    Write -->|yes| Persist{"Product still present<br/>after restart?"}
    Persist -->|no| NoVol["Volume not mounted<br/>empty schema recreated at import"]
    Persist -->|yes| Record["Record image tag by hand<br/>no deployment record exists"]
    NoVol --> Stop
    Stop --> Rebuild["Re-run previous tag<br/>restore shop.db copy if models changed"]
```

*Figure 8.8.2-1 — Deployment workflow. Neither the test gate nor the build gate is automated; the three post-deploy gates are the minimum that proves liveness, data-plane reachability, writability and volume persistence.*

### 8.8.3 Environment Promotion Flow

Promotion moves one configuration-free image from a local interpreter to a container, with no staging tier and no per-environment settings. Nothing varies between tiers except the volume and the proxy, which is why the same artefact can be promoted unchanged — and why there is no way to give a staging instance its own database without editing `database.py:4`.

```mermaid
flowchart LR
    subgraph LocalTier["Local development tier"]
        L1["pip install -r requirements.txt"]
        L2["pytest from repository root"]
        L3["uvicorn app:app<br/>shop.db beside sources"]
    end
    subgraph ArtefactTier["Single artefact"]
        Image["Same image everywhere<br/>no ENV, no ARG, no env var read"]
    end
    subgraph ProdTier["Production tier"]
        P1["docker run with volume at /app"]
        P2[("shop.db on mounted volume")]
    end
    L1 --> L2 --> L3 --> Image --> P1 --> P2
    NoStaging["No staging tier<br/>no compose, manifest or IaC"] -.-> Image
    NoConfig["No per-environment configuration<br/>promotion equals the same image"] -.-> P1
```

*Figure 8.8.3-1 — Environment promotion. The dotted nodes are the two absences that define the flow: no staging tier exists, and no environment-specific configuration can be applied without a rebuild.*

### 8.8.4 Network Architecture

The network is one inbound TCP port carrying plain HTTP, one same-origin browser client, and no runtime egress. Firewalling, TLS and any proxy header handling sit entirely outside the image.

```mermaid
flowchart LR
    subgraph Internet["Untrusted network"]
        Client["Browser client<br/>same-origin fetch to /products"]
        Docs["cdn.jsdelivr.net and fonts.googleapis.com<br/>only when /docs or /redoc is viewed"]
    end
    subgraph HostEdge["Deployment host — not described in the repository"]
        FW["Firewall / security group<br/>inbound 8000 restricted to the proxy"]
        EdgeProxy["TLS terminator<br/>plain HTTP upstream, no proxy-header flag"]
    end
    subgraph ContainerNs["Container network namespace"]
        Port["TCP 8000 plain HTTP<br/>EXPOSE 8000 is metadata only"]
        Router["uvicorn app:app<br/>8 routes, /static mount, /docs"]
        Store[("shop.db<br/>no listener, no auth, root-owned")]
    end
    Egress["Runtime egress: none required"]
    Client --> FW
    FW --> EdgeProxy
    EdgeProxy --> Port
    Port --> Router
    Router --> Store
    Client --> Docs
    Router -.-> Egress
```

*Figure 8.8.4-1 — Network architecture. One ingress path to port 8000 through an external TLS terminator; the store has no network surface at all. The one outbound dependency is a browser fetching the Swagger UI assets, which affects `/docs` rendering only, never the API.*


## 8.9 References

Every claim in this section was read from the twelve tracked files, verified against all four git refs, or measured on an unmodified copy of the repository running its own pinned dependency set in a throwaway virtual environment. Repository timings and throughput in this section that are not marked as measured here come from the runtime measurements recorded in Section 6.5.3.2, taken against the same pins on the same host class. Nothing in the repository was modified, and the working tree was restored after measurement.

Repository files cited as evidence:

- `Dockerfile` — the entire deployment artefact: `FROM python:3.12-slim` with a mutable tag (`Dockerfile:1`), `WORKDIR /app` (`Dockerfile:2`), the dependency-then-source copy order (`Dockerfile:3-5`), `EXPOSE 8000` (`Dockerfile:6`), and the exec-form single-process `CMD` with no workers, TLS, log configuration, `USER`, `HEALTHCHECK`, `ENV` or `ARG` (`Dockerfile:7`).
- `requirements.txt` — the seven exact pins (`requirements.txt:1-7`); evidence of one flat dependency set with no dev/production split, no hashes, no index URL and no lock file, and the basis of the 30-distribution, 89 MB site-packages measurement.
- `app.py` — the ASGI entry point, the constant liveness body used as the only health surface (`app.py:20-22`), the import-time `Base.metadata.create_all` that makes restart a schema operation (`app.py:11`), the `FastAPI(title="Shop Demo API", version="1.0.0")` literal that is the system's only version string (`app.py:12`), the `/static` mount and `Jinja2Templates` wiring (`app.py:13-14`), and the undifferentiated `401` on the login path (`app.py:35-36`).
- `database.py` — `create_engine("sqlite:///./shop.db", connect_args={"check_same_thread": False})`, the working-directory-relative store path that fixes the volume mount point and forbids horizontal scaling (`database.py:4`), and the session factory and request-scoped generator (`database.py:5-13`).
- `models.py` — the three tables and columns (`models.py:4-24`), cited for the personal data at rest (`email`, `password_hash`), the absence of any timestamp or audit column, and the uniqueness rule on `email`.
- `security.py` — `hash_password` and `verify_password` (`security.py:3-14`): PBKDF2-HMAC-SHA256 at 120,000 iterations with a 16-byte salt, the source of the credential CPU cost that drives the sizing guidance.
- `schemas.py` — the field bounds (`name` 2–80/2–120 characters, `price > 0`, `stock ≥ 0`, `password` 8–128) used as the valid write payload in the post-deployment validation step (`schemas.py:3-16`).
- `static/app.js` — the same-origin `fetch("/products")` client (`static/app.js:5`), evidence that no runtime egress or third-party call exists.
- `templates/index.html` — the single four-line page baked into the image, evidence that no build step, CDN asset or asset pipeline is required.
- `tests/test_api.py` — `test_health` asserting equality with `{"status": "ok"}` (`tests/test_api.py:6-7`), the health contract a probe must match, and the `422` validation test.
- `tests/test_e2e.py` — the register, login, product, order and read-back sequence, the only end-to-end exercise a pipeline would run.
- `README.md` — ten bytes, `# PIT_7651`; evidence that no deployment, operations or recovery documentation exists.
- `tests/`, `static/`, `templates/` — the three folders in the tree; between them they hold the test suite, the browser client and the template, and none contains a CI, deployment, monitoring or backup artefact.
- repository root (`""`) — enumerated exhaustively: twelve tracked files, two commits (`49db88d` "Initial commit" for `README.md`; `cb0d290` "Add files via upload" for the other eleven), zero tags, and four refs (`main`, `origin/main`, `origin/2611_01`, `0112_01`) listing the same twelve paths. No `.github`, `.gitlab-ci.yml`, `Jenkinsfile`, Docker Compose, Kubernetes, Helm, Terraform, CloudFormation, Pulumi, Ansible, `.dockerignore`, `.gitignore`, lock file or `.env` exists, and `git grep -i` across all tracked files for deployment, container, orchestration, provisioning, backup, monitoring and environment-variable terms returned zero matches.

Specification sections relied on rather than re-derived:

- Section 3.5 — the primary data store, its pragmas (`journal_mode = delete`, `foreign_keys = 0`), the single-writer constraint and the storage requirements reused in 8.1.2 and 8.4.
- Section 3.6 — the development toolchain, build system and the Dockerfile instruction table, extended here with versioning, scanning, build-optimisation and pipeline requirements.
- Section 5.5.1 — assumptions A-1 (stable writable working directory), A-2 (one process owns the store) and A-6 (TLS supplied outside the repository), all cited in 8.1.1, 8.2 and 8.8.4.
- Section 6.5 — the observability inventory, the liveness-versus-readiness gap and the runtime baselines used as external reference points in 8.4 and 8.6.
- Section 6.5.3.2 — the measured latency, payload and concurrency baselines cited for `/health`, `/products` and `POST /login`.

Runtime measurements taken for this section (throwaway virtual environment built from `requirements.txt`, `uvicorn app:app` over loopback, 64-core host): resident memory 75,092 KB idle and 80,700 KB under 32-way concurrency with 5 to 16 threads; 128 credential operations in 3.28 s (39 requests/s); `shop.db` 32,768 bytes after three products and 45,056 bytes after 64 users; 89 MB of site-packages across 30 distributions; source tree 108 KB and `.git` 244 KB; `pytest` 3 passed in 0.37 s.

External sources used for image size and list pricing only, never for repository behaviour:

- [web] Docker Hub registry API, `python:3.12-slim` tag metadata — compressed image size 43,254,974 bytes for linux/amd64 (https://hub.docker.com/v2/repositories/library/python/tags/3.12-slim); with published unpacked measurements of 115–150 MB for the slim base.
- [web] Amazon Web Services, Fargate pricing — $0.04048 per vCPU-hour and $0.004445 per GB-hour for Linux/x86, $0.03238 and $0.003556 for Linux/ARM in us-east-1, with 20 GB ephemeral storage included per task (https://aws.amazon.com/fargate/pricing/).
- [web] Amazon Web Services, EBS gp3 pricing — $0.08 per GiB-month for 3,000 IOPS and 125 MB/s included, used for the 10 GB volume line.
- [web] Fly.io resource pricing — `shared-cpu-1x` 512 MB at $3.69 per month and volumes at $0.15 per GB-month (https://fly.io/docs/about/pricing).
- [web] Hetzner Cloud pricing and changelog — CX23 at €5.99 per month including the primary IPv4, volumes at €0.0572 per GB-month, and the retirement of CX22 on 1 January 2026 (https://www.hetzner.com/cloud/cost-optimized, https://docs.hetzner.cloud/changelog).


# 9. Appendices

## 9.1 Supplementary Technical Reference

This appendix consolidates the reference material that supports Sections 1 through 8 without restating them. Everything below was read from the twelve tracked files at commit `cb0d290` or measured against a copy of the repository running the seven pins in `requirements.txt` on Python 3.12.3. Material already tabulated elsewhere is cited rather than repeated: dependency metadata and supply-chain posture in Section 3.3, DDL, pragmas and query behaviour in Section 6.2, and throughput, latency and capacity envelopes in Sections 5.4.5 and 6.1.

### 9.1.1 Repository Manifest

| Path | Lines | Bytes | Role |
|---|---|---|---|
| `app.py` | 64 | 2 856 | ASGI application object, eight route handlers, template and static wiring |
| `models.py` | 24 | 960 | The three ORM models: `users`, `products`, `orders` |
| `tests/test_e2e.py` | 19 | 917 | Purchase-workflow integration test |
| `schemas.py` | 16 | 450 | Three Pydantic request contracts with length and range bounds |
| `security.py` | 14 | 538 | PBKDF2-HMAC-SHA256 hash and verify helpers |
| `database.py` | 13 | 384 | Engine, session factory, declarative `Base`, `get_db` dependency |
| `tests/test_api.py` | 11 | 326 | Liveness and validation-failure tests |
| `static/app.js` | 9 | 447 | Browser click handler for `GET /products` |
| `Dockerfile` | 7 | 197 | Single-stage build: interpreter, `pip install`, `COPY`, `uvicorn` `CMD` |
| `requirements.txt` | 7 | 129 | Seven exact pins serving both runtime and tests |
| `templates/index.html` | 4 | 391 | Landing page: `#load` button, `#output` panel |
| `README.md` | 0 | 10 | Single line `# PIT_7651`, no trailing newline; documents nothing |

The twelve files total 188 lines and 7 605 bytes across the root, `static/`, `templates/` and `tests/`, the last three holding exactly one or two files each. There is no `__init__.py`, no package directory, no `conftest.py`, no `LICENSE`, no `.dockerignore`, no `.gitignore` at the root, no lock file, no `pyproject.toml` or `setup.py`, and no workflow, compose, Kubernetes, Helm or Terraform manifest anywhere in the tree.

### 9.1.2 Artifact and Import Map

```mermaid
flowchart TD
    subgraph RuntimeProc["Runtime process: uvicorn app:app"]
        APP["app.py<br/>8 route handlers"]
        DBMOD["database.py<br/>engine · SessionLocal · get_db"]
        MODEL["models.py<br/>User · Product · Order"]
        SCHEMA["schemas.py<br/>3 request contracts"]
        SECMOD["security.py<br/>hash_password · verify_password"]
        STORE[("shop.db<br/>SQLite file, CWD-relative")]
    end
    subgraph BrowserLayer["Browser"]
        PAGE["templates/index.html<br/>#load · #output"]
        SCRIPT["static/app.js<br/>click handler"]
    end
    subgraph TestSuite["pytest: in-process"]
        TAPI["tests/test_api.py"]
        TE2E["tests/test_e2e.py"]
    end
    subgraph BuildArtifacts["Build"]
        IMAGE["Dockerfile<br/>python:3.12-slim"]
        PINS["requirements.txt<br/>7 exact pins"]
    end
    APP --> DBMOD
    APP --> MODEL
    APP --> SCHEMA
    APP --> SECMOD
    MODEL --> DBMOD
    DBMOD --> STORE
    APP -->|"GET / renders"| PAGE
    APP -->|"mounts at /static"| SCRIPT
    SCRIPT -->|"fetch /products"| APP
    TAPI -->|"TestClient(app)"| APP
    TE2E -->|"TestClient(app)"| APP
    PINS -->|"pip install"| IMAGE
    IMAGE -->|"CMD uvicorn app:app"| APP
```

Figure 9.1 — File-level import and artifact map. Every arrow is an observed import, mount, render or command: `app.py` imports `database`, `models`, `schemas` and `security` (`app.py:5-9`) and `models.py` imports `database.Base` (`models.py:2`). The graph is acyclic, with `database.py` at the bottom and `app.py` the only module that imports the framework.

Reading the map confirms three properties stated elsewhere in this document. First, the third-party import roots are exactly three for the application — `fastapi`, `sqlalchemy` and `pydantic` — with `hashlib`, `hmac` and `os` (`security.py:1`) and `uuid` (`tests/test_e2e.py:3`) as the only standard-library additions, so the test modules add nothing but `fastapi.testclient`. Second, no application module imports an HTTP client, so the single outbound request in the whole system is the browser's same-origin `fetch("/products")` at `static/app.js:5`; `httpx` reaches the process only inside Starlette's test client. Third, the browser layer couples to the server through two DOM identifiers (`load`, `output`) and one URL (`/products`), which is the entire presentation contract.

### 9.1.3 Identifier and Numbering Conventions

| Family | Format | Coverage in this document | Defined in |
|---|---|---|---|
| Feature identifier | `F-001` … `F-011` | 11 features, all `Status: Completed` | Section 2.1.1 |
| Requirement identifier | `F-XXX-RQ-YYY` (parent feature + sequence) | One row per testable requirement | Section 2.2 |
| Architectural assumption | `A-1` … `A-11` | The assumptions the architecture rests on | Section 5.5.1 |
| Figure identifier | `Figure 4.x`, `Figure 5.x`, `Figure 9.1` | 14 figures in Section 4.4, 7 across Section 5, 1 here | Sections 4.4, 5.1–5.4, 9.1.2 |

Section references use the decimal hierarchy of the headings themselves (`X.Y`, `X.Y.Z`), and code references use `path:line` or `path:start-end` — `app.py:11`, `security.py:3-6`, `templates/index.html:3`. Tables carry no caption of their own; they are identified by the sub-section that contains them.

### 9.1.4 Verbatim Constants and Literal Strings

These are the exact values a reader needs when reproducing or asserting behaviour, quoted rather than paraphrased.

| Constant | Verbatim value | Location |
|---|---|---|
| Application identity | `FastAPI(title="Shop Demo API", version="1.0.0")` | `app.py:12` |
| Database URL | `"sqlite:///./shop.db"` with `connect_args={"check_same_thread": False}` | `database.py:4` |
| Session factory | `sessionmaker(autocommit=False, autoflush=False, bind=engine)` | `database.py:5` |
| Static mount and template root | `app.mount("/static", StaticFiles(directory="static"), name="static")`; `Jinja2Templates(directory="templates")` | `app.py:13-14` |
| Container bind | `EXPOSE 8000`; `uvicorn app:app --host 0.0.0.0 --port 8000` | `Dockerfile:6-7` |
| Key-derivation parameters | `hashlib.pbkdf2_hmac("sha256", password.encode(), salt, 120_000)` with `salt = os.urandom(16)` | `security.py:4-5` |
| Stored hash format | `salt.hex() + "$" + digest.hex()` — 97 characters: 32 hex salt, `$`, 64 hex digest | `security.py:6` |
| Error strings | `"Email already registered"` (409), `"Invalid credentials"` (401), `"User not found"`, `"Product not found"`, `"Order not found"` (404) | `app.py:27`, `36`, `53`, `54`, `63` |
| Landing-page identity | `<title>Shop Demo</title>`, `<h1>Shop Demo</h1>`, `"Sample application for Proactive Insights Testing validation."` | `templates/index.html:2-3` |
| Browser DOM contract | element ids `load` and `output`; script source `/static/app.js` | `templates/index.html:4` |
| Browser strings | `"Loading..."`; `` `HTTP ${response.status}` ``; `` `Unable to load products: ${error.message}` `` | `static/app.js:3`, `6`, `8` |
| Test fixtures | email `` `buyer-{uuid.uuid4().hex[:8]}@example.com` ``, password `"StrongPass123"`, product `"Test Keyboard"` at `49.99` with `stock` `10`, `quantity` `2`, asserted `total` `99.98` | `tests/test_e2e.py:8-18` |

Two of these literals are load-bearing beyond their immediate line. The database URL is relative, so `shop.db` follows the process working directory rather than any configured path. The stored-hash format carries no algorithm or version prefix, so the `sha256` digest and the 120 000-iteration count are fixed in code, and no stored value can record different parameters.

### 9.1.5 Complete Response Catalogue

The eight operations below were exercised against a fresh database on the pinned dependency set. The last column shows what `/openapi.json` declares for the operation — only `2xx` and `422` appear, so `401`, `404` and `409` are undocumented.

| Operation | Success | Failure responses observed | Declared |
|---|---|---|---|
| `GET /` | `200` `text/html`, 390-byte rendered document | — | `200` |
| `GET /health` | `200` `{"status": "ok"}` | — | `200` |
| `POST /users` | `201` `{"id", "name", "email"}`; the hash is never returned | `409` `{"detail": "Email already registered"}`; `422` validation | `201`, `422` |
| `POST /login` | `200` `{"message": "Login successful", "user_id"}` | `401` `{"detail": "Invalid credentials"}`; `422` for a missing `name` or a password shorter than 8 | `200`, `422` |
| `GET /products` | `200` JSON array, `[]` when the table is empty | — | `200` |
| `POST /products` | `201` persisted product | `422` validation | `201`, `422` |
| `POST /orders` | `201` persisted order carrying `total` | `404` `"User not found"`; `404` `"Product not found"`; `422` validation | `201`, `422` |
| `GET /orders/{order_id}` | `200` persisted order | `404` `"Order not found"`; `422` `{"type": "int_parsing", "loc": ["path", "order_id"], …}` | `200`, `422` |

Framework-generated responses complete the catalogue. Unknown paths answer `404` `{"detail": "Not Found"}`; a method the path does not offer answers `405` `{"detail": "Method Not Allowed"}` with an `allow` header (verified for `GET /users`, `OPTIONS /orders` and `HEAD /health`); a trailing slash is redirected onto the route by Starlette. The four documentation routes answer `200` without credentials — `/docs` (937 bytes), `/redoc` (897 bytes), `/openapi.json` (4 212 bytes) and `/docs/oauth2-redirect` (3 012 bytes) — and the static mount serves `/static/app.js` as `text/javascript` (447 bytes). Two serialization details follow from the absence of a `response_model`: response bodies are the ORM objects themselves, so key order is not part of any contract, and an unhandled exception leaves as Starlette's plain-text `Internal Server Error` with no JSON body and no correlation identifier.

### 9.1.6 Reference Environment and Resolved Versions

The seven pins leave every other package to resolution at install time, as Section 3.3.2 explains. The versions below are what pip selected when the pins were installed for this document's measurements, on Linux with CPython 3.12.3.

| Package | Version | Constraint origin |
|---|---|---|
| `fastapi` · `uvicorn` · `sqlalchemy` · `pydantic` | `0.115.12` · `0.34.0` · `2.0.38` · `2.10.6` | Exact pins, `requirements.txt:1-4` |
| `jinja2` · `pytest` · `httpx` | `3.1.5` · `8.3.4` · `0.28.1` | Exact pins, `requirements.txt:5-7` |
| `starlette` · `anyio` | `0.46.2` · `4.16.0` | Transitive: FastAPI's range, then Starlette's own |
| `pydantic_core` · `greenlet` · `MarkupSafe` | `2.27.2` · `3.5.6` · `3.0.4` | Transitive, exact or ranged by their parents |
| `h11` · `click` · `email-validator` | `0.16.0` · `8.5.1` · `2.4.0` | Transitive through `uvicorn` twice and `pydantic[email]` |
| `httpcore` · `idna` · `certifi` · `typing_extensions` · `dnspython` | `1.0.9` · `3.20` · `2026.11.20` · `4.16.0` · `2.9.2` | Transitive below `httpx`, `email-validator` and the pins |

Two qualifications belong with these figures. The suite result is `3 passed, 1 warning`; the warning is a `DeprecationWarning` for the `anyio.abc.BlockingPortal` alias raised from `starlette/testclient.py:37`, so it originates in the test transport rather than in this repository. And the measurement environments installed the pins without the `standard` extra's optional parsers and reactor, so the latency and throughput figures quoted in Sections 5.4.5 and 6.1 describe the pure-Python `h11` path, not the `httptools`/`uvloop` path that `Dockerfile:4` installs; those numbers read the serving stack conservatively rather than measuring it.

### 9.1.7 Provenance and Version-Control Record

| Item | Observed value |
|---|---|
| Remote | `https://github.com/lakshya-blitzy/PIT_7651.git`, configured as `origin` for fetch and push |
| `HEAD` | `cb0d290210b01ad7fd3e45fc9f9ee9da371dc004` (`cb0d290`) |
| Commit history | `49db88d` "Initial commit" at 2026-11-26 18:15:06 +0530; `cb0d290` "Add files via upload" at 2026-11-26 18:18:23 +0530, both authored by `lakshya-blitzy` |
| Branches | `0112_01` (checked out), `main`, `origin/main`, `origin/0112_01`, `origin/2611_01` |
| Tags | none (0) |
| Tracked content | 12 files, 188 lines, 7 605 bytes; working tree clean apart from an untracked `__pycache__/` |

The history is two commits 3 minutes 17 seconds apart, so no branch, tag or merge message carries design intent the files do not already show. The repository identity `PIT_7651` appears only in `README.md` and in the remote path.

### 9.1.8 Items Not Verifiable From the Repository

Each row names something this specification could not establish from repository evidence, together with where the consequence is discussed.

| Item | State in the repository | Consequence |
|---|---|---|
| Configuration and secrets | No environment variable, settings module, `.env` or config file is read anywhere | Every deployment value is fixed in code; all external provisioning is out of tree (Section 5.5) |
| Build and delivery automation | No workflow, pipeline, compose, Kubernetes, Helm or Terraform file exists | Sections 8.4 and 8.5 document the absence and the manual steps instead of a pipeline |
| Browser behaviour | No JavaScript test, browser automation or DOM assertion exists; `tests/` imports only `app` | F-010 rests on reading `static/app.js`, corroborated only by `/static/app.js` answering `200` (Section 2.1.11) |
| Response contracts | No `response_model`, and no declared `401`/`404`/`409` response | OpenAPI `200`/`201` schemas are empty, so response shape is enforced nowhere (Sections 6.3, 9.1.5) |
| Licensing | No `LICENSE`, no package metadata, no generated notice | Third-party obligations are unstated (Section 3.3.1) |
| Schema evolution | No Alembic directory, version table or seed script; only `create_all` at import | A model change requires discarding or hand-migrating `shop.db` (Sections 2.1.2, 6.2.3) |
| Serving-stack performance | Images built from `Dockerfile` install extras the measurement environments omitted | Every latency figure describes the `h11` path (Section 9.1.6); nothing here measures `httptools` or `uvloop` |
| Transport security and access control | No TLS material, proxy configuration, credential store or authorization dependency exists | Both are assumed to sit outside the repository (Sections 5.5, 6.4) |


## 9.2 Glossary

Definitions are scoped to how each term is used in this document and in the repository it describes; the third column gives the best place to read more.

| Term | Meaning in this document | Further reading |
|---|---|---|
| AnyIO thread limiter | The mechanism bounding how many synchronous handlers execute at once. Measured at 40 tokens, so at most 40 requests run handler code concurrently. | Sections 5.4.5, 6.1.4 |
| ASGI application | The callable `app` created at `app.py:12`; `uvicorn app:app` imports that object from module `app`. It is the project's only entry point. | Section 5.1.1 |
| Busy timeout | How long SQLite waits for a write lock before failing. Observed at 5 000 ms, after which a blocked write surfaces as a `500`. | Sections 5.4.5, 6.2.2 |
| Connection pool | SQLAlchemy's `QueuePool` over the SQLite file: 5 resident connections plus 10 overflow and a 30 s checkout wait, so 15 concurrent checkouts is the ceiling for the six data-bearing routes. | Section 6.2.5 |
| Declarative base | `Base = declarative_base()` at `database.py:6`. The three models inherit it, and `Base.metadata.create_all(bind=engine)` emits their DDL at import. | Sections 2.1.2, 6.2.3 |
| Dependency injection | FastAPI's `Depends` mechanism. Its only use here is `db: Session = Depends(get_db)` on the six data-bearing handlers, supplying one session per request. | Section 5.2 |
| Deterministic fixture | The repository's self-described role: a stateful HTTP target for validation work that starts identically anywhere because it reads no configuration and calls no external service (`templates/index.html:3`). | Sections 1.1, 1.3 |
| Foreign key | The two `FOREIGN KEY` clauses in the `orders` DDL. Declared but unenforced, because `PRAGMA foreign_keys` reports `0`, so an order may reference a user or product id that does not exist. | Section 6.2.2 |
| Idempotency | The property that repeating a request produces one effect. Absent here: `POST /orders` has no request key and no unique constraint, so two identical requests create two orders. | Sections 6.3, 2.4 |
| Journal mode | SQLite's write strategy. The engine runs `journal_mode=delete` — a rollback journal — which admits one writer at a time, the reason the write path does not scale horizontally. | Sections 6.2.2, 6.1.2 |
| Liveness / readiness | A liveness check proves the process is serving; a readiness check proves it can do useful work. `GET /health` returns a constant and answers `200` while database writes fail, so it is liveness only. | Sections 5.4.1, 6.5.3.1 |
| Migration | A versioned schema change. None exists: no Alembic directory, version table or seed script, and `create_all` only creates missing tables. | Section 6.2.3 |
| ORM object | A SQLAlchemy model instance. Handlers return these directly with no `response_model`, so FastAPI serializes whatever attributes the object holds. | Sections 6.3, 9.1.5 |
| PBKDF2-HMAC-SHA256 | The password key-derivation function in `security.py`: 120 000 iterations over a 16-byte per-password salt, about 20 ms per call on the measurement host. | Sections 6.4.3, 5.4.5 |
| Pinned dependency | One of the seven `==` entries in `requirements.txt`. Everything below them is a transitive dependency the repository does not fix. | Section 3.3 |
| Read-then-write pre-check | The existence query at `app.py:26-27` preceding the insert in `POST /users`. It makes a duplicate email `409` sequentially, but concurrent callers all pass it and the loser hits the unique index as an unhandled `500`. | Sections 6.1.4, 6.4.2 |
| Request-scoped session | The `SessionLocal()` instance produced by the `get_db` generator and closed in its `finally` block (`database.py:8-13`). The dependency commits nothing; handlers commit explicitly. | Sections 4.3, 6.2.5 |
| Response model | A declared output contract. None is used, which is why OpenAPI `200`/`201` schemas are empty and why response field order is not contractual. | Sections 6.3, 9.1.5 |
| Salt | The 16 random bytes from `os.urandom` mixed into each derivation and stored as 32 hex characters before the `$` separator. | Sections 6.4.3, 9.1.4 |
| Server-authoritative pricing | The rule that the amount owed comes from stored catalogue state — `round(product.price * quantity, 2)` at `app.py:56` — with any client-supplied `total` ignored. | Section 2.1.8 |
| SQLite file database | A single database file, `shop.db`, read and written in-process through the standard-library `sqlite3` driver. The URL is relative, so the file lives in the process working directory. | Section 6.2.1 |
| Static mount | `app.mount("/static", StaticFiles(directory="static"), name="static")`, which publishes `static/app.js` at `/static/app.js` without authentication. | Sections 5.2, 7.3 |
| Template rendering | Producing the landing page from `templates/index.html` through `Jinja2Templates`. The template is fully static: no expression, loop, block or inheritance is used. | Sections 2.1.10, 7.1 |
| TestClient | Starlette's in-process client, wrapping the ASGI application over an `httpx` transport. Both test modules use it, so the suite starts no server and opens no socket. | Section 6.6.2 |
| Unhandled exception | An error no handler catches, such as the `IntegrityError` from a duplicate-email race. It leaves the process as Starlette's plain-text `500` plus a SQLAlchemy traceback on stderr. | Sections 5.4.2, 6.4.2 |
| Validation error | The `422` produced by Pydantic before a handler runs: a JSON `detail` list whose entries carry `type`, `loc`, `msg`, `input` and sometimes `ctx`. | Sections 2.2, 9.1.5 |
| WAL | Write-ahead logging, the SQLite journal mode that would let readers proceed during a write. It is not in use (`journal_mode=delete`), so one writer serializes every commit. | Sections 6.1.2, 6.2.5 |


## 9.3 Acronyms

Acronyms are listed once each, alphabetically, with the role the term plays in this system rather than a generic gloss.

| Acronym | Expansion | Where it matters here |
|---|---|---|
| API | Application Programming Interface | The eight HTTP operations the service publishes and describes at `/openapi.json` |
| ASGI | Asynchronous Server Gateway Interface | The interface `uvicorn` uses to call the `app` object; no ASGI middleware is registered |
| ASVS | Application Security Verification Standard (OWASP) | Benchmark against which the credential policy is measured in Section 6.4 |
| AWS | Amazon Web Services | Referenced for sizing and cost in Section 8.7 only; no AWS service is called by the code |
| CDN | Content Delivery Network | `cdn.jsdelivr.net` serves the Swagger UI and ReDoc assets when `/docs` or `/redoc` is opened |
| CI/CD | Continuous Integration / Continuous Delivery | Absent from the repository; Section 8.5 documents that absence and the manual alternative |
| CPU | Central Processing Unit | Sizing unit in Section 8.7, alongside the `vCPU` basis used for pricing |
| CSS | Cascading Style Sheets | No stylesheet exists in the tree; the page relies on browser defaults |
| DDL | Data Definition Language | The `CREATE TABLE` and `CREATE INDEX` statements `create_all` emits at import |
| DOM | Document Object Model | The `#load` button and `#output` panel are the only DOM identifiers the application uses |
| E2E | End-to-end | `tests/test_e2e.py` walks registration through order retrieval in one in-process test |
| ERD | Entity Relationship Diagram | The diagram type used for the schema in Section 6.2.6 |
| HMAC | Hash-based Message Authentication Code | `hmac.compare_digest` provides the constant-time comparison in `verify_password`; PBKDF2 is HMAC-based |
| HTML | HyperText Markup Language | The single rendered page and the markup the documentation routes return |
| HTTP | HyperText Transfer Protocol | The only protocol the service speaks — HTTP/1.1 over `h11`, with no HTTP/2 |
| IaC | Infrastructure as Code | No Terraform or equivalent exists in the repository (Section 8.4) |
| JSON | JavaScript Object Notation | Request and response format for every operation except `GET /` |
| JS | JavaScript | `static/app.js`, nine lines of framework-free browser script |
| KDF | Key Derivation Function | PBKDF2 is the KDF used for password storage |
| KPI | Key Performance Indicator | The success measures enumerated in Section 1.2 |
| MiB | Mebibyte (1 024 × 1 024 bytes) | Memory and image-size unit in Sections 8.3 and 8.7 |
| NIST | National Institute of Standards and Technology | Its SP 800-63B password guidance is the benchmark cited in Section 6.4 |
| ORM | Object–Relational Mapper | SQLAlchemy 2.0.38 maps the three models onto the SQLite tables |
| OWASP | Open Worldwide Application Security Project | Publisher of the password-storage guidance cited in Section 6.4 |
| PBKDF2 | Password-Based Key Derivation Function 2 | The derivation in `security.py`, run at 120 000 iterations |
| PII | Personally Identifiable Information | Registration data that a SQLAlchemy traceback can print to stderr (Section 5.4.2) |
| RPO | Recovery Point Objective | Data-loss tolerance discussed in Section 5.4.6; here "since the last operator copy" |
| RPS | Requests Per Second | Throughput unit for the measurements in Section 6.1 |
| RTO | Recovery Time Objective | Recovery duration in Section 5.4.6; effectively process start-up time |
| SHA | Secure Hash Algorithm | `sha256` is the PBKDF2 pseudo-random function |
| SLA | Service Level Agreement | None is offered for the service; Section 6.5 records the absence |
| SLO | Service Level Objective | Likewise absent; discussed in Section 6.5 alongside the metric gaps |
| SQL | Structured Query Language | Emitted only through the ORM; no raw SQL string appears in the tree |
| SQLite | *(product name, not an acronym)* | The embedded, file-based database engine behind `shop.db` |
| TLS | Transport Layer Security | No certificate, key or proxy configuration exists in the repository |
| URL | Uniform Resource Locator | The hardcoded database URL and the same-origin fetch target are the only two |
| UUID | Universally Unique Identifier | `uuid.uuid4().hex[:8]` makes each test run's buyer email unique |
| vCPU | Virtual Central Processing Unit | Pricing and sizing unit in Section 8.7 |
| WAL | Write-Ahead Log | The SQLite journal mode that is *not* enabled (`journal_mode=delete`) |
| XSS | Cross-Site Scripting | Avoided on the client by writing through `textContent`, and server-side by rendering no untrusted data |
| YAML | YAML Ain't Markup Language | No configuration or pipeline file of any format exists in the tree |


## 9.4 References

- `app.py` — the eight route handlers, the `FastAPI(title="Shop Demo API", version="1.0.0")` constructor, the `/static` mount, the templates environment, `create_all` at import, and every HTTP error string quoted in 9.1.4 and 9.1.5.
- `database.py` — the `sqlite:///./shop.db` URL, `check_same_thread=False`, the session factory flags, the declarative `Base` and the `get_db` generator used to describe sessions and pooling.
- `models.py` — the three table definitions, their columns and bounds, and the two `orders` foreign keys that 9.2 records as unenforced.
- `schemas.py` — the `UserCreate`, `ProductCreate` and `OrderCreate` contracts and their length and range bounds referenced in the response catalogue.
- `security.py` — the PBKDF2 parameters, the 16-byte salt, the `salt$digest` storage format and the constant-time verification.
- `requirements.txt` — the seven exact pins that fix the direct dependencies listed in 9.1.6.
- `Dockerfile` — the `python:3.12-slim` base, the `pip install` step, `EXPOSE 8000` and the exec-form `uvicorn app:app` command.
- `README.md` — the ten-byte repository identity, `# PIT_7651`, and the evidence that the file documents nothing else.
- `static/app.js` — the click handler, the same-origin `/products` fetch, the status guard and the three user-visible strings quoted in 9.1.4.
- `templates/index.html` — the page title, heading, purpose statement, `#load` and `#output` identifiers, and the `/static/app.js` script reference.
- `tests/test_api.py` — the liveness and validation-failure assertions behind the `3 passed` result in 9.1.6.
- `tests/test_e2e.py` — the purchase-workflow fixtures (email, password, product, quantity, asserted total) quoted in 9.1.4.
- `static/`, `templates/`, `tests/` — the three folders holding the browser layer and the test suite; each contains no more than two files.
- Repository root (`""`) — the manifest in 9.1.1 and the absence findings in 9.1.8: no package files, no CI, IaC, orchestration, lock, licence or dotfile configuration.

No external web source was consulted for this section. The external benchmarks cited elsewhere in the specification — package metadata in Section 3.3, OWASP and NIST password guidance in Section 6.4, and cloud pricing in Section 8.7 — are listed in the References sub-sections of those sections.


