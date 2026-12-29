# Third-Party Open-Source Licences and Attributions

Paper Research is built entirely in Rust using open-source libraries under permissive licences (`MIT`, `Apache-2.0`, `BSD`, `ISC`, `Unicode-3.0`, and `Zlib`). Every dependency is checked against `deny.toml` with `cargo-deny`.

## Core Rust libraries

- **Tokio** and **tokio-util** (`MIT`): asynchronous runtime, timers, and cancellation tokens.
- **futures-util** (`MIT OR Apache-2.0`): processes downloads in chunks as they arrive.
- **reqwest** (`MIT / Apache-2.0`) with **rustls** (`Apache-2.0 / ISC / MIT`): HTTPS client without external OpenSSL system libraries.
- **serde**, **serde_json**, and **toml** (`MIT / Apache-2.0`): data serialisation for API responses and configuration files.
- **quick-xml** (`MIT`): streaming XML parser for PubMed and Europe PMC JATS XML.
- **htmd** (`Apache-2.0`): converts web pages from HTML to Markdown.
- **lopdf** (`MIT`): pure-Rust PDF inspection and text extraction.
- **hayagriva** and **citationberg** (`MIT / Apache-2.0`): offline Citation Style Language (CSL 1.0.2) engine from the Typst project.
- **jiff** (`Unlicense / MIT`): date and timestamp handling.
- **sha2**, **flate2**, and **crc32fast** (`MIT / Apache-2.0`): SHA-256 checksum verification and pure-Rust `.tar.gz` and `.zip` handling for release archives and offline updates.
- **minisign-verify** (`MIT`): checks the signature on the file that lists available updates.
- **zip** (`MIT`): creates ZIP files for your projects.
- **regex**, **unicode-normalization**, and **url** (`MIT / Apache-2.0`): identifier matching, slug generation, and deduplication.
- **clap**, **thiserror**, **anyhow**, **tracing**, and **tracing-subscriber** (`MIT / Apache-2.0`): CLI parsing, typed errors, and structured logging.

## Desktop UI libraries (`research-desktop`)

- **egui**, **eframe**, and **egui_extras** (`MIT / Apache-2.0`): native cross-platform GUI framework using the `glow` OpenGL backend and sortable `TableBuilder`.
- **egui_commonmark** (`MIT / Apache-2.0`): in-app Markdown preview for source files and embedded Help chapters.
- **pulldown-cmark** (`MIT`): CommonMark and GitHub-flavoured Markdown parser used to generate self-contained HTML previews for browser reading.
- **rfd** (`MIT`): native cross-platform file and folder dialogs (`xdg-desktop-portal` on Linux, native dialogs on macOS and Windows).
- **open** (`MIT`): opens project folders, Markdown files in an external editor, and HTML previews in the system browser.

## Bundled SIL OFL fonts

The desktop application embeds open-licensed fonts directly in the binary so typography stays consistent across Linux, macOS, and Windows without relying on commercial system fonts:

- **Carlito** (`Carlito-Regular.ttf`, copyright tyPoland Lukasz Dziedzic, licensed under the SIL Open Font License 1.1; see `assets/fonts/Carlito-OFL.txt`): proportional UI typeface.
- **Liberation Mono** (`LiberationMono-Regular.ttf`, copyright Google Corporation and Red Hat, Inc., licensed under the SIL Open Font License 1.1; see `assets/fonts/LiberationMono-OFL.txt`): monospace typeface for queries, identifiers, and raw Markdown.

## Country names

The names of countries come from Unicode CLDR 49.0.0 and are licensed under the Unicode License v3 (`Unicode-3.0`). See `assets/countries/NOTICE.md` for details.

## Cities

The names of cities come from GeoNames (`https://www.geonames.org`), licensed under the Creative Commons Attribution 4.0 Licence (`CC-BY-4.0`). Paper Research left out places without inhabitants and names in most languages. See `assets/cities/NOTICE.md` for details.

## Publishers and their cities

The list of publishers was made from the book records of libraries, and from a register of institutions. It holds counts of publishers, cities, years and ISBN prefixes, and no records of books.

- The Library of Congress (MDSConnect, books up to 2014).
- Courtesy of the U.S. National Library of Medicine. The library has not endorsed Paper Research.
- The German National Library (Deutsche Nationalbibliothek), `CC0-1.0`.
- [Open Library](https://openlibrary.org/developers/dumps) of the Internet Archive, the editions of November 2026. Open Library claims no rights of its own in these data.
- The Research Organization Registry (ROR), `CC0-1.0`.

See `assets/publishers/NOTICE.md` for details.

## Bundled CSL styles


The seven built-in citation styles (`vancouver`, `apa-7`, `ama`, `harvard`, `chicago-author-date`, `nature`, and `ieee`) come from the Citation Style Language styles project (`https://github.com/citation-style-language/styles`) via the `hayagriva` archive and are licensed under the Creative Commons Attribution-ShareAlike 3.0 Unported Licence (`CC-BY-SA-3.0`). The same project (`https://citationstyles.org`) made the more than 10,000 other styles in the list of **Select styles…**, under the same licence; see `assets/styles/NOTICE.md`. See `assets/csl/NOTICE.md` for details.
