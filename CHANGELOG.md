# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0](https://github.com/Stadt-Geschichte-Basel/pdf-metadata-enhancer/releases/tag/v1.0.0) - 2026-12-08

### Added

- Zenodo DOI badge, Software Heritage badge, and latest-release badge in `README.md`
- Zenodo concept DOI in `CITATION.cff`
- Citation section in `README.md` with DOI content negotiation examples

### Changed

- Release 1.0.0 as the first stable version
- Bump Python and npm dependencies, including commitizen 6 (requires Node 22.23.5, 24.22.3, or 26.13.1 and later)

## [1.0.0-rc.1](https://github.com/Stadt-Geschichte-Basel/pdf-metadata-enhancer/releases/tag/v1.0.0-rc.1) - 2026-12-03

### Fixed

- Sort CSL records by string id in `get_metadata.py`
- Keep the application producer in both XMP and the PDF Info dictionary
- Align the Contributor Covenant version in `AGENTS.md` with `CODE_OF_CONDUCT.md`

### Added

- Stadt-Geschichte-Basel (SGB) dataset with 88 DOIs and pre-fetched metadata
- DOI metadata harvester script (`src/scripts/get_metadata.py`)
- Comprehensive documentation for SGB dataset in `sgb/README.md`
- Helper script documentation in main README

### Changed

- Updated README.md with SGB dataset documentation
- Updated example files to use real SGB DOIs
- Enhanced project structure documentation
- Updated TODO.md to reflect completed work

### Changed

- Sorted SGB metadata snapshot and DOI list case-insensitively
- Fixed data license badge and prepared Zenodo archival metadata

### Documentation

- Docs for Zenodo added
- Fixed various typos and replaced favicon
- Documented the DOI extraction and metadata fetching workflow

### Features

- Initial version of PDF metadata enhancer CLI
- Support for CSV, TSV, and JSONL input formats
- PDF InfoDict and XMP metadata embedding
- Provenance tracking with sidecar JSON files
