# App config

Auto-generated from `backend.app_config`.

---

<a id="backend.app_config"></a>

# backend.app\_config

<a id="backend.app_config.router"></a>

# backend.app\_config.router

<a id="backend.app_config.constants"></a>

# backend.app\_config.constants

<a id="backend.app_config.service"></a>

# backend.app\_config.service

Database operations on the `app_config` table.

`app_config` is a flat key/value store of JSON-encoded values: each known key
maps to a typed value (string, bool, list[str]) that loaders/routers normalise
at the edges.

<a id="backend.app_config.service.remember_output_dir"></a>

#### remember\_output\_dir

```python
async def remember_output_dir(
        db: aiosqlite.Connection,
        output_dir: str,
        limit: int = KNOWN_OUTPUT_DIRS_LIMIT) -> list[str]
```

Append `output_dir` to known_output_dirs (most-recent first, deduped).

<a id="backend.app_config.exceptions"></a>

# backend.app\_config.exceptions

<a id="backend.app_config.exceptions.PostprocessRootNotConfigured"></a>

## PostprocessRootNotConfigured Objects

```python
class PostprocessRootNotConfigured(BadRequestError)
```

Raised when an operation requires postprocess_root but it is unset.

<a id="backend.app_config.schemas"></a>

# backend.app\_config.schemas

