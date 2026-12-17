## Section 1: Overview of the AMO Ontology

### Ontology Metadata
The AMO ontology is designed as a lightweight module for **spatial modeling** in the cMod context. It integrates existing standards (PROV-O, DCTerms, GeoSPARQL, OULD) and provides a minimal but precise vocabulary for Areas, Anchors, and spatial scopes.

- **Ontology IRI**: `https://w3id.org/cmod/amo` (term namespace: `https://w3id.org/cmod/amo#`)
- **Prefix**: `amo: <https://w3id.org/cmod/amo#>`
- **Imports**: OWL-Time (`http://www.w3.org/2006/time#`), PROV-O, DCTerms, OULD, GeoSPARQL, OCP (enables `amo:hasAreaLifecycle` as subproperty of `ocp:hasLifecycle`)
- **Core Classes**: `amo:Area`, `amo:Anchor`, `amo:AnchorLine`
- **Core Properties**: `amo:hasAnchor` / `amo:isAnchorOf`, `amo:hasSpatialScope`, `amo:hasCRS` / `amo:hasCRSCode`, `amo:hasGeometry` / `amo:refersToIfcElement`, `amo:hasAreaLifecycle`

### Overall Structure
AMO is deliberately compact. Instead of providing a full spatial GIS model, it defines **only the minimal building blocks** needed to bind cMods, IFC files, and documents to spatial regions.

### Logic of the Area Model Ontology (AMO)
The core logic consists of three steps:
1. **Define a project area (Area)** – Create an Area with CRS
2. **Create Anchors within the Area** – With at least one spatial description (geometry, IFC ref, or LinkedData)
3. **Spatially link artefacts** – Bind via `amo:hasSpatialScope` to Anchors

### Relation to Other Ontologies
- **OULD**: Generic containers; AMO uses these for spatial scope information
- **OCP/OCCP**: Temporal flows; AMO adds the spatial dimension

### Coverage and Limits
- **Covered**: Area, Anchor, Spatial Scope, CRS, Geometry, SHACL, `amo:hasAreaLifecycle`, physical presence constraints
- **Not covered**: Reified spatial parthood models; no long ABox learning series like OCP (instead, targeted examples in `ABOX/series/`)

### Complete Functional Overview

| Component | Location | Function |
|-----------|----------|----------|
| **TBox** | TBOX/AMO_TBOX.ttl | Area, Anchor, AnchorLine, hasSpatialScope, hasAreaLifecycle, CRS, Geometry |
| **SHACL** | SHACL/AMO_SHACL-Shapes.ttl | AreaShape, AreaLifecycleShape, AnchorShape, GeometryShape, SpatiallyScopedEntityShape, AnchorPhysicalExclusivityShape, HasSpatialScopeUsageShape, IsSpatialScopeOfUsageShape, WktCrsConsistencyShape, RefersToIfcElementNonEmptyShape, AnchorLineGeometryShape |
| **CONSTRUCT** | (1) AMO package: `01_isSpatialScopeOf.rq`; (2) OCCP **minimal:** `10_phase_realization_flags.rq` for `phaseRealization`, a prerequisite of `ocsh:ActivePhasePrerequisiteShape` and not of `amo:AnchorPhysicalExclusivityShape`; (3) **full CMA chain:** [`../../_shared/materialize_cma_publication.py`](../../_shared/materialize_cma_publication.py) / `_runner/validate.py` |
| **SPARQL** | SPARQL/series/*.rq | 6 CQ queries; reference results in expected_results/ |
| **Dependencies** | OCP, OCCP | amo:hasAreaLifecycle. Exclusivity reads actual times and does not read occp:phaseRealization. |
