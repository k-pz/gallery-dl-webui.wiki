# Downloads

Auto-generated from `backend.downloads`.

---

<a id="backend.downloads"></a>

# backend.downloads

<a id="backend.downloads.router"></a>

# backend.downloads.router

<a id="backend.downloads.gallery"></a>

# backend.downloads.gallery

<a id="backend.downloads.gallery.Manifest"></a>

## Manifest Objects

```python
@dataclass
class Manifest()
```

Result of a simulation pass: which files we expect, plus discovered metadata.

`series_name` is the first non-empty `manga` (or `series`) value seen in any
directory's kwdict — gallery-dl exposes a per-source metadata dict before
pages are enumerated, so we capture it without running a real download.

<a id="backend.downloads.gallery.Gallery"></a>

## Gallery Objects

```python
class Gallery()
```

Thin wrapper around gallery-dl, scoped to one Settings instance.

Configures gallery-dl's global state on construction. Constructing more
than one instance per process is supported but will overwrite the previous
configuration.

<a id="backend.downloads.gallery.Gallery.extract_manifest"></a>

#### extract\_manifest

```python
def extract_manifest(url: str,
                     skip_chapter: SkipChapterFn | None = None) -> Manifest
```

Run gallery-dl in simulate mode; return the expected files (as paths
relative to the configured downloads directory) plus the first series
name we observed in any directory's metadata.

When `skip_chapter` is supplied, manifest entries belonging to chapters
the callable identifies as already-done are omitted, so progress
accounting reflects only the work the real download will perform.

<a id="backend.downloads.gallery.Gallery.run_download"></a>

#### run\_download

```python
def run_download(
        url: str,
        on_file_complete: Callable[[str], None] | None = None,
        skip_chapter: SkipChapterFn | None = None
) -> tuple[int, list[FileRecord]]
```

Run a real download. Returns (exit_code, per-file metadata records).

Records are only collected when an `on_file_complete` callback is
supplied (the worker always supplies one); otherwise the list is empty.
`skip_chapter`, when set, causes the download job to short-circuit
URLs whose chapter the callable says is already packed.

<a id="backend.downloads.models"></a>

# backend.downloads.models

<a id="backend.downloads.constants"></a>

# backend.downloads.constants

Status taxonomy for downloads.

A download moves through `pending → extracting → running → (completed | failed | cancelled)`.
Active means the worker is still touching it; terminal means it is settled.

<a id="backend.downloads.progress"></a>

# backend.downloads.progress

<a id="backend.downloads.progress.chapter_progress_from_completed"></a>

#### chapter\_progress\_from\_completed

```python
def chapter_progress_from_completed(
        relpaths: list[str],
        completed: list[str],
        download_status: str = "running",
        postprocess_status: str | None = None) -> list[ChapterProgress]
```

Like chapter_progress, but counts matches against an in-memory set of
completed relpaths instead of scanning the filesystem. Stem matching is
preserved so a real-extension/simulated-extension mismatch still resolves.

The in-memory snapshot is only used while the download is live, so dir
existence is implied (true) and the stage never reports "completed" from
the disk signal — that path is only reached via `postprocess_status`.

<a id="backend.downloads.postprocess"></a>

# backend.downloads.postprocess

Pack downloaded manga chapter directories into CBZ archives with ComicInfo.xml.

Records are produced by `_ProgressDownloadJob` in `gallery.py` as files complete;
this module groups them into chapters and packs each into a Komga-compatible CBZ
at `<output_dir>/<series>/<chapter-name>.cbz` (chapter name from config template).

<a id="backend.downloads.postprocess.chapter_with_minor"></a>

#### chapter\_with\_minor

```python
def chapter_with_minor(kwdict: dict[str, Any]) -> str
```

gallery-dl splits fractional chapter numbers — e.g. "700.5" arrives as
chapter=700 + chapter_minor=".5". Re-join them so downstream naming keeps
the decimal suffix.

<a id="backend.downloads.postprocess.coerce_record_from_kwdict"></a>

#### coerce\_record\_from\_kwdict

```python
def coerce_record_from_kwdict(kwdict: dict[str, Any],
                              full_path: Path) -> FileRecord
```

Snapshot the metadata fields we need from a gallery-dl kwdict.

gallery-dl mutates kwdict during the download lifecycle, so callers should
invoke this immediately after the relevant `handle_url` step.

<a id="backend.downloads.postprocess.collect_chapters"></a>

#### collect\_chapters

```python
def collect_chapters(records: list[FileRecord]) -> list[ChapterRecord]
```

Group records by parent dir. Records lacking manga or chapter are dropped.

<a id="backend.downloads.postprocess.chapter_already_packed"></a>

#### chapter\_already\_packed

```python
def chapter_already_packed(output_dir: Path, manga: str, chapter: str) -> bool
```

True if a CBZ for this chapter exists under output_dir.

Matches the cbz_target_path stem pattern so re-pack variants ("(1)") and
title-bearing variants ("- Title") all count as already-packed.

<a id="backend.downloads.postprocess.run"></a>

#### run

```python
async def run(
        records: list[FileRecord],
        output_dir: Path,
        downloads_dir: Path,
        delete_raw: bool,
        naming_template: str = DEFAULT_CHAPTER_NAMING_TEMPLATE) -> PostResult
```

Pack every eligible chapter into a CBZ under `output_dir`.

<a id="backend.downloads.service"></a>

# backend.downloads.service

Database operations on the `downloads` and `download_files` tables.

<a id="backend.downloads.service.cancel_pending"></a>

#### cancel\_pending

```python
async def cancel_pending(db: aiosqlite.Connection, id_: int) -> bool
```

Atomically flip a still-pending row to cancelled. Returns True if changed.

<a id="backend.downloads.service.reset_to_pending"></a>

#### reset\_to\_pending

```python
async def reset_to_pending(db: aiosqlite.Connection, id_: int) -> bool
```

Reset a terminal row back to pending so the worker can re-pick it up.

Also clears the cached manifest so the next run re-extracts (the gallery
may have grown new chapters since the last attempt).

<a id="backend.downloads.exceptions"></a>

# backend.downloads.exceptions

<a id="backend.downloads.exceptions.DownloadVanished"></a>

## DownloadVanished Objects

```python
class DownloadVanished(WebUIError)
```

Raised when a row we just mutated has disappeared on us.

<a id="backend.downloads.schemas"></a>

# backend.downloads.schemas

<a id="backend.downloads.dependencies"></a>

# backend.downloads.dependencies

<a id="backend.downloads.worker"></a>

# backend.downloads.worker

<a id="backend.downloads.worker.Worker"></a>

## Worker Objects

```python
class Worker()
```

<a id="backend.downloads.worker.Worker.request_cancel"></a>

#### request\_cancel

```python
def request_cancel(id_: int) -> bool
```

Flag the in-flight job for cancellation. Returns True if it matched.

<a id="backend.downloads.live_progress"></a>

# backend.downloads.live\_progress

<a id="backend.downloads.live_progress.LiveProgress"></a>

## LiveProgress Objects

```python
class LiveProgress()
```

Per-download in-memory record of completed file relpaths.

Single writer (the worker thread running gallery-dl) and many readers (the
progress endpoint). List append is atomic under the GIL; snapshot() returns
a copy so readers can iterate without locks.

