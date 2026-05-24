# Downloads

Auto-generated from `backend.downloads`.

---

<a id="backend.downloads"></a>

# backend.downloads

<a id="backend.downloads.router"></a>

# backend.downloads.router

<a id="backend.downloads.gallery"></a>

# backend.downloads.gallery

<a id="backend.downloads.gallery.MetadataResult"></a>

## MetadataResult Objects

```python
@dataclass
class MetadataResult()
```

What a metadata-only sim pass discovers about a series.

`series_name` is the first non-empty `manga` (or `series`) value seen in any
directory's kwdict — gallery-dl exposes a per-source metadata dict before
pages are enumerated, so we capture it without running a real download.

`series_status` is the first kwdict-supplied publication status we manage
to map to a Komga-compatible label (one of `SERIES_STATUSES`). `None` when
no directory exposed a recognised status — leaves the target's existing
value untouched.

`series_tags` is the first non-empty list of tags/genres surfaced by any
directory's kwdict (gallery-dl extractors variously expose this as `tags`,
`genres`, or `genre`). `None` when no directory exposed any — leaves the
target's existing value untouched.

`chapter_dates` maps `(manga_name, chapter_string)` to an ISO `YYYY-MM-DD`
date when the extractor surfaced one — extractors that derive chapter
dates from the chapter page itself (kaliscan et al.) won't populate this
until the chapter has been visited; mangadex-style API extractors fill it
from the series-level chapter list. `len(chapter_dates)` is the discovered
chapter count.

<a id="backend.downloads.gallery.Gallery"></a>

## Gallery Objects

```python
class Gallery()
```

Thin wrapper around gallery-dl, scoped to one Settings instance.

Configures gallery-dl's global state on construction. Constructing more
than one instance per process is supported but will overwrite the previous
configuration.

<a id="backend.downloads.gallery.Gallery.extract_metadata"></a>

#### extract\_metadata

```python
def extract_metadata(url: str) -> MetadataResult
```

Run a metadata-only sim: capture per-chapter and series-level
kwdict fields without enumerating page URLs.

Used by the download worker to discover the chapter list (and seed
series metadata) before a real download starts, and by the regen
maintenance job to rediscover series status, tags, and chapter
release dates against the upstream extractor.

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

<a id="backend.downloads.progress.chapter_progress"></a>

#### chapter\_progress

```python
def chapter_progress(
        chapter_names: list[str],
        downloads_dir: Path,
        download_status: str = "running",
        postprocess_status: str | None = None) -> list[ChapterProgress]
```

Settle-time progress: no live record stream, so per-chapter completion
state is inferred from the overall job status.

`downloads_dir` is unused (kept for API compatibility) — without the live
record stream we can't map a chapter back to its on-disk directory.

<a id="backend.downloads.progress.chapter_progress_from_completed"></a>

#### chapter\_progress\_from\_completed

```python
def chapter_progress_from_completed(
        chapter_names: list[str],
        completed: list[str],
        download_status: str = "running",
        postprocess_status: str | None = None) -> list[ChapterProgress]
```

Live-time progress: count unique chapter directories observed in the
record stream and mark the first N rows as downloaded (order-based).

Gallery-dl downloads chapter-by-chapter, so "N unique chapter directories
have received at least one file" maps cleanly to "the first N rows in our
chapter manifest are at least started". The last started chapter is
technically mid-flight, but `downloaded` is the closest stage label and
flips to `completed` once the job settles.

<a id="backend.downloads.progress.count_present_chapters"></a>

#### count\_present\_chapters

```python
def count_present_chapters(records_paths: list[Path]) -> int
```

Count unique chapter directories represented in a list of file paths.

Used by the worker to derive `files_downloaded` (now: chapters downloaded)
from the FileRecords returned by a real download run, or from the live
snapshot when a download fails mid-flight.

<a id="backend.downloads.postprocess"></a>

# backend.downloads.postprocess

Pack downloaded manga chapter directories into CBZ archives with ComicInfo.xml.

Records are produced by `_ProgressDownloadJob` in `gallery.py` as files complete;
this module groups them into chapters and packs each into a Komga-compatible CBZ
at `<output_dir>/<series>/<chapter-name>.cbz` (chapter name from config template).
A Mylar-style `series.json` is written next to each series so Komga can import
series-level metadata (description, authors, tags, reading direction).

<a id="backend.downloads.postprocess.SeriesMetadata"></a>

