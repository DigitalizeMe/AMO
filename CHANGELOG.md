# Changelog

All notable changes to the AMO publication package are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

- Enriched ontology `dct:description` (TBox) from the existing English documentation intro (`Documentation/EN/Title_Page_and_Introduction.md`, `Documentation/EN/Section_1_Overview.md`, `Documentation/EN/Section_5_SHACL-Shapes.md`). Class and constraint logic unchanged.
- Klasse `amo:AnchorLine`, Object Property `amo:hasBoundary` und Shapes `amo:AnchorLineGeometryShape` und `amo:WktCrsConsistencyShape` in der Dokumentation ergänzt (TBox unverändert).

## [1.0] — PUBLICATION snapshot

Publication-ready package for **AMO – Area Model Ontology** (`https://w3id.org/cmod/amo`, TBox `owl:versionInfo` 1.0).

- **License:** CC-BY-4.0 (Copyright 2026 Albrecht Vaatz)
- **TBOX:** `TBOX/AMO_TBOX.ttl`
- **SHACL:** `SHACL/AMO_SHACL-Shapes.ttl` (shapes remain in the `amo:` term namespace)
- **SPARQL:** construct queries and series under `SPARQL/`
- **ABox:** validation series under `ABOX/series/` including expected results
- **Documentation:** bilingual Markdown under `Documentation/`
- **Validation:** `VALIDATION.md`, `run_amo_offline.py`, `requirements.txt`

This snapshot prepares the repository layout for transfer to `DigitalizeMe/AMO`; it does not denote a published GitHub Release or Zenodo deposit by itself.
