# 1. Executive Summary

## 1.1 Project Overview

Shop Demo API is a single-file FastAPI service on SQLite exposing eight HTTP operations — a home page, a health probe, user registration and login, product listing and creation, and order creation and retrieval. This work is a documentation pass over it: the handler serving the home page now carries a one-line summary of what it does, and the README states how to install and run the service as it exists today. No route, handler, dependency, template or asset changed.

## 1.2 Completion Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 71% Complete
    "Completed Work (5h)" : 5
    "Remaining Work (2h)" : 2
```

| Metric | Hours |
|---|---|
| Total Hours | 7.0 |
| Completed Hours (Baseline: Human with agentic-assist) | 5.0 |
| Remaining Hours | 2.0 |
| Completion | 71% |

5.0 hours of scoped work is complete and verified; 2.0 hours remains — 1.0 hour of README wording a human must decide on (no working directory in the run command; an unversioned `python3` under a Python 3.12 heading) and 1.0 hour of clean-host rehearsal and merge sign-off. 5.0 ÷ 7.0 = 71%.

## 1.3 Key Accomplishments

- The home-page handler carries a one-line summary naming its route, template and client (`app.py:16`), with no other line altered.
- Its three claims hold in code and at runtime: `GET /` returns the render of `templates/index.html`.
- The README states install and run in 13 lines, under the 15-line ceiling.
- Every README statement resolves to a repository fact: Python 3.12, the pinned install, `uvicorn app:app`, port 8000, startup table creation.
- The documented start command boots the service and creates the three tables at import.
- The change set is two files, 12 insertions and 0 deletions, the other ten tracked files byte-identical; the suite passes 3 of 3 and `compileall` exits 0.

## 1.4 Critical Unresolved Issues

No requirement of this work remains open (0 of 2). Five items are open below: two path-to-production steps, the two halves of one documentation-wording divergence, and one grouped pre-existing product risk for the owner to decide.

| Issue | Impact | Owner | ETA |
|---|---|---|---|
| The run block does not state that the command must be issued from the repository root, and the unfenced install commands collapse into one line in a rendered view (`README.md:5-7,11`) | Running from another directory fails with `ModuleNotFoundError: No module named 'app'`; copying from a rendered page yields one unusable line | Repository owner | 0.5h |
| The install heading names Python 3.12 while the command is an unversioned `python3` (`README.md:3,5`) | On a host whose `python3` is newer the environment is not the declared runtime; today all seven pins install and the page is identical on 3.12.16 and 3.13.18 | Repository owner | 0.5h |
| The documented install and run sequence has not yet been rehearsed on a clean host from a fresh clone | Instructions are verified against a provisioned environment; a pristine host could surface a missing system package | Repository owner | 0.5h |
| Review and merge of `app.py` and `README.md` is outstanding | The two files are committed but not yet signed off | Repository owner | 0.5h |
| Pre-existing application risk: one `POST /products` with `price: 1e400` persists `Inf` and then makes `GET /products` return 500 for every caller until that row is removed; integers outside SQLite's signed 64-bit range return 500; concurrent duplicate registrations return 500 instead of 409; no route is authenticated | Any caller can degrade the product read path, and the API is unsafe to expose beyond a trusted network | Repository owner | 4h fix, 8h auth decision |

## 1.5 Access Issues

No access issues identified. The service needs no credentials, external API, database server or environment variables; the SQLite file is created on first import.

## 1.6 Recommended Next Steps

1. [High] Rehearse the documented install and run sequence on a clean host.
2. [High] Review and merge the two changed files against the acceptance criteria.
3. [Medium] State the working directory in the run block and keep the commands copy-safe.
4. [Medium] Pin the interpreter the install heading names.
5. [Medium] Harden the write paths and add authentication if the API leaves a trusted network.

# 2. Project Hours Breakdown

## 2.1 Completed Work Detail

| Component | Hours | Description |
|---|---|---|
| Handler summary comment | 0.5 | Located the request handler among the eight route registrations in `app.py`, wrote the one-sentence summary of what it serves, and placed it at line 16 above the decorator without altering another line. |
| README install and run rewrite | 1.0 | Replaced the title-only README with a 13-line install and run document under the 15-line ceiling, drawing every statement from `Dockerfile:1,4,6,7`, `requirements.txt:1-7` and `app.py:11-12` and keeping the existing title line. |
| Constraint and scope verification | 1.0 | Confirmed byte-identity of the ten untouched tracked files, zero created or deleted paths, and the absence of every excluded artefact: new file, `docs/`, diagram, badge, extra README section, test file, lockfile, dependency, 404 or error handler, environment-variable configuration and refactor. |
| Documentation-truth verification | 1.0 | Traced the comment's three claims and the README's eight statements to their sources, and matched every documented endpoint path to the operations the service publishes at `/openapi.json` — including `GET /products`, the product-data read, and `GET /orders/{order_id}`. |
| Runtime verification of the documented path | 1.5 | Confirmed the pinned environment (`pip check` clean at all seven declared versions), the flagless start and clean shutdown, `GET /` equal to the rendered template, `GET /health`, `GET /products`, `/static/app.js`, the `users`/`products`/`orders` tables at startup, and the browser load-and-click flow with zero JavaScript errors. |
| **Total** | **5.0** | Matches Completed Hours in Section 1.2. |

## 2.2 Remaining Work Detail

| Category | Hours | Priority |
|---|---|---|
| Documentation wording — state the working directory the run command depends on and keep the install commands copy-safe in a rendered view | 0.5 | Medium |
| Documentation wording — pin the interpreter the install heading names so the command matches the declared Python 3.12 runtime | 0.5 | Medium |
| Path to production — clean-host rehearsal of the documented install and run sequence from a fresh clone | 0.5 | High |
| Path to production — review and merge of the two changed files against the acceptance criteria | 0.5 | High |
| **Total** | **2.0** | Matches Remaining Hours in Section 1.2 and the Remaining Work slice in Section 7. |

Completed hours (5.0) plus remaining hours (2.0) give the 7.0 total in Section 1.2, and 5.0 ÷ 7.0 = 71% complete. The pre-existing application items in Section 6 — non-finite numeric input, out-of-range integers, the duplicate-registration race and the absent authentication — are properties of the service before this work and sit outside its scope, so the work of closing them is not counted in these hours; they are carried as risks and as backlog in Section 8.

# 3. Test Results

Every number below was produced by running the command in the row on this checkout, on CPython 3.12.16 with the pinned dependencies.

```bash
.venv/bin/python -m pytest tests/ -v
# 3 passed, 1 warning in 0.87s   (the warning is starlette's third-party
# DeprecationWarning for anyio.abc.BlockingPortal)
```

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
|---|---|---|---|---|---|---|
| Health route and product input validation (`tests/test_api.py`) | pytest 8.3.4, CPython 3.12.16 | 2 | 2 | 0 | None configured | The health probe answers exactly `{"status":"ok"}` at `GET /health`, and a product with a negative price is rejected with 422 at `POST /products` rather than stored. |
| End-to-end purchase workflow (`tests/test_e2e.py`) | pytest 8.3.4, CPython 3.12.16 | 1 | 1 | 0 | None configured | A user can register, log in, add a product and place an order whose total is 99.98 for 2 × 49.99, and the order reads back from `GET /orders/{order_id}`. |
| Documented start-up and read path | uvicorn 0.34.0, curl, headless Chrome 158 | 6 | 6 | 0 | Not applicable | The documented command boots the service; `GET /` returns 200 `text/html` with the render of `templates/index.html` (390 of 391 bytes — Jinja2 drops the trailing newline); `GET /health` returns `{"status":"ok"}`; `/static/app.js` returns 200 at 447 bytes; the page's button reads product data from `GET /products`; no JavaScript error occurs. |
| Write and read routes over a live socket | curl | 6 | 6 | 0 | Not applicable | `POST /users` 201 with no password hash in the response, `POST /login` 200, `POST /login` without `name` 422, `POST /products` 201, `POST /orders` 201 with total 99.98, `GET /orders/{order_id}` 200 identical to the creating POST; `/openapi.json` publishes the eight operations. |
| Static compile gate | `compileall` / `py_compile`, CPython 3.12.16 | 6 | 6 | 0 | Not applicable | The edited module, its four siblings and the test package compile cleanly, so the inserted comment left the module valid Python and nothing else broke at import. |

## Not Covered

- **The README itself.** No test asserts its content, its line count or that its commands work. It is verified by inspection and by running the documented start command; a clean-host rehearsal is the remaining step (Section 2.2).
- **The handler summary's presence and wording.** Nothing in the suite asserts the summary line in `app.py`, so a later edit could reword or detach it without any test failing.
- **`templates/index.html` and `static/app.js`.** No automated test covers the page or its script; the button flow was exercised only by a manual browser session, and only against an empty product list, so the populated-list rendering is exercised through `GET /products` by the API tests but not through the page.
- **Coverage.** No coverage tooling is configured in this repository, so no line or branch coverage figure exists for any of the three tests.
- **Static analysis beyond compilation.** No lint, formatter or type-check gate is configured; `compileall` is the strongest static check available.
- **The container image.** The Dockerfile build was never exercised; it is unchanged by this work.
- **The other seven handlers.** They carry no documentation and nothing measures documentation coverage; that is the agreed scope of this work, not a gap in it.

# 4. Runtime Validation & UI Verification

The service was started with the command the README documents, from the repository root, and driven over HTTP and in a browser.

- ✅ **Start-up** — `uvicorn app:app` logged `Application startup complete` with no import error or traceback, and shut down cleanly on SIGTERM (`Waiting for application shutdown` → `Application shutdown complete`).
- ✅ **Database bootstrap** — the first import created `./shop.db` holding the `users`, `products` and `orders` tables (`app.py:11`).
- ✅ **Home page** — `GET /` returned 200 `text/html; charset=utf-8`, 390 bytes, byte-equal to the render of `templates/index.html` apart from the trailing newline Jinja2 drops.
- ✅ **Health probe** — `GET /health` returned 200 `{"status":"ok"}`.
- ✅ **Product data read** — `GET /products` returned 200 `application/json` with the product array: the operation the specification publishes and the one the page's button calls.
- ✅ **Static asset** — `GET /static/app.js` returned 200 `text/javascript`, 447 bytes, byte-identical to the file on disk.
- ✅ **Browser render** — the page is the server-rendered template: one `h1` "Shop Demo", one descriptive paragraph, `button#load`, `pre#output` reading "Click to load products." and one script tag; it ships no stylesheet, so it renders unstyled by design.
- ✅ **Browser interaction** — one click issued `GET /products` (200) and rendered the JSON into `pre#output`; keyboard focus reaches the button and Enter activates it; zero JavaScript errors or unhandled rejections in the session.
- ✅ **Write routes** — live `POST /users` (201), `POST /login` (200), `POST /products` (201), `POST /orders` (201, total 99.98) and `GET /orders/{order_id}` (200) all answered as the published OpenAPI schema declares, including the 422 returned when `name` is omitted from a login body.
- ⚠ **`/favicon.ico`** — 404 on every page load because the template links no icon and no route serves one. Benign and unchanged by this work.

