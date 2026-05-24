# Core (main, config, db)

Auto-generated from `backend.main, backend.config, backend.database, backend.dependencies, backend.exceptions`.

---

<a id="backend.main"></a>

# backend.main

<a id="backend.config"></a>

# backend.config

Global application configuration loaded from the environment.

Per-domain knobs (delete-raw, default watch period, postprocess root) live in
the `app_config` table — see `backend.app_config` — and are mutable from the UI.
This module only covers the things uvicorn needs at startup: the data dir and
the host/port to bind.

<a id="backend.database"></a>

# backend.database

SQLite connection lifecycle, schema, and migrations.

All persistent state lives in one aiosqlite database (`jobs.db`); each domain's
`service.py` runs its queries against the connection opened here. Schema and
migrations live in this one place so the DB shape has a single source of truth.

<a id="backend.database.insert_returning_id"></a>

#### insert\_returning\_id

```python
async def insert_returning_id(db: aiosqlite.Connection, sql: str,
                              params: Iterable[object]) -> int
```

Run an INSERT and return its lastrowid, failing loud if it's missing.

Centralises the cursor.lastrowid dance so callers never have to assert
(asserts get stripped under `python -O`; the DB layer should fail loud).

<a id="backend.database.open_database"></a>

#### open\_database

```python
async def open_database(path: Path) -> aiosqlite.Connection
```

Open the SQLite file, install the schema, run migrations, and return it.

<a id="backend.dependencies"></a>

# backend.dependencies

Cross-domain FastAPI dependencies.

Domain-specific dependencies live next to their routes (see
`backend.downloads.dependencies` etc.); only deps that are needed in multiple
domains are surfaced here.

<a id="backend.exceptions"></a>

# backend.exceptions

Base exception types used by domain modules.

Each domain raises HTTPException subclasses with a fixed status/detail so the
route handlers don't repeat the same `raise HTTPException(404, ...)` boilerplate.
Per the FastAPI best-practices guide, custom exceptions are how we centralise
error wording and status codes.

<a id="backend.exceptions.WebUIError"></a>

## WebUIError Objects

```python
class WebUIError(HTTPException)
```

Base class for all domain-specific HTTP errors raised by routes.