## SeriesMetadata Objects

```python
@dataclass
class SeriesMetadata()
```

User-supplied + extractor-derived series-level metadata.

Threaded through postprocessing so the per-chapter ComicInfo and the
per-series series.json end up with consistent values. `tags` and
`reading_direction` are user-supplied (defaults pulled from config);
description, authors, etc. come from gallery-dl when available.

<a id="backend.downloads.postprocess.normalize_reading_direction"></a>

#### normalize\_reading\_direction

```python
def normalize_reading_direction(value: str | None) -> str
```

Coerce arbitrary input to one of the known reading-direction tokens.

<a id="backend.downloads.postprocess.normalize_series_status"></a>

#### normalize\_series\_status

```python
def normalize_series_status(value: str | None) -> str
```

Map an arbitrary publication-status string to a Komga-compatible label.

Returns one of `SERIES_STATUSES` or an empty string when the input is blank
or doesn't match any known synonym. The empty-string sentinel mirrors the
rest of `SeriesMetadata` — empty values are dropped from the on-disk
series.json rather than written as null/blank fields.

<a id="backend.downloads.postprocess.normalize_tags"></a>

#### normalize\_tags

```python
def normalize_tags(value: list[str] | None) -> list[str]
```

Strip enclosing brackets/quotes/whitespace from each tag; drop blanks.

<a id="backend.downloads.postprocess.strip_enclosing_brackets"></a>

#### strip\_enclosing\_brackets

```python
def strip_enclosing_brackets(value: str) -> str
```

Remove a matching pair of enclosing brackets/quotes from a string.

Repeats until no more matching pairs are found (handles `"[Author]"`).

<a id="backend.downloads.postprocess.date_iso"></a>

#### date\_iso

```python
def date_iso(value: Any) -> str
```

Coerce a gallery-dl `date` kwdict value to a YYYY-MM-DD string.