**Never exercised at runtime:** the container image (the Dockerfile build and run), any deployment topology (reverse proxy, TLS, multiple workers or a database other than the embedded SQLite file), concurrency or load of any kind, and the populated-product rendering through the browser — populated product data was exercised through `GET /products` directly, not through the page.

# 5. Compliance & Quality Review

## 5.1 Compliance Matrix

| Deliverable | Benchmark | Status | Progress |
|---|---|---|---|
| One-line handler summary above the request handler | Documentation completeness of the entry route; one line, no tag block, no example | PASS | 100% |
| Comment placement and diff shape | Insertion only, immediately above the decorator, no other line altered | PASS | 100% |
| Comment accuracy | All three claims true of the code — home page, `templates/index.html`, browser client | PASS | 100% |
| README length and structure | Under 15 lines, no contributing/licence/testing/deployment/architecture section, no table of contents | PASS | 100% |
| README install instruction | Executable against the pinned manifest; `pip check` reports no broken requirement | PASS | 100% |
| README run instruction and address | Starts the ASGI target `app:app`; the flagless bind is loopback port 8000 | PASS | 100% |
| README startup-table claim | The three tables exist at startup before the first request | PASS | 100% |
| Change surface | Two files changed; no other file created, deleted or renamed | PASS | 100% |
| Dependency and test integrity | No dependency, lockfile or test artefact added; `tests/` untouched | PASS | 100% |
| Hardening restraint | No 404 handler, error handler, middleware or environment-variable configuration added | PASS | 100% |
| Regression safety | Existing suite 3 of 3 pass, `compileall` clean, published OpenAPI contract unchanged | PASS | 100% |
| Delivered text fidelity | Both files equal the agreed content character for character | PASS | 100% |

