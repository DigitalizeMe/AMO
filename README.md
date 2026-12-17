# AMO – Area Model Ontology

**Part of the [cMod – Chronological Model Ontology Suite](https://github.com/DigitalizeMe/cMod)** (suite IRI: `https://w3id.org/cmod/`)

Publication package of the AMO ontology (Area Model) for spatial location in the cMod context. AMO defines Areas, Anchors and spatial scopes.

**Ontology IRI**: `https://w3id.org/cmod/amo` (term namespace: `https://w3id.org/cmod/amo#`)

**Note:** Integrated CMA examples (Chronological Model ABox) demonstrating all cMod ontologies together live under [cMod/CMA/](https://github.com/DigitalizeMe/cMod/tree/main/CMA/).

## Contents

**Extension (2026):** `amo:hasBoundary` – optional Area boundary (geo:Geometry) for project outline / site envelope. See `AMO_abox_area_with_boundary.ttl`.

| Folder | Contents |
|--------|----------|
| **TBOX/** | `AMO_TBOX.ttl` |
| **SHACL/** | `AMO_SHACL-Shapes.ttl` |
| **SPARQL/** | CONSTRUCT `01_isSpatialScopeOf.rq`; series SELECT CQ1–CQ6 |
| **ABOX/** | `series/` (`AMO_abox_valid`, `AMO_abox_area_with_boundary`, `anchor_*`, `gm_*`, `invalid_*`), `expected_results` |
| **Documentation/** | German (`DE/`) and English (`EN/`) |

## Dependencies

- **OCP** (Ontology for Chronological Processes) – for `amo:hasAreaLifecycle`; sibling package [DigitalizeMe/OCP](https://github.com/DigitalizeMe/OCP) (IRI `https://w3id.org/cmod/ocp`; `owl:imports <https://w3id.org/cmod/ocp>`)
- **OCCP** – phase classes and actual times for `amo:AnchorPhysicalExclusivityShape`. This shape does not read `occp:phaseRealization`. Materialization of `phaseRealization` (`10_phase_realization_flags.rq` or the full OCCP pipeline, `generate_post_graph`) belongs to `ocsh:ActivePhasePrerequisiteShape`. Sibling package [DigitalizeMe/OCCP](https://github.com/DigitalizeMe/OCCP).
- **AMO CONSTRUCT:** `SPARQL/construct/01_isSpatialScopeOf.rq` — run via the unified runner in [DigitalizeMe/cMod](https://github.com/DigitalizeMe/cMod) `_runner/validate.py` (OCCP-minimal `10_phase_realization_flags.rq` from the sibling package **OCCP** + AMO CONSTRUCT; order: OCCP-minimal `10_phase_realization_flags.rq`, then `SPARQL/construct/01_isSpatialScopeOf.rq` — see `_runner/validate.py` in [DigitalizeMe/cMod](https://github.com/DigitalizeMe/cMod) and `SPARQL/construct/README.md`)
- OWL-Time, PROV-O, DCTerms, OULD, GeoSPARQL – referenced via the AMO TBox

## Quick start

### Prerequisites

- Python 3.11+
- `pip install -r requirements.txt` (rdflib, pyshacl, PyYAML; pins in `_runner/requirements_lock.txt`)

### Standalone (this repository)

From this package root (the AMO repository root). GitHub ZIP extracts named `AMO-main` are accepted.

```text
pip install -r requirements.txt
python run_amo_offline.py
```

The bundled `_runner/validate.py` runs this package. Sibling TBox, SHACL and CONSTRUCT copies live under `_shared/deps/` when the other modules are absent.

### Full suite

The unified runner needs all five module folders as siblings (`OCP`, `OCCP`, `OULD`, `AMO`, `cMod`). A clone of only [DigitalizeMe/cMod](https://github.com/DigitalizeMe/cMod) is not sufficient for `validate.py`.

From the suite root (the parent of those five folders):

```text
pip install -r _runner/requirements_lock.txt
python _runner/validate.py --only AMO,AMO_queries,AMO_order
```

The unified runner checks this package in the suites `AMO` (CONSTRUCT OCCP-minimal `10_phase_realization_flags.rq` and AMO `01_isSpatialScopeOf`, then SHACL for all files in `ABOX/series/` per `expected_validation.csv`, including the failcases `AMO_abox_invalid_*`), `AMO_order` (every `.rq` in `SPARQL/construct/` is listed in `AMO_CONSTRUCT_STEMS` and vice versa) and `AMO_queries` (CQs against `ABOX/series/expected_results/`; 6 CQs × 22 ABoxes = 132). Exit 0 means all results match. Results are written to `validation_out/`. With `--only AMO,AMO_queries,AMO_order` only this package is checked.

Runner provided **as is**; use at your own risk.

## Reports

- `validation_out/report.md` of the unified runner (generated per run)
- [`VALIDATION.md`](VALIDATION.md) – release certificate

## Validation (SHACL)

**Reference implementation:** pyshacl. GraphDB SHACL may diverge on `sh:sparql` constraints. AMO shapes live in the term namespace (`amo:…Shape`).

### GraphDB — competency queries (manual)

1. Load TBox + the chosen ABox from `ABOX/series/` (including OCCP-minimal CONSTRUCT if needed).
2. Run the queries under `SPARQL/series/CQ*.rq`.
3. Compare with `ABOX/series/expected_results/*.json`.

## License

CC-BY-4.0 — see [LICENSE](LICENSE).

## Deutsch

**Part of the [cMod – Chronological Model Ontology Suite](https://github.com/DigitalizeMe/cMod)** (suite IRI: `https://w3id.org/cmod/`)

Vollständiges Veröffentlichungspaket der AMO-Ontologie (Area Model) für räumliche Verortung im cMod-Kontext. AMO definiert Gebiete, Anker und räumliche Geltungsbereiche.

**Ontologie-IRI**: `https://w3id.org/cmod/amo` (Term-Namespace: `https://w3id.org/cmod/amo#`)

**Hinweis**: Die integrierten CMA-Beispiele (Chronological Model ABox), die das Zusammenspiel aller cMod-Ontologien demonstrieren, befinden sich im [cMod/CMA/](https://github.com/DigitalizeMe/cMod/tree/main/CMA/) Ordner.

## Inhalt

**Erweiterung (2026):** `amo:hasBoundary` – optionale Gebietsgrenze (geo:Geometry) für Projektumriss, Site-Envelope. Siehe `AMO_abox_area_with_boundary.ttl`.

| Ordner | Inhalt |
|--------|--------|
| **TBOX/** | AMO_TBOX.ttl |
| **SHACL/** | AMO_SHACL-Shapes.ttl |
| **SPARQL/** | 6 CQ-Queries (.rq), Runner |
| **ABOX/** | series (AMO_abox_valid, AMO_abox_area_with_boundary, anchor_*, gm_*, invalid_*), expected_results |
| **Documentation/** | DE und EN |

## Abhängigkeiten

- **OCP** (Ontology for Chronological Processes) – für `amo:hasAreaLifecycle`; Geschwisterpaket [DigitalizeMe/OCP](https://github.com/DigitalizeMe/OCP) (`owl:imports <https://w3id.org/cmod/ocp>`)
- **OCCP** – Phasenklassen und Ist-Zeiten für `amo:AnchorPhysicalExclusivityShape`. Diese Shape liest `occp:phaseRealization` nicht. Die Materialisierung von `phaseRealization` (`10_phase_realization_flags.rq` oder volle OCCP-Pipeline, `generate_post_graph`) gehört zu `ocsh:ActivePhasePrerequisiteShape`.
- **AMO CONSTRUCT:** `SPARQL/construct/01_isSpatialScopeOf.rq` — Ausführung über `_runner/validate.py` in [DigitalizeMe/cMod](https://github.com/DigitalizeMe/cMod) (OCCP-Minimal `10_phase_realization_flags.rq` aus dem Geschwisterpaket **OCCP** + AMO-CONSTRUCT; Reihenfolge: OCCP-Minimal `10_phase_realization_flags.rq`, dann `SPARQL/construct/01_isSpatialScopeOf.rq` — siehe `_runner/validate.py` in [DigitalizeMe/cMod](https://github.com/DigitalizeMe/cMod) und `SPARQL/construct/README.md`)
- OWL-Time, PROV-O, DCTerms, OULD, GeoSPARQL – über AMO-TBox referenziert

## Quick Start

### Voraussetzungen

- Python 3.11+
- `pip install -r requirements.txt` (rdflib, pyshacl, PyYAML; Pins in `_runner/requirements_lock.txt`)

### Standalone (dieses Repository)

Aus diesem Paketroot. GitHub-ZIP-Ordner namens `AMO-main` werden akzeptiert.

```text
pip install -r requirements.txt
python run_amo_offline.py
```

Der mitgelieferte `_runner/validate.py` prüft dieses Paket. TBox, SHACL und CONSTRUCT der Geschwister liegen unter `_shared/deps/`, wenn die anderen Module fehlen.

### Gesamte Suite

Der einheitliche Runner braucht alle fünf Modulordner als Geschwister (`OCP`, `OCCP`, `OULD`, `AMO`, `cMod`). Ein Klon nur von [DigitalizeMe/cMod](https://github.com/DigitalizeMe/cMod) reicht für `validate.py` nicht.

Aus dem Suite-Root (Elternordner dieser fünf Ordner):

```text
pip install -r _runner/requirements_lock.txt
python _runner/validate.py --only AMO,AMO_queries,AMO_order
```

Der Runner prüft dieses Paket in den Suites `AMO` (CONSTRUCT OCCP-Minimal `10_phase_realization_flags.rq` und AMO `01_isSpatialScopeOf`, dann SHACL für alle Dateien in `ABOX/series/` laut `expected_validation.csv`, einschließlich der Failcases `AMO_abox_invalid_*`), `AMO_order` (jede `.rq` in `SPARQL/construct/` steht in `AMO_CONSTRUCT_STEMS` und umgekehrt) und `AMO_queries` (6 CQs je ABox gegen `ABOX/series/expected_results/`). Exit 0 heißt, alle Ergebnisse stimmen. Die Ergebnisse stehen in `validation_out/`. Mit `--only AMO,AMO_queries,AMO_order` wird nur dieses Paket geprüft.

Runner **ohne Gewähr** („as is“).

## Validierungsberichte

- `validation_out/report.md` des PUBLICATION-Runners (je Lauf erzeugt)
- [`VALIDATION.md`](VALIDATION.md) – Release-Zertifikat

## Validation (SHACL)

**Referenzimplementierung:** pyshacl. GraphDB-SHACL kann bei `sh:sparql`-Constraints abweichen. AMO-Shapes liegen im Term-Namespace (`amo:…Shape`).

### GraphDB — Competency Queries (manuell)

1. TBox + gewünschte ABox aus `ABOX/series/` laden (inkl. OCCP-Minimal-CONSTRUCT falls nötig).
2. Queries unter `SPARQL/series/CQ*.rq` ausführen.
3. Mit `ABOX/series/expected_results/*.json` vergleichen.

## Lizenz

CC-BY-4.0 – siehe [LICENSE](LICENSE).
