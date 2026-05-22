# Targets

Auto-generated from `backend.targets`.

---

<a id="backend.targets"></a>

# backend.targets

<a id="backend.targets.router"></a>

# backend.targets.router

<a id="backend.targets.models"></a>

# backend.targets.models

<a id="backend.targets.models.Unset"></a>

## Unset Objects

```python
class Unset()
```

Sentinel allowing update_target to distinguish "leave as-is" from "set to NULL".

<a id="backend.targets.service"></a>

# backend.targets.service

Database operations on the `targets` table.

<a id="backend.targets.service.upsert"></a>

#### upsert

```python
async def upsert(db: aiosqlite.Connection,
                 url: str,
                 extractor: str | None,
                 output_dir: str | None,
                 watched: bool = False,
                 tags: list[str] | None = None,
                 reading_direction: str | None = None) -> Target
```

Find a target by URL, or create a fresh one. Updates output_dir/extractor
from the latest submit so the next poll reuses what the user picked. When
`tags` / `reading_direction` are supplied, they overwrite whatever the
target currently has — last submit wins, so the user can re-submit to
update series metadata.

<a id="backend.targets.service.list_all"></a>

#### list\_all

```python
async def list_all(db: aiosqlite.Connection) -> list[TargetSummary]
```

List every target with a tiny summary of its latest download.

<a id="backend.targets.service.get_summary"></a>

#### get\_summary

```python
async def get_summary(db: aiosqlite.Connection,
                      id_: int) -> TargetSummary | None
```

Single-row equivalent of list_all — for routes that return one summary.

<a id="backend.targets.service.set_name"></a>

#### set\_name

```python
async def set_name(db: aiosqlite.Connection, id_: int,
                   name: str) -> Target | None
```

Capture or refresh the human-readable series name (no-op when empty).

<a id="backend.targets.service.set_series_status"></a>

#### set\_series\_status

```python
async def set_series_status(db: aiosqlite.Connection, id_: int,
                            status: str) -> Target | None
```

Persist a freshly auto-detected publication status (no-op when empty).

Called by the download worker after the manifest simulation pass surfaces a
normalised status from gallery-dl. We never overwrite an existing value
here — the user's explicit PATCH always wins; auto-detect only fills the
initial blank or refines a previously-blank target.

<a id="backend.targets.service.set_series_tags"></a>

#### set\_series\_tags

```python
async def set_series_tags(db: aiosqlite.Connection, id_: int,
                          tags: list[str]) -> Target | None
```

Persist freshly auto-detected series tags/genres (no-op when empty).

Fill-only: same shape as `set_series_status`. The user's explicit PATCH (or
a re-submit that carries tags) always wins; auto-detect only populates
targets whose tags column is NULL or an empty JSON array.

<a id="backend.targets.service.unwatch_ended"></a>

#### unwatch\_ended

```python
async def unwatch_ended(db: aiosqlite.Connection) -> list[int]
```

Flip `watched = 0` on every watched target whose series_status is "Ended".

Returns the ids of the rows that were actually flipped, so callers can fan
out events / log a per-target line without re-querying. Targets that are
Ended but already unwatched aren't touched (and aren't reported), which
keeps the count meaningful when re-running the job is a no-op.

<a id="backend.targets.utils"></a>

# backend.targets.utils

Human-readable durations.

Accept compact specs like `30s`, `5m`, `2h`, `1d`, `1w`, `2h30m`, `1w2d3h`.
Whitespace between parts is tolerated. Bare numbers without a unit are
rejected — `60` is ambiguous (seconds? minutes?).

<a id="backend.targets.poller"></a>

# backend.targets.poller

Periodic watcher: re-queue downloads for watched targets whose period has elapsed.

The poller wakes on a fixed cadence (TICK_SECONDS), pulls every watched target,
and for each one whose `last_polled_at + period <= now` enqueues a fresh
download via downloads.service.insert_pending and nudges the Worker. The poller
does not itself run downloads — it only seeds them. If a target already has an
in-flight download we skip it: a single watched target should never have two
concurrent download rows.

<a id="backend.targets.poller.Poller"></a>

## Poller Objects

```python
class Poller()
```

<a id="backend.targets.poller.Poller.notify"></a>

#### notify

```python
def notify() -> None
```

Wake the poller early — e.g. when a target's watch flag flips on.

<a id="backend.targets.exceptions"></a>

# backend.targets.exceptions

<a id="backend.targets.schemas"></a>

# backend.targets.schemas

<a id="backend.targets.dependencies"></a>

# backend.targets.dependencies