## 5.2 AAP & Rule Divergences and Gaps

| What the AAP/Rule Required | What Was Delivered Instead | Why It Diverged | Impact | Remediation |
|---|---|---|---|---|
| The summary comment in the `/** … */` JSDoc form, kept to one line | A single Python `#` line carrying the same one-sentence summary (`app.py:16`) — **Sanctioned** | JSDoc markers are a syntax error in Python: they would stop the module importing, breaking both the comment-only constraint and the service | None — the summary, its one-line form, its placement and the behaviour it describes are exactly as required | None |
| The comment added to `server.js`, the file the request named — **Sanctioned** | The comment added to `app.py`, where all eight handlers live | The repository holds no `server.js` and no Node manifest, and the same request forbids creating a file, so the handler's own file is the only place the comment can go | None on behaviour or documentation value | None |
| Accurate install and run instructions for the repository as it exists today | A 13-line document that is accurate when issued from the repository root, uses an unversioned `python3` under a "Python 3.12" heading, and keeps its install commands unfenced (`README.md:3,5-7,11`) | The acceptance criteria fixed those 13 lines verbatim and forbade code fences and extra lines; improving the wording was outside what the work was authorised to change, so the delivery followed the agreed content rather than the wider intent | A reader whose `python3` is newer builds a non-3.12 environment (all seven pins install and the page is byte-identical on 3.12.16 and 3.13.18); a reader running the command from another directory gets `ModuleNotFoundError: No module named 'app'`, because `templates/`, `static/` and `./shop.db` resolve against the working directory; a reader copying from a rendered view gets one run-on line | 0.5h to state the working directory and keep the commands copy-safe, 0.5h to pin the interpreter — both in Section 2.2, both an owner decision |

