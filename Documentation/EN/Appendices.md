## Appendices

### Glossary

Alphabetical list of key terms from the AMO ontology (plus closely related terms from GeoSPARQL and OULD).

- **amo:Anchor**: Class for spatial anchors within an `amo:Area`. Subclass of `ould:UpdatableEntity`. Each Anchor belongs to exactly one Area (`amo:isAnchorOf`) and must have at least one spatial description (geometry, IFC reference or LinkedData).
- **amo:AnchorLine**: Subclass of `amo:Anchor`. The spatial description is a LINESTRING. A leading CRS IRI in the WKT is allowed and not required. Exclusivity, the area and spatial scope apply as for every anchor. Stationing and IFC linear placement are not part of this class.
- **amo:Area**: Class for spatial scopes (e.g. project areas, construction sites, sub-areas). An Area has at least one Anchor (`amo:hasAnchor`) and at least one CRS information (`amo:hasCRS` or `amo:hasCRSCode`).
- **amo:AreaShape**: SHACL NodeShape for `amo:Area`. Enforces at least one Anchor and at least one CRS information.
- **amo:AreaLifecycleShape**: SHACL NodeShape for `amo:Area` (Warning severity). If `amo:hasAreaLifecycle` is set, at most one `ocp:Lifecycle` may be linked.
- **amo:AnchorShape**: SHACL NodeShape for `amo:Anchor`. Enforces exactly one Area assignment, at least one CRS information and at least one spatial description. Optional: `amo:isSpatialScopeOf` (inverse of hasSpatialScope, typically materialized via CONSTRUCT).
- **amo:GeometryShape**: SHACL NodeShape for `geo:Geometry`. Enforces at least one `geo:asWKT` of type `geo:wktLiteral`.
- **amo:SpatiallyScopedEntityShape**: SHACL NodeShape (with SPARQL target) for top-level spatially scoped entities. Root `ould:UpdatableEntity` (without `ould:hasParent`) require at least one `amo:hasSpatialScope` relationship to an Anchor; child entities inherit scope from the hierarchy. Excluded are `ould:Update` and `ould:LinkedData` (and `amo:Anchor` itself). Convention: file-like objects in the AMO context are `ould:UpdatableEntity`; a plain `prov:Entity` is not checked (no warning).
- **amo:AnchorPhysicalExclusivityShape**: SHACL NodeShape for physical exclusivity per Anchor (at most one physically present entity per Anchor at any point in time). Child, ancestor and siblings that share an anchor ancestor are exceptions in the SPARQL FILTER NOT EXISTS, not extra hits.
- **amo:AnchorLineGeometryShape**: SHACL NodeShape for `amo:AnchorLine` (Violation). The geometry must be a LINESTRING.
- **amo:hasAnchor**: Object Property (Area → Anchor). Links an Area with one or more Anchors.
- **amo:isAnchorOf**: Object Property (Anchor → Area). Inverse of `amo:hasAnchor`. Links an Anchor to exactly one Area.
- **amo:hasSpatialScope**: Object Property. Expected subjects are `prov:Entity` or `ould:UpdatableEntity`. Expected object is `amo:Anchor`. These types are not stated as `rdfs:domain` or `rdfs:range`. SHACL checks them in `amo:HasSpatialScopeUsageShape`.
- **amo:hasAreaLifecycle**: Object Property (Area → ocp:Lifecycle). Links an Area to its OCP Lifecycle.
- **amo:hasCRS**: Object Property. The TBox states no `rdfs:domain` and no `rdfs:range`. SHACL requires at least `amo:hasCRS` or `amo:hasCRSCode` on Area and Anchor and requires each `amo:hasCRS` value to be an IRI.
- **amo:hasCRSCode**: Datatype Property. The TBox states no `rdfs:domain`. The range remains `xsd:string`. SHACL requires at least `amo:hasCRS` or `amo:hasCRSCode` on Area and Anchor.
- **amo:hasGeometry**: Object Property (Anchor → `geo:Geometry`). Links Anchors to GeoSPARQL geometries.
- **amo:refersToIfcElement**: Datatype Property (Anchor → `xsd:string`). Reference to IFC elements (e.g. GlobalIds).
- **geo:Geometry**: Class from GeoSPARQL for geometric objects. Used by AMO via `amo:hasGeometry`; must have at least one `geo:asWKT`.
- **geo:asWKT**: Datatype Property (Geometry → `geo:wktLiteral`). Stores WKT representations of geometries.
- **ould:LinkedData**: Class from OULD for linked files (e.g. IFC, Shapefile, GeoJSON). Can be referenced by Anchors via `ould:hasLinkedData`.
- **ould:hasLinkedData**: Object Property from OULD, by which an entity (e.g. `amo:Anchor`) references `ould:LinkedData` instances.

### References

- **OWL-Time / Temporal modelling**
  - Cox, S. & Little, C. (2022). *Time Ontology in OWL*. W3C Recommendation.

- **GeoSPARQL / Geometry**
  - Open Geospatial Consortium (OGC). *OGC GeoSPARQL – A Geographic Query Language for RDF Data*.

- **PROV-O / Provenance**
  - Lebo, T., Sahoo, S. & McGuinness, D. (2013). *PROV-O: The PROV Ontology*. W3C Recommendation.