Extractors variously expose the chapter publication timestamp as a
`datetime` (parsed via gallery-dl's helpers) or as a pre-formatted string.
Anything else round-trips through `str(value)` — same fallback as the
rest of the kwdict-coercion helpers.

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

<a id="backend.downloads.postprocess.build_series_json_bytes"></a>

#### build\_series\_json\_bytes

```python
def build_series_json_bytes(meta: SeriesMetadata,
                            total_issues: int | None = None) -> bytes
```

Construct a Mylar-style series.json payload that Komga can import.

Komga reads keys under `metadata` (per their import docs) — we emit the
handful Komga recognises plus a `reading_direction` hint that future
metadata pipelines can rely on. Empty values are omitted so Komga doesn't
overwrite imported defaults with blanks.

<a id="backend.downloads.postprocess.write_series_json"></a>

#### write\_series\_json

```python
def write_series_json(series_dir: Path, meta: SeriesMetadata,
                      total_issues: int | None) -> Path
```

Write `<series_dir>/series.json` atomically. Creates the directory if needed.

<a id="backend.downloads.postprocess.derive_series_metadata"></a>

#### derive\_series\_metadata

```python
def derive_series_metadata(
        chapters: list[ChapterRecord],
        overrides: SeriesMetadata | None = None) -> SeriesMetadata
```

Combine per-chapter records with user overrides into a single SeriesMetadata.

Overrides win for `tags`, `reading_direction`, and any explicitly-set
string fields; everything else falls back to the first non-empty value
seen across the chapters. Author/artist values get bracket-stripped here
so the series.json + ComicInfo see the same clean name regardless of
whether the FileRecord went through coerce_record_from_kwdict.

<a id="backend.downloads.postprocess.run"></a>

#### run

```python
async def run(
        records: list[FileRecord],
        output_dir: Path,
        downloads_dir: Path,
        delete_raw: bool,
        naming_template: str = DEFAULT_CHAPTER_NAMING_TEMPLATE,
        metadata_overrides: SeriesMetadata | None = None,
        max_parallel: int = 1,
        on_chapter_done: Callable[[str, bool], None] | None = None
) -> PostResult
```

Pack every eligible chapter into a CBZ under `output_dir`.

When `metadata_overrides` is supplied, its `tags` and `reading_direction`
are baked into every per-chapter ComicInfo.xml, and a series.json is
written under each series subdir so Komga can ingest the description,
authors, and reading direction.

`max_parallel` controls how many chapters are packed concurrently. Each
pack runs on a thread (zipfile releases the GIL during deflate), so a few
threads overlap CPU-bound deflate with the shutil.rmtree on the previous
chapter. Target paths are reserved sequentially before packing kicks off
so two chapters that resolve to the same stem don't race to the same file.

<a id="backend.downloads.postprocess.MaintenanceCancelled"></a>

## MaintenanceCancelled Objects

```python
class MaintenanceCancelled(Exception)
```

Raised by a maintenance routine when its cancel-check fires.

Carries the partial progress accumulated up to the cancel point so the
caller can persist what actually happened before unwinding.

<a id="backend.downloads.postprocess.regenerate_series_metadata"></a>

#### regenerate\_series\_metadata

```python
def regenerate_series_metadata(
        output_roots: Sequence[Path],
        overrides_for: SeriesOverrideLookup | None = None,
        progress: RegenProgressSink | None = None,
        should_cancel: Callable[[], bool] | None = None,
        exclude_dirs: list[str] | None = None,
        chapter_date_for: ChapterDateLookup | None = None
) -> RegenMetadataResult
```

Walk each of `output_roots`, rewrite ComicInfo.xml + series.json for
every series found within.

Each `<series_dir>` is the parent of one or more CBZs; we rewrite every
archive (so author normalisation + reading direction + tags propagate),
then drop a fresh series.json next to them. `overrides_for(series_name)`
supplies user-set tags / reading direction / description on a per-series
basis — the maintenance worker plumbs this in from the targets table.
`chapter_date_for(series_name, chapter)`, when supplied, lets the regen
backfill chapter release dates rediscovered from the upstream extractor.

The traversal runs in two phases. Phase 1 reads every CBZ's ComicInfo.xml
so the chapter list per series is known up front; nothing is written to
disk yet. Phase 2 walks the discovered series; for each one the fresh
series.json is written FIRST, and only then are the per-chapter CBZs
rewritten. Importers that mtime-watch series.json (Komga in particular)
therefore see the series-level update before per-chapter ComicInfo
changes start to ripple in.

<a id="backend.downloads.service"></a>

# backend.downloads.service

Database operations on the `downloads` and `download_files` tables.

<a id="backend.downloads.service.claim_next_pending"></a>

#### claim\_next\_pending

```python
async def claim_next_pending(db: aiosqlite.Connection) -> Download | None
```

Pick the oldest pending row, flip it to `extracting`, return it.

Two-step (SELECT then guarded UPDATE) so callers don't need RETURNING:
the UPDATE includes `status = 'pending'` so a slot that lost the race
sees `rowcount == 0` and retries — at worst we make one more SELECT.

<a id="backend.downloads.service.save_manifest"></a>

#### save\_manifest

```python
async def save_manifest(db: aiosqlite.Connection, download_id: int,
                        chapter_names: list[str]) -> None
```

Persist the chapter list discovered by the metadata pull.

Each chapter gets one row in `download_files`; we reuse that table even
though the rows no longer represent individual files. `files_expected`
and `chapters_total` both equal the chapter count — the legacy
`files_*` columns are kept in sync so older UI fallbacks keep working.

<a id="backend.downloads.service.get_manifest"></a>

#### get\_manifest

```python
async def get_manifest(db: aiosqlite.Connection,
                       download_id: int) -> list[str]
```

Return the chapter-name list previously saved by `save_manifest`.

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

<a id="backend.downloads.service.delete_all"></a>

#### delete\_all

```python
async def delete_all(db: aiosqlite.Connection) -> int
```

Drop every row from downloads + download_files. Returns the count deleted.

Used by the rebuild_library maintenance job to fully reset download
history; targets are preserved (they're the source of truth) and so is
app_config (user-set knobs).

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

Background coroutine pool that drains the `downloads` queue.

`Worker` runs N "slots" (asyncio tasks) concurrently; each slot calls
`service.claim_next_pending`, which is atomic (see its docstring) so two
slots never end up on the same job. The pool size comes from
`app_config.max_concurrent_downloads` when available, with a small default.

`request_cancel(id)` signals a per-id flag the gallery-dl worker thread
polls inside its per-file callback; the bool is single-writer (the event
loop) / single-reader (the worker thread) so the GIL is the only sync we
need.

<a id="backend.downloads.worker.Worker.request_cancel"></a>

#### request\_cancel

```python
def request_cancel(id_: int) -> bool
```

Flag an in-flight job for cancellation. Returns True if it matched.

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

