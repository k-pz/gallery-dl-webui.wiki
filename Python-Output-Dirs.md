# Output dirs

Auto-generated from `backend.output_dirs`.

---

<a id="backend.output_dirs"></a>

# backend.output\_dirs

<a id="backend.output_dirs.router"></a>

# backend.output\_dirs.router

<a id="backend.output_dirs.service"></a>

# backend.output\_dirs.service

Filesystem queries for postprocess output dirs.

The picker only ever surfaces *direct children* of the configured root:
a series-level folder like `/mnt/nas/Media/Manga`, never a per-series
subdir. The packing step writes the series subdirectory itself.

<a id="backend.output_dirs.service.list_direct_children"></a>

#### list\_direct\_children

```python
def list_direct_children(root: Path) -> list[DirEntry]
```

Return non-hidden first-level subdirectories of root.

<a id="backend.output_dirs.utils"></a>

# backend.output\_dirs.utils

Validation helpers for postprocess output dirs.

All output dirs are absolute paths that must live under a configured root
(e.g. `/mnt/nas/Media`). The helpers here turn a raw user-supplied string
into a resolved `Path`, creating it via `mkdir -p`, and raising HTTP 400
on every kind of bad input.

These helpers are imported by every domain that accepts user-supplied paths
(downloads, targets, library, app_config), not just the output_dirs router.

<a id="backend.output_dirs.schemas"></a>

# backend.output\_dirs.schemas