The one divergence that needs a decision is the README wording, and it is worth a deliberate choice rather than a silent fix. The file states `uvicorn app:app` and `python3 -m venv .venv` without the two preconditions the code imposes: `Jinja2Templates(directory="templates")` (`app.py:14`), the `/static` mount (`app.py:13`) and the relative SQLite URL (`database.py:4`) all resolve against the process working directory, so the commands are correct only from the repository root, and the heading promises Python 3.12 while the command inherits whatever `python3` the host provides. Both halves were proven harmless in practice — the seven pins install and the page serves identically on CPython 3.12.16 and on 3.13.18 — but a reader on a newer interpreter has no way to know which runtime they built. The decision is whether to spend one hour making the preconditions explicit in a file that is currently under a 15-line ceiling with two lines to spare.

The request's own exclusions leave the other seven handlers undocumented and the README without contributing, licence, testing, deployment or architecture sections, and without a table of contents, badges or diagrams. Those omissions are the agreed scope of this work, not divergences, and nothing in the two delivered files departs from them.

# 6. Risk Assessment

| Risk | Category | Severity | Probability | Mitigation | Status |
|---|---|---|---|---|---|
| A single `POST /products` with `price: 1e400` persists `Inf` and then makes `GET /products` return 500 for every caller until that row is removed; integers outside SQLite's signed 64-bit range return 500; concurrent duplicate registrations return 500 instead of 409 (`app.py:27-31,44-48,62`, `schemas.py`) | Technical | High | Medium | Reject non-finite and out-of-range numbers at the schema boundary, guard the integer cast, and map a unique-constraint violation to 409 | Open — pre-existing, outside this work's scope |
| No route carries authentication or authorisation, and `POST /login` returns a user id with no session or token; `POST /users`, `/products` and `/orders` are open to any caller | Security | High | Medium | Add a token or session layer, or restrict the service to a trusted network; passwords are already PBKDF2-SHA256 with a per-user salt and no response ever includes the hash | Open — pre-existing |
| The documented run command is correct only from the repository root, and the README does not say so (`README.md:11`; `templates/`, `static/` and `./shop.db` are working-directory relative) | Technical | Medium | Medium | State the working directory in the run block | Open — 0.5h in Section 2.2 |
| No `.gitignore`, so following the README's own install leaves `.venv/` (about 90 MB), `shop.db` and `__pycache__/` untracked and one `git add -A` away from being committed | Operational | Medium | High | Add a `.gitignore` covering `.venv/`, `shop.db`, `__pycache__/` and `.pytest_cache/` before the next commit | Open — backlog |
| Three automated tests and no CI, lint or type-check gate, so a regression in `app.py` — or a silently reworded or detached handler summary — passes unnoticed | Operational | Medium | High | Add a CI job running `python -m pytest tests/ -v` and `compileall` | Open — backlog |
| No `.dockerignore` and `COPY . .` in the Dockerfile, so an image built from the repository root would carry `.venv/`, `shop.db` and `__pycache__/`; the image build itself has never been exercised | Integration | Medium | Medium | Add a `.dockerignore` or build from a clean source archive, then build the image once | Open — backlog |
| The schema is created by `Base.metadata.create_all` at import against a single SQLite file, with no migration, backup or health-check strategy | Operational | Medium | Medium | Introduce migrations and a backup routine before the database holds anything worth keeping | Open — backlog |
| The install heading names Python 3.12 while the command is an unversioned `python3` (`README.md:3,5`) | Technical | Low | Medium | Pin the interpreter in the install command | Open — 0.5h in Section 2.2 |

