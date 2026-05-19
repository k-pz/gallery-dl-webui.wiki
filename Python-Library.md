# Library

Auto-generated from `backend.library`.

---

<a id="backend.library"></a>

# backend.library

<a id="backend.library.router"></a>

# backend.library.router

Export/import the library (targets + watch state) as YAML.

Round-trip example::

    version: 1
    series:
      - url: https://example.com/manga/abc
        name: ABC Series
        extractor: manganato
        output_dir: /mnt/nas/Media/Manga
        watch:
          enabled: true
          period: 1d

<a id="backend.library.constants"></a>

# backend.library.constants

<a id="backend.library.service"></a>

# backend.library.service

Serialise targets to/from the YAML library format.

The schema is intentionally tiny so a human can hand-edit a file before
re-importing: one `series:` list, one entry per target. Anything we don't
know how to round-trip (download history, status, IDs) is omitted.

<a id="backend.library.schemas"></a>

# backend.library.schemas