- **OULD / cMod ecosystem**
  - [OULD documentation](https://github.com/DigitalizeMe/OULD/tree/main/Documentation/).

- **In the publication package**
  - `TBOX/AMO_TBOX.ttl` – TBox definition of the AMO ontology.
  - `SHACL/AMO_SHACL-Shapes.ttl` – SHACL validation rules for AMO.
  - `ABOX/series/` – AMO example ABOXes (valid, Anchor variants, invalid).
  - `SPARQL/series/CQ*.rq` – 6 Competency Questions (executed by the runner via `_runner/validate.py`).
  - `SPARQL/AMO_publication_CQs.ttl` – parallel CQ catalogue (not loaded by the runner).

### ABOX Series Overview

The AMO ABOX series comprises targeted examples for spatial localisation (Area, Anchor, Spatial Scope). Series files are located in `ABOX/series/`.

**Valid examples:**

| ABOX file | Focus |
|-----------|-------|
| AMO_abox_valid | Canonical example: Area, three Anchors (polygon, IFC ref, LinkedData), cMod hierarchy, Area-Lifecycle |
| AMO_abox_anchor_point_sensor | Point Anchor with sensor |
| AMO_abox_anchor_ifc_only | Anchor with IFC reference only |
| AMO_abox_anchor_gis_linkeddata_only | Anchor with LinkedData only |
| AMO_abox_anchor_three_points_local_ks | Three points, local coordinate system. Height 125 is a chosen example value in metres with no survey source |
| AMO_abox_area_with_boundary | Area with a boundary. The origin polygon is schematic example geometry |
| AMO_abox_gm_multi_anchor_scope | Multi-anchor scope. Origin polygons are schematic example geometry |
| AMO_abox_valid_anchor_exclusivity_endsphase | Deconstruction end only via endsPhase. Stays conformant |
| AMO_abox_valid_prov_entity_without_scope | Plain prov:Entity without hasSpatialScope. Stays conformant |
| AMO_abox_valid_anchorline_coexistence | Two anchor lines with the same linestring and overlapping actual construction intervals. A child inherits the scope. Stays conformant |

**Fail cases (invalid):**

| ABOX file | Focus |
|-----------|-------|
| AMO_abox_invalid_missing_anchor | `amo:AreaShape` at `ex:Area_Project_B`. Area without an anchor |
| AMO_abox_invalid_anchor_no_spatial_description | `amo:AnchorShape` at `ex:Anchor_Invalid_C` |
| AMO_abox_invalid_entity_without_scope | `amo:SpatiallyScopedEntityShape` at `ex:IFC_Project_D_v1` |
| AMO_abox_invalid_scope_wrong_target | `amo:HasSpatialScopeUsageShape` and `amo:SpatiallyScopedEntityShape` at `ex:Entity_WrongScope_E`. `amo:IsSpatialScopeOfUsageShape` at `ex:Area_Project_E` |
| AMO_abox_invalid_ue_without_scope | `amo:SpatiallyScopedEntityShape` at `ex:IFC_Project_U_v1` |
| AMO_abox_invalid_anchor_exclusivity_startsphase | `amo:AnchorPhysicalExclusivityShape` at `ex:Anchor_Excl_Start` |
| AMO_abox_invalid_crs_blank_node | `amo:AreaShape` at `ex:Area_Crs_Blank` |
| AMO_abox_invalid_empty_ifc_ref | Warning `amo:RefersToIfcElementNonEmptyShape` at `ex:Anchor_Empty_Ifc` |
| AMO_abox_invalid_wkt_crs_mismatch | Warning `amo:WktCrsConsistencyShape` at `ex:Geom_Wkt_Mismatch` |
| AMO_abox_invalid_anchorline_no_crs | `amo:AnchorShape` at `ex:Anchor_Line_NoCrs`. Anchor line without a CRS indicator |
| AMO_abox_invalid_anchorline_polygon | `amo:AnchorLineGeometryShape` at `ex:Anchor_Line_Poly`. Polygon instead of LINESTRING |
| AMO_abox_invalid_anchorline_exclusivity | `amo:AnchorPhysicalExclusivityShape` at `ex:Anchor_Line_Excl`. Two actual construction starts and no actual deconstruction end |

**Validation:** `_runner/validate.py` (CONSTRUCT from OCCP package + pyshacl). SPARQL: 6 CQ queries over 22 ABoxes (132 pairs) via `_runner/validate.py`. Reference results in `ABOX/series/expected_results/`.

### Index

- **Classes** (Section 2):  
  `amo:Area`, `amo:Anchor`, `amo:AnchorLine`, `geo:Geometry` (in AMO context), `ould:LinkedData` (in AMO context).

- **Object Properties** (Section 3):  
  `amo:hasAnchor`, `amo:isAnchorOf`, `amo:hasSpatialScope`, `amo:hasAreaLifecycle`, `amo:hasCRS`, `amo:hasGeometry`, `ould:hasLinkedData`.

- **Datatype Properties** (Section 4):  
  `amo:hasCRSCode`, `amo:refersToIfcElement`.

- **SHACL Shapes** (Section 5):  
  `amo:AreaShape`, `amo:AreaLifecycleShape`, `amo:AnchorShape`, `amo:GeometryShape`, `amo:SpatiallyScopedEntityShape`, `amo:AnchorPhysicalExclusivityShape`, `amo:HasSpatialScopeUsageShape`, `amo:IsSpatialScopeOfUsageShape`, `amo:WktCrsConsistencyShape`, `amo:RefersToIfcElementNonEmptyShape`, `amo:AnchorLineGeometryShape`.