The service has no external integrations — no third-party API, message broker, cache or remote database — so no integration risk arises beyond the container image noted above. None of these risks was introduced by the documentation work: apart from the two README wording items, every one predates it and sits outside what this change was authorised to alter.

# 7. Visual Project Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown
    "Completed Work (5h)" : 5
    "Remaining Work (2h)" : 2
```

| Status | Hours | Share |
|---|---|---|
| Completed Work | 5.0 | 71% |
| Remaining Work | 2.0 | 29% |
| **Total** | **7.0** | **100%** |

Remaining hours by category (from Section 2.2):

| Category | Hours | Priority |
|---|---|---|
| Documentation wording — working directory and copy-safe commands | 0.5 | Medium |
| Documentation wording — pin the interpreter | 0.5 | Medium |
| Path to production — clean-host rehearsal | 0.5 | High |
| Path to production — review and merge | 0.5 | High |
| **Total** | **2.0** | |

Completed hours by component (from Section 2.1):

| Component | Hours |
|---|---|
| Handler summary comment | 0.5 |
| README install and run rewrite | 1.0 |
| Constraint and scope verification | 1.0 |
| Documentation-truth verification | 1.0 |
| Runtime verification of the documented path | 1.5 |
| **Total** | **5.0** |

# 8. Summary & Recommendations

The documentation work is delivered and verified. The entry handler that serves the home page now carries a one-sentence summary of what it does immediately above its decorator (`app.py:16`), and the README states how to install and run the service in 13 lines (`README.md`). Nothing else moved: the change set is two files, 12 insertions and 0 deletions, the ten other tracked files are byte-identical to where they started, and no dependency, lockfile, test artefact, route, handler, template or asset was added or altered. The service still boots with the documented command, `GET /` still answers 200 with the render of `templates/index.html`, `GET /products` still returns the product array the page's button renders, every write route answers as the published schema declares, and the existing suite passes 3 of 3 with a clean compile.

The status is **71% complete: 5.0 hours delivered of 7.0 total**. Both requirements are fulfilled; the remaining 2.0 hours are the steps that follow delivery rather than unfinished engineering — one hour of README wording that improves on the content the work was authorised to write (stating the working directory the run command depends on, and pinning the interpreter the install heading names) and one hour of clean-host rehearsal and merge sign-off. That the figure is not 100% is deliberate: the documented commands are accurate only from the repository root, and the install step inherits whatever `python3` the reader's host provides, so a new reader carries a small avoidable risk until those two notes are added.

The critical path to production is short and does not touch the application: rehearse the documented sequence on a clean host, apply the two wording notes, and merge. Beyond it, the readiness of the *service* — as opposed to this documentation change — depends on pre-existing properties that this work was explicitly scoped not to change: one `POST /products` carrying a non-finite price can persist `Inf` and degrade `GET /products` for every caller until the row is removed, out-of-range integers and duplicate-registration races surface as 500s, no route is authenticated, and there is no CI, migration or backup path. Treat the documentation change as ready to merge; treat the API as a demo until those items are addressed.

| Measure of success | Target | Observed |
|---|---|---|
| Handler summary present, one line, correctly placed | 1 comment line above the decorator | 1 line at `app.py:16`, no other line altered |
| README length | Under 15 lines | 13 lines |
| Documented statements true of the repository | All | 8 of 8 traced to `Dockerfile`, `requirements.txt`, `app.py`, `database.py` |
| Documented endpoint paths match the published specification | All | 8 of 8 operations, including `GET /products` and `GET /orders/{order_id}` |
| Documented start command boots and serves | `GET /` 200 rendered template | 200, 390 bytes, equal to the template render |
| Existing suite | All passing | 3 of 3 passed, compile clean |
| Change surface | Two files, no new file | 2 files, 12 insertions, 0 deletions |

The order to work through, whose estimates are itemised in Section 2.2: first the clean-host rehearsal, then review and merge; then the two wording notes that state the working directory and pin the interpreter; then, on the owner's own schedule and outside these hours, a `.gitignore` and `.dockerignore`, a CI job running the suite and the compile gate, a migration and backup path for the database, range and race hardening on the write routes, and a decision on whether the API needs authentication before it leaves a trusted network.

# 9. Development Guide

Every command below except the container path was run on this checkout and is copy-pasteable. Run all of them from the repository root: `templates/`, `static/` and `./shop.db` all resolve against the working directory. Every HTTP path quoted here is the one the service publishes at `/openapi.json`.

## System Prerequisites

- **CPython 3.12** — the runtime the `Dockerfile` pins (`FROM python:3.12-slim`); verified here as 3.12.16. Use an interpreter you can name, not whatever `python3` happens to resolve to.
- **pip** and the `venv` module (Debian-derived hosts need `python3.12-venv`).
- **bash** (the activate script is a bash idiom).
- Optional: **`sqlite3`** to inspect the database by hand, and **Docker** only if you want the container path.
- No Node, no database server, no message broker, no external API, no environment variables and no secrets are required.

```bash
python3 --version      # expect Python 3.12.x
```

## Environment Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
which python           # .../.venv/bin/python
```

