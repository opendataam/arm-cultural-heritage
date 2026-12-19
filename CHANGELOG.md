# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Draft technical specification (in Russian) for a multilingual Armenian cultural heritage portal modelled on Europeana: [`docs/tz-heritage-portal.md`](docs/tz-heritage-portal.md). Version 0.2 adopts a component-based architecture around a custom core and adds pipeline orchestration requirements.
- Portal MVP built on the included Goskatalog records: an aggregation pipeline with immutable snapshots, date normalization to EDTF, entity links from the term registry and a volume check that blocks publication; SQLite full-text search with Armenian, Russian and English stemming, facets and cross-language entity expansion; a server-rendered site in Armenian, Russian, English, French and Spanish; a REST API with EDM and schema.org JSON-LD, IIIF Presentation 3.0 manifests and bulk dumps; and Dagster definitions over the pipeline. See [`docs/mvp.md`](docs/mvp.md).
- Resumable Goskatalog image downloader with per-record manifests, `Content-Length` checks, signature-based file extensions, optional SHA-256 verification on resume, cancellation of queued downloads on interrupt, and sample-based volume estimates covering multiple images and unavailable links.
- Deterministic, API-refreshed image sampling with a hard file cap, full API-response caching with refetching of throttled or failed responses, and support for bounded first-iteration downloads.
- Europeana Search/Record API and NEB catalog importers with a shared normalized Parquet schema, response caching, the shared term registry, `source_query_only` review candidates, all matching queries kept in `source_queries`, and detection of unrecognized NEB card layouts.
- Shared Europeana/NEB asset downloader with resumable manifests, an open-rights allowlist for Europeana, a `--max-bytes` file size limit, and a mandatory per-run `--max-files` bound for NEB.
- Armeniana taxonomy with 5 zones, 19 themes, 210 subthemes, and 13 initial person IDs.
- Deterministic field-aware thematic tagger with multi-label Parquet outputs, assignment evidence, person IDs confirmed by strong name forms, separate counts for content-based and typology- or museum-only tagging, taxonomy export, summary reports, and editorial audit samples.
- End-to-end tests for thematic assignments, unclassified records, person confirmation, false substrings, confirmed-only input, the Europeana and NEB importers, rights filtering, and truncated downloads.
- Tagging methodology, Europeana/NEB methodology, and technical specification for the Armeniana web portal.
- `.gitignore` rules that keep downloaded images, files, and HTTP caches out of Git.
- Thematic collection builder `scripts/extract_collection.py` with `confirmed` and `candidate` tiers, regional museum candidate rules, manual labels, and a review listing.
- Hamshen Armenians collection: 14 multilingual terms, 78 manual labels, and a full-corpus result with 63 confirmed and 155 candidate records.
- Collection format documentation in `docs/collections.md` and end-to-end collection tests.

## [1.0.0] - 2026-10-31

### Added

- Initial standalone repository, separated from `opendataam/armenian-keywords`.
- Streaming DuckDB/PyArrow extractor for Armenia-related Goskatalog records, including field-aware decisions, match metadata, deterministic audit samples, and resumable reclassification.
- Field-aware matcher and the 10,296-row multilingual term-registry snapshot used for the published result.
- Current full-corpus outputs with 58,291 included and 86,714 review records, plus the archived first complete result with 50,548 included and 75,968 review records.
- Evaluation tooling, 93 manually labeled records, sample-scoped evaluation reports, and end-to-end tests.
- Registry documentation, JSON Schema, dependency manifests, and MIT license.