## Dependency Installation

The seven pins in `requirements.txt` are the whole dependency set; nothing else is needed to boot the service.

```bash
pip install -r requirements.txt
pip check              # expect: No broken requirements found.
pip list | grep -iE '^(fastapi|uvicorn|sqlalchemy|pydantic|jinja2|pytest|httpx) '
# fastapi 0.115.12 · uvicorn 0.34.0 · SQLAlchemy 2.0.38 · pydantic 2.10.6
# Jinja2 3.1.5 · pytest 8.3.4 · httpx 0.28.1
```

## Application Startup

The `Dockerfile`'s `CMD` adds `--host 0.0.0.0 --port 8000`; the bare command below binds loopback on port 8000, which is the address the README states.

```bash
uvicorn app:app
# INFO:     Started server process [<pid>]
# INFO:     Waiting for application startup.
# INFO:     Application startup complete.
# INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

The first import creates `./shop.db` and its `users`, `products` and `orders` tables (`app.py:11`). Stop the server with `Ctrl+C`; it logs `Application shutdown complete`.

## Verification Steps

```bash
curl -sS -o /dev/null -w 'GET /                -> %{http_code}\n' http://127.0.0.1:8000/
curl -sS -w 'GET /health        -> %{http_code}\n' http://127.0.0.1:8000/health
curl -sS -o /dev/null -w 'GET /products      -> %{http_code}\n' http://127.0.0.1:8000/products
curl -sS -o /dev/null -w 'GET /static/app.js -> %{http_code}\n' http://127.0.0.1:8000/static/app.js
sqlite3 shop.db '.tables'          # orders    products    users
curl -sS http://127.0.0.1:8000/openapi.json | python -m json.tool | grep -E '"/[a-z{]' 
# "/", "/health", "/login", "/orders", "/orders/{order_id}", "/products", "/users"
```

```bash
python -m pytest tests/ -v
# tests/test_api.py::test_health PASSED
# tests/test_api.py::test_product_validation PASSED
# tests/test_e2e.py::test_customer_purchase_workflow PASSED
# 3 passed, 1 warning
python -m compileall -q app.py database.py models.py schemas.py security.py tests
```

## Example Usage

The full flow, using the paths the service publishes. Each response below is what this service returns.

```bash
curl -sS -X POST http://127.0.0.1:8000/users -H 'Content-Type: application/json' \
  -d '{"name":"Ada Lovelace","email":"ada@example.com","password":"StrongPass123"}'
# {"id":1,"name":"Ada Lovelace","email":"ada@example.com"}   (201; no password hash)

curl -sS -X POST http://127.0.0.1:8000/login -H 'Content-Type: application/json' \
  -d '{"name":"Ada Lovelace","email":"ada@example.com","password":"StrongPass123"}'
# {"message":"Login successful","user_id":1}                 (200)

curl -sS -X POST http://127.0.0.1:8000/products -H 'Content-Type: application/json' \
  -d '{"name":"Mechanical Keyboard","price":49.99,"stock":10}'
# {"name":"Mechanical Keyboard","price":49.99,"stock":10,"id":1}   (201)

curl -sS http://127.0.0.1:8000/products
# the product data: [{"name":"Mechanical Keyboard","price":49.99,"stock":10,"id":1}]
# GET /products is the product-data read; the home page's button calls this same path.

curl -sS -X POST http://127.0.0.1:8000/orders -H 'Content-Type: application/json' \
  -d '{"user_id":1,"product_id":1,"quantity":2}'
# {"user_id":1,"product_id":1,"total":99.98,"quantity":2,"id":1}   (total = price x quantity)

curl -sS http://127.0.0.1:8000/orders/1
```

Open `http://127.0.0.1:8000/` in a browser and press **Load products** on the page: it issues `GET /products` and prints the JSON into the page. The full API surface is published at `/openapi.json` and browsable at `/docs` and `/redoc`.

## Container Path

The repository has no `.dockerignore`, and the Dockerfile copies the whole context, so build from a source archive rather than the working tree — otherwise `.venv/`, `shop.db` and `__pycache__/` are baked into the image. This path has not been exercised here.

```bash
mkdir -p ../shop-image && git archive HEAD | tar -x -C ../shop-image
docker build -t shop-demo-api ../shop-image
docker run -d --name shop-demo-api -p 8000:8000 shop-demo-api
```

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'app'`, or the template cannot be found | The command ran outside the repository root | `cd` to the repository root first |
| `ModuleNotFoundError: No module named 'app'` from pytest | There is no `conftest.py` and no `pytest.ini`, so pytest does not put the root on the path | Invoke it as `python -m pytest tests/ -v` (or `PYTHONPATH=. .venv/bin/pytest tests/ -v`) |
| Every write returns 500 `attempt to write a readonly database` | `shop.db` was deleted while the server held it open | Stop the server, delete `shop.db`, start again |
| `POST /login` returns 422 with `loc: ["body","name"]` | The login body is typed as the full user payload, so `name` is required as well as `email` and `password` | Send all three fields |
| `GET /favicon.ico` returns 404 on every page load | No favicon route and no `<link>` in the template | Expected; harmless |
| `GET /products` returns 500 for every caller after one create | A product was stored with a non-finite price (`price: 1e400`) | Delete that row: `sqlite3 shop.db "delete from products where name='<name>'"` |
| `[Errno 98] address already in use` | Another process holds port 8000 | `uvicorn app:app --port 8001`, or stop the other process |
| One `DeprecationWarning` from `starlette/testclient.py` | Third-party code in the test client | Expected; it does not affect results |

# 10. Appendices

## A. Command Reference

| Purpose | Command |
|---|---|
| Create and activate the environment | `python3 -m venv .venv && source .venv/bin/activate` |
| Install the pinned dependencies | `pip install -r requirements.txt` |
| Check the environment is consistent | `pip check` |
| Start the service (loopback, port 8000) | `uvicorn app:app` |
| Start it the way the container does | `uvicorn app:app --host 0.0.0.0 --port 8000` |
| Run the suite | `python -m pytest tests/ -v` |
| Run one test file | `python -m pytest tests/test_api.py -v` |
| Compile gate | `python -m compileall -q app.py database.py models.py schemas.py security.py tests` |
| Inspect the database | `sqlite3 shop.db '.tables'` |
| Read product data | `curl -sS http://127.0.0.1:8000/products` |
| Read the published API specification | `curl -sS http://127.0.0.1:8000/openapi.json` |

### API Operations and Their Exact Paths

These are the eight operations the service publishes at `/openapi.json`; every path quoted anywhere in this guide is one of them.

| Method and path | Handler (`app.py`) | Purpose |
|---|---|---|
| `GET /` | `home` | The home page, returned as rendered HTML |
| `GET /health` | `health` | Health probe, `{"status":"ok"}` |
| `POST /users` | `create_user` | Register a user; 409 on a duplicate email |
| `POST /login` | `login` | Verify credentials; the body also carries `name` |
| `GET /products` | `list_products` | **Read product data** — the array of products, and the call the home page's button makes |
| `POST /products` | `create_product` | Create a product |
| `POST /orders` | `create_order` | Create an order with a computed total |
| `GET /orders/{order_id}` | `get_order` | Read one order by its integer `order_id` |

## B. Port Reference

| Port | Service | Source |
|---|---|---|
| 8000 | The application's only listener (HTTP) | `Dockerfile:6` (`EXPOSE 8000`), uvicorn's default bind for the documented command |

No other port is opened by this project: the database is an embedded SQLite file, not a server.

## C. Key File Locations

| Path | Contents |
|---|---|
| `app.py` | Application object, `/static` mount, Jinja2 environment, import-time table creation, and the eight route handlers; line 16 carries the handler summary |
| `database.py` | SQLAlchemy engine on `sqlite:///./shop.db`, session factory, `Base`, `get_db` dependency |
| `models.py` | `User`, `Product`, `Order` — tables `users`, `products`, `orders` |
| `schemas.py` | `UserCreate`, `ProductCreate`, `OrderCreate` validation models |
| `security.py` | PBKDF2-SHA256 password hashing and constant-time verification |
| `templates/index.html` | The home page: heading, paragraph, `button#load`, `pre#output`, script tag |
| `static/app.js` | The button's click handler: `fetch("/products")`, print the JSON, show errors |
| `tests/test_api.py`, `tests/test_e2e.py` | The three automated tests |
| `requirements.txt` | The seven pinned dependencies |
| `Dockerfile` | `python:3.12-slim`, pinned install, `EXPOSE 8000`, uvicorn CMD |
| `README.md` | Install and run instructions (13 lines) |

## D. Technology Versions

| Component | Version | Where it is declared |
|---|---|---|
| CPython | 3.12 (verified 3.12.16) | `Dockerfile:1` |
| FastAPI | 0.115.12 | `requirements.txt:1` |
| uvicorn (standard extras) | 0.34.0 | `requirements.txt:2` |
| SQLAlchemy | 2.0.38 | `requirements.txt:3` |
| pydantic (email extras) | 2.10.6 | `requirements.txt:4` |
| Jinja2 | 3.1.5 | `requirements.txt:5` |
| pytest | 8.3.4 | `requirements.txt:6` |
| httpx | 0.28.1 | `requirements.txt:7` |
| SQLite | Python standard library, embedded | `database.py:4` |

## E. Environment Variable Reference

The application reads no environment variables: `os.environ`, `getenv` and any dotenv loader are absent from `app.py`, `database.py`, `models.py`, `schemas.py` and `security.py`. A start with an otherwise empty environment boots and serves normally, so no variable has to be set for local use. `uvicorn` itself honours `UVICORN_HOST` and `UVICORN_PORT` for a bare invocation; those are framework-level defaults, not configuration this project requires, and the documented address is the default they override.

## F. Developer Tools Guide

| Tool | Use |
|---|---|
| `pytest` | The suite. Invoke as `python -m pytest`, never as a bare `pytest` script, because there is no `conftest.py` or `pytest.ini` to put the repository root on the import path |
| `compileall` / `py_compile` | The only static gate configured; no linter, formatter or type checker exists in this repository |
| `sqlite3` | Row-level inspection of `./shop.db`; the file is created on first import and is safe to delete while the server is stopped |
| `curl` | Exercising the published routes; `/docs`, `/redoc` and `/openapi.json` describe them at runtime |
| `uvicorn --reload` | Convenient while editing `app.py`; do not use it to reproduce the documented start command |
| Docker | Optional container path only; see Section 9 for building from a clean archive rather than the working tree |

## G. Glossary

- **ASGI target `app:app`** — the module `app.py` and the FastAPI object named `app` inside it; what uvicorn starts.
- **Flagless start** — `uvicorn app:app` with no `--host` or `--port`, which binds `127.0.0.1:8000`; the container command adds `--host 0.0.0.0` instead.
- **Pinned install** — `pip install -r requirements.txt`, which installs exactly the seven versions listed in Appendix D.
- **Handler** — a function decorated with an `@app.<method>(...)` route registration; `app.py` declares eight.
- **Product data read** — `GET /products`, the operation that returns the product array; the home page's button calls it, and `POST /products` creates a product.
- **Path parameter `order_id`** — the integer segment of `GET /orders/{order_id}`; a non-integer value returns 422 and an unknown one returns 404.
- **Home page render** — the `GET /` response produced by `templates.TemplateResponse("index.html", ...)`; Jinja2 drops the template's trailing newline, so the served body is 390 bytes against the template's 391.
- **CWD-relative** — resolved against the process working directory; `templates/`, `static/` and `./shop.db` are all CWD-relative, which is why the documented commands must run from the repository root.
- **PBKDF2-SHA256** — the password hashing used by `security.py`: 120,000 iterations, a random 16-byte salt per password, compared in constant time.
- **OpenAPI contract** — the schema the service publishes at `/openapi.json`, listing the eight operations in Appendix A; it is unchanged by this work.
